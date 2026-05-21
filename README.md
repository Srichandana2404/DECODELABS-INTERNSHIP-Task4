# DECODELABS-INTERNSHIP-Task4
🏠 Housing Price Prediction
📂 Dataset Overview
File: housing.csv

Type: California Housing dataset (commonly used for regression tasks).

Target Variable: median_house_value

Features:

median_income

housing_median_age

total_rooms, total_bedrooms

population, households

latitude, longitude

Other socio-economic and geographic attributes.

🎯 Project Objective
The goal of this project was to predict median house values using regression models.
This dataset is widely used to benchmark regression algorithms and explore the relationship between income, location, and housing prices.

⚙️ Steps Performed
Data Cleaning

Checked for missing values and handled them appropriately.

Normalized features where necessary.

Exploratory Data Analysis (EDA)

Histogram plots to understand distributions of features.

Boxplot for median house value to detect outliers.

Scatter plot (median_income vs median_house_value) to visualize correlation.

Heatmap to analyze feature correlations.

Modeling

Applied multiple regression models:

Linear Regression → R² ≈ 60–65%

Lasso Regression → R² ≈ 60–65%

Ridge Regression → R² ≈ 60–65%

ElasticNet Regression → R² ≈ 60–65%

Finally, applied Random Forest Regression → R² ≈ 72%

Evaluation

Compared models using R² score and error metrics.

Random Forest outperformed linear models due to its ability to capture non-linear relationships.

📊 Results
Linear Models (Linear, Lasso, Ridge, ElasticNet): 60–65% accuracy

Random Forest Regression: 72% accuracy

Strong predictors: median_income, location (latitude/longitude), population density

Visualizations confirmed clear patterns between income and housing prices.

🚀 How to Run
bash
# Clone repository
git clone <your-repo-link>

# Install dependencies
pip install -r requirements.txt

# Run the script
python housing_price_prediction.py
📈 Visualizations
Histogram plots → Show feature distributions.

Boxplot (Median House Value) → Detects outliers in housing prices.

Scatter Plot (Median Income vs Median House Value) → Reveals strong positive correlation.

Heatmap → Highlights correlations among features.

📝 Conclusion
Linear models provided a baseline accuracy (~60–65%).

Random Forest Regression improved performance to 72%, capturing complex feature interactions.

Future improvements could include:

Feature engineering (e.g., rooms per household, bedrooms per room).

Trying Gradient Boosting (XGBoost, LightGBM).

Hyperparameter tuning for Random Forest.
