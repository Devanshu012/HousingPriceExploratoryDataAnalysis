# Housing Price Exploratory Data Analysis

Exploratory analysis of residential house sales (Ames Housing data) to understand what relates to sale price. It covers data cleaning, univariate and multivariate analysis, feature engineering, sales trends, amenities and a simple clustering of houses.

## Dataset

- **File:** `Data/housing_data.csv`
- **Size:** 1,460 rows and 80 columns (the first CSV column is used as the index)
- **Target:** `SalePrice`
- **Sales period:** 2006 to 2010
- **Feature types:** lot and location, building type, quality and condition ratings, areas (square feet), rooms, garage, amenities and sale details

## Project Structure

The notebook loads `../Data/housing_data.csv`, so it must sit one folder below the project root.

```
project/
├── Data/
│   └── housing_data.csv
├── Notebooks/
│   └── <your_notebook>.ipynb
└── README.md
```

## Setup

Python 3.11 or later is recommended.

```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install numpy pandas seaborn matplotlib plotly scipy nbformat scikit-learn prince jupyter
jupyter notebook
```

Open the notebook and run the cells from top to bottom.

## Workflow

| Step | What it does |
|---|---|
| 1. Loading | Reads the data and checks shape, types and missing values |
| 2. Cleaning | Fills missing values in `Alley`, `MasVnrType`, `Electrical` and `GarageYrBlt` |
| 3. Univariate analysis | Distributions, skewness, IQR outlier detection and category counts |
| 4. Multivariate analysis | Correlation heatmap, scatter matrix and box plots |
| 5. Feature engineering | Creates `HouseAge`, `RemodAge`, `TotalBathrooms`, `TotalSF` and `PricePerSF` |
| 6. Feature impact | Bedrooms, bathrooms and total area against price |
| 7. Market trends | Average price by year and month sold |
| 8. Preferences and amenities | Pool and garage impact, K-Means clustering (3 clusters) on area and bathrooms |

## Observations

- `SalePrice` is right-skewed (skewness about 1.88). The median is $163,000 and the mean is about $180,921.
- `LotArea` is very strongly right-skewed (skewness about 12.2).
- `Street`, `Utilities`, `LandSlope`, `Condition2`, `RoofMatl` and `CentralAir` are each dominated by one category, so they may add little to a model.
- `Neighborhood` and the basement quality features show useful variety.
- Rare categories in exterior and foundation features may need grouping.

## Known Limitations

- `LotFrontage` has 259 zeros that represent missing values. These are not yet imputed.
- `GarageYrBlt` is set to 0 where there is no garage, which distorts year-based statistics.
- `PricePerSF` is calculated from `SalePrice`. Do not use it as a model input, as it leaks the target.
- `MoSold` is stored as text, so the monthly trend is plotted in alphabetical rather than calendar order.
- `select_dtypes(include=['object'])` raises a deprecation warning in pandas 3.
- `plotly`, `prince`, `PCA`, `OneHotEncoder`, `ColumnTransformer` and `Pipeline` are imported but not used.

## Next Steps

- Impute `LotFrontage` (for example, with the neighbourhood median).
- Order the months correctly.
- Log-transform skewed variables.
- Encode categorical features and build price prediction models.
