# Next-Day Peak Electricity Demand Forecasting

Predicting **tomorrow's highest electricity demand** from what is known today, using regression models in Python.

> Final project for **MIS444** at **BRAC University**.

| | |
|---|---|
| **Problem** | Regression: forecast the daily peak demand one day ahead |
| **Data** | 103,776 hourly records, March 2003 to December 2014 (4,324 days) |
| **Models** | Linear Regression, Decision Tree, Random Forest, SVM (SVR) |
| **Best test result** | About **3.6 to 3.8% average error (MAPE)**, against 5.4% for the no-model baseline |
| **Tools** | Python, pandas, NumPy, scikit-learn, Matplotlib, Seaborn |

## Why it matters
A power company has to plan generation before demand happens. A good forecast of tomorrow's peak helps avoid both shortages and unused capacity.

## Workflow
1. **Cleaning:** checked missing, duplicate and negative values. Fixed 12 autumn clock-change days where demand at hour 2 was about double (two hours added together).
2. **Daily aggregation:** turned 24 hourly rows into one row per day.
3. **Outliers:** 115 unusually high days, all between June and September. They are real hot days, so they were **kept**.
4. **EDA:** charts use the training years only, so the test years stay unseen.
5. **Feature engineering:** previous days' peaks, last week's peak, 7-day average, yesterday's temperature, month and weekday. Only information available **before** the predicted day is used, to avoid data leakage.
6. **Time-based split:** train on 2003 to 2012 (3,587 days), test on 2013 to 2014 (730 days). No random shuffling.
7. **Feature selection:** correlation and random forest importance, keeping 21 of 28 features.
8. **Tuning:** `GridSearchCV` with `TimeSeriesSplit`.

## Exploratory analysis
![Peak demand by month and weekday](images/peak-by-month-weekday.png)

Demand is highest in summer and lower at weekends.

![Temperature and peak demand](images/temperature-vs-peak.png)

Demand rises in both cold and hot weather, so the relationship with temperature is U-shaped.

## Results (test years 2013 to 2014)
| Model | MAE | MAPE | RMSE | R² | Avg. MAE in time-series CV (training years) |
|---|---:|---:|---:|---:|---:|
| Baseline: same as yesterday | 944 | 5.44% | 1,343 | 0.661 | n/a |
| **Linear Regression** | 639 | 3.68% | **885** | **0.853** | **631** |
| SVM (SVR) | **627** | **3.56%** | 927 | 0.839 | 661 |
| Random Forest (tuned) | 669 | 3.82% | 939 | 0.834 | 666 |
| Random Forest | 672 | 3.83% | 940 | 0.834 | 670 |
| Decision Tree (tuned) | 780 | 4.48% | 1,081 | 0.780 | 797 |
| Decision Tree | 913 | 5.20% | 1,286 | 0.689 | 927 |

![Model comparison](images/model-comparison.png)

## Key findings
- **Simple models did very well.** Linear Regression had the lowest cross-validation error and the best RMSE and R². SVR had the lowest test MAE.
- **The plain decision tree overfit:** R² of 1.000 on training data but 0.689 on the test years. Tuning raised it to 0.780.
- **Summer is hardest to predict.** For the tuned Random Forest, average error is 1,275 in July and 256 in October.

![Actual vs predicted, and errors](images/final-model-errors.png)

*The diagnostic charts above are for the tuned Random Forest.*

## Possible improvements
- Use a weather forecast for the predicted day instead of only yesterday's temperature.
- Add public holidays as a feature.
- Add separate "hot day" and "cold day" temperature features to capture the U shape.

## How to run
```bash
pip install -r requirements.txt
jupyter notebook Electricity_Demand_Regression.ipynb
```
Keep `PDB_Load_History.csv` in the same folder as the notebook. It also runs in Google Colab: upload the CSV when asked.

## Files
| File | Contents |
|---|---|
| `Electricity_Demand_Regression.ipynb` | Full analysis with outputs |
| `PDB_Load_History.csv` | Hourly demand and temperature data |
| `images/` | Charts exported from the notebook |
| `requirements.txt` | Python libraries |

---
*Author: **Abdullah Al Nafiz**, BBA (MIS), BRAC University*
