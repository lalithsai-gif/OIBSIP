Car Price Prediction – Linear Regression Project:
This project aims to predict the selling price of used cars based on various features such as vehicle age, fuel type, transmission, and more. It demonstrates a complete machine learning workflow using Linear Regression, including data preprocessing, feature engineering, model training, and evaluation.

Technologies Used
- Python
- Pandas – Data manipulation
- Matplotlib & Seaborn – Data visualization
- Scikit-learn – Machine learning models and metrics

📁 Dataset
- File Name: car data.csv
- Features:
- Year: Year of manufacture
- Present_Price: Current market price
- Selling_Price: Price at which the car was sold
- Driven_kms: Kilometers driven
- Fuel_Type, Selling_type, Transmission: Categorical features
- Additional engineered features:
- Vehicle_Age: Age of the car (calculated as 2025 - Year)
- Price_Depreciation: Difference between present price and selling price

Data Preprocessing
- Removed duplicate and missing entries
- Converted categorical variables using One-Hot Encoding
- Created new features to enhance model performance:
- Vehicle_Age
- Price_Depreciation

Exploratory Data Analysis (EDA):
Selling Price Distribution:
- Histogram with KDE to visualize how selling prices are distributed
Vehicle Age vs Selling Price:
- Scatter plot showing how older vehicles tend to sell for less

Model Building
- Model Used: Linear Regression
- Features Selected:
- Present_Price
- Driven_kms
- Vehicle_Age
- Encoded categorical variables (Fuel_Type, Selling_type, Transmission)
- Train-Test Split: 70% training, 30% testing

Model Evaluation
- R² Score: Measures how well the model explains variance in the data
- Mean Absolute Error (MAE): Average absolute difference between predicted and actual prices
R² Score: XX.XX
Mean Absolute Error: YY.YY



Feature Importance
- Bar chart showing which features most influence the selling price
- Helps interpret the model and understand key drivers of car value

How to Run
- Clone the repository:
clone the given repository link 
cd car-price-prediction
- Install dependencies:
pip install pandas matplotlib seaborn scikit-learn
- Run the script:
python car_price_prediction.py


Acknowledgements
- Thanks to my internship and giving this opportunity for oasis infobyte
- Dataset sourced from public car resale records
- Libraries: Scikit-learn, Pandas, Seaborn, Matplotlib


