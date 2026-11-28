cat << 'EOF' > README.md
# Nettoyage et exploration de données — Dirty Cafe Sales

## Problème
Auditer et nettoyer un jeu de données de ventes brutes comportant des espaces superflus, des chaînes parasites (`ERROR`, `UNKNOWN`), des types de colonnes inadéquats (`object` au lieu de numérique ou date) et des valeurs manquantes (`NaN`), puis traiter ces valeurs manquantes de manière cohérente avant l'analyse.

## Source des données
Jeu de données `dirty_cafe_sales.csv` (10 000 transactions, 8 colonnes : `Transaction ID`, `Item`, `Quantity`, `Price Per Unit`, `Total Spent`, `Payment Method`, `Location`, `Transaction Date`).

## Ce que j'ai appris
* Standardiser les valeurs manquantes et parasites (`ERROR`, `UNKNOWN`) vers `NaN` avant de convertir les colonnes numériques (`pd.to_numeric`) et dates (`pd.to_datetime`).
* Exploiter les relations métier entre variables (`Total Spent`, `Quantity`, `Price Per Unit` et médiane par `Item`) pour imputer les valeurs manquantes, utiliser la médiane sur les variables numériques discrètes ou asymétriques, et conserver les dates manquantes plutôt que d'inventer des dates de transaction.
* Utiliser `groupby` et des visualisations pour guider les choix de nettoyage et d'imputation[cite: 1].
EOF
