# Spotify Song Popularity Analysis and Prediction

## Project Overview

This project explores the relationship between audio characteristics, genres, and song popularity using a Spotify dataset. Through exploratory data analysis (EDA), interactive visualizations, and machine learning, we aim to identify meaningful patterns and evaluate whether musical characteristics can accurately predict song popularity.

This project was developed as part of CS 133: Introduction to Data Visualization at SJSU Fall 2026.

### **Group 11 - Team Members:** Hien Nguyen, Thy Tran, Evie Ho, Ashton Moraes

## Dataset

**Source:** [30,000 Spotify Songs - Kaggle](https://www.kaggle.com/datasets/joebeachcapital/30000-spotify-songs)

- 32,833 original records
- 28,356 unique tracks
- 23 original features
- 6 playlist genres: Pop, Rap, Rock, Latin, R&B, and EDM

The dataset includes audio characteristics, track metadata, genre information, and popularity scores ranging from 0 to 100.

## Project Structure

| Notebook                                 | Description                                    |
| ---------------------------------------- | ---------------------------------------------- |
| `Group_11__P1_Initial_Exploration.ipynb` | Initial data exploration and feature analysis. |
| `Group_11_P2_EDA_questions.ipynb`        | Exploratory data analysis and visualizations.  |
| `P3_interactive.ipynb`                   | Interactive visualizations and dashboard.      |
| `Group_11_train_test_ml.ipynb`           | Model training, tuning, and evaluation.        |

## Methodology

- **Data Preprocessing:** Inspected missing values, removed duplicate tracks, selected relevant features, encoded categorical variables, and scaled numerical features. Used an 80/20 train-test split.
- **Exploratory Data Analysis:** Examined audio feature correlations, popularity distributions, genre differences, and historical trends.
- **Interactive Visualizations:** Developed a Spotify Popularity Explorer dashboard using Plotly and Panel with customizable features, genre filtering, and summary statistics.
- **Machine Learning:** Implemented Linear Regression, Decision Tree Regressor, Logistic Regression, and K-Nearest Neighbors (KNN). Used a median popularity threshold of 42 for classification and 10-fold cross-validation for model evaluation.

## Model Performance

### Cross-Validation Results

| Model                   | Metric   | Result |
| ----------------------- | -------- | -----: |
| Linear Regression       | RMSE     |  21.73 |
| Decision Tree Regressor | RMSE     |  30.52 |
| Logistic Regression     | Accuracy | 64.35% |
| K-Nearest Neighbors     | Accuracy | 60.79% |

### Final Model: Logistic Regression

| Metric    | Test Performance |
| --------- | ---------------: |
| Accuracy  |           63.95% |
| Precision |           63.92% |
| Recall    |           67.13% |
| F1 Score  |           65.49% |

Logistic Regression achieved the highest classification accuracy and was selected for further hyperparameter tuning.

## Key Findings

- Individual audio characteristics have weak correlations with song popularity.
- Pop and Latin have higher average popularity scores, while EDM has the lowest.
- Energy and loudness have a relatively strong positive correlation.
- Average song duration has decreased over time.
- Audio characteristics and genre information alone provide limited predictive power for song popularity.

## Limitations & Future Work

The dataset's selected predictive features do not capture external factors such as artist recognition, marketing, and social media trends. Additionally, zero popularity scores and uneven data distributions may affect model performance.

Future improvements include:

- Incorporating additional features such as artist popularity.
- Using alternative approaches to handling zero popularity scores.
- Experimenting with Random Forest and Gradient Boosting models.
- Exploring additional feature engineering and hyperparameter tuning.

## Getting Started

1. Clone this repository.
2. Download the dataset from [3000 Spotify Songs on Kaggle](https://www.kaggle.com/datasets/joebeachcapital/30000-spotify-songs).
3. Upload `spotify_songs.csv` to Google Drive.
4. Open the notebooks in Google Colab.
5. Install the required dependencies and run the notebook cells in order.
