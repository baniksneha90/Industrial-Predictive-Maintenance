# Industrial-Predictive-Maintenance
Machine learning project for tool wear prediction and machine learning failures classification using AI4I 2020 dataset.
🚀 Industrial Predictive Maintenance using Machine Learning

📌 Project Overview

This project focuses on Predictive Maintenance (PdM) using Machine Learning techniques to estimate tool wear and predict machine failures before they occur. By analyzing industrial sensor data, the system helps improve equipment reliability, reduce unexpected downtime, and optimize maintenance scheduling.
The project is developed using the AI4I 2020 Predictive Maintenance Dataset and implements both Regression and Classification models.

 Objectives:

- Predict tool wear using Machine Learning.
- Classify machine failures based on sensor readings.
- Perform data preprocessing and feature engineering.
- Evaluate model performance using appropriate metrics.

 Dataset:
Dataset: AI4I 2020 Predictive Maintenance Dataset
The dataset contains 10,000 industrial machine records with sensor measurements such as:
- Air Temperature
- Process Temperature
- Rotational Speed
- Torque
- Tool Wear
- Machine Failure Labels

 Technologies Used:

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Jupyter Notebook

 Machine Learning Workflow:

1. Data Collection
2. Data Preprocessing
3. Feature Engineering
4. Train-Test Split (80:20)
5. Model Training
6. Model Evaluation

 Models Used:

Random Forest Regressor
Used to predict the amount of tool wear.
Random Forest Classifier
Used to classify machine failures.

 Feature Engineering:

Additional features were created to improve model performance, including:

- Temperature Difference
- Machine Load (Torque × Rotational Speed)
- Operating Hours

 Results:

The models were evaluated using:

- R² Score
- RMSE
- Confusion Matrix
- Actual vs Predicted Analysis

The results demonstrate the effectiveness of Machine Learning in predicting equipment health and supporting predictive maintenance strategies.

 Future Improvements:

- Real-time IoT sensor integration
- Deep Learning models
- Deployment as a web application
- Cloud-based monitoring dashboard


Team Members:

- Sneha Banik
- Shrestha Mohanty
- Swagata Ranjan Mohapatra

 References:

- AI4I 2020 Predictive Maintenance Dataset (UCI Machine Learning Repository)
- Scikit-learn Documentation
