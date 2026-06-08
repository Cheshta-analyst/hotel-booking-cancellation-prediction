# Hotel Booking Cancellation Prediction

## Overview
A machine learning project that predicts whether a hotel booking will be 
cancelled using Random Forest classification on 87,000+ real hotel bookings.

## Business Problem
Hotel cancellations cause significant revenue loss. This model helps hotels 
identify high-risk bookings in advance so they can take proactive action.

## Model Performance
- Accuracy: 82.76%
- ROC AUC: 0.861

## Key Findings
- Lead time is the strongest predictor — bookings made far in advance cancel more
- Higher room prices increase cancellation risk
- Guests with special requests are less likely to cancel
- Booking timing significantly affects cancellation behaviour

## Tech Stack
Python, Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn

## Dataset
Kaggle — Hotel Booking Demand
119,390 bookings from two hotels in Portugal (2015-2017)

## Project Structure
- Data Cleaning
- Feature Engineering
- Random Forest Model
- Model Evaluation (Accuracy, ROC AUC, Confusion Matrix)
- Feature Importance Analysis
- Prediction on New Booking
