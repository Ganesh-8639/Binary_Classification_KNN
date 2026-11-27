# Binary_Classification_KNN
Heart Disease Prediction System

Project Overview

The Heart Disease Prediction System is a Machine Learning-based web application that predicts the possibility of heart disease using patient health and lifestyle information.

This project uses Binary Classification to classify the prediction into two categories:

Yes – Heart Disease

No – No Heart Disease

The application is developed using Python and Flask, with an HTML and CSS frontend that allows users to enter their health information and receive predictions from a trained Machine Learning model.

Project Objectives

Predict the possibility of heart disease using Machine Learning.

Analyze patient health and lifestyle-related information.

Build a user-friendly web interface for collecting patient details.

Integrate a trained classification model with a Flask application.

Display prediction results dynamically.

Technologies Used

Technology

Purpose

Python

Programming Language

Pandas

Data Manipulation

NumPy

Numerical Operations

Scikit-learn

Machine Learning

Flask

Backend Development

HTML5

Frontend Structure

CSS3

Frontend Styling

Pickle

Model Serialization

VS Code

Development Environment

Dataset Information

The project uses a Heart Disease dataset containing:

Total Records: 10,000

Total Columns: 21

Input Features: 20

Target Variable: Heart Disease Status

Input Features

Age

Gender

Blood Pressure

Cholesterol Level

Exercise Habits

Smoking

Family Heart Disease

Diabetes

BMI

High Blood Pressure

Low HDL Cholesterol

High LDL Cholesterol

Alcohol Consumption

Stress Level

Sleep Hours

Sugar Consumption

Triglyceride Level

Fasting Blood Sugar

CRP Level

Homocysteine Level

Target Variable

Heart Disease Status

The target variable contains two classes:

Yes

No

Machine Learning Approach:

This project follows a Binary Classification approach.

Workflow

Load the heart disease dataset.

Perform data preprocessing.

Handle missing values.

Encode categorical variables.

Separate input features and target variable.

Split the dataset into training and testing sets.

Train the classification model.

Evaluate model performance.

Save the trained model using Pickle.

Integrate the model with Flask.

Web Application Features:

Professional and responsive user interface.

20 input fields for patient information.

Dropdown selections for categorical features.

Numerical inputs for health measurements.

Flask-based backend integration.

Real-time prediction after form submission.

Binary classification output (Yes/No).
