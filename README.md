# 🚢 Titanic Survival Prediction (Classification Project)

This project predicts whether a passenger survived the Titanic disaster using machine learning models.  
It is built step by step with **scikit-learn** and follows a complete ML pipeline from preprocessing to model evaluation.  

## 📊 Project Objectives
- Handle missing values, categorical encoding, and feature scaling.
- Compare multiple classification models:
  - Logistic Regression
  - K-Nearest Neighbors (KNN)
  - Decision Tree
- Tune hyperparameters of the best model.
- Evaluate performance using accuracy, confusion matrix, and classification report.
- Visualize the Decision Tree for interpretability.

## 📂 Dataset
- **Source:** [Kaggle Titanic Dataset](https://www.kaggle.com/c/titanic/data)
- Features include passenger demographics, ticket class, fare, and embarkation port.

## 🛠️ Tech Stack
- Python 🐍
- Pandas & NumPy (data preprocessing)
- Scikit-learn (ML models & evaluation)
- Matplotlib (visualization)

## 🚀 Results
- Logistic Regression Accuracy: ~81%
- KNN Accuracy: ~77%
- Decision Tree Accuracy: ~82% ✅ (Best Model)

The Decision Tree was chosen as the final model due to interpretability and performance.  
Key survival factors: **Sex, Pclass, Age**.

## 📌 Key Files
- `titanic_classification.ipynb` → Jupyter Notebook with full pipeline.
- `requirements.txt` → Dependencies for running the project.

## 📷 Example Output
- Confusion Matrix
- Classification Report
- Decision Tree Visualization

## 🏁 Conclusion
This project demonstrates:
- End-to-end ML pipeline
- Handling of real-world data issues
- Model comparison & interpretability
- Insights from Titanic passenger survival patterns
