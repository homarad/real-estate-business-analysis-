# Real Estate Business Analytics on Divar

Exploratory data analysis of real-world housing listings from Divar, Iran's largest classified ads platform, answering five business questions a marketplace product team would ask.

## Dataset

- **Source:** [Divar real estate ads on Hugging Face](https://huggingface.co/datasets/divarofficial/real_estate_ads)
- **Content:** property details, prices, location, timestamps, advertiser type and amenities (60 columns, most of them sparsely filled)

## Business questions

1. **How do private owners use the product, compared with agents?** Private owners mostly post residential sale listings, while most residential rent listings come from agents.
2. **Which listings should be reviewed for possible fraud?** Flagged listings with extreme price-per-square-metre values and inconsistent rent and deposit combinations.
3. **When does listing activity peak?** Found the months with the most residential sale and rent listings, which is useful for marketing and capacity planning.
4. **How informative are apartment listings?** Measured how complete listings are, as a starting point for product ideas that encourage advertisers to add details.
5. **What does a square metre cost across Tehran neighbourhoods?** Compared average price per square metre by neighbourhood.

## Tech stack

Python · pandas · NumPy · Matplotlib · Seaborn · Jupyter / Google Colab

## Next steps

- Predictive pricing models (see [real-estate-price-prediction](https://github.com/homarad/real-estate-price-prediction))
- Geospatial dashboards
- Clustering neighbourhoods into market segments
- Adjusting prices for inflation

## Repository

```
real-estate-business-analysis-/
├── real-estate-business-analytics.ipynb
└── README.md
```
