# Student Performance Prediction | Machine Learning

An End-to-End Machine Learning project that predicts students' mathematics scores based on demographic information, parental education, lunch type, test preparation course, and reading and writing scores.

The project implements a complete Machine Learning workflow, including Exploratory Data Analysis (EDA), data ingestion, preprocessing, model training, hyperparameter tuning, evaluation, model serialization, and Flask-based prediction.

## Project Overview

Student academic performance can be influenced by several factors, including demographic background, parental education, availability of resources, and preparation.

This project uses supervised Machine Learning regression algorithms to predict a student's mathematics score using seven input features.

The primary objective is to build an end-to-end regression pipeline that processes student information and generates mathematics score predictions.

## Key Features

- **Exploratory Data Analysis:** Analyzes student demographics, academic scores, and performance patterns.
- **Data Ingestion:** Loads the student performance dataset and splits it into training and testing datasets.
- **Data Preprocessing:** Handles numerical and categorical features using Scikit-learn pipelines.
- **Feature Engineering:** Applies One-Hot Encoding and Standard Scaling.
- **Model Training:** Trains and evaluates multiple regression algorithms.
- **Hyperparameter Tuning:** Uses GridSearchCV with cross-validation.
- **Model Evaluation:** Evaluates models using R² Score, Mean Absolute Error (MAE), and Root Mean Squared Error (RMSE).
- **Model Serialization:** Saves trained models and preprocessing objects using Dill.
- **Web Application:** Provides an interactive Flask interface for student mathematics score prediction.

## Technology Stack

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Data Analysis | Pandas, NumPy |
| Data Visualization | Matplotlib, Seaborn |
| Machine Learning | Scikit-learn |
| Advanced ML | XGBoost, CatBoost |
| Preprocessing | OneHotEncoder, StandardScaler |
| Hyperparameter Tuning | GridSearchCV |
| Model Evaluation | R² Score, MAE, RMSE |
| Web Framework | Flask |
| Model Serialization | Dill |
| Development Environment | Jupyter Notebook, VS Code |

## Dataset Information

The project uses the Student Performance dataset containing **1,000 student records and 8 original columns**.

### Input Features

| Feature | Description |
|---|---|
| gender | Student's gender |
| race_ethnicity | Student's race or ethnicity group |
| parental_level_of_education | Parent's education level |
| lunch | Type of lunch program |
| test_preparation_course | Test preparation course status |
| reading_score | Reading examination score |
| writing_score | Writing examination score |

### Target Variable

`math_score`

The model predicts the student's mathematics examination score based on the seven input features.

## Exploratory Data Analysis (EDA)

The EDA notebook explores the dataset to understand its structure, distributions, and relationships.

The analysis includes:

- Dataset dimensions and data types.
- Missing value analysis.
- Duplicate record detection.
- Statistical summaries.
- Unique category analysis.
- Distribution of mathematics, reading, and writing scores.
- Total score and average score calculations.
- Performance comparisons across demographic groups.
- Data visualization using Matplotlib and Seaborn.

**Notebook:** `notebook/1. EDA STUDENT PERFORMANCE.ipynb`

## Machine Learning Workflow

The project follows a modular end-to-end Machine Learning architecture.

```text
             Student Performance Dataset
                         |
                         v
                 Data Ingestion
                         |
                         v
                 Train-Test Split
                         |
                         v
               Data Transformation
                         |
              +----------+----------+
              |                     |
              v                     v
        Numerical Features    Categorical Features
              |                     |
         Simple Imputer          Simple Imputer
              |                     |
        Standard Scaler         One-Hot Encoding
                                    |
                               Standard Scaler
              |                     |
              +----------+----------+
                         |
                         v
                  Model Training
                         |
                         v
               Hyperparameter Tuning
                    GridSearchCV
                         |
                         v
                  Model Evaluation
                         |
                         v
                  Best Model Selection
                         |
                         v
                  Model Serialization
                         |
                         v
                  Flask Web Application
                         |
                         v
                Mathematics Score Prediction
```

## Machine Learning Algorithms

The project explores multiple regression algorithms:

1. Linear Regression
2. Lasso Regression
3. Ridge Regression
4. K-Neighbors Regressor
5. Decision Tree Regressor
6. Random Forest Regressor
7. Gradient Boosting Regressor
8. XGBoost Regressor
9. CatBoost Regressor
10. AdaBoost Regressor

