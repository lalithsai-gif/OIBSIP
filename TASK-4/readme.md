Spam Message Detection – Machine Learning Project
This project uses Natural Language Processing (NLP) and Machine Learning to classify text messages as either Spam or Not Spam. It demonstrates a complete pipeline from data cleaning and feature extraction to model training, evaluation, and deployment.

Technologies Used
- Python
- Pandas – Data manipulation
- Scikit-learn – Machine learning and NLP tools
- Joblib – Model serialization
- TfidfVectorizer – Text feature extraction

📁 Dataset
- File Name: spam.csv
- Source: Public SMS Spam Collection Dataset
- Features:
- v1: Label (ham or spam)
- v2: Message content

Data Preprocessing
- Selected only relevant columns (v1, v2)
- Renamed columns to label and message
- Converted labels to binary format:
- ham → 0 (Not Spam)
- spam → 1 (Spam)
- Removed missing values and ensured clean data

Feature Extraction:
Used TF-IDF Vectorization to convert text messages into numerical features:
- Removed English stop words
- Transformed messages into sparse matrix format suitable for model training

Model Training
- Model Used: Multinomial Naive Bayes (ideal for text classification)
- Train-Test Split: 80% training, 20% testing
- Trained the model on TF-IDF features

Model Evaluation
- Accuracy Score: Measures overall correctness
- Classification Report: Includes precision, recall, and F1-score
Accuracy Score: XX.XX
Classification Report:
- Precision
- Recall
- F1-score

Model Deployment
Saved the trained model and vectorizer using joblib:
- spam_detector_model.pkl
- tfidf_vectorizer.pkl

Spam Prediction Function
Created a function to classify new messages:
def predict_spam(message):
    loaded_vectorizer = joblib.load('tfidf_vectorizer.pkl')
    loaded_model = joblib.load('spam_detector_model.pkl')
    msg_vec = loaded_vectorizer.transform([message])
    prediction = loaded_model.predict(msg_vec)
    return '❌ Spam' if prediction[0] == 1 else '✅ Not Spam'


Example:
predict_spam("Congratulations! You've won a free cruise. Click here to claim.")


How to Run:
- Clone the repository:
git clone given link
cd spam-message-detector
- Install dependencies:
pip install pandas scikit-learn joblib
- Run the script:
python spam_detector.py



Acknowledgements
- Thanks to my internship and giving this opportunity for oasis infobyte
- Dataset from UCI ML Repository
- Libraries: Scikit-learn, Pandas, Joblib

