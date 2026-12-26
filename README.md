# Heart Disease Prediction Using Machine Learning

## Project Overview

This project focuses on predicting the presence of heart disease using machine learning classification algorithms.

The objective is to analyse patient health-related information, identify patterns in the dataset, and build machine learning models to classify whether a patient has heart disease.

Four classification algorithms were implemented and evaluated to identify the best-performing model.

## Dataset Description

The project uses two CSV files:

- `values.csv` – Contains patient health-related features.
- `labels.csv` – Contains the target labels indicating the presence or absence of heart disease.

**Dataset Information:**
- Total Records: 180
- Total Features: 15 (after merging the datasets)
- Target Variable: Heart disease classification
- Dataset files are merged using `patient_id`.

## Technologies and Libraries Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Project Workflow

1. **Data Loading**
   - Imported the dataset using Pandas.
   - Merged `values.csv` and `labels.csv` using `patient_id`.

2. **Data Cleaning**
   - Checked for missing values and duplicate records.
   - Removed unnecessary features where required.

3. **Exploratory Data Analysis (EDA)**
   - Analysed patient health-related features.
   - Explored patterns and relationships between variables.
   - Used visualisations to understand the dataset.

4. **Data Preprocessing**
   - Encoded categorical variables such as `thal`.
   - Prepared numerical features for model training.
   - Applied feature scaling for Logistic Regression.

5. **Model Building**
   - Split the dataset into training and testing sets.
   - Trained four machine learning classification algorithms.

6. **Model Evaluation**
   - Compared model performance using multiple evaluation metrics.
   - Used confusion matrices, ROC curves, and feature importance for further analysis.

## Machine Learning Models

The following algorithms were implemented:

1. Logistic Regression
2. Decision Tree Classifier
3. Random Forest Classifier
4. Gradient Boosting Classifier

## Model Performance

The models were evaluated using Accuracy, Precision, Recall, F1-Score, and AUC Score.

| Model | Accuracy |
|---|---:|
| Logistic Regression | 83.33% |
| Decision Tree | 77.78% |
| Random Forest | 61.11% |
| Gradient Boosting | 91.67% |

**Best Performing Model: Gradient Boosting Classifier**

The default Gradient Boosting Classifier achieved the best overall performance:

- Accuracy: 91.67%
- Precision: 84.21%
- Recall: 100%
- F1-Score: 91.43%
- AUC Score: 0.9531

Hyperparameter tuning using GridSearchCV did not improve the performance compared with the default model.

## Feature Importance

Feature importance analysis identified the following features among the influential variables:

- Thalassemia status (`thal`)
- Chest pain type
- Age
- Maximum heart rate
- ST depression (`oldpeak`)

## Challenges Faced

- Understanding medical attributes and their meanings.
- Handling categorical and numerical features during preprocessing.
- Comparing multiple machine learning algorithms.
- Understanding the impact of hyperparameter tuning.
- Interpreting evaluation metrics and model limitations.

## Project Limitations

- The dataset contains only 180 records.
- Model performance may vary on new and independent datasets.
- Further testing and external validation are required to evaluate model generalisation.
- The results are experimental and should not be considered clinically reliable.

## Conclusion

This project demonstrates the application of machine learning classification algorithms to a heart disease prediction dataset.

Among the four models, the Gradient Boosting Classifier achieved the best overall test performance with an accuracy of 91.67% and an AUC score of 0.9531.

The project provided practical experience in data preprocessing, exploratory data analysis, model building, evaluation, and feature importance analysis.

**Important Note:** This project is developed for educational purposes only. It is not a medically validated diagnostic tool and should not be used for real-world diagnosis or treatment decisions.

## Project Files

- `HEART_DISEASE_PREDICTION.ipynb` – Jupyter Notebook containing the complete project implementation.
- `values.csv` – Patient feature dataset.
- `labels.csv` – Target label dataset.

---

**Developed using Python and Machine Learning.**
