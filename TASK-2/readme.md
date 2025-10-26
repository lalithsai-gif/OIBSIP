
📊 Unemployment in India – Data Analysis Project
This project explores unemployment trends across India using real-world data. It includes data cleaning, visualization, and statistical insights to understand how unemployment varies by region, area type (urban/rural), and over time.

Technologies Used:
- Python
- Pandas – Data manipulation
- Matplotlib & Seaborn – Static visualizations
- Plotly Express – Interactive visualizations
- Google Colab – Cloud-based development environment

📁 Dataset
- File Name: Unemployment in India.csv
- Source: Collected from reliable government and public data portals
- Features:
- Date: Observation date
- Region: Indian state/region
- Area: Urban or Rural
- Estimated Unemployment Rate (%)
- Estimated Employed
- Estimated Labour Participation Rate (%)

Data Preprocessing
- Uploaded dataset using google.colab.files
- Removed missing values with dropna()
- Converted Date column to datetime format
- Ensured clean and consistent data for analysis

Exploratory Data Analysis (EDA):
Distribution Plot:
- Visualized the distribution of unemployment rates across all observations
- Used KDE (Kernel Density Estimation) to understand the shape of the distribution
Regional Comparison
- Calculated average unemployment rate per region
- Displayed using a horizontal bar chart for easy comparison
Area-wise Boxplot:
- Compared unemployment rates between Urban and Rural areas
- Boxplot reveals median, quartiles, and outliers
Time Series Analysis:
- Line plot showing unemployment trends over time
- Separate lines for Urban and Rural areas to highlight differences
Interactive Visualization:
- Created an interactive line chart using Plotly
- Faceted by area type and colored by region for deeper insights
Correlation Matrix
- Heatmap showing relationships between:
- Unemployment Rate
- Estimated Employed
- Labour Participation Rate
- Helps identify which factors move together

Visualizations:
- Histogram of unemployment rate
- Bar chart of regional averages
- Boxplot for area comparison
- Line chart over time
- Interactive Plotly chart
- Correlation heatmap

How to Run:
- Open Google Colab
- Upload the dataset using:
from google.colab import files
uploaded = files.upload()
- Run the analysis cells step-by-step to explore the data

Acknowledgements:
- Thanks to my internship and giving this opportunity for oasis infobyte
- Data sourced from public unemployment records
- Libraries: Pandas, Seaborn, Matplotlib, Plotly
