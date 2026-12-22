# System Architecture

## Overview

The OptiCrop system consists of four major components.

1. User Interface
2. Flask Backend
3. Machine Learning Model
4. Dataset

## Architecture Flow

User

↓

Enter Soil Parameters

↓

HTML Form

↓

Flask Application

↓

Input Validation

↓

Load Trained Model

↓

Predict Crop

↓

Display Recommended Crop

## Components

### Frontend

- HTML
- CSS
- JavaScript

Collects user input and displays prediction results.

### Backend

- Flask

Receives user input, processes requests, and communicates with the machine learning model.

### Machine Learning

- Logistic Regression
- K-Means Clustering

Generates crop recommendations based on trained data.

### Dataset

The Crop_recommendation.csv dataset contains:

- Nitrogen
- Phosphorous
- Potassium
- Temperature
- Humidity
- pH
- Rainfall
- Crop Label

## Advantages

- Modular architecture.
- Easy to maintain.
- Easy to deploy.
- Scalable for future enhancements.