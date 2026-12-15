# Algorithme 1 : Recherche approximative d'un nom

## 1. Objectif et problématique

l'application doit permettre de chercher une personnalité du cinéma ou une oeuvre même en cas de faute d'orthographe , de faute de frappe ou d'oublie de lettre (ex. si l'on saisi '"Leonrda Dicapryo"' ou trouvera quand meme `"Leonardo DiCaprio"` ).

**Contraintes techniques : **

- **Volumétrie :** `name_basics` contient \*\* environ 16M de ligne et `title_basics` environ 13M.
- **Temps de reponse :** la recherche doit rester fluide (dans l'ideal <200ms).
- ** Sécurité :** les requêtes exécutées par PHP utilisent exclusivement le compte `sae_reader` (qui peut juste faire des select ).

## 2. Étude comparative des approches

| Approche                             | Fonctionnement                                                                          | Limite sur notre base (> 15M lignes)                                                                             |
| :----------------------------------- | :-------------------------------------------------------------------------------------- | :--------------------------------------------------------------------------------------------------------------- |
| **Levenshtein en PHP**               | Charger les noms depuis la BDD et calculer la distance d'édition côté serveur web.      | **Inexploitable** : saturation mémoire PHP et temps d'exécution de plusieurs minutes.                            |
| **SQL `ILIKE '%...%'`**              | Recherche de sous-chaîne insensible à la casse.                                         | Ne tolère **aucune faute de frappe** et force un parcours séquentiel complet (`Seq Scan`) sans index spécialisé. |
| **PostgreSQL `pg_trgm` + Index GIN** | Découpage en trigrammes, filtrage par index inversé GIN et tri par score de similarité. | **Solution retenue** : tolère les fautes de frappe et évite le scan complet de la table.                         |

## 3. Principe algorithmique

Un **trigramme** est une suite de 3 caractères consécutifs extraite d'une chaîne normalisée(pas d'accent pas de majuscule ).

_Exemple pour `"chat"` :_ `{"  c", " ch", "cha", "hat", "at "}`

Pour comparer une saisie utilisateur $A$ et un nom en base $B$, PostgreSQL calcule la similarité via l'**indice de Jaccard** :

$$\text{similarity}(A, B) = \frac{\vert{}T(A) \cap T(B)\vert{}}{\vert{}T(A) \cup T(B)\vert{}} \in [0, 1]$$

- $0$ : aucun trigramme en commun.
- $1$ : chaînes identiques.
- Par défaut, l'opérateur `%` retient les candidats dont la similarité est $\ge 0,3$.
