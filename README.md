# Selecting the Best SVM Model for Heart Disease Classification

## Project Overview
This project evaluates multiple Support Vector Machine (SVM) models to determine the best model for heart disease classification. Different SVM kernels are tested and compared with PCA-SVM models to analyze their performance.

## Dataset
The HeartDisease dataset contains medical information about patients.

Features include:

- **Age** – Age of the patient in years
- **Sex** – Gender (0: Female, 1: Male)
- **RestingBP** – Resting blood pressure
- **Cholesterol** – Serum cholesterol (mg/dl)
- **MaxHR** – Maximum heart rate achieved
- **ST_Slope** – Slope of the peak exercise ST segment
- **HeartDisease** – Target variable (0: Normal, 1: Heart Disease)

## Objectives
- Train SVM models using different kernels:
  - Linear Kernel
  - Polynomial Kernel
  - RBF Kernel
- Compare SVM performance with PCA-SVM models.
- Evaluate model performance using training and testing accuracy.
- Identify the best performing model.

## Methodology
1. Load the dataset using Pandas.
2. Perform preprocessing and feature selection.
3. Train SVM models using different kernels.
4. Apply PCA to reduce dimensionality.
5. Compare accuracy between SVM and PCA-SVM models.

## Tools and Libraries
- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Jupyter Notebook

## Results
The results show that the **SVM model with Linear Kernel achieved the highest training and testing accuracy** compared to PCA-SVM models. Therefore, the SVM Linear Kernel model is the most suitable model for this classification problem.
