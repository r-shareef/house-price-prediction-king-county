# House Price Prediction — King County

A Python data analysis and regression project focused on predicting residential house prices in King County, Washington.

This project was completed as the final project for **Data Analysis with Python**, part of the **IBM Data Analyst Professional Certificate**.

## Project Scenario

In this project, I worked as a data analyst for a hypothetical Real Estate Investment Trust interested in residential real estate.

The objective was to analyze housing data and determine the market price of a house using features such as square footage, bedrooms, bathrooms, floors, location, condition, and other property characteristics.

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
- `grade`
- `sqft_above`
- `sqft_basement`
- `lat`
- `view`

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

### 2. Data Wrangling
- Removed unnecessary identifier columns
- Identified missing values
- Replaced missing bedroom and bathroom values using column means

### 3. Exploratory Data Analysis
- Examined the distribution of homes by number of floors
- Compared house prices for waterfront and non-waterfront properties
- Visualized the relationship between above-ground square footage and price
- Calculated correlations between numerical features and house price

`sqft_living` had one of the strongest correlations with price at approximately **0.70**.

### 4. Model Development
Built and evaluated several regression approaches:

- Simple Linear Regression using living area
- Multiple Linear Regression using several property features
- Polynomial regression pipeline using:
  - StandardScaler
  - PolynomialFeatures
  - LinearRegression

### 5. Model Evaluation and Refinement
- Split the data into training and testing sets
- Evaluated Ridge Regression with `alpha = 0.1`
- Applied second-degree polynomial feature transformation
- Evaluated the final Ridge model using the test set

## Model Results

| Model | R² |
|---|---:|
| Simple Linear Regression — `sqft_living` | 0.493 |
| Multiple Linear Regression | 0.658 |
| Polynomial Regression Pipeline | 0.751* |
| Ridge Regression — Test Set | 0.648 |
| Polynomial Features + Ridge — Test Set | **0.700** |

\*The polynomial pipeline score was calculated on the fitted dataset, while the final Ridge models were evaluated using a train/test split.

### Best Test Result

The strongest evaluated test model used:

- Polynomial Features: degree 2
- Ridge Regression
- Alpha: 0.1

**Test R² ≈ 0.70**

## Repository Files

- `House_Price_Prediction_King_County.ipynb` — completed Jupyter Notebook with code and outputs
- `House_Price_Prediction_King_County.pdf` — PDF version of the completed analysis

## Skills Demonstrated

Python • Pandas • Data Cleaning • Exploratory Data Analysis • Data Visualization • Correlation Analysis • Linear Regression • Polynomial Features • Ridge Regression • Model Evaluation • Scikit-learn

## Course

**Data Analysis with Python**  
IBM Data Analyst Professional Certificate
