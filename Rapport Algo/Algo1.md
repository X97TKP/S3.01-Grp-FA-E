# Algorithme 1 : Recherche approximative d'un nom

## 1. Objectif et problématique

L'application doit permettre de chercher une personnalité du cinéma ou une oeuvre même en cas de faute d'orthographe, de faute de frappe ou d'oubli de lettre (par exemple si on saisi `"Leonrda Dicapryo"`, on doit quand meme retrouver `"Leonardo DiCaprio"`).

Contraintes techniques :
- Volumétrie : `name_basics` contient 15 818 137 lignes et `title_basics` 12 965 577 lignes.
- Temps de reponse : la recherche doit rester fluide pour l'utilisateur (dans l'idéal sous quelques centaines de ms).
- Sécurité : les requêtes exécutées par PHP utilisent uniquement le compte `sae_reader` (qui a juste les droits `SELECT`) et des requêtes préparées PDO.

## 2. Étude comparative des approches

| Approche | Fonctionnement | Limite sur notre base (> 15M lignes) |
| --- | --- | --- |
| Levenshtein en PHP | Charger les noms depuis la BDD et calculer la distance d'édition côté serveur web. | Inexploitable : saturation mémoire PHP et temps d'exécution de plusieurs minutes. |
| SQL `ILIKE '%...%'` | Recherche de sous-chaîne insensible à la casse. | Ne tolère aucune faute de frappe (`'%Leonrda Dicapryo%'` renvoie 0 ligne) et force un parcours complet sans index spécialisé. |
| PostgreSQL `pg_trgm` + Index GIN | Découpage en trigrammes, filtrage par index inversé GIN et tri par score de similarité. | Solution retenue : tolère les fautes de frappe et évite le scan complet de la table. |

## 3. Principe algorithmique

Un trigramme est une suite de 3 caractères consécutifs extraite d'une chaîne mise en minuscules (avec deux espaces ajoutés au début et un à la fin).

Exemple pour `"chat"` : `{"  c", " ch", "cha", "hat", "at "}`

Pour comparer une saisie utilisateur A et un nom en base B, PostgreSQL calcule la similarité avec l'indice de Jaccard :

`similarity(A, B) = |T(A) ∩ T(B)| / |T(A) ∪ T(B)|` (résultat entre 0 et 1)

- 0 : aucun trigramme en commun.
- 1 : chaînes identiques.
- Par défaut, l'opérateur `%` garde les candidats dont la similarité est >= 0,3.

L'index GIN (Generalized Inverted Index) stocke un dictionnaire inversé qui associe chaque trigramme à la liste des lignes ou il apparait. Lors d'une recherche, PostgreSQL ne consulte que les lignes qui partagent des trigrammes avec la saisie au lieu de lire les 15,8 millions de ligne.

## 4. Implémentation technique

### A. Préparation de la base PostgreSQL

```sql
-- Activation de l'extension officielle PostgreSQL
CREATE EXTENSION IF NOT EXISTS pg_trgm;

-- Création de l'index GIN sur les noms de personnalités
CREATE INDEX idx_name_basics_trgm
ON name_basics USING gin (primaryname gin_trgm_ops);

-- Même principe pour la recherche approximative sur les titres de films
CREATE INDEX idx_title_basics_trgm
ON title_basics USING gin (primarytitle gin_trgm_ops);
```

### B. Requête SQL retenue

```sql
SELECT nconst,
       primaryname,
       similarity(primaryname, :recherche) AS score
FROM name_basics
WHERE primaryname % :recherche
ORDER BY score DESC
LIMIT 10;
```

Il faut bien utiliser l'opérateur `%` dans le `WHERE` : c'est lui qui permet à PostgreSQL de passer par l'index `idx_name_basics_trgm`. Si on écrivait directement `WHERE similarity(primaryname, :recherche) >= 0.3`, l'index ne serait pas utilisé et la base ferait un scan complet de la table.

### C. Intégration côté PHP (PDO)

```php
<?php
function rechercherPersonneApproximative(PDO $pdo, string $saisie, int $limite = 10): array
{
    $saisie = trim($saisie);
    if (mb_strlen($saisie) < 3) {
        return [];
    }

    $sql = "
        SELECT nconst,
               primaryname,
               ROUND(similarity(primaryname, :q)::numeric, 3) AS score
        FROM name_basics
        WHERE primaryname % :q
        ORDER BY score DESC
        LIMIT :limite
    ";

    $stmt = $pdo->prepare($sql);
    $stmt->bindValue(':q', $saisie, PDO::PARAM_STR);
    $stmt->bindValue(':limite', $limite, PDO::PARAM_INT);
    $stmt->execute();

    return $stmt->fetchAll(PDO::FETCH_ASSOC);
}
```

On bloque volontairement les recherches de moins de 3 caractères parce qu'il y a trop peu de trigrammes et ca remonterait beaucoup trop de candidats inutiles. Les paramètres sont passés avec `bindValue` pour éviter les injections SQL.

## 5. Jeux d'essais et benchmarks (EXPLAIN ANALYZE)

Tous les tests ci-dessous ont été lancés directement sur notre conteneur `db_dev` (PostgreSQL 16, avec le compte `sae_reader`) sur le serveur Dell OptiPlex 7050 (4 cœurs, 7,5 Go de RAM, config PostgreSQL par défaut avec `shared_buffers = 128MB` et `work_mem = 4MB`), sur la table `name_basics` entière (15 818 137 lignes).

### A. Comparaison sans index vs avec index GIN (`"Leonrda Dicapryo"`)

