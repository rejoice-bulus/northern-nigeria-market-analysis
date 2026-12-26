# Northern Nigeria Market Distribution & Geospatial Analysis

Cleaning and analysing WFP market location data to map how markets are distributed across Northern Nigeria — a data analysis project by **Rejoice Dergyer Bulus**.

## Overview

Markets are where food security is won or lost. This project takes raw World Food Programme (WFP) market location data for Nigeria, cleans it into an analysis-ready dataset, filters it to Northern Nigeria, and visualises both the count of markets per state and their geographic spread using latitude and longitude.

## Dataset

- WFP markets data for Nigeria: market ID, market name, country, state (`admin1`), LGA (`admin2`), latitude, and longitude
- 120 rows as loaded, including a metadata/header row from the source file
- **118 valid market records** after cleaning, all with usable coordinates
- **92 markets** in the Northern Nigeria subset analysed in the notebook

> The dataset CSV is not included in this repository. To rerun the notebook, place the source file at `data/wfp_markets_nga.csv`. The notebook saves cleaned outputs to `data/clean_nigeria_market_locations.csv` and `data/northern_nigeria_market_locations.csv`.

## Tools

- Python
- Pandas and NumPy for cleaning and analysis
- Matplotlib and Seaborn for visualisation

## Method

1. Inspected the raw data (shape, types, missing values, duplicates)
2. Removed the source file's metadata row and one incomplete record
3. Standardised text fields (trimmed whitespace, upper-cased country code)
4. Converted latitude and longitude to numeric values
5. Checked for duplicate market IDs and complete duplicate records (none found)
6. Validated coordinates against valid latitude/longitude ranges (no invalid coordinates)
7. Filtered to Northern Nigerian states and analysed the distribution
8. Charted markets per state and plotted market locations geographically
9. Saved cleaned national and Northern Nigeria datasets as CSV files

## Key Findings

Markets in the Northern Nigeria subset are concentrated in the North-East:

| State | Markets |
| --- | --- |
| Borno | 36 |
| Yobe | 20 |
| Adamawa | 19 |
| Zamfara | 7 |
| Jigawa | 3 |
| Kaduna | 3 |
| Gombe | 2 |
| Abuja | 1 |
| Kebbi | 1 |

- Borno, Yobe, and Adamawa together account for **75 of the 92** Northern markets in the analysed subset — a concentration consistent with the humanitarian focus on the North-East.
- One market, Gujba (Buni Yadi) in Yobe, is missing its LGA in the source data; it was kept, with the gap documented rather than silently dropped.
- The geographic scatter plot in the notebook shows markets clustering along the northern border states, with a sparser spread further south.

## How to Run

```bash
pip install pandas numpy matplotlib seaborn
jupyter notebook northern_nigeria_market_analysis.ipynb
```

Place the source dataset at `data/wfp_markets_nga.csv` before running all cells.

## Author

**Rejoice Dergyer Bulus** — Machine Learning & Data Analyst  
[LinkedIn](https://www.linkedin.com/in/rejoice-bulus-41696a377/) · [GitHub](https://github.com/rejoice-bulus)
