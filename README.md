# Seattle Building Energy Benchmarking 2016

Prediction of the **energy consumption** (`SiteEnergyUse(kBtu)`) and the **CO2 emissions** (`TotalGHGEmissions`) of non-residential buildings in Seattle, from their physical characteristics. We also measure how useful the **ENERGY STAR score** is.

## Files

| File | Content |
|---|---|
| `EDA.ipynb` | Full notebook: EDA, cleaning, encoding, PCA, models, tuning, ENERGY STAR (all choices explained in the cells) |
| `2016-building-energy-benchmarking-6af870b7ba821669818300.csv` | The data (3,376 rows, 46 columns) |
| `variable-6afac40ad2511856277407.ipynb` | Description of every column |
| `requirements.txt` | Python libraries needed |

## How to run

```bash
python3 -m venv venv
source venv/bin/activate          # Windows: venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook EDA.ipynb        # then Run All
```
The notebook reads the CSV from the same folder. It runs from start to end without error (about 1 minute) and gives the same results each time (`random_state = 42`).

## What the notebook does

1. **EDA (sections 1-16)**: structure, missing values, zeros and negatives, outliers, consistency of energy sources and EUI, ENERGY STAR score, correlations, data leakage.
2. **Cleaning (19-20)**: 1,666 -> 1,630 properties; missing values filled with the training median inside a pipeline; log of skewed areas.
3. **Encoding (21)**: one-hot encoding, final dataset 1,630 x 50, all numeric; targets in log.
4. **PCA (23)**: 37 components keep 95% of the variance.
5. **Models (24-25)**: Dummy, Linear Regression, Ridge, Random Forest, Gradient Boosting (with 5-fold cross-validation); overfitting check with train/test gap and learning curve.
6. **Tuning (26)**: GridSearchCV on Gradient Boosting, compared with the default model.
7. **ENERGY STAR (28)**: same buildings and same split, with and without the score.

## Main results (test set)

| Target | Default Gradient Boosting R2 | Tuned R2 |
|---|---|---|
| Energy | 0.660 | 0.657 |
| Emissions | 0.455 | 0.473 |

- Total floor area is the most important input.
- PCA did not improve the models; Random Forest overfits.
- The ENERGY STAR score adds about +0.04 to +0.06 R2 but is missing for 34% of properties and is partly built from the energy itself (leakage), so it is not recommended as a main input.

## Group
Group 4: KABDANI Sami, VOISIN GALINDO HERNANDEZ Xareni, CHANSELME Saleh
