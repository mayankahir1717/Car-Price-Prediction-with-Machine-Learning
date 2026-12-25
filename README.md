# 🚗 Car Price Prediction with Machine Learning

## 📌 Project Overview

Car Price Prediction with Machine Learning is a Python-based Data Analytics and Machine Learning project that predicts the selling price of used cars based on different features.

The project analyzes car-related information such as manufacturing year, present price, kilometres driven, fuel type, transmission, ownership, and selling type to understand the factors affecting car prices.

A Random Forest Regression model is implemented to predict used car selling prices.

## 🎯 Project Objectives

- Predict the selling price of used cars.
- Analyze different factors affecting car prices.
- Understand the relationship between car age and selling price.
- Explore the impact of kilometres driven on car prices.
- Perform Exploratory Data Analysis (EDA).
- Build and evaluate a Machine Learning model.
- Identify the most important features influencing car prices.

## 🛠️ Technologies & Libraries Used

| Technology | Purpose |
|---|---|
| Python | Programming |
| Pandas | Data cleaning and manipulation |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Scikit-learn | Machine Learning |
| Jupyter Notebook | Development environment |

## 📂 Dataset Information

**Dataset:** `car data.csv`

The dataset contains 301 car records and 9 columns.

Important features include:

| Feature | Description |
|---|---|
| Car_Name | Name of the car |
| Year | Manufacturing year |
| Selling_Price | Actual selling price |
| Present_Price | Current showroom price |
| Driven_kms | Total kilometres driven |
| Fuel_Type | Type of fuel |
| Selling_type | Dealer or individual |
| Transmission | Manual or automatic |
| Owner | Number of previous owners |

## 🔍 Project Workflow

### 1. Data Collection
- Loaded the car dataset using Pandas.
- Explored the dataset structure and columns.
- Checked the number of records and features.

### 2. Data Cleaning
- Removed duplicate records.
- Cleaned column names.
- Converted numerical columns into appropriate data types.
- Handled missing values using median and mode.
- Removed records with missing target values.

### 3. Exploratory Data Analysis (EDA)
- Analyzed car price distribution.
- Calculated average, highest, and lowest selling prices.
- Explored relationships between car features and selling prices.
- Studied the impact of car age and kilometres driven.

### 4. Feature Engineering
Created additional features to improve the analysis:

- **Car_Age:** Calculated using the manufacturing year.
- **Brand:** Extracted the first word from the car name.

### 5. Data Visualization

Created visualizations to understand:

- Car Selling Price Distribution.
- Present Price vs Selling Price.
- Car Age vs Selling Price.
- Kilometres Driven vs Selling Price.
- Actual vs Predicted Car Prices.
- Feature Importance Analysis.

### 6. Machine Learning Model

Implemented a **Random Forest Regression** model.

**Input Features:**
- Brand
- Car Age
- Present Price
- Kilometres Driven
- Fuel Type
- Selling Type
- Transmission
- Previous Owners

**Target Variable:**
- Selling Price

**Model Details:**
- Algorithm: Random Forest Regressor
- Number of Estimators: 100
- Training Data: 80%
- Testing Data: 20%

Categorical features were converted into numerical values using One-Hot Encoding.

### 7. Model Evaluation

Evaluated the model using:

- Mean Absolute Error (MAE)
- R² Score
- Actual vs Predicted Price Comparison

### 8. Feature Importance

Analyzed feature importance to identify which car-related factors contribute most to predicting selling prices.

## 💡 Key Analysis

The project explores:

- How present price affects selling price.
- How car age influences resale value.
- How kilometres driven affect car prices.
- Differences in prices based on fuel type and transmission.
- How previous ownership affects selling prices.
- Which features are most useful for price prediction.

## 🚀 How to Run This Project

**Step 1: Clone the repository**

```bash
git clone https://github.com/mayankahir1717/Car-Price-Prediction-with-Machine-Learning.git
```

**Step 2: Navigate to the project folder**

```bash
cd Car-Price-Prediction-with-Machine-Learning
```

**Step 3: Install the required libraries**

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

**Step 4: Start Jupyter Notebook**

```bash
jupyter notebook
```

**Step 5:** Open `Task_3_Car_Price_Prediction.ipynb` and run all cells.

Make sure `car data.csv` is in the same folder as the notebook.

## 📁 Project Structure

```text
Car-Price-Prediction-with-Machine-Learning/
│
├── Task_3_Car_Price_Prediction.ipynb
│
├── car data.csv
│
└── README.md
```

## 📌 Conclusion

This project demonstrates how Python and Machine Learning can be used to predict used car selling prices.

Through data cleaning, Exploratory Data Analysis, feature engineering, data visualization, and Random Forest Regression, the project identifies important factors affecting car prices and estimates selling prices based on historical car data.

It provides practical experience in Data Analytics, Machine Learning, and predictive modeling.

## 👨‍💻 Author

**Mayank Ahir**

Data Analyst & scientist

- **GitHub:** [mayankahir1717](https://github.com/mayankahir1717)
- **LinkedIn:** [Mayank Ahir](https://linkedin.com/in/mayank-ahir-4514a537b)

