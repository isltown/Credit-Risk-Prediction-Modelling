# Credit Risk Prediction Modelling

## 1) Dataset
The dataset used contains information on default payments, demographic factors, credit data, history of payment, and bill statements of credit card clients in Taiwan from April 2005 to September 2005.

Link- https://www.kaggle.com/datasets/uciml/default-of-credit-card-clients-dataset

## 2) Repository Contents:
1) Dataset -> input/dataset.csv
2) Code -> code.ipynb
3) requirements.txt
4) README.md

## 3) Project Workflow

a) Data Loading & Cleaning - Handle missing values, incorrect data types, and outliers.

b) Exploratory Data Analysis (EDA) - Visualize feature distributions and correlations using Matplotlib and Seaborn.

c) Feature Engineering - Prepare features for model training using train_test_split.

d) Modeling - Evaluate multiple machine learning algorithms: Random Forest Classifier, AdaBoost Classifier, CatBoost Classifier

e) Model Evaluation - Performance measured using ROC-AUC Score and other metrics.

## 4) Results

Models were compared on performance metrics to determine the most effective approach for default prediction. CatBoost and Random Forest generally performed best due to their ability to handle non-linear patterns and categorical data effectively.

* 1. We started with **RandomForrestClassifier**, for which we obtained an AUC scode of **0.66**. 
   For the **RandomForrestClassifier** we also experimented with **OneHotEncoder**, replacing the categorical features with dummified values (introducing one dummy variable for each category). The AUC score did not improved significantly in this case.
* 2. Next we used  an **AdaBoostClassifier** model, with lower AUC score (**0.65**).   
* 3. Finally, we followed with an **CatBoostClassifier** model, with lower AUC score (**0.66**).  
