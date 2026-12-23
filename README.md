# Dhaka AirLens
### Historical PM₂.₅ analysis & next-day forecasting in Bangladesh

An end-to-end data science portfolio project investigating the predictability of daily fine-particulate air pollution at the U.S. Embassy monitoring station in Dhaka.

![Historical PM2.5](outputs/01_historical_series.png)

## Research question
Can past air-quality measurements and calendar features improve tomorrow's PM₂.₅ forecast over simply using today's concentration?

## Data and methodology

- 44,990 recorded hourly rows from January 2016 to June 2021.
- 1,781 usable daily means after retaining valid, nonnegative observations and requiring at least 18 distinct valid hours per day.
- Exploratory analysis of coverage, seasonal distributions and autocorrelation.
- Calendar-aligned lag features and shifted rolling statistics; no target-day readings or future interpolation.
- Chronological train, validation and holdout periods, using identical scored dates for each method.
- Six benchmarks: persistence, seven-day lag, seasonal median, Ridge, Random Forest and histogram gradient boosting.

The data is an archive of historical U.S. Department of State / EPA AirNow station measurements, not a synthetic dataset, not live AQI, and not a nationwide spatial sample. See [data documentation](data/README.md).

## Results

**Ridge regression** was selected by validation mean absolute error. It also had the lowest MAE among the six models on the final chronological holdout (319 scored days, July 2020–May 2021).

| Method | Holdout MAE (µg/m³) ↓ | RMSE (µg/m³) ↓ | R² ↑ |
|---|---:|---:|---:|
| **Ridge** | **21.19** | **30.65** | **0.832** |
| Random forest | 21.63 | 31.80 | 0.819 |
| Persistence | 22.62 | 33.15 | 0.804 |
| Histogram gradient boosting | 22.98 | 34.33 | 0.789 |
| Seasonal median | 28.14 | 42.23 | 0.681 |
| Lag 7 | 38.85 | 55.35 | 0.453 |

Ridge reduced MAE by **6.3%** versus persistence. The MAE and RMSE are concentration errors; R² is not an accuracy percentage.

![Model comparison](outputs/06_model_comparison.png)

On training data, the winter mean was **168.2 µg/m³** compared with **33.3 µg/m³** in monsoon months. The selected model's average test error was higher in winter than in monsoon. The residual plot shows a tendency to underpredict high concentrations, an important limitation.

![Seasonality](outputs/03_monthly_pattern.png)

![Holdout predictions](outputs/07_predictions.png)

## Reproduce

1. Extract this project folder. Open the folder itself (not just the notebook) in VS Code.
2. Create a Python environment and install packages:

   ```bash
   python -m venv .venv
   # Windows PowerShell:
   .venv\Scripts\Activate.ps1
   # macOS/Linux:
   # source .venv/bin/activate
   pip install -r requirements.txt
   jupyter notebook
   ```

3. Open **Dhaka_Air_Quality_Forecasting.ipynb** from the project root and select Python 3; choose Run All.
4. All six input files are included. Figures, metrics, and forecasts are saved into `outputs/`.

The notebook comes with saved results so it can also be reviewed on GitHub without running any commands. For Colab, upload the ZIP, extract it, and ensure the working directory is the extracted project folder before using relative paths.

## Files

```text
Dhaka_Air_Quality_Forecasting.ipynb
data/raw/                     # archived source CSV files
data/README.md                # provenance, data dictionary & cleaning choices
data/SHA256SUMS               # checksums for reproducibility
outputs/                      # actual plots, evaluation CSVs & daily predictions
requirements.txt
README.md
```

## Limits and extensions

- The source is one embassy station with missing days and possible reported timestamp anomalies. It cannot establish population-wide exposure or represent all neighborhoods.
- Historical station records end in 2021; the trained model is not a current AQI monitoring or forecasting service.
- Forecasts assume yesterday's daily mean is available. Days without that input or without a valid target are not scored. 319 of 324 holdout days with valid target measurements were scorable.
- Seasonal associations and permutation importance are not causal findings. Weather, emissions, traffic and other station data are promising extensions.
- The chronological holdout was reserved from model selection; no independent new-city or current-period validation was performed.

## Attribution

AirNow U.S. State Department / EPA station data, preserved in the cited TSGreen archive. The analysis and notebook were prepared with AI coding assistance; review and run the notebook before describing your own contribution in a portfolio or interview.
