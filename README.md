# US flight delays, 2003–2005

When did delays build up during the day, and how well could scheduled flight information identify a late arrival? This coursework examines US domestic flights in the ASA Data Expo records using R and Python. The [report](reports/flight-delay-report.pdf) covers departure time, aircraft age, route traffic, cascading delays and prediction.

In the report’s time-of-day analysis, morning and afternoon flight volumes were similar, while delayed flights were more frequent in the afternoon. The code labels an arrival as delayed when `ArrDelay > 15` minutes and excludes cancelled and diverted flights from the main exploratory analysis.

## Reading the model comparison

The predictors include scheduled departure hour, origin, carrier, month and distance. The report describes fitting the Python models on about 2.04 million rows (10% of its preprocessed data) and the R models on about 20,356 (0.1%). Each implementation has its own sampling and validation procedure, so its scores should be interpreted within that analysis.

| Entry point | Contents |
| --- | --- |
| [Python notebook](ST2195_190526753.ipynb) | Data preparation, visual analysis and classification in pandas and scikit-learn. |
| [R Markdown](ST2195_190526753.Rmd) and [R script](ST2195_190526753.R) | R analysis, class resampling and model comparisons. |
| [Reports](reports/) | Original brief, written report in PDF and Word, and downloadable R and Python HTML outputs. |

## Data and local setup

1. Download the three annual flight files from [Harvard Dataverse](https://doi.org/10.7910/DVN/HG7NV7).
2. Place `2003.csv.bz2`, `2004.csv.bz2` and `2005.csv.bz2` in [data files/](data%20files/) alongside the included airport, carrier, aircraft and variable-description CSVs. Keep the annual files compressed.
3. Open the Python notebook in Jupyter or the R Markdown file in RStudio from the repository root. The Python imports and R library calls list the dependencies for each implementation.

The reports can be read without downloading the annual records. A full run loads all three years before taking the smaller modelling samples.
