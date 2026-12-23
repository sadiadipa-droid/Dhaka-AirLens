# Dataset documentation

This project contains six yearly/year-to-date source CSVs from the public [TSGreen/bangladesh-air-quality archive](https://github.com/TSGreen/bangladesh-air-quality/tree/1dd2ccc6b1213279cf209c5ed235010f71789996/data/bronze/us_embassy) at commit `1dd2ccc6b1213279cf209c5ed235010f71789996`. The 2021 file is partial. No raw measurements were manufactured or replaced.

Original data provider: U.S. Department of State and U.S. Environmental Protection Agency, AirNow international air quality monitoring partnership. [EPA monitoring program](https://gispub.epa.gov/OAR_OAQPS/airnowembassy/); [U.S. Embassy Dhaka information](https://bd.usembassy.gov/air-quality-data-information/).

Hourly data courtesy of the US Department of State and the EPA AirNow program. These readings are preliminary and subject to correction; this project is not an official air-quality report. This redistribution contains original publicly released government measurements; check provider data-exchange guidelines for downstream uses. No rights are asserted over source data or upstream repository code. Daily aggregates in this project are derived locally from the hourly raw values.

Related methodology: [Characterizing variations in ambient PM2.5 concentrations at the U.S. Embassy in Dhaka](https://pmc.ncbi.nlm.nih.gov/articles/PMC10581604/) (2016–2021 measurements; minimum 18 valid hours for daily means). We do not adopt the paper's imputation of long missing periods.

## Selected fields
| Field | Meaning |
|---|---|
| Site | Dhaka station |
| Parameter | PM2.5 - Principal |
| Date (LT) | source-reported local timestamp |
| Year, Month, Day, Hour | timestamp fields |
| Raw Conc. | hourly PM2.5 concentration in micrograms per cubic meter |
| Conc. Unit | UG/M3 |
| QC Name | source validation status |
| NowCast Conc., AQI, AQI Category | source-provided derived quantities; not used as model inputs |
| Duration | 1 Hr |

## Quality policy
- Accept only records marked Valid with a numeric nonnegative concentration. Fifteen negative entries marked Valid are also excluded.
- Average duplicate valid readings reported at an identical timestamp to count any hour just once. The archive has duplicate timestamps in March in several years; the reason is unverified.
- Require 18 distinct valid hours for any daily mean; dates with fewer hours stay missing, other model-input gaps are handled by the individual models.
- Preserve calendar spacing. No future interpolation or use of current-day target values in own features.
