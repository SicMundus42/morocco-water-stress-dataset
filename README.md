# Regional Water Stress Prediction in Morocco

Predicting monthly evapotranspiration (ETP) across four Moroccan basins with multiple linear regression, implemented in both Python and R.

## Overview

**Question:** Can we predict monthly ETP (mm/month) from temperature, humidity and rainfall?

| Item | Description |
|---|---|
| Basins | Loukkos (North), Bouregreg (Center), Souss-Massa (South-West), Draa (South-East) |
| Period | January 2014 to December 2024 |
| Dataset | 528 monthly rows, no missing values |
| Train set | 2014–2021 (384 rows) |
| Test set | 2022–2024 (144 rows) |

## Variables

| Column | Role | Unit |
|---|---|---|
| `evapotranspiration_mm` | Target | mm/month |
| `temperature_c` | Predictor | °C |
| `humidity_pct` | Predictor | % |
| `precipitation_mm` | Predictor | mm/month |

## Model

```
ETP = 81.4391 + 6.9520 × Temperature − 1.3951 × Humidity − 0.1008 × Rain
```

## Results

| Set | MAE (mm/month) | RMSE (mm/month) | R² |
|---|---|---|---|
| Train (2014–2021) | 17.048 | 20.480 | 0.8848 |
| Test (2022–2024) | 18.614 | 22.482 | 0.8518 |

- All three predictors are significant (p < 0.01).
- VIF values (1.81, 2.06, 1.73) indicate no problematic multicollinearity.
- Python and R give the same results, apart from rounding.

## Data sources

| Source | Used for | Period |
|---|---|---|
| [Miyah.ma](https://www.miyah.ma) | Climate for Loukkos, Bouregreg and Draa; dam fill rates | 2014–2024 |
| [Open-Meteo (ERA5)](https://open-meteo.com) | Rain, temperature and ETP for Souss-Massa | 2014–2024 |
| [NASA POWER](https://power.larc.nasa.gov) | Relative humidity for Souss-Massa | 2014–2024 |
| ABH Souss-Massa | Station rainfall check and Oued Souss flow | 2014–2024 |
| MAPMDREF | National crop production (exploration only) | 2014–2022 |

## Main files

| File | Description |
|---|---|
| `prepare_maroc4.py` | Builds the 4-basin dataset |
| `train_maroc4.csv` | Training data |
| `test_maroc4.csv` | Test data |
| `analyse_maroc4.R` | Regression, VIF and diagnostics in R |
| `Regional_Water_Stress_Prediction_in_Morocco.pdf` | Full study report |

## Getting started

### Requirements

```bash
# Python
pip install pandas matplotlib statsmodels scikit-learn
```

```r
# R
install.packages(c("car", "lmtest"))
```

### Run

```bash
python prepare_maroc4.py   # prepare the data (needs the source files)
Rscript analyse_maroc4.R   # run the R analysis
```

## Limitations

- **Autocorrelated residuals** (Durbin-Watson = 0.62): p-values should be read with caution.
- **Non-normal residuals** (Shapiro-Wilk p = 0.007): normality is rejected at the 5% level.
- **ERA5 rainfall bias** in Souss-Massa: it is much higher than station values in some years, such as 2018 and 2021.
- **Dam fill rates** were the first target, but reached only R² = 0.68. Irrigation and urban withdrawal data were not available.

## Future work

- Add month dummies or sine/cosine seasonal terms.
- Test autocorrelation within each basin separately.
- Add wind speed and solar radiation, if available.

## Authors

**Aymane El Attar** and **Mahmoud Snidi** (Group 3)

Supervised by **Prof. BARAKA Achraf Chakir**

Master Intelligent Processing Systems, Faculty of Sciences of Rabat, Mohammed V University (2026–2027)
