# Heart Disease Prediction

## Project Overview
This project uses Machine Learning to predict the presence of heart disease based on medical data. It compares Logistic Regression and Random Forest classification models.

## Dataset
- Dataset: Cleveland Heart Disease Dataset
- Total records: 303
- Input features: 13
- Target: 0 = No Heart Disease, 1 = Heart Disease

## Technologies Used
- Python
- Google Colab
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn

## Data Preprocessing
- Handled missing values using median imputation.
- Converted the original target into a binary classification problem.
- Split the dataset into 80% training and 20% testing data.
- Applied StandardScaler for feature scaling.

## Machine Learning Models
1. Logistic Regression
2. Random Forest Classifier

## Model Performance

| Model | Accuracy |
|---|---:|
| Logistic Regression | 86.89% |
| Random Forest | 88.52% |

Random Forest achieved the higher accuracy on the test dataset.

## Project Files
- `Heart_Disease_Prediction.ipynb` – Complete project notebook.
- `heart_disease_model.pkl` – Saved Random Forest model.
- `heart_disease_scaler.pkl` – Saved feature scaler.

## Conclusion
The project demonstrates how machine learning classification algorithms can be used to identify patterns associated with heart disease.

**Disclaimer:** This is an educational machine learning project and is not intended for medical diagnosis or clinical use.
