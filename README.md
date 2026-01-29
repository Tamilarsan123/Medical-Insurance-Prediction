Medical Insurance Cost Prediction using Machine Learning

This project builds a machine learning regression model to predict medical insurance charges based on personal and lifestyle factors such as age, sex, BMI, number of children, smoking habits, and region.

The goal is to understand how these factors influence insurance costs and to create a reliable model that can estimate future medical expenses.

Project Overview

Medical insurance charges vary significantly depending on demographic and health-related attributes. In this project, a Linear Regression model is trained to predict insurance costs using historical data. The project follows a complete end-to-end machine learning pipeline, including data preprocessing, feature engineering, model training, evaluation, and model serialization.

 Dataset Features

The dataset contains the following features:

age – Age of the insured person

sex – Gender (male/female)

bmi – Body Mass Index

children – Number of dependents

smoker – Smoking status (yes/no)

region – Residential region

charges – Medical insurance cost (target variable)

Data Preprocessing

Converted categorical variables (sex, smoker) into numerical format using binary encoding

Applied one-hot encoding to the region feature

Split the dataset into training (80%) and testing (20%)

Standardized features using StandardScaler (fit only on training data)

Model Used

Linear Regression

Feature scaling applied before training

Model trained on scaled training data

 Model Evaluation

The model performance is evaluated using:

RMSE (Root Mean Squared Error) – Measures prediction error

R² Score – Measures how well the model explains variance in the data

Actual vs Predicted Scatter Plot – Visual performance comparison

 Model Saving

The trained components are saved for deployment:

model.pkl – Trained Linear Regression model

scaler.pkl – Fitted StandardScaler

These files can be reused in a Flask web application or any production environment.

 Future Improvements

Try advanced models (Decision Tree, Random Forest, XGBoost)

Hyperparameter tuning

Deploy model using Flask

Add user-friendly web interface

Improve feature engineering

 Technologies Used

Python

NumPy, Pandas

Matplotlib, Seaborn

Scikit-learn

Pickle

get readme
Medical Insurance Prediction – Readme
 Medical Insurance Cost Prediction using Machine Learning
  Project Description

This project focuses on building a machine learning regression model to predict medical insurance charges based on individual attributes such as age, gender, BMI, number of children, smoking habits, and residential region.

The model helps understand how different factors impact insurance costs and provides a practical foundation for deploying a real-world prediction system using Flask.

 Dataset Information

The dataset contains the following features:

age – Age of the insured person

sex – Gender (male / female)

bmi – Body Mass Index

children – Number of dependents

smoker – Smoking status (yes / no)

region – Residential region

charges – Medical insurance cost (Target variable)

 Data Preprocessing

Converted categorical features (sex, smoker) using binary encoding

Applied one-hot encoding for the region feature

Split data into training (80%) and testing (20%) sets

Normalized features using StandardScaler (fit only on training data)

 Machine Learning Model

Algorithm Used: Linear Regression

Model trained on scaled numerical features

Suitable for understanding feature impact on insurance charges

Model Evaluation Metrics

RMSE (Root Mean Squared Error) – Measures prediction error

R² Score – Measures model accuracy and variance explanation

Actual vs Predicted Plot – Visual comparison of predictions

 Model Saving

The trained components are saved using pickle:

model.pkl – Trained Linear Regression model

scaler.pkl – StandardScaler used for feature normalization

These files can be directly used for deployment in a Flask web application.

 Technologies Used

Python

NumPy

Pandas

Matplotlib & Seaborn

Scikit-learn

Pickle

 Future Enhancements

Implement advanced models (Decision Tree, Random Forest, XGBoost)

Hyperparameter tuning

Deploy model using Flask

Create a web-based user interface

Improve feature engineering

 Use Case

This project is ideal for:

Machine Learning beginners

Academic projects

End-to-end ML pipeline demonstration

Flask-based ML deployment

👨‍💻 Author

Tamila
asan
