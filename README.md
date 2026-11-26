# 💧 Household Water Usage Analysis (AquaSense)

> An intelligent, interactive Data Science web application built with **Python**, **Streamlit**, **Pandas**, and **Plotly** to monitor domestic water consumption, identify high-usage sectors, compare against global benchmarks, and simulate practical water conservation savings.

---

## 🌟 Overview

Water scarcity and excessive domestic consumption are pressing global challenges. **AquaSense** provides households with clear, actionable insights into their everyday water footprints. By logging daily activities (bathing, laundry, cooking, flushing, gardening, cleaning, and dishes), the system calculates statistical trends, grades the household with a **Water Eco-Score**, and generates customized conservation plans.

---

## ✨ Key Features

- **📊 Executive Dashboard:** 
  - Real-time KPIs for Total Volume, Daily Average, and Per-Capita consumption.
  - Interactive **Water Eco-Score Gauge (0–100)** rating household sustainability.
  - Monthly water budget progress bar with remaining litres tracker.
- **📝 Flexible Data Entry (CRUD):** 
  - One-click rapid presets (e.g., *1 Bucket Bath (+20L)*, *Full Machine Load (+65L)*).
  - Single activity form and complete daily batch logging.
  - Interactive table to view, filter, edit, and delete records.
- **🔍 In-Depth Data Analytics:** 
  - Activity breakdown matrices, percentage shares, and weekday vs. weekend patterns.
  - Per-person evaluation against **WHO & BIS Guidelines** (125 L/person/day ceiling).
- **📈 Publication-Grade Visualizations (Plotly):** 
  - Percentage share donut chart with central volume indicator.
  - Activity comparison bar chart highlighting peak consumption sectors.
  - Time-series trendline with 7-day moving averages and benchmark thresholds.
  - Day-by-day stacked composition bar charts.
- **💡 Conservation Advisor & Simulator:** 
  - Dynamic rule-based recommendations tailored to actual household data.
  - Interactive **"What-If" Savings Simulator** calculating annual litres saved and utility bill reduction (₹).
- **📑 Official Audit Report & Export:** 
  - In-memory **PDF Audit Report** generation powered by ReportLab.
  - Raw dataset export as CSV for Excel/Pandas workflows.

---

## 🛠️ Technology Stack

| Category | Technologies |
| :--- | :--- |
| **Language** | Python 3.9+ |
| **Web Framework** | Streamlit |
| **Data Processing** | Pandas, NumPy |
| **Visualizations** | Plotly Express & Graph Objects |
| **PDF Generation** | ReportLab |
| **Storage** | CSV (Persistent local file storage) |

---

## 📁 Repository Structure

```text
household-water-analysis/
│
├── app.py                      # Main Streamlit web application
├── requirements.txt            # Python dependencies
├── README.md                   # Project documentation
├── GITHUB_SETUP.md             # GitHub upload & deployment guide
├── .gitignore                  # Git ignore rules
│
├── .streamlit/
│   └── config.toml             # Custom theme settings
│
├── data/
│   └── water_usage.csv         # 30-day baseline consumption dataset
│
└── modules/
    ├── __init__.py
    ├── analytics.py            # Pandas aggregations, KPIs & benchmarks
    ├── data_manager.py         # CRUD operations & CSV persistence
    ├── report_generator.py     # ReportLab PDF generator & CSV exporter
    ├── suggestions.py          # Dynamic recommendations & savings simulator
    └── visualizations.py       # Plotly charts & Water Eco-Score gauge
```

---

## 📊 Benchmark Reference Guidelines

Based on standards from the **World Health Organization (WHO)** and the **Bureau of Indian Standards (BIS)**:

| Household Activity | Standard Benchmark (L/person/day) | Efficient Practice |
| :--- | :--- | :--- |
| **Bathing** | 30 – 40 L | Bucket bath or 4-min aerated shower |
| **Toilet Flushing** | 20 – 30 L | Dual-flush cisterns (4–5 flushes/day) |
| **Washing Clothes** | 15 – 25 L | Full machine loads only |
| **Washing Dishes** | 10 – 18 L | Two-basin sink washing |
| **Cooking & Drinking** | 5 – 10 L | Food preparation & hydration |
| **Gardening** | 8 – 15 L | Morning drip or recycled greywater |
| **Cleaning** | 10 – 15 L | Measured bucket mopping |
| **Total Ceiling** | **~125 – 135 L** | **Per person per day** |

---

## 🚀 Getting Started Locally

### 1. Clone the Repository
```bash
git clone https://github.com/<YOUR-USERNAME>/<YOUR-REPO-NAME>.git
cd <YOUR-REPO-NAME>
```

### 2. Install Dependencies
```bash
pip install -r requirements.txt
```

### 3. Run the Web Application
```bash
streamlit run app.py
```
Open **`http://localhost:8501`** in your browser.

---

## 🌐 Deploy to Streamlit Cloud (Free)

1. Fork or push this repository to GitHub.
2. Sign in to [share.streamlit.io](https://share.streamlit.io).
3. Select your repository, set the main entry file to `app.py`, and click **Deploy**!

---

## 🤝 Contributing & License

Contributions, feature requests, and bug reports are welcome!  
Distributed under the **MIT License**.
