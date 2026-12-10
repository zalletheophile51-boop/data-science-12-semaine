# Nettoyage de données — Dirty Cafe Sales

Projet de nettoyage d'un jeu de données de ventes de café volontairement sale, réalisé avec Python et pandas. Premier livrable d'une formation en Data Science de 12 semaines.

## Problème

Le fichier brut contient 10 000 transactions avec plusieurs défauts qui empêchent toute analyse fiable :

- des espaces superflus dans les textes ;
- des valeurs parasites (`ERROR`, `UNKNOWN`) mélangées aux vraies valeurs ;
- des colonnes numériques et la date stockées en texte (`object`) ;
- des valeurs manquantes (`NaN`), en grande quantité pour `Payment Method` (environ 26 %) et `Location` (environ 33 %).

Objectif : auditer ces défauts, les corriger de façon cohérente et documenter chaque décision.

## Source des données

Jeu de données `dirty_cafe_sales.csv` (Kaggle, « Cafe Sales - Dirty Data for Cleaning Training ») : [https://www.kaggle.com/datasets/rana963/dirty-cafe-sales].

10 000 lignes et 8 colonnes : `Transaction ID`, `Item`, `Quantity`, `Price Per Unit`, `Total Spent`, `Payment Method`, `Location`, `Transaction Date`.

## Méthode

1. **Audit initial** : dimensions, types, valeurs manquantes (nombre et pourcentage), doublons (aucun) et comptage des valeurs parasites par colonne.
2. **Standardisation** : suppression des espaces, puis conversion de `ERROR`, `UNKNOWN` et des cellules vides en `NaN`. Une copie du fichier brut est conservée pour comparer avant et après.
3. **Correction des types** : `Quantity`, `Price Per Unit` et `Total Spent` en numérique (`pd.to_numeric`), `Transaction Date` en date (`pd.to_datetime`).
4. **Colonnes textuelles** (`Item`, `Payment Method`, `Location`) : les valeurs manquantes sont remplacées par la catégorie `Inconnu`, pour ne pas perdre les lignes.
5. **Colonnes numériques**, en deux temps :
   - *Recalcul par la relation métier* `Total Spent = Quantity × Price Per Unit` : quand deux des trois valeurs sont connues, la troisième est déduite. Cela a résolu environ 495 des 533 prix manquants.
   - *Médiane en dernier recours* pour les cas où deux valeurs manquaient en même temps. La médiane a été choisie, plutôt que la moyenne, car `Total Spent` et `Price Per Unit` ont une distribution déséquilibrée et `Quantity` est une variable discrète (nombres entiers de 1 à 5). Le choix a été guidé par des histogrammes.
6. **Dates manquantes** : conservées telles quelles (4,6 %), car il est impossible de deviner une date de transaction.

## Résultats

Pourcentage de valeurs manquantes après conversion des valeurs parasites en `NaN`, avant et après traitement :

| Colonne | Avant | Après |
| --- | --- | --- |
| Quantity | 4,79 % | 0 % |
| Price Per Unit | 5,33 % | 0 % |
| Total Spent | 5,02 % | 0 % |
| Transaction Date | 4,60 % | 4,60 % (conservé volontairement) |
| Item, Payment Method, Location | traités en catégorie `Inconnu` | 0 % |

Les dimensions restent identiques : 10 000 lignes et 8 colonnes, car aucune ligne n'a été supprimée.

## Ce que j'ai appris

- Standardiser les valeurs parasites vers `NaN` **avant** de convertir les types, sinon la conversion échoue.
- Exploiter les relations entre variables pour **recalculer** une valeur manquante plutôt que la deviner.
- Choisir moyenne ou médiane selon la forme de la distribution, avec un histogramme comme preuve.
- Expliquer chaque décision de nettoyage, y compris celle de ne **pas** remplir une colonne.

## Limites et pistes d'amélioration

- Le contrôle `groupby("Item")` sur les prix a été fait après les remplissages par la médiane, donc il mélange vrais prix et prix imputés. À refaire **avant** l'imputation : chaque article semble avoir un prix unique, ce qui permettrait de retrouver la plupart des prix restants sans médiane.
- Les colonnes `Quantity`, `Price Per Unit` et `Total Spent` restantes sont remplies séparément : la relation `Total = Quantity × Price` n'est donc pas garantie sur toutes les lignes imputées. Un contrôle final du nombre de lignes incohérentes est à ajouter.
- Les 38 prix qui n'étaient pas recalculables correspondent à des lignes où il manquait aussi une autre valeur.

## Comment reproduire

1. Installer Python 3.12 et les bibliothèques : `pip install pandas numpy matplotlib jupyter`.
2. Placer `dirty_cafe_sales.csv` dans le même dossier que le notebook.
3. Ouvrir le notebook avec Jupyter, puis exécuter *Kernel → Restart & Run All*.

## Contenu du dépôt

- `test1.ipynb` : le notebook de nettoyage (à renommer, par exemple `nettoyage_cafe.ipynb`) ;
- `journal-formation.md` : le journal de suivi de la formation ;
- `README.md` : ce fichier.
