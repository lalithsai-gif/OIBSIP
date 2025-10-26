🌸 Iris Flower Classification Project
Welcome to my internship project on Iris Flower Classification! This project demonstrates a complete machine learning workflow—from data preprocessing and exploratory analysis to model training, evaluation, and comparison—using the classic Iris dataset.
📂 Project Overview
The goal is to classify iris flowers into three species: Setosa, Versicolor, and Virginica, based on four features:
- Sepal Length
- Sepal Width
- Petal Length
- Petal Width
We explore the dataset, visualize relationships, train multiple models, and evaluate their performance to select the best classifier.

Technologies Used
- Python
- Pandas – Data manipulation
- Seaborn & Matplotlib – Data visualization
- Scikit-learn – Machine learning models and evaluation

Dataset:
- Source: UCI Machine Learning Repository
- File: Iris.csv
- Contains 150 samples with 5 columns: Id, SepalLengthCm, SepalWidthCm, PetalLengthCm, PetalWidthCm, Species

Exploratory Data Analysis (EDA):
📊 Pairplot
Visualizes pairwise relationships between features, colored by species. Helps identify separability between classes.
🔥 Correlation Heatmap
Shows correlation between features. Petal length and petal width are highly correlated, indicating strong predictive power.

Data Preprocessing:
- Dropped the Id column (not useful for prediction).
- Encoded the Species column using LabelEncoder to convert categorical labels into numerical format.
- Split data into features (X) and target (y).

Train-Test Split:
- Split the dataset into training and testing sets using train_test_split with 80/20 ratio and random_state=42 for reproducibility.

Model Training & Comparison:
Trained four classification models:
- 🌲 Random Forest
- 🧠 Support Vector Machine (SVM)
- 🏃 K-Nearest Neighbors (KNN)
- 📈 Logistic Regression


Final Evaluation: Random Forest
Chosen as the best model due to perfect accuracy and interpretability.
📌 Metrics:
- Accuracy Score
- Classification Report (Precision, Recall, F1-score)
- Confusion Matrix (Visualized with heatmap)
📊 Feature Importance
Bar plot showing which features contributed most to the model's decisions.

 Cross-Validation:
Performed 5-fold cross-validation to ensure model generalization.
Cross-Validation Accuracy: XX.XX% (+/- YY.YY%)



 Visualizations:
- Pairplot of features
- Correlation heatmap
- Confusion matrix
- Feature importance bar chart

 How to Run:
- Clone the repository:
given git clone link
cd iris-flower-classification
- Install dependencies:
pip install pandas seaborn matplotlib scikit-learn
- Run the script:
python iris_classification.py



🙌 Acknowledgements
- Thanks to my internship mentor and team for guidance.
- Dataset from UCI ML Repository
- Libraries: Scikit-learn, Seaborn, Matplotlib, Pandas

Let me know if you'd like help formatting this directly into your GitHub repo or adding badges, screenshots, or a license section!
