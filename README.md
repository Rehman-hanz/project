# Titanic Survival Prediction using Machine Learning

This repository contains an end-to-end machine learning project to predict passenger survival on the RMS Titanic. The goal is to demonstrate a complete data science workflow, from data cleaning and exploratory data analysis (EDA) to model building and hyperparameter tuning.

## Project Overview

The project follows these key steps:
1.  **Data Cleaning & Preprocessing:** Handled missing values in `Age` and `Embarked` and converted categorical features into a machine-readable format.
2.  **Exploratory Data Analysis (EDA):** Investigated relationships between features like gender, class, and age with survival rates using visualizations from Seaborn and Matplotlib.
3.  **Feature Engineering:** Created new features such as `FamilySize` and `IsAlone` to potentially improve model accuracy.
4.  **Model Building:** Implemented and evaluated two classification models:
    *   Logistic Regression (as a baseline)
    *   Random Forest Classifier
5.  **Hyperparameter Tuning:** Optimized the Random Forest model using `GridSearchCV` to find the best combination of parameters.
6.  **Final Evaluation:** The tuned model achieved an **accuracy of approximately 82%** on the unseen test data.

## Results

| Model                   | Test Accuracy |
| ----------------------- | ------------- |
| Logistic Regression     | ~81%          |
| Random Forest (Default) | ~80%          |
| **Random Forest (Tuned)** | **~82%**      |

The final tuned Random Forest model provided a significant improvement over the baseline, demonstrating the effectiveness of hyperparameter optimization.

## Tools and Libraries

*   **Python 3.x**
*   **Pandas:** For data manipulation and analysis.
*   **NumPy:** For numerical operations.
*   **Matplotlib & Seaborn:** For data visualization and EDA.
*   **Scikit-learn:** For machine learning models, preprocessing, and evaluation.

## How to Run

1.  Clone this repository:
    ```bash
    git clone https://github.com/your-username/titanic-survival-prediction.git
    ```
2.  Navigate to the project directory:
    ```bash
    cd titanic-survival-prediction
    ```
3.  Install the required packages:
    ```bash
    pip install -r requirements.txt
    ```
4.  Run the Jupyter Notebook or Python script:
    ```bash
    jupyter notebook Titanic_Survival_Prediction.ipynb
    ```
    or
    ```bash
    python titanic_script.py
    ```