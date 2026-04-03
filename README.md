# LPI Classification using KNN and Naive Bayes

This project builds and compares two machine learning models — **K-Nearest Neighbours (KNN)** and **Gaussian Naive Bayes** — to classify countries into logistics performance tiers based on World Bank LPI data enriched with UNCTAD maritime datasets.

---

## Overview

The **Logistics Performance Index (LPI)**, published by the World Bank, measures countries' trade logistics efficiency across six dimensions. This notebook uses those scores, combined with maritime trade data from UNCTAD, to train classifiers that predict which performance tier a country belongs to.

---

## Data Sources

| Variable | Description | Source |
|---|---|---|
| `df_lpi` | LPI scores 2007–2023 (multi-sheet Excel) | World Bank |
| `df_teu` | Container port throughput (TEU) | UNCTAD |
| `df_port_calls` | Port calls — vessel statistics | UNCTAD |
| `df_arrivals` | Port call arrivals | UNCTAD |
| `df_seaborne` | Seaborne trade by cargo type | UNCTAD |
| `df_shipbuilding` | Shipbuilding gross tonnage | UNCTAD |
| `df_vessel_value` | Vessel value by ownership | UNCTAD |

UNCTAD datasets are distributed as `.7z` compressed CSV archives.

---

## Features

The six LPI component scores are used as model features:

- Customs Score
- Infrastructure Score
- International Shipments Score
- Logistics Competence and Quality Score
- Timeliness Score
- Tracking and Tracing Score

---

## Target Variable

Countries are assigned to one of **four tiers** based on quartile thresholds of their overall LPI Score:

| Tier | LPI Score Range |
|---|---|
| Tier 1 | Below Q1 (lowest) |
| Tier 2 | Q1 – Q2 |
| Tier 3 | Q2 – Q3 |
| Tier 4 | Above Q3 (highest) |

---

## Methodology

1. **Data Loading** — LPI Excel file is parsed across sheets for years 2007–2023, handling two distinct header formats (pre-2023 and 2023). UNCTAD datasets are extracted from `.7z` archives.
2. **Preprocessing** — Features are coerced to numeric, missing values dropped, and the target tier column is derived via quartile binning.
3. **Train/Test Split** — 80/20 split with `random_state=42`.
4. **Scaling** — `StandardScaler` applied to features (fit on training set only).
5. **KNN Tuning** — k values from 1 to 20 are evaluated; the best k is selected by test accuracy.
6. **Model Training** — Final KNN (best k) and GaussianNB models are trained and evaluated.
7. **Evaluation** — Accuracy, precision, recall, F1-score, and confusion matrices are reported for both models.

---

## Requirements

```
pandas
numpy
openpyxl
scikit-learn
py7zr
```

Install with:

```bash
pip install pandas numpy openpyxl scikit-learn py7zr
```

---

## Usage

1. Place the following data files in the same directory as the notebook:
   - `LPI_data.xlsx` (or equivalent World Bank LPI Excel file)
   - `US_ContPortThroughput.csv.7z`
   - `US_PortCalls_S.csv.7z`
   - `US_PortCallsArrivals_S.csv.7z`
   - `US_SeaborneTrade.csv.7z`
   - `US_ShipBuilding.csv.7z`
   - `US_VesselValueByOwnership.csv.7z`

2. Open `LPI_KNN_NB_Notebook.ipynb` in Jupyter and run all cells.

---

## Results

Model performance is compared using accuracy and a full classification report. As a general expectation:

- **KNN** tends to perform better when local similarity between observations is informative.
- **Naive Bayes** assumes feature independence, which may not hold for the six LPI component scores (they are often correlated).

Actual results will vary depending on the dataset version and year range used.
