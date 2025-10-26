Advertising Spend vs Sales – Linear Regression Project
This project explores how advertising budgets across different media channels (TV, Radio, Newspaper) influence product sales. Using Linear Regression, we build a predictive model to estimate future sales based on ad spend.

Technologies Used
- Python
- Pandas – Data manipulation
- Matplotlib & Seaborn – Data visualization
- Scikit-learn – Machine learning and evaluation

📁 Dataset
- File Name: Advertising.csv
- Source: Public advertising dataset
- Features:
- TV: Budget spent on TV ads
- Radio: Budget spent on radio ads
- Newspaper: Budget spent on newspaper ads
- Sales: Units sold

Data Preprocessing
- Loaded dataset and removed index column
- Checked for missing values and data types
- Performed basic statistical summary using .describe()

Exploratory Data Analysis (EDA):
Pairplot
- Scatter plots between each advertising channel and sales
- Helps visualize linear relationships
Correlation Heatmap
- Shows correlation between features
- TV and Radio show stronger correlation with Sales than Newspaper

Model Building
- Model Used: Linear Regression
- Features Selected: TV, Radio, Newspaper
- Target Variable: Sales
- Train-Test Split: 80% training, 20% testing

Model Evaluation
- Mean Squared Error (MSE): Measures average squared difference between actual and predicted values
- R² Score: Indicates how well the model explains variance in sales
Mean Squared Error: XX.XX
R² Score: YY.YY


Actual vs Predicted Sales
- Scatter plot comparing real sales vs predicted sales
- Helps visualize model accuracy

Future Prediction:
Predicted sales for new advertising budgets:
TV: [150, 200]
Radio: [30, 40]
Newspaper: [20, 25]


Predicted Sales: [Sales_1, Sales_2]



How to Run
- Clone the repository:
git clone given link
cd advertising-sales-prediction
- Install dependencies:
pip install pandas matplotlib seaborn scikit-learn
- Run the script:
python advertising_model.py



Acknowledgements
- Thanks to my internship and giving this opportunity for oasis infobyte
- Dataset sourced from public advertising records
- Libraries: Scikit-learn, Pandas, Seaborn, Matplotlib


