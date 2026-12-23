# Customer-Segmentation-Analysis
Customer segmentation using K-Means clustering, Python, and Streamlit to identify customer groups and build an interactive prediction dashboard
# Customer Segmentation Analysis Using Machine Learning

## Project Overview

This project focuses on customer segmentation using Machine Learning techniques. The goal is to group customers based on their purchasing behavior and identify meaningful customer segments using the K-Means Clustering algorithm.

An interactive web application is developed using Streamlit, allowing users to input customer information and predict which customer segment they belong to.

## Project Objectives

- Analyze customer purchasing behavior.
- Perform data preprocessing and exploratory data analysis (EDA).
- Apply K-Means clustering to identify customer segments.
- Scale numerical features using StandardScaler.
- Save and reuse the trained machine learning model.
- Develop an interactive dashboard using Streamlit.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Streamlit
- Joblib
- Jupyter Notebook

## Machine Learning Approach

**Algorithm:** K-Means Clustering

**Data Preprocessing:**
- Data cleaning
- Feature selection
- Feature scaling using StandardScaler

**Model Development:**
- Train the K-Means clustering model.
- Identify customer clusters.
- Save the trained model and scaler for future predictions.

## Interactive Dashboard

The Streamlit application allows users to:
- Enter customer details.
- Process customer information.
- Predict the customer's cluster.
- View the predicted customer segment.

## Project Structure

```text
Customer-Segmentation-Analysis/
│
├── Analysis_Model.ipynb
├── segmentation.py
├── customer_segmentation.csv
├── kmeans_model.pkl
├── scaler.pkl
├── requirements.txt
├── README.md
└── .gitignore
```

## Installation and Setup

1. Clone the repository:

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

2. Navigate to the project folder:

```bash
cd Customer-Segmentation-Analysis
```

3. Install the required libraries:

```bash
pip install -r requirements.txt
```

4. Run the Streamlit application:

```bash
streamlit run segmentation.py
```

5. Open the local URL displayed in the terminal.

## Project Outcome

This project demonstrates the application of unsupervised machine learning for customer segmentation and provides an interactive interface for predicting customer clusters.

## Skills Demonstrated

Python Programming | Data Cleaning | Exploratory Data Analysis | Data Visualization | Machine Learning | K-Means Clustering | Streamlit | Model Deployment
