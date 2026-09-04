# House Price Prediction — King County

A Python data analysis and regression project focused on predicting residential house prices in King County, Washington.

This project was completed as the final project for **Data Analysis with Python**, part of the **IBM Data Analyst Professional Certificate**.

## Project Scenario

In this project, I worked as a data analyst for a hypothetical Real Estate Investment Trust interested in investing in residential real estate.

The objective was to analyze housing data and estimate the market price of a house using features such as square footage, bedrooms, bathrooms, floors, location, grade, waterfront status, and other property characteristics.

## Dataset

The dataset contains house sales from **King County, Washington**, including Seattle, from **May 2014 to May 2015**.

The target variable is:

- `price` — house sale price

Example predictor variables include:

- `sqft_living`
- `bedrooms`
- `bathrooms`
- `floors`
- `waterfront`
- `view`
- `grade`
- `sqft_above`
- `sqft_basement`
- `lat`
- `long`

## Tools & Libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Project Workflow

### 1. Data Import and Inspection

- Loaded the housing dataset with Pandas
- Reviewed column data types
- Generated descriptive statistics
- Inspected the structure and features of the dataset

### 2. Data Wrangling

- Removed unnecessary identifier columns
- Identified missing values in the `bedrooms` and `bathrooms` columns
- Replaced missing values using the mean of each respective column

### 3. Exploratory Data Analysis

The analysis explored how different housing characteristics relate to sale price.

#### Waterfront vs. Price

![Waterfront vs. Price Boxplot](images/waterfront_price_boxplot.png)

The boxplot compares the price distributions of waterfront and non-waterfront homes and shows substantially higher prices among waterfront properties.

#### Above-Ground Square Footage vs. Price

![Square Footage vs. Price Regression Plot](images/sqft_above_price_regression.png)

The regression plot shows a clear positive relationship between `sqft_above` and house price, indicating that homes with more above-ground square footage tend to sell for higher prices.

The correlation analysis showed that `sqft_living` had the strongest positive correlation with price among the analyzed predictors at approximately **0.702**, followed by `grade` at approximately **0.667** and `sqft_above` at approximately **0.606**.

### 4. Model Development

Several regression approaches were developed and compared:

- Simple Linear Regression using `sqft_living`
- Multiple Linear Regression using multiple property features
- A polynomial regression pipeline using:
  - `StandardScaler`
  - `PolynomialFeatures`
  - `LinearRegression`

### 5. Model Evaluation and Refinement

The dataset was split into training and testing sets to evaluate model performance on unseen data.

Additional models included:

- Ridge Regression with `alpha = 0.1`
- Second-degree polynomial feature transformation
- Ridge Regression applied to the transformed training data

## Model Results

| Model | R² |
|---|---:|
| Simple Linear Regression — `sqft_living` | 0.493 |
| Multiple Linear Regression | 0.658 |
| Polynomial Regression Pipeline | 0.751* |
| Ridge Regression — Test Set | 0.648 |
| Polynomial Features + Ridge — Test Set | **0.700** |

\*The polynomial regression pipeline score was calculated on the fitted dataset, while the final Ridge models were evaluated using a train/test split.

### Best Test Result

The strongest evaluated test model used:

- Second-degree polynomial features
- Ridge Regression
- `alpha = 0.1`

**Test R² ≈ 0.70**

#### Final Model Evaluation

![Polynomial Ridge Final Result](images/polynomial_ridge_final_result.png)

The final polynomial Ridge model achieved a test R² of approximately **0.7003**, meaning it explained about 70% of the variation in house prices in the test data.

## Repository Files

- [`House_Price_Prediction_King_County.ipynb`](House_Price_Prediction_King_County.ipynb) — completed Jupyter Notebook with code and outputs
- [`House_Price_Prediction_King_County.pdf`](House_Price_Prediction_King_County.pdf) — PDF version of the completed analysis
- `images/` — project visualizations and model-result screenshots

## Skills Demonstrated

Python • Pandas • Data Cleaning • Exploratory Data Analysis • Data Visualization • Correlation Analysis • Linear Regression • Polynomial Features • Ridge Regression • Model Evaluation • Scikit-learn

## Course

**Data Analysis with Python**  
IBM Data Analyst Professional Certificate
