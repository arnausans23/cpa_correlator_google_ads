# Google Ads Correlation Analysis

Automated correlation analysis tool for Google Ads performance reports. Generates scatter plots with regression lines to uncover relationships between key advertising metrics.

## What It Does

Two analysis functions that read exported Google Ads CSV reports and produce correlation plots:

- **`correlation_google_ads_analysis()`** — Measures how **Average Impression Frequency per User** correlates with efficiency metrics (Conv. Rate, CPA, Cost, CPC, CPM, CTR).
- **`correlation_cpa_analysis()`** — Measures how **Cost per Conversion (CPA)** correlates with performance metrics, using Spearman correlation and IQR-based outlier removal for more robust results.

## Data Requirements

Your Google Ads CSV export must:

1. Be broken down by a **time dimension** (Week, Day, Date, or Month).
2. Include **"Campaign status"** and **"Currency code"** columns.
3. Have at least 2 header/metadata rows (standard Google Ads export format).

The script automatically filters to `Total: Campaigns` rows in `EUR` currency and excludes global aggregate rows.

## Quick Start

```python
from correlation_analysis import correlation_google_ads_analysis, correlation_cpa_analysis

# Impression frequency correlations
correlation_google_ads_analysis('path/to/your_report.csv')

# CPA correlations (with outlier removal + Spearman)
correlation_cpa_analysis('path/to/your_report.csv')
```

## Supported Metrics

| Function | X-Axis | Y-Axis Metrics |
|---|---|---|
| `correlation_google_ads_analysis` | Avg. impr. freq. / user | Conv. rate, Cost / conv., Cost, Avg. CPC, Avg. CPM, CTR |
| `correlation_cpa_analysis` | Cost / conv. | Conv. rate, Cost, Avg. CPC, Avg. CPM, CTR, Conversions, Avg. impr. freq. / user, Conv. value / cost |

## Dependencies

```
pip install pandas matplotlib seaborn numpy
```

## Key Features

- Auto-detects time columns in English and Spanish (Week/Semana, Day/Día, Date/Fecha, Month/Mes)
- Handles Google Ads formatting quirks (`--`, `%`, `€`, `<`, `>`)
- Supports both comma and semicolon-separated CSVs
- IQR outlier removal and Spearman correlation in CPA analysis
- Prints diagnostic info if something goes wrong
