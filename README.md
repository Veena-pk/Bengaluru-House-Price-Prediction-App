## 🏡 Bengaluru House Price Prediction

This project predicts house prices in Bengaluru using machine learning techniques. The aim is to provide insights into the factors affecting housing prices and build a predictive model that can estimate prices based on various features.

### 📌 Project Overview

The Bengaluru real estate market has grown rapidly, and predicting house prices can be helpful for buyers, sellers, and real estate agencies.
In this project, I applied data cleaning, feature engineering, and regression models to predict housing prices.

### 📂 Dataset

Source: Bengaluru House Price Dataset (Kaggle)

* Size: ~13,000 rows

Key Features:

* location
* size (BHK)
* total_sqft
* bath
* balcony
* price (Target variable, in Lakhs INR)

### 🔧 Workflow

#### Data Cleaning

* Handled missing values
* Removed outliers (e.g., unrealistic sqft per BHK)
* Converted categorical variables (location, size)

#### Feature Engineering

* Created price_per_sqft feature
* Reduced dimensionality by grouping rare locations as "other"

#### Model Building

* Applied Linear Regression, Lasso, and Decision Tree Regressor
* Used GridSearchCV for hyperparameter tuning
* Evaluated with R² score & cross-validation

#### Deployment (Optional)

* Built a simple Flask app for predictions

 ###  📊 Results

* Best model achieved: ~82% R² Score on test data
* Outlier handling improved model stability significantly
* Prediction works well for common locations and average-sized houses

### 🚀 Tech Stack

* Python (Pandas, NumPy, Scikit-learn, Matplotlib, Seaborn)
* Jupyter Notebook for development
* Flask 

### ✨ My Contributions

Although this project was inspired by Codebasics, I added several unique elements to strengthen the analysis:

  ✅ Enhanced data cleaning with additional outlier checks

  ✅ Experimented with multiple models (not just Linear Regression) and compared performance

  ✅ Improved feature engineering (grouping locations, sqft per BHK logic)

  ✅ Documented findings with clear visualizations and insights

  ✅ Explored possible improvements for future iterations

### 🛠 Key Skills Demonstrated

* Data Wrangling & Cleaning (handling missing values, outliers)
* Exploratory Data Analysis (EDA) with visualization libraries
* Feature Engineering (categorical encoding, new feature creation)
* Model Development (Linear Regression, Lasso, Decision Tree, GridSearchCV)
* Model Evaluation (R² score, cross-validation)
* Deployment (Flask for prediction app)
* Version Control (Git/GitHub project workflow)

## 🙌 Acknowledgements

* Dataset from Kaggle
* Project inspired by Codebasics YouTube tutorials
