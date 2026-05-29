# Real Estate Business Analytics & Fraud Detection on Divar.ir
This project analyzes real-world housing listings from Divar.ir to uncover market trends, user behavior patterns, fraudulent listings, and pricing insights across Tehran neighborhoods.

The project combines exploratory data analysis, anomaly detection, and business-oriented analytics to generate actionable product and marketplace insights.
# Objectives
- Detect suspicious/fraudulent listings
- Analyze seasonal trends in housing demand
- Study independent vs agency user behavior
- Evaluate listing quality and completeness
- Estimate neighborhood-level price per square meter
# Dataset
- Source: Divar.ir housing listings on [Hugging Face]([url](https://huggingface.co/datasets/divarofficial/real_estate_ads))
- Domain: Real estate marketplace analytics
- Features: property details, pricing, location, timestamps, advertiser type, amenities, etc.
# Tech Stack
- Python
- Pandas
- NumPy
- Matplotlib / Seaborn
- Scikit-learn
- Jupyter Notebook
# Key Analyses
## Fraud Detection
Identified suspicious listings using price-per-meter outlier analysis and inconsistent rent/deposit combinations.
## Market Trends
Analyzed seasonal peaks in rental and sale listings.
## Listing Quality Analysis
Measured completeness and informativeness of advertisements.
## Neighborhood Price Mapping
Compared average property prices across Tehran districts.

# Results / Insights
- Residential sell listings were the dominant category among independent users
- Several pricing outliers indicated potentially fraudulent or low-quality listings
- Listing activity peaked during specific seasonal periods
- Significant price-per-meter differences existed between Tehran neighborhoods

# Repository Structure
real-estate-business-analytics/
│
├── README.md
├── requirements.txt
├── real_estate_business_analysis.ipynb
│
├── data/
│   └── sample_dataset.csv
│
├── images/
│   ├── fraud_detection.png
│   ├── market_trends.png
│   └── price_analysis.png
│── src/
│   ├── data_cleaning.py
│   ├── preprocessing.py
│   ├── exploratory_analysis.py
│   ├── anomaly_detection.py
│   ├── visualization.py
│   └── business_insights.py
└── reports/
    └── project_report.pdf

# Future Improvements
- Build predictive pricing models
- Add geospatial visualization dashboards
- Deploy interactive Streamlit dashboard
- Apply clustering for neighborhood segmentation
- Apply Inflation data as an important contributer
