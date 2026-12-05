# What Drives Appliance Energy Use in a Home?

Final project for **Introduction to Data Analytics** ("From Question to Insight").

**Team:** Team Lagyo 
- Auman, Gracelyn
- Bregente, Elouise Divine
- Sagarino, Felici Cara Cuoreina

## What this project is

We study what is linked to the electricity used by household appliances in one low-energy house. We clean the data, explore it, test whether daytime and night-time use differ, and build a simple model to see whether the measured conditions can predict appliance use better than guessing the average.

**Questions**

1. Does appliance energy use differ between daytime and nighttime?
2. Which conditions (indoor temperature, indoor humidity, outdoor weather, or time of day) are most linked to higher appliance energy use?
3. Can we predict appliance energy use from these conditions, and how much better is the prediction than simply guessing the average?

## Dataset

**Appliances Energy Prediction**, UCI Machine Learning Repository.

- 19,735 rows and 29 columns (28 features plus the date and time).
- One row is one 10-minute reading, from 2016-01-11 17:00 to 2016-05-27 18:00.
- The data come from a low-energy house in Stambruges, Belgium, collected by researchers at the University of Mons (location from the original paper below).
- Key columns: `Appliances` (appliance energy use in Wh, our target), `lights` (lighting energy in Wh), `T1`-`T9` and `RH_1`-`RH_9` (temperature and humidity at nine sensors; eight are indoors and `T6`/`RH_6` is outdoors on the north side), and `T_out`, `RH_out`, `Press_mm_hg`, `Windspeed`, `Visibility`, `Tdewpoint` (outdoor weather from the Chièvres airport station, about 12 km away). `rv1` and `rv2` are random-number columns added by the data's creators.

**Dataset citation:** Candanedo, L. (2017). *Appliances Energy Prediction* [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5VC8G

**Original study:** Candanedo, L. M., Feldheim, V., & Deramaix, D. (2017). Data driven prediction models of energy use of appliances in a low-energy house. *Energy and Buildings, 140*, 81-97.

## Repository contents

```
.
├── README.md
├── requirements.txt
├── energydata_complete.csv   # original (raw) dataset from UCI
├── energydata_clean.csv      # cleaned dataset, created by cleaning.ipynb
├── cleaning.ipynb            # Step 2: look at, clean and explore the data
└── analysis.ipynb            # Step 3: statistical test, correlations, prediction model
```

## Set up the environment

We used Python 3.12.10.

``` 
git clone https://github.com/elouisedivine-commits/appliances-energy-analysis.git
cd appliances-energy-analysis

python -m venv .venv
.venv\Scripts\activate         

pip install -r requirements.txt
```

`requirements.txt` contains:

```
pandas
numpy
matplotlib
seaborn
scipy
scikit-learn
jupyter
```

Versions used in our runs: pandas 3.1.1, NumPy 2.5.5, SciPy 1.18.1, scikit-learn 1.9.1 (printed in the first cell of `analysis.ipynb`).

## Run everything from raw data to results

1. Keep `energydata_complete.csv` in the same folder as the notebooks.
2. Start Jupyter: `jupyter notebook` (or open the folder in VS Code).
3. Open **`cleaning.ipynb`** and choose **Run All**. It reads the raw data and writes `energydata_clean.csv`.
4. Open **`analysis.ipynb`** and choose **Run All**. It reads `energydata_clean.csv` and produces all results below.

**Random seed:** the bootstrap confidence interval uses `numpy.random.default_rng(42)`. Linear regression is deterministic, so there is no other randomness.

## What `cleaning.ipynb` does

- Checks size, column types, missing values and duplicates (none of the last two were found, so nothing was removed).
- Converts `date` to a datetime and creates `hour` and `day_night` (Day = 6:00 am to 9:59 pm, Night = 10:00 pm to 5:59 am). This cutoff is our own choice, because the data has no day/night label.
- Drops `rv1` and `rv2` (random-number columns with no real meaning).
- Finds outliers with the 1.5 × IQR rule (2,138 readings above 175 Wh, 10.8%) and keeps them, because they look like real high-use events, not errors.
- Summarizes `Appliances` (mean 97.7 Wh, median 60 Wh, standard deviation 102.5 Wh, minimum 10 Wh, maximum 1,080 Wh). The mean is well above the median because the data are right-skewed.
- Compares Day and Night: average use is about 119.7 Wh per 10-minute reading during the day and 53.7 Wh at night (13,159 Day readings and 6,576 Night readings).
- Saves the result as `energydata_clean.csv` and draws the exploration charts (histogram, Day vs. Night boxplot, average use by hour, correlation heatmap).

## Results (`analysis.ipynb`)

**Question 1: Day vs. Night.** A paired t-test on the daily Day and Night averages (136 complete dates; the first and last dates are partial days and were dropped).

- Hypotheses: H0 = there is no difference between Day and Night appliance use; H1 = there is a difference. We used a significance level of 0.05.
- Day was higher than Night by **65.9 Wh per 10-minute reading** (95% CI 58.2 to 73.5 Wh; t = 16.95, p = 3.1e-35).
- Day was higher on 133 of the 136 dates.
- The daily differences are not normally distributed (Shapiro-Wilk p < 0.001), so we also ran a Wilcoxon signed-rank test (p = 1.4e-23) and a bootstrap confidence interval (58.2 to 73.7 Wh). All agree.

**Question 2: Which variables are linked to appliance use?** Pearson correlations with `Appliances`.

| Variable | Correlation |
|---|---:|
| Hour of day | +0.22 |
| Lights | +0.20 |
| Temperature in the living room (T2) and at the outdoor sensor (T6) | +0.12 |
| Outdoor relative humidity | -0.15 |

All links are weak, and correlation does not show cause and effect.

**Question 3: Prediction.** Linear regression on 26 predictors (indoor temperature and humidity, outdoor weather, hour, and a Day/Night indicator). `Appliances` (the target), `lights`, `rv1` and `rv2` are not used as predictors. The data were split by time: training on 2016-01-11 to 2016-04-30 (15,788 readings) and testing on 2016-04-30 to 2016-05-27 (3,947 readings).

| Metric | Linear regression | Mean baseline |
|---|---:|---:|
| MAE (Wh) | 49.06 | 52.69 |
| RMSE (Wh) | 84.77 | 91.05 |
| R-squared | 0.133 | -0.000 |

Training RMSE was 94.90 Wh, so there is no sign of overfitting. The model beats the baseline (RMSE about 7% lower) but explains only about 13% of the variation.

## Limitations

- One house, in one country, from January to May 2016 only, so the results may not apply to other homes or seasons.
- Outdoor weather comes from an airport station about 12 km away, not from the house.
- The sensors do not record what people are doing, which is probably the main driver of appliance use.
- The Day/Night cutoff is our own choice.
- Readings 10 minutes apart are not independent, and the daily differences are not normally distributed (we used backup tests).
- Correlations are weak and only measure straight-line relationships. Correlation does not show causation.
- The test period (late April to May) differs from the training period, and linear regression cannot capture the two-peak daily pattern.

## Conclusion

Appliance use is clearly higher during the day, by about 66 Wh per 10-minute reading. Time of day, lighting and outdoor humidity are the variables most linked to appliance use, but all links are weak. The conditions we measured predict appliance use only slightly better than guessing the average, so most of what drives appliance use is not captured by these sensors.

## Use of AI tools
We used an AI assistant to help compare datasets, understand the statistical methods, and review our notebooks and README. We checked the dataset ourselves and made the decisions as a team.