| Méthode | Plan d'exécution | Temps | Résultat principal |
| --- | --- | --- | --- |
| `ILIKE '%Leonrda Dicapryo%'` | Bitmap Index Scan (`idx_name_basics_trgm`) | 1 402 ms | Aucun résultat (0 ligne) |
| `pg_trgm` sans index (`enable_bitmapscan = off`) | Parallel Seq Scan (2 workers) | 42 171 ms (~42,2 s) | `Leonardo DiCaprio` (0,400) |
| `pg_trgm` avec index GIN (à froid) | Bitmap Index Scan + Bitmap Heap Scan | 5 445 ms | `Leonardo DiCaprio` (0,400) |
| `pg_trgm` avec index GIN (à chaud) | Bitmap Index Scan + Bitmap Heap Scan | 142,7 ms | `Leonardo DiCaprio` (0,400) |

À chaud, l'index GIN rend la requête quasiment 300 fois plus rapide qu'un parcours séquentiel complet.

### B. Résultats sur plusieurs jeux d'essais

| Saisie testée | Type d'erreur | 1er résultat pertinent | Score | Candidats index | Temps à froid | Temps à chaud |
| --- | --- | --- | --- | --- | --- | --- |
| `Leonrda Dicapryo` | Inversion + faute | `Leonardo DiCaprio` (`nm0000138`) | 0,400 | 560 | 5 445 ms | 142,7 ms |
| `Thieri Lermite` | Phonétique / oublis | `Thierry Lhermitte` (`nm0508293`) | 0,435 | 5 543 | 14 119 ms | 301,7 ms |
| `Jon Travolta` | Oubli de lettre | `John Travolta` (`nm0000237`, 3e) | 0,688 | 57 134 | 14 197 ms | 554,3 ms |
| `Harrison Ford` | Nom exact (seuil 0,3) | `Harrison Ford` | 1,000 | 59 288 | 14 742 ms | - |
| `Harrison Ford` | Nom exact (seuil 0,4) | `Harrison Ford` | 1,000 | 37 089 | - | 558,6 ms |

Petite remarque sur `"Jon Travolta"` : `Travolta` (0,692) et `Joey Travolta` (0,688) sortent juste avant ou à égalité avec `John Travolta` (0,688), tout simplement parce que l'algo regarde uniquement la ressemblance du texte et pas la popularité de l'acteur.

### C. Extrait d'un plan d'exécution (`EXPLAIN ANALYZE`)

```text
Limit  (cost=6203.81..6203.83 rows=10 width=28) (actual time=5444.443..5444.451 rows=10 loops=1)
  ->  Sort  (cost=6203.81..6207.76 rows=1582 width=28) (actual time=5444.440..5444.444 rows=10 loops=1)
        Sort Key: (similarity(primaryname, 'Leonrda Dicapryo'::text)) DESC
        Sort Method: quicksort  Memory: 26kB
        ->  Bitmap Heap Scan on name_basics  (actual time=1708.416..5444.295 rows=20 loops=1)
              Recheck Cond: (primaryname % 'Leonrda Dicapryo'::text)
              Rows Removed by Index Recheck: 540
              Heap Blocks: exact=554
              ->  Bitmap Index Scan on idx_name_basics_trgm  (actual time=1675.918..1675.919 rows=560 loops=1)
                    Index Cond: (primaryname % 'Leonrda Dicapryo'::text)
Planning Time: 1.406 ms
Execution Time: 5444.655 ms
```

On voit bien que PostgreSQL n'a eu a lire que 554 blocs dans la table pour vérifier 560 candidats, et n'en garder que 20 au final après le recheck du seuil.

## 6. Réglages de la base et limites observées

- Place prise par l'index GIN : sur `db_dev`, `idx_name_basics_trgm` fait 460 Mo (sur une table `name_basics` de 3 156 Mo au total avec ses autres index). C'est raisonnable vu le gain de temps, par contre ca ralentit beaucoup les insertions en masse, donc il faut toujours créer l'index après le chargement `COPY`. L'index équivalent `idx_title_basics_trgm` sur `title_basics` n'est pas encore créé sur `db_dev` et devra etre ajouté si on met la même recherche sur les titres de films.
- Mémoire PostgreSQL (`shared_buffers` / `work_mem`) : la grosse différence entre les temps à froid (5 à 14 s) et à chaud (140 à 550 ms) vient surtout de la config par défaut de PostgreSQL (`shared_buffers = 128MB` et `work_mem = 4MB`), alors que l'index seul pèse 460 Mo. Comme le serveur a 7,5 Go de RAM (avec environ 4,8 Go dispo), passer `shared_buffers` à `1GB` ou `2GB` et `work_mem` à `16MB` aidera à garder l'index en RAM plus longtemps.
- Réglage du seuil de similarité : avec le seuil par défaut (0,3), les noms ou prénoms tres courants remontent enormément de candidats (pres de 60 000 pour `"Harrison Ford"`). En passant le seuil à 0,4 via `SET pg_trgm.similarity_threshold = 0.4` (ou `SELECT set_limit(0.4)`), on tombe de 59 288 à 37 089 candidats et de 45 921 à 30 436 blocs lus. Par contre il ne faut pas monter trop haut : `"Leonrda Dicapryo"` n'a qu'un score de 0,400, donc à 0,45 on ne le trouverait plus.
- Limites qu'on a remarquées :
  - En dessous de 3 caractères, il y a trop peu de trigrammes pour avoir des résultats propres.
  - `pg_trgm` ne retire pas les accents tout seul : si besoin dans l'appli, on pourra ajouter l'extension `unaccent` plus tard.
  - Le tri se base uniquement sur l'orthographe, donc un homonyme inconnu peut parfois passer devant un acteur connu (on pourra croiser avec le nombre de films ou les notes pour améliorer l'ordre d'affichage).
