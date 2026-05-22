# NeroGuard-AI

## Machine Learning Pipeline for Stroke Prediction

NeroGuard-AI is a healthcare focused machine learning project developed for stroke prediction using advanced data preprocessing, imbalance handling, dimensionality reduction, and classification techniques.

The project demonstrates a complete end-to-end machine learning workflow including preprocessing pipelines, outlier handling, SMOTE balancing, PCA comparison, and Random Forest classification.

---

## Overview

The objective of this project is to predict stroke occurrence using patient healthcare data while addressing common machine learning challenges such as:

- Missing values
- Outliers
- Imbalanced datasets
- Feature preprocessing
- Dimensionality reduction

The system compares model performance with and without PCA to evaluate dimensionality reduction effects on classification accuracy.

---

## Key Features

- Advanced preprocessing pipelines
- KNN-based missing value imputation
- IQR-based outlier capping
- Z-score outlier handling
- Feature scaling and encoding
- SMOTE oversampling for class imbalance
- PCA dimensionality reduction
- Random Forest classification
- Pipeline-based ML architecture
- Stroke dataset exploratory analysis

---

## Machine Learning Workflow

The project implements:

- Data Exploration and Visualization
- Missing Value Analysis
- KNN Imputation
- Outlier Detection
- Outlier Capping
- Feature Engineering
- One-Hot Encoding
- Feature Scaling
- SMOTE Oversampling
- PCA Dimensionality Reduction
- Random Forest Classification
- Performance Evaluation

---

## Technologies Used

### Data Science & Machine Learning
- Python
- NumPy
- Pandas
- Scikit-learn
- SciPy
- Imbalanced-learn

### Visualization
- Matplotlib
- Seaborn

---

## Project Structure

```bash
NeroGuard-AI/
│
├── data/
├── notebooks/
├── report/
│
├── healthcare_stroke_ml_pipeline.py
├── README.md
├── requirements.txt
├── .gitignore
```

---

## Installation

### Clone Repository

```bash
git clone https://github.com/sarosh-majeed-dev/NeroGuard-AI.git
cd NeroGuard-AI
```

---

### Create Virtual Environment

```bash
python -m venv venv
```

#### Windows

```bash
venv\Scripts\activate
```

#### Linux / macOS

```bash
source venv/bin/activate
```

---

### Install Dependencies

```bash
pip install -r requirements.txt
```

---

## Running the Project

Run the main pipeline:

```bash
python healthcare_stroke_ml_pipeline.py
```

---

## Dataset Features

The dataset includes healthcare-related attributes such as:

- Age
- BMI
- Average Glucose Level
- Hypertension
- Heart Disease
- Smoking Status
- Marital Status
- Work Type
- Residence Type

Target Variable:
- Stroke occurrence prediction

---

## Research Concepts Implemented

- Pipeline-based Machine Learning
- Imbalanced Classification
- Dimensionality Reduction
- Outlier Engineering
- Data Imputation Techniques
- Healthcare Data Analytics

---

## Future Improvements

- Hyperparameter optimization
- Deep learning implementation
- Explainable AI integration
- Web-based deployment
- Model comparison expansion

---

## Author

**Sarosh Majeed**

GitHub:  
https://github.com/sarosh-majeed-dev