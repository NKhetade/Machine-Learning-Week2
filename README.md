# Week 2: Prepare the Data – Machine Learning

## Project Overview
This project focuses on preparing the Titanic Survival Dataset for machine learning. The main objective is to clean the dataset, handle missing values, convert categorical text data into numerical values, scale numerical features, and divide the dataset into training and testing sets.

This project uses Python and popular machine learning libraries to prepare data for model training and evaluation.

## Objectives

1. Handle missing values in the dataset.
2. Convert categorical text columns into numerical values using One-Hot Encoding.
3. Scale numerical features using StandardScaler.
4. Split the dataset into 80% training data and 20% testing data.
5. Select five important features and explain their relevance.
6. Prepare the dataset for machine learning model development.

## Dataset

**Dataset Name:** Titanic Survival Dataset

**Target Column:** `survived`

- 0 – Did not survive
- 1 – Survived

### Selected Features

| Feature | Description |
|---|---|
| pclass | Passenger class |
| sex | Passenger gender |
| age | Passenger age |
| fare | Ticket fare |
| sibsp | Number of siblings/spouses aboard |

## Technologies Used

- Python
- Google Colab
- Jupyter Notebook
- Pandas
- NumPy
- Scikit-learn
- Seaborn
- Matplotlib

## Data Preparation Steps

### 1. Handling Missing Values
- Numerical columns: Missing values are replaced with the median.
- Categorical columns: Missing values are replaced with the most frequent category.

### 2. Encoding Categorical Data
One-Hot Encoding is used to convert the categorical `sex` column into numerical indicator columns.

### 3. Feature Scaling
StandardScaler is used to standardize numerical features so that they have comparable scales.

### 4. Train-Test Split
The dataset is divided into:
- 80% Training Data
- 20% Testing Data

The testing dataset contains unseen records that help evaluate how well the model performs on new data.

## Five Selected Features

1. **Pclass:** Passenger class may influence survival chances.
2. **Sex:** Survival outcomes differed by sex.
3. **Age:** Age may influence evacuation priority.
4. **Fare:** Ticket fare can indicate passenger class and travel circumstances.
5. **SibSp:** Family relationships aboard may influence survival patterns.

## Project Files

```text
Week2-Prepare-the-Data/
│
├── ScreenShots
├── Machine_learning_Week2.ipynb
├── Machine_learning_Week2_Report.docx
└── README.md
```

## How to Run the Project

1. Download or clone this repository.
2. Open Google Colab.
3. Upload `Machine_learning_Week2.ipynb`.
4. Run all notebook cells.
5. Observe the data preparation results and model evaluation output.

## Why Train-Test Splitting Is Important

Testing on unseen data helps determine whether a machine learning model can make predictions on new information rather than simply memorizing training examples. It provides a more realistic evaluation of model performance and helps identify overfitting.

## Expected Outcome

After completing this project:
- Missing values are handled.
- Categorical data is encoded.
- Numerical features are scaled.
- Data is divided into training and testing sets.
- Five relevant features are selected.
- Prepared data is ready for machine learning model development.

## Conclusion

This project demonstrates the importance of data preprocessing in machine learning. Cleaning, encoding, scaling, and splitting data are essential steps before training a model. The Titanic dataset provides a practical example of preparing real-world data using Python and Scikit-learn.
