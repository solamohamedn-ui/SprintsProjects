# 🫀 Heart Disease Prediction Project

## 📌 Overview

This project focuses on analyzing and predicting the likelihood of heart
disease using the **UCI Heart Disease dataset**.\
We applied several **machine learning techniques** for preprocessing,
feature selection, clustering, and classification.

------------------------------------------------------------------------

## 📊 Steps in the Project

1.  **Data Preprocessing**
    -   Handled missing values\
    -   Scaled features using `StandardScaler`
2.  **Exploratory Data Analysis (EDA)**
    -   Histograms of features\
    -   Correlation heatmap
3.  **Feature Selection**
    -   **PCA (Principal Component Analysis)** to reduce dimensionality\
    -   **RFE (Recursive Feature Elimination)** to select most important
        features
4.  **Clustering**
    -   **KMeans Clustering**\
    -   **Agglomerative Clustering** (Hierarchical)\
    -   Visualized clusters using **t-SNE**
5.  **Model Training**
    -   Trained multiple classifiers:
        -   Logistic Regression\
        -   Random Forest\
        -   Support Vector Machine (SVM)\
    -   Compared accuracies and selected the best model
6.  **Model Saving**
    -   Saved the best model using `joblib`\
    -   File: `best_heart_model.pkl`

------------------------------------------------------------------------

## 📂 Project Files

-   `Heart_Disease_Analysis.ipynb` → Jupyter Notebook with full code\
-   `heart.csv` → Dataset\
-   `best_heart_model.pkl` → Saved trained model\
-   `requirements.txt` → Dependencies list\
-   `README.md` → Project documentation

------------------------------------------------------------------------

## ⚙️ Requirements

Install dependencies using:

``` bash
pip install -r requirements.txt
```

------------------------------------------------------------------------

## 🚀 Usage

1.  Clone the repository

    ``` bash
    git clone https://github.com/YourUsername/Heart-Disease-ML-Pipeline.git
    cd Heart-Disease-ML-Pipeline
    ```

2.  Run the Jupyter Notebook:

    ``` bash
    jupyter notebook Heart_Disease_Analysis.ipynb
    ```

3.  Load the saved model in Python:

    ``` python
    import joblib
    model = joblib.load("best_heart_model.pkl")
    prediction = model.predict([[63,1,3,145,233,1,0,150,0,2.3,0,0,1]])
    print("Prediction:", prediction)
    ```

------------------------------------------------------------------------

## ✅ Results

-   Best performing model achieved high accuracy in predicting heart
    disease.\
-   Feature selection and clustering improved interpretability.
