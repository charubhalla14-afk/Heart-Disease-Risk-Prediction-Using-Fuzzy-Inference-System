# Heart Disease Risk Prediction using Fuzzy Inference System

## Overview

This project implements a **Heart Disease Risk Prediction System using a Fuzzy Inference System (FIS)** to estimate the likelihood of heart disease based on multiple health-related risk factors.

Unlike traditional machine learning models, this approach uses **fuzzy logic** to handle uncertainty and approximate reasoning, making it suitable for medical decision-support systems where risk factors are not always strictly defined.

The system evaluates key patient attributes and applies fuzzy rules to generate a heart disease risk prediction.



## Objective

The main objective of this project is to demonstrate how **fuzzy logic can be used in healthcare analytics** to support early detection of heart disease risk.

The model analyzes multiple medical parameters and determines the level of risk through a rule-based fuzzy inference system.



## Key Features

* Implementation of a **Fuzzy Inference System (FIS)**
* Use of **fuzzy membership functions** to represent medical parameters
* Rule-based reasoning using **IF–THEN fuzzy rules**
* Risk prediction based on multiple health indicators
* Visualization of fuzzy membership functions



## Input Parameters

The fuzzy inference system considers several medical factors commonly associated with heart disease risk, such as:

* Age
* Blood Pressure
* Cholesterol Level
* Heart Rate
* Other clinical indicators

Each parameter is represented using fuzzy sets such as:

* Low
* Medium
* High



## Fuzzy System Workflow

The system follows the standard fuzzy inference process:

1. **Fuzzification**
   Convert numerical input values into fuzzy membership values.

2. **Rule Evaluation**
   Apply IF–THEN fuzzy rules based on medical knowledge.

3. **Aggregation**
   Combine the results of all activated rules.

4. **Defuzzification**
   Convert the fuzzy output into a crisp risk score representing the predicted heart disease risk.



## Technologies Used

* Python
* Google Colab / Jupyter Notebook
* NumPy
* Scikit-Fuzzy
* Matplotlib



## Project Structure

```
Heart-Disease-Fuzzy-Inference-System/
│
├── heart_disease_fuzzy_system.ipynb
├── README.md
└── requirements.txt
```



## Applications

This project demonstrates how fuzzy systems can be used in:

* Medical decision support systems
* Health risk prediction
* AI-based healthcare analytics
* Early disease risk assessment



## Important Note

This project is intended for **educational and research purposes only**.
It is not intended to replace professional medical diagnosis.

---

## Author

**Charu Bhala**
Data Science Student | Machine Learning Enthusiast

Interested in AI applications in healthcare and sustainability.

