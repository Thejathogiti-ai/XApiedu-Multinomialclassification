
🎓 Student Performance Prediction using Multinomial Logistic Regression (Softmax Regression)
📌 Project Overview
This project predicts student academic performance using Multinomial Logistic Regression (Softmax Regression). The objective is to classify students into one of three performance categories—Low, Middle, and High—based on demographic information, classroom engagement, learning behavior, and parental involvement.
Unlike binary classification, this model estimates the probability of each class simultaneously using the Softmax function, enabling multiclass prediction in a single optimization framework.
The project demonstrates an end-to-end machine learning workflow encompassing data preprocessing, feature engineering, feature selection, model training, optimization, and performance evaluation.
📂 Dataset
The dataset contains 480 student records collected from educational institutions.
Input Features
Student Information
Gender
Nationality
Place of Birth
Educational Stage
Grade Level
Section
Semester
Academic Behaviour
Raised Hands
Visited Learning Resources
Announcement Views
Discussion Participation
Parent & School Interaction
Parent Responsible
Parent Survey Response
Parent School Satisfaction
Attendance
Student Absence Days
🎯 Target Variable
The model predicts one of the following academic performance categories:
🔴 Low
🟡 Middle
🟢 High
🛠 Technologies Used
Python
Pandas
NumPy
Matplotlib
Scikit-learn
Jupyter Notebook
⚙️ Machine Learning Pipeline
Data Exploration
Data Cleaning
Label Encoding of Categorical Variables
Feature Selection using Sequential Backward Selection (SBS)
Train-Test Split
Model Training using Multinomial Logistic Regression
Optimization using the L-BFGS (Limited-memory Broyden–Fletcher–Goldfarb–Shanno) algorithm
Performance Evaluation
🧠 Model Architecture
Unlike binary Logistic Regression that uses the Sigmoid function, this model employs the Softmax function to estimate the probability of each student belonging to every academic performance class.
For each observation:
Softmax computes class probabilities.
The probabilities sum to 1.
The class with the highest probability becomes the predicted outcome.
The model parameters are optimized using the L-BFGS optimizer, an efficient quasi-Newton optimization algorithm widely used for convex optimization problems such as Multinomial Logistic Regression.
📊 Model Performance
Metric
Score
Training Accuracy
76%
Testing Accuracy
76%
The close agreement between training and testing accuracy indicates good generalization and minimal overfitting.
📈 Evaluation Metrics
The model was evaluated using:
Accuracy
Precision
Recall
F1 Score
Classification Report
These metrics provide a comprehensive assessment of multiclass prediction performance across all student categories.
💼 Business & Educational Impact
Educational institutions can leverage this model to:
Identify academically at-risk students early.
Enable proactive intervention strategies.
Improve student engagement and retention.
Analyze behavioral factors influencing academic performance.
Support data-driven educational planning and resource allocation.
📁 Repository Structure
├── Theja.xApiEdu(Multinomialclassification).ipynb
├── README.md
├── requirements.txt
└── dataset.csv
🚀 Future Enhancements
Compare with Decision Tree, Random Forest, XGBoost, and SVM.
Hyperparameter optimization using GridSearchCV.
Explain predictions using SHAP.
Deploy the model using Streamlit.
Develop an interactive educational analytics dashboard.
📚 Key Concepts Demonstrated
Multiclass Classification
Multinomial Logistic Regression
Softmax Regression
L-BFGS Optimization
Sequential Backward Feature Selection (SBS)
Label Encoding
Feature Engineering
Model Evaluation
Classification Metrics
Educational Analytics

