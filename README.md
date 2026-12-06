# Digital India Dashboard

An interactive Streamlit dashboard exploring selected indicators associated with India's digital transformation across the years **2016–2025**. The application combines a small tabular dataset, data-cleaning and analysis notebooks, a simple internet-use trend extrapolation, and interactive visualisations.

> **Data-quality and provenance note:** the repository contains a ten-row project dataset, but the checked-in CSV files do not document primary-source URLs or a complete source methodology for each indicator. Treat the values and resulting charts as project analysis inputs, not as independently verified official statistics. Verify original sources and definitions before using the figures in academic, policy, or business decisions.

## Live dashboard

https://digital-india-dashboard-ngvazdxdbefjr2vxvg8sse.streamlit.app/

## Project overview

The dashboard is organised around five indicators:

- GDP (`GDP_Billion`)
- Internet users (`Internet_Users`)
- UPI transactions (`UPI_Billion`)
- Smartphone users (`Smartphone_Million`)
- Literacy rate (`Literacy_Rate`)

It provides year and metric filters, KPI cards, trend charts, a correlation heatmap, an internet-user forecast chart, a tabular view, and a CSV download control.

## Repository structure

```text
Digital-India-Dashboard/
├── dashboard/
│   └── app.py
├── data/
│   ├── raw/
│   │   └── digital_india.csv
│   └── processed/
│       ├── digital_india_cleaned.csv
│       ├── collection_report.csv
│       ├── cleaning_report.csv
│       ├── analysis_summary.csv
│       └── internet_forecast.csv
├── notebooks/
│   ├── 01_data_collection.ipynb
│   ├── 02_data_cleaning.ipynb
│   ├── 03_analysis.ipynb
│   └── 04_forecasting.ipynb
├── reports/
│   ├── dashboard_home.png
│   ├── forecast_section.png
│   └── heatmap.png
├── requirements.txt
└── README.md
```

## Dashboard preview

### Main dashboard

![Digital India Dashboard](reports/dashboard_home.png)

### Internet forecast

![Internet forecast](reports/forecast_section.png)

### Correlation analysis

![Correlation heatmap](reports/heatmap.png)

## Current dataset and recorded analysis

The raw CSV contains **10 annual rows**, from 2016 through 2025, and six columns: one year field and five indicators. The committed cleaning report records 10 rows, 6 columns, 0 missing values, and 0 duplicate rows for the processed dataset.

The committed analysis summary gives these start/end values and percentage changes:

| Indicator | 2016 value | 2025 value | Recorded change |
|---|---:|---:|---:|
| Internet users | 27 | 75 | +177.78% |
| GDP (billions; currency not specified in the CSV) | 2,290 | 4,200 | +83.41% |
| UPI transactions (billions) | 0.02 | 160 | +799,900% |
| Smartphone users (millions) | 300 | 900 | +200.00% |
| Literacy rate | 74 | 79 | +6.76% |

These percentages are calculated from the values stored in `data/processed/analysis_summary.csv`. In particular, the very large UPI percentage change reflects the small 2016 starting value; compare the absolute values and definitions as well as the percentage.

### Column interpretation

| Column | Interpretation used by the dashboard |
|---|---|
| `Year` | Calendar year |
| `GDP_Billion` | GDP value in billions; currency is not specified in the checked-in CSV |
| `Internet_Users` | Internet-use value presented as a percentage in the dashboard |
| `UPI_Billion` | UPI transaction volume in billions |
| `Smartphone_Million` | Smartphone-user estimate in millions |
| `Literacy_Rate` | Literacy-rate percentage |

The repository does not currently include source citations or detailed operational definitions for every annual value. That is a material limitation of the dataset, even though the cleaning report records no missing or duplicate rows.

## Forecasting methodology and limitation

The forecasting notebook uses **scikit-learn LinearRegression** on the historical `Year` and `Internet_Users` values, then saves projected values to `data/processed/internet_forecast.csv`.

Recorded projections:

| Year | Projected internet-use value |
|---|---:|
| 2026 | 80.87 |
| 2027 | 86.19 |
| 2028 | 91.51 |
| 2029 | 96.83 |
| 2030 | 102.15 |

This is a simple linear extrapolation, not a causal model or a validated official forecast. The 2030 projection exceeds 100, which is a warning that the unconstrained linear model should not be interpreted literally as an internet-penetration percentage. The notebook does not provide a forecast uncertainty interval.

## Technology stack

- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- Plotly
- scikit-learn
- Streamlit
- Jupyter Notebook

## Run locally

Use Python from the repository root.

### 1. Create and activate a virtual environment

Windows PowerShell:

```powershell
python -m venv .venv
.\\.venv\\Scripts\\Activate.ps1
```

macOS / Linux:

```bash
python -m venv .venv
source .venv/bin/activate
```

### 2. Install dependencies

```bash
python -m pip install -r requirements.txt
```

### 3. Start Streamlit

```bash
streamlit run dashboard/app.py
```

Open the local URL printed by Streamlit, normally `http://localhost:8501`.

The dashboard loads its processed dataset and forecast from the repository's `data/processed/` directory using relative paths. Run it from the repository root.

## Reproduce the analysis

The notebooks are numbered in the intended workflow:

1. `01_data_collection.ipynb`
2. `02_data_cleaning.ipynb`
3. `03_analysis.ipynb`
4. `04_forecasting.ipynb`

Review notebook paths before running them: some saved notebook cells contain machine-specific local file paths. For reproducible execution on another computer, update those notebook paths to point to the repository's `data/` directory.

## Recommended next improvements

1. Add primary-source citations, retrieval dates, definitions, and units for every indicator and year.
2. Identify the GDP currency and document whether each indicator is a percentage, count, or annual transaction volume.
3. Replace unconstrained linear extrapolation with a method appropriate to bounded rates, and report uncertainty and validation results.
4. Add automated checks for data ranges, units, and year continuity.
5. Add source-level validation and clearly distinguish estimated values from official published statistics.
