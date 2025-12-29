# Heart Disease Prediction using Machine Learning

## 🏥 Project Overview
This project, titled **Heart Disease Detection using Machine Learning**, demonstrates the application of supervised learning algorithms to predict cardiovascular risk. Cardiovascular disease is a leading global health threat, and this system aims to provide accurate early detection to improve treatment effectiveness. 

## 🧠 Machine Learning Methodology
The system evaluates a patient's health by analyzing 14 clinical parameters, including age, blood pressure, cholesterol, and maximum heart rate. The system uses a dataset of 303 patient records, handles missing values, and performs feature selection.

### Algorithm Performance
Five different classification models were implemented and compared based on their accuracy:

| Algorithm | Accuracy Score |
| :--- | :--- |
| **Random Forest** | **0.89 (89%)**  |
| Logistic Regression | 0.85 (85%) |
| Naive Bayes | 0.85 (85%)  |
| Decision Tree | 0.79 (79%)  |
| K-Nearest Neighbors (KNN) | 0.67 (67%)  |

### Critical Risk Indicators
The model's **Feature Importance** analysis identified the following factors as the most influential in predicting heart disease:
* **ca**: Number of major vessels (0-3) colored by fluoroscopy.
* **thal**: Thalassemia status.
* **thalach**: Maximum heart rate achieved.
* **cp**: Chest pain type.

## 🛠️ Software Requirements
* **Language**: Python (Version 3.7 or higher).
* **Libraries**: NumPy, Pandas, Matplotlib, Seaborn, Scikit-learn, and Joblib.
* **Platform**: Developed in Google Colab.
* **Web Framework**: Django.

## 🔮 Future Scope
* **Web Interface**: Users enter data into a "Heart Health Assessment" form, covering symptoms, test results, and blood health.
* **Real-Time Integration**: Connecting to wearable devices like smartwatches for continuous monitoring.
* **Deep Learning**: Implementing neural networks to boost accuracy and uncover hidden patterns.
* **Advanced Features**: Adding multi-class prediction for severity levels and personalized lifestyle recommendations.

