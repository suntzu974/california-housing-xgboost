# California Housing avec XGBoost

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/suntzu974/california-housing-xgboost/blob/main/california_housing_xgboost.ipynb)

Prédiction de la valeur médiane des logements en Californie (jeu de données **California Housing** de `scikit-learn`) à l'aide de `XGBRegressor` avec arrêt anticipé (*early stopping*).

> La variable cible est exprimée en centaines de milliers de dollars.

## Contenu du dépôt

- [`california_housing_xgboost.ipynb`](california_housing_xgboost.ipynb) — Notebook principal : chargement des données, découpage train / validation / test (60 % / 20 % / 20 %), entraînement `XGBRegressor` avec `early_stopping_rounds=50` et évaluation (RMSE, MAE, R²).
- [`requirements.txt`](requirements.txt) — Dépendances Python.

## Résultats observés

Meilleure itération : **959**

| Jeu        | RMSE   | MAE    | R²     |
| ---------- | ------ | ------ | ------ |
| Train      | 0.1773 | 0.1281 | 0.9763 |
| Validation | 0.4497 | 0.2958 | 0.8528 |
| Test       | 0.4413 | 0.2875 | 0.8514 |

## Exécution locale

```bash
pip install -r requirements.txt
jupyter notebook california_housing_xgboost.ipynb
```
