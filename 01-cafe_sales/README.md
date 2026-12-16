# Nettoyage et exploration de données — Dirty Cafe Sales

Projet de nettoyage, puis d'analyse exploratoire, d'un jeu de données de ventes de café volontairement sale, réalisé avec Python, pandas et seaborn. Premier livrable d'une formation en Data Science de 12 semaines.

## Problème

Le fichier brut contient 10 000 transactions avec plusieurs défauts qui empêchent toute analyse fiable :

- des espaces superflus dans les textes ;
- des valeurs parasites (`ERROR`, `UNKNOWN`) mélangées aux vraies valeurs ;
- des colonnes numériques et la date stockées en texte (`object`) ;
- des valeurs manquantes, importantes pour `Location` (39,6 %), `Payment Method` (31,8 %) et `Item` (9,7 %) une fois les valeurs parasites comptées.

Objectif : nettoyer ces données de façon cohérente et documentée, puis les explorer pour en tirer des constats chiffrés.

## Source des données

Jeu de données `dirty_cafe_sales.csv` (Kaggle, « Cafe Sales - Dirty Data for Cleaning Training ») : [colle ici le lien Kaggle].

10 000 lignes et 8 colonnes : `Transaction ID`, `Item`, `Quantity`, `Price Per Unit`, `Total Spent`, `Payment Method`, `Location`, `Transaction Date`.

Le fichier de données n'est pas inclus dans ce dépôt. Télécharge-le depuis le lien ci-dessus.

## Méthode

### Nettoyage

1. **Audit initial** : dimensions, types, valeurs manquantes (nombre et pourcentage), doublons (aucun) et comptage des valeurs parasites par colonne. Une copie du fichier brut est conservée pour comparer avant et après.
2. **Standardisation** : suppression des espaces, puis conversion de `ERROR`, `UNKNOWN` et des cellules vides en `NaN`.
3. **Correction des types** : `Quantity`, `Price Per Unit` et `Total Spent` en numérique (`pd.to_numeric`), `Transaction Date` en date (`pd.to_datetime`).
4. **Colonnes textuelles** (`Item`, `Payment Method`, `Location`) : les valeurs manquantes sont remplacées par la catégorie `Inconnu`, pour ne pas perdre les lignes.
5. **Colonnes numériques**, en privilégiant ce qui peut être déduit plutôt que deviné :
   - *Prix* : chaque article a un prix unique. Les prix manquants sont remplis avec le prix de leur article (479 sur 533), puis recalculés par `Total Spent / Quantity` (48). Il en reste 6.
   - *Quantité et total* : `Quantity = Total Spent / Price Per Unit` (456 recalculées sur 479) et `Total Spent = Quantity × Price Per Unit` (479 recalculés sur 502).
   - *Médiane en dernier recours* pour les 52 valeurs restantes (23 quantités, 6 prix, 23 totaux), quand deux des trois colonnes manquaient sur la même ligne.
6. **Dates manquantes** : conservées telles quelles (460 lignes, 4,6 %), car il est impossible de deviner une date de transaction.

### Exploration (7 questions)

Taille, types, manquants (y compris les `Inconnu` cachés), distributions (histogrammes), valeurs aberrantes (règle Q3 + 1,5 × écart interquartile, puis vérification de leur légitimité), corrélations (carte de chaleur) et segments (nombre de ventes, quantité, total et moyenne par article, lieu, moyen de paiement et mois).

## Résultats du nettoyage

Pourcentage de valeurs manquantes après conversion des valeurs parasites en `NaN`, avant et après traitement :

| Colonne | Avant | Après |
| --- | --- | --- |
| Quantity | 4,79 % | 0 % |
| Price Per Unit | 5,33 % | 0 % |
| Total Spent | 5,02 % | 0 % |
| Transaction Date | 4,60 % | 4,60 % (conservé volontairement) |
| Item | 9,69 % | 0 % (catégorie `Inconnu`) |
| Payment Method | 31,78 % | 0 % (catégorie `Inconnu`) |
| Location | 39,61 % | 0 % (catégorie `Inconnu`) |

