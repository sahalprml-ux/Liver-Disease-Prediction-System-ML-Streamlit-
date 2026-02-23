🩺 Liver Disease Prediction Web App using Machine Learning

A machine learning–based system that predicts the likelihood of liver disease using patient clinical data. The project compares multiple classification algorithms and deploys the best-performing model through a Streamlit web interface.

🚀 Project Overview

Liver disease cases are increasing due to lifestyle factors such as alcohol consumption, environmental exposure, and poor diet. Early prediction can assist doctors in screening and diagnosis.

This project:

✔ Performs exploratory data analysis (EDA)
✔ Implements multiple ML classifiers
✔ Compares model performance
✔ Selects the best model
✔ Deploys a web app using Streamlit

📊 Dataset

Indian Liver Patient Dataset (ILPD)

Total records: 583

Liver disease patients: 416

Healthy patients: 167

Attributes include clinical test values and demographic details

Features Used

Age

Gender

Total Bilirubin

Direct Bilirubin

Alkaline Phosphotase

ALT (Alamine Aminotransferase)

AST (Aspartate Aminotransferase)

Total Proteins

Albumin

Albumin & Globulin Ratio

Target:

1 → Liver Disease

0 → No Liver Disease

🤖 Machine Learning Models Implemented

Logistic Regression

Decision Tree

Random Forest

Support Vector Machine (SVM)

K-Nearest Neighbors (KNN)

⭐ XGBoost (Best Performing)

🏆 Model Evaluation

Models were evaluated using:

Accuracy

Precision

Recall

F1-score

Confusion Matrix

⭐ XGBoost achieved the best overall performance and was selected for deployment.

🌐 Web Application (Streamlit)

A user-friendly interface allows users to input patient details and obtain instant predictions.

Features

✔ Interactive input form
✔ Real-time prediction
✔ Supports clinical parameters
✔ Easy to use

🛠️ Tech Stack

Python

Pandas & NumPy

Scikit-learn

XGBoost

Matplotlib & Seaborn

Streamlit

▶️ How to Run the Project
1️⃣ Clone the repository
git clone https://github.com/your-username/liver-disease-prediction.git
cd liver-disease-prediction
2️⃣ Install dependencies
pip install -r requirements.txt
3️⃣ Run the Streamlit app
streamlit run app.py
📂 Project Structure
liver-disease-prediction/
│
├── app.py                # Streamlit web application
├── model.pkl             # Trained ML model
├── notebook.ipynb        # Data analysis & training
├── dataset.csv           # Dataset
├── requirements.txt      # Dependencies
└── README.md             # Project documentation
⚠️ Disclaimer

This project is for educational purposes only and should not be used as a substitute for professional medical diagnosis.

📌 Future Improvements

Hyperparameter tuning

Handling class imbalance with SMOTE

Model explainability (SHAP)

Deployment to cloud platforms

Integration with real medical systems

👨‍💻 Author

Mohamed Sahal