GridSearchCV is used for hyperparameter optimization and model selection in the modular training pipeline.

## Model Evaluation

The models are evaluated using the following regression metrics:

- **R² Score:** Measures how well the model explains the variance in the target variable.
- **Mean Absolute Error (MAE):** Measures the average absolute prediction error.
- **Root Mean Squared Error (RMSE):** Measures prediction error while penalizing larger errors.

### Experimental Results

In the model training notebook, Linear Regression achieved the following test results:

| Metric | Result |
|---|---:|
| R² Score | 0.8804 |
| MAE | 4.2148 |
| RMSE | 5.3940 |

The notebook also reports an R² score of approximately **88.04%** for Linear Regression.

Ridge Regression achieved an R² score of 0.8806 in the same experiment.

*These are notebook experiment results, not a claim that the modular training pipeline always selects the same model.*

**Notebook:** `notebook/2. MODEL TRAINING.ipynb`

## Project Structure

```text
MLProjects/
│
├── .ebextensions/
│   └── python.config
│
├── artifacts/
│   ├── data.csv
│   ├── train.csv
│   ├── test.csv
│   ├── model.pkl
│   └── preprocessor.pkl
│
├── logs/
│
├── notebook/
│   ├── 1. EDA STUDENT PERFORMANCE.ipynb
│   ├── 2. MODEL TRAINING.ipynb
│   ├── data/
│   │   └── stud.csv
│   └── catboost_info/
│
├── src/
│   ├── components/
│   │   ├── data_ingestion.py
│   │   ├── data_transformation.py
│   │   └── model_trainer.py
│   │
│   ├── pipeline/
│   │   ├── predict_pipeline.py
│   │   └── train_pipeline.py
│   │
│   ├── exception.py
│   ├── logger.py
│   └── utils.py
│
├── templates/
│   ├── home.html
│   └── index.html
│
├── app.py
├── application.py
├── requirements.txt
├── setup.py
└── README.md
```

## Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/georgeprince3787/MLProjects.git

cd MLProjects
```

### 2. Create a virtual environment

```bash
python -m venv venv
```

Activate the environment.

**Windows:**

```bash
venv\Scripts\activate
```

**Linux / macOS:**

```bash
source venv/bin/activate
```

### 3. Install dependencies

```bash
pip install --upgrade pip

pip install -r requirements.txt
```

### 4. Run the application

```bash
python app.py
```

Open the application in your browser:

```text
http://127.0.0.1:8000
```

## Making Predictions

1. Open the Flask web application.
2. Navigate to the prediction form.
3. Enter the student's demographic information.
4. Select parental education, lunch type, and test preparation status.
5. Enter reading and writing examination scores.
6. Click the prediction button.
7. View the predicted mathematics score.

The application uses the saved preprocessing object and trained regression model to generate predictions.

## Model Artifacts

The trained model and preprocessing pipeline are saved using Dill serialization.

```text
artifacts/
│
├── model.pkl
└── preprocessor.pkl
```

- `model.pkl`: Stores the trained regression model.
- `preprocessor.pkl`: Stores the fitted preprocessing pipeline.

These artifacts are loaded during prediction.

## Future Improvements

- Add additional academic and behavioral features.
- Improve model performance through advanced feature engineering.
- Introduce automated model monitoring.
- Add interactive performance dashboards.
- Deploy the application on a cloud platform.
- Improve prediction visualization and reporting.

## Learning Reference & Acknowledgement

This project was developed as a practical learning implementation based on concepts and project workflows taught by **Krish Naik** through his Machine Learning and End-to-End ML tutorials.

The project provided hands-on experience with:

- End-to-end Machine Learning development.
- Modular ML project architecture.
- Data ingestion and transformation.
- Regression model development.
- Hyperparameter optimization.
- Model evaluation and serialization.
- Flask-based model deployment.

**Learning Reference:** Krish Naik – End-to-End Machine Learning Projects.

**Implementation:** George Prince

## Author

**George Prince**

B.Tech – Computer Science and Engineering

GitHub: [@georgeprince3787](https://github.com/georgeprince3787)

LinkedIn: [George Prince](https://www.linkedin.com/in/georgeprince3787/)

---

If you find this project useful, consider giving the repository a star!## End to End Machine Learning Project