Les dimensions restent identiques : 10 000 lignes et 8 colonnes, car aucune ligne n'a été supprimée.

## Résultats de l'exploration

Les ventes totalisent 89 280 $. Par article :

| Article | Ventes | Total (\$) | Moyenne par vente (\$) |
| --- | --- | --- | --- |
| Salad | 1 148 | 17 361,0 | 15,12 |
| Sandwich | 1 131 | 13 748,0 | 12,16 |
| Smoothie | 1 096 | 13 360,0 | 12,19 |
| Juice | 1 171 | 10 539,0 | 9,00 |
| Cake | 1 139 | 10 412,0 | 9,14 |
| Inconnu | 969 | 8 531,5 | 8,80 |
| Coffee | 1 165 | 7 112,0 | 6,10 |
| Tea | 1 089 | 4 968,5 | 4,56 |
| Cookie | 1 092 | 3 248,0 | 2,97 |

### Constats

1. **La quantité moyenne par vente est d'environ 3 partout** : de 2,97 à 3,05 selon l'article, le lieu et le moyen de paiement.
2. **Le total dépend du prix et de la quantité, qui sont indépendants entre eux** : `Total Spent` est corrélé à `Quantity` (0,70) et à `Price Per Unit` (0,65), alors que `Quantity` et `Price Per Unit` ne le sont presque pas (0,007). C'est cohérent avec `Total Spent = Quantity × Price Per Unit`.
3. **Les valeurs extrêmes de `Total Spent` ne sont pas des erreurs** : 269 ventes à 25 $ dépassent la borne de 24 $, mais 25 $ est le maximum possible (5 unités × 5 $ pour la salade).
4. **Deux distributions sont à peu près symétriques, une ne l'est pas** : `Quantity` (moyenne 3,03, médiane 3,0) et `Price Per Unit` (moyenne 2,95, médiane 3,0) sont proches de la symétrie. `Total Spent` est étirée vers la droite (moyenne 8,93 supérieure à la médiane 8,0).

## Ce que j'ai appris

- Standardiser les valeurs parasites vers `NaN` **avant** de convertir les types, sinon la conversion échoue.
- **Déduire** une valeur manquante à partir d'une relation (un article = un prix, `Total = Quantité × Prix`) est plus fiable que la remplacer par une moyenne ou une médiane.
- Un manquant peut se **cacher derrière un texte** : après le remplacement par `Inconnu`, `isnull()` n'en voit plus aucun.
- Une valeur extrême selon une règle statistique n'est pas forcément une erreur : il faut la comparer à ce que la logique du métier autorise.
- Pour comparer des segments, regarder le nombre de ventes, le total **et** la moyenne : le total seul avantage les gros groupes.

## Limites et pistes d'amélioration

- **25 lignes** ont `Quantity × Price Per Unit ≠ Total Spent`, parce que les valeurs restantes ont été remplies séparément par la médiane. Un contrôle final et une correction sont à ajouter.
- **Beaucoup d'inconnus** : 39,6 % des lieux et 31,8 % des moyens de paiement sont `Inconnu`, ce qui limite la fiabilité des comparaisons par lieu et par paiement.
- **460 ventes sans date** (4 173,5 $, soit 4,7 % du total) sont absentes de l'analyse par mois.
- **Les 969 lignes dont l'article est `Inconnu`** n'ont pas de prix de référence : leur prix n'a pu être déduit que du total et de la quantité.

## Comment reproduire

1. Installer Python 3 et les bibliothèques : `pip install pandas numpy matplotlib seaborn jupyter`.
2. Télécharger `dirty_cafe_sales.csv` depuis le lien de la section « Source des données » et le placer dans le même dossier que le notebook.
3. Ouvrir `nettoyage_cafe_sales.ipynb` avec Jupyter, puis exécuter *Kernel → Restart & Run All*.

## Contenu du dépôt

- `nettoyage_cafe_sales.ipynb` : le notebook de nettoyage et d'exploration ;
- `README.md` : ce fichier.
