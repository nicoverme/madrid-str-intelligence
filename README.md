# MadridSTR Intelligence

A market intelligence and pricing tool for professional property managers of short-term rentals in Madrid.

This is the final project for the Corporate Intelligence course at Universidad Francisco de Vitoria (4th year, Business Analytics + ADE). The project combines a descriptive dashboard, a clustering segmentation and a predictive pricing model to help property managers make data-driven decisions in the new regulatory context after Plan RESIDE (August 2025) and Decreto 27/2026 (March 2026).

## Author

Nicolás Vermeulen
Universidad Francisco de Vitoria
Corporate Intelligence, Academic Year 2025/2026

## What the project does

The project takes the public Inside Airbnb snapshot of Madrid (14 September 2025, 25,000 listings) and turns it into three analytical layers:

1. A descriptive layer with KPIs, geographic maps and district breakdowns of the Madrid STR market.
2. A diagnostic layer with K-means clustering that identifies four natural market segments (Underperformers, High-Performance Core, Casual Performers, Premium Family Properties).
3. A predictive layer with a Gradient Boosting model that flags listings as underpriced, fair-priced or overpriced based on their characteristics (MAE of 33.74€, R² of 0.655).

All of this is integrated in a SAS Visual Analytics dashboard with three pages and 12 visualisations.

## Repository structure

```
madrid-str-intelligence/
├── README.md                          # This file
├── data/
│   ├── raw/                           # Inside Airbnb raw CSV (not included, too large)
│   └── processed/
│       └── listings_dashboard_es.csv  # Clean dataset (European format for SAS Viya)
├── code/
│   ├── 01_etl.ipynb                   # Cleaning, feature engineering, compliance classifier
│   ├── 02_clustering.ipynb            # K-means segmentation with K=4
│   └── 03_pricing_model.ipynb         # Gradient Boosting pricing model
├── dashboard/
│   └── figures/                       # PNG outputs from the notebooks
├── report/
│   └── final_report.pdf               # 19-page written report
└── presentation/
    └── MadridSTR_Presentation.pdf     # Executive slides
```

## How to reproduce

The whole pipeline runs on Python 3.10+ with the standard data science stack (pandas, scikit-learn, matplotlib, seaborn).

### Setup

```bash
# Clone the repo
git clone https://github.com/[username]/madrid-str-intelligence.git
cd madrid-str-intelligence

# Install dependencies
pip install pandas numpy scikit-learn matplotlib seaborn jupyter
```

### Running the notebooks

The notebooks are designed to run in order:

1. `01_etl.ipynb`: reads the raw Inside Airbnb CSV, applies cleaning and feature engineering, and saves the clean dataset to `data/processed/`.
2. `02_clustering.ipynb`: loads the clean dataset, runs K-means with K from 2 to 10, picks K=4, and exports cluster assignments.
3. `03_pricing_model.ipynb`: trains Linear Regression, Random Forest and Gradient Boosting models, picks the best one, and exports predictions and pricing flags.

The final output of the notebooks is `listings_dashboard_es.csv`, which is the file imported into SAS Viya.

### Loading the dashboard in SAS Viya

The dashboard was built in SAS Visual Analytics (Viya for Learners environment). To replicate it:

1. Upload `listings_dashboard_es.csv` to your CAS library.
2. Important: the CSV uses European format (semicolon separator, comma as decimal). This is needed for SAS Viya to parse the coordinates correctly with the Spanish locale.
3. The dashboard has three pages with four visualisations each (12 total).

## Key results

- Only 27% of listings in Madrid appear to be legally compliant under the new regulation.
- 40% of all listings are in the Centro district, which is exactly the zone most affected by Plan RESIDE.
- The top 5% of hosts control around 45% of all listings, confirming the structural concentration of the market.
- The pricing model identifies around 3,100 underpriced listings and 2,400 overpriced ones, which is about one third of the active market.

## Data source

The data comes from Inside Airbnb (https://insideairbnb.com/), an independent project that scrapes publicly available Airbnb data and publishes snapshots for major cities. The Madrid snapshot used here is from 14 September 2025.

## Limitations

The dataset is a single snapshot, not a live feed, so some findings may not hold a few months later. The compliance classifier is rule-based on regex patterns, not a legal verification. The revenue numbers are the Inside Airbnb estimate, not real revenue. The pricing model has an MAE of around 27% of the median price, so it is useful for detecting big gaps but not for setting the exact optimal price. More detail in section 7.2 of the final report.

## License

Academic project, free to use for educational purposes. The Inside Airbnb data follows its own licence terms.
