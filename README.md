🚀 NAIVE BAYES – EMAIL SPAM DETECTION



📌 ML ALGORITHMS SERIES – PROJECT 10



\---



📖 PROJECT OVERVIEW



This project uses the Naive Bayes Machine Learning Algorithm to classify SMS messages into two categories:



\- Ham: Normal messages

\- Spam: Unwanted or promotional messages



The project uses the UCI SMS Spam Collection dataset and Multinomial Naive Bayes for text classification.



🎯 PROJECT OBJECTIVES



\- Understand the Naive Bayes algorithm.

\- Perform Exploratory Data Analysis (EDA).

\- Clean and preprocess SMS data.

\- Convert text messages into numerical features.

\- Train a Multinomial Naive Bayes model.

\- Evaluate model performance using classification metrics.

\- Predict whether a new SMS message is Spam or Ham.



📂 PROJECT STRUCTURE



Naive\_Bayes\_Email\_Spam\_Detection\_10/

│

├── dataset/

│   └── SMSSpamCollection

│

├── notebooks/

│   └── Naive\_Bayes\_Email\_Spam\_Detection.ipynb

│

├── graphs/

│   ├── spam\_ham\_distribution.png

│   ├── message\_length\_distribution.png

│   ├── spam\_ham\_message\_length.png

│   ├── naive\_bayes\_confusion\_matrix.png

│   └── naive\_bayes\_roc\_curve.png

│

├── model/

│   ├── naive\_bayes\_spam\_model.pkl

│   └── count\_vectorizer.pkl

│

├── reports/

│   ├── naive\_bayes\_predictions.csv

│   └── naive\_bayes\_performance.csv

│

├── .gitignore

└── requirements.txt



🛠️ TECHNOLOGIES USED



\- Python

\- NumPy

\- Pandas

\- Matplotlib

\- Seaborn

\- Scikit-learn

\- Jupyter Notebook

\- Joblib



📊 DATASET INFORMATION



Dataset: UCI SMS Spam Collection



\- Dataset Type: SMS Text Messages

\- Target Column: "label"

\- Input Column: "message"

\- Classes: Ham and Spam

\- Duplicate Records Found: 403



⚙️ MACHINE LEARNING ALGORITHM



Multinomial Naive Bayes



Multinomial Naive Bayes is a probabilistic classification algorithm commonly used for text classification problems.



In this project, CountVectorizer converts SMS messages into numerical features before training the model.



📈 MODEL PERFORMANCE



Evaluation Metric| Score

Accuracy| 98.16%

Precision| 98.14%

Recall| 98.16%

F1-Score| 98.13%

ROC-AUC| 98.04%



📉 MODEL VISUALIZATIONS



Spam vs Ham Distribution



Message Length Distribution



Spam vs Ham Message Length



Confusion Matrix



ROC Curve



🔍 MODEL TESTING



The trained model was tested using new custom SMS messages to predict whether a message belongs to the Spam or Ham category.



💾 MODEL SAVING



The trained model and CountVectorizer were saved using Joblib.



\- "naive\_bayes\_spam\_model.pkl"

\- "count\_vectorizer.pkl"



▶️ HOW TO RUN THE PROJECT



Step 1: Clone Repository



git clone https://github.com/avi235678/Naive\_Bayes\_Email\_Spam\_Detection\_10.git



Step 2: Install Required Libraries



pip install -r requirements.txt



Step 3: Open Jupyter Notebook



jupyter notebook



Step 4: Open the notebook from the "notebooks" folder and run the cells.



🎓 KEY LEARNINGS



\- Text classification

\- Exploratory Data Analysis

\- Data cleaning

\- CountVectorizer

\- Multinomial Naive Bayes

\- Model evaluation

\- Confusion Matrix

\- ROC-AUC Curve

\- Model serialization using Joblib



👩‍💻 AUTHOR



GitHub: "avi235678" (https://github.com/avi235678)



ML Algorithms Series – Project 10



\---



⭐ If you find this project useful, don't forget to give it a star!

