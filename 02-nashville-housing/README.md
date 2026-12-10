# Nettoyage de données — Nashville Housing (2013-2016)

Projet de nettoyage d'un jeu de données de ventes de maisons à Nashville, réalisé avec Python et pandas. Deuxième livrable d'une formation en Data Science de 12 semaines.

## Problème

Le fichier brut contient 56 636 ventes immobilières et 31 colonnes. Plusieurs défauts empêchent une analyse fiable :

- deux colonnes d'index en double (`Unnamed: 0.1` et `Unnamed: 0`), qui cachent des lignes en double ;
- une date de vente stockée en texte (`object`) ;
- de nombreuses valeurs manquantes, dont 19 colonnes vides à plus de 50 % ;
- des variantes d'une même catégorie dans `Land Use` ;
- des prix de vente très asymétriques (de 50 $ à plus de 54 millions de dollars).

Objectif : auditer ces défauts, les corriger quand c'est justifié, et documenter chaque décision, y compris celle de ne pas remplir certaines colonnes.

## Source des données

Fichier `Nashville_housing_data_2013_2016.csv` (Kaggle) : [colle ici le lien de la page Kaggle d'où tu as téléchargé le fichier].

56 636 lignes et 31 colonnes, pour des ventes du 2 janvier 2013 au 31 octobre 2016.

Le fichier de données n'est pas inclus dans ce dépôt. Télécharge-le depuis le lien ci-dessus.

## Méthode

1. **Audit initial** : dimensions, types (`info`), doublons, nombre de valeurs distinctes par colonne, et recherche des valeurs parasites `error` et `unknown` dans toutes les colonnes (sans tenir compte des majuscules). Une seule valeur trouvée : `Property City = UNKNOWN`. Une copie du fichier brut (`data_org`) est gardée pour comparer avant et après.
2. **Standardisation** : suppression des espaces au début et à la fin de chaque colonne texte.
3. **Colonnes d'index** : `Unnamed: 0.1` et `Unnamed: 0` sont identiques au numéro de ligne, donc supprimées.
4. **Doublons** : le premier comptage donne 0 doublon, car les deux colonnes d'index sont différentes à chaque ligne. Après leur suppression, on trouve **103 doublons** (206 lignes concernées). Ils sont supprimés : 56 636 → 56 533 lignes.
5. **`Suite/ Condo #`** : supprimée. Elle est vide à 89,2 %, mais ce n'est pas un défaut : elle n'est renseignée que pour les condos. Conséquence assumée : on perd les numéros d'unité des condos.
6. **`Sale Date`** : convertie de texte en date (`pd.to_datetime`). Aucune date invalide.
7. **Adresse et ville manquantes** : les 159 valeurs manquantes de `Property Address` et `Property City` sont remplacées par `inconnu`, pour ne pas perdre ces lignes.
8. **`Land Use`** : `VACANT RES LAND` est fusionnée avec `VACANT RESIDENTIAL LAND`, et la valeur cassée `GREENBELT/RES` + saut de ligne + `GRRENBELT/RES` est renommée `GREENBELT/RES`. De 39 à 38 catégories.
9. **Colonnes à plus de 50 % de manquants** : listées (19 colonnes, entre 54 % et 57 %) et conservées telles quelles, car les remplir reviendrait à inventer des données.
10. **`Sale Price`** : moyenne et médiane comparées.
11. **Tableau avant/après** : types et nombre de manquants par colonne.

## Résultats

| Mesure | Avant | Après |
| --- | --- | --- |
| Lignes | 56 636 | 56 533 |
| Colonnes | 31 | 28 |
| Type de `Sale Date` | texte (`object`) | date (`datetime64`) |
| Manquants dans `Property Address` et `Property City` | 159 chacune | 0 |
| Catégories de `Land Use` | 39 | 38 |
| Colonnes à plus de 50 % de manquants | 19 | 19 (conservées volontairement) |

Prix de vente : **moyenne 327 502 $**, **médiane 205 875 $**, écart de 121 627 $. La moyenne est tirée vers le haut par quelques ventes très élevées, donc la médiane décrit mieux une vente typique.

## Ce que j'ai appris

- Les colonnes d'identifiant ou d'index **cachent les doublons** : il faut les retirer avant de compter.
- Une colonne vide n'est pas toujours une colonne à remplir : `Suite/ Condo #` est vide parce qu'elle ne s'applique qu'aux condos.
- Un test mal écrit donne un faux sentiment de sécurité : avec une faute de frappe (`unknow`), la recherche de valeurs parasites ne trouvait rien.
- Quand moyenne et médiane sont très différentes, la distribution est déséquilibrée et la médiane est plus fiable.
- Documenter pourquoi on ne remplit pas une colonne est aussi important que de remplir les autres.

## Limites et pistes d'amélioration

- **Bloc de 9 colonnes vide en même temps** : `Address`, `City`, `State`, `Acreage`, `Tax District`, `Neighborhood`, `Land Value`, `Building Value` et `Total Value` manquent ensemble sur les mêmes 30 562 lignes (54,1 %), jamais partiellement, et aucun condo ne figure dans le groupe complet. Ce motif n'est pas exploré dans ce notebook : il suggère une source de données qui n'a pas été reliée aux ventes. À analyser ensuite.
- **Variantes de `Land Use` restantes** : `CONDO` et `RESIDENTIAL CONDO`, ainsi que `VACANT RESIENTIAL LAND` (faute de frappe présente dans les données d'origine), n'ont pas été fusionnées dans cette version.
- **Deux conventions pour une valeur inconnue** : `inconnu` (les 159 valeurs que j'ai remplies) et `UNKNOWN` (1 valeur d'origine dans `Property City`).
- **Prix extrêmes non vérifiés** : minimum 50 $ et maximum 54 278 060 $.

## Comment reproduire

1. Installer Python 3 et les bibliothèques : `pip install pandas numpy jupyter`.
2. Télécharger `Nashville_housing_data_2013_2016.csv` depuis le lien de la section « Source des données » et le placer dans le même dossier que le notebook.
3. Ouvrir `nettoyage_nashville.ipynb` avec Jupyter, puis exécuter *Kernel → Restart & Run All*.

## Contenu du dossier

- `nettoyage_nashville.ipynb` : le notebook de nettoyage ;
- `README.md` : ce fichier.
