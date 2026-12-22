# Food Access in ASEAN

A Data Mining project exploring food supply indicators, population trends and food security patterns across selected ASEAN countries using exploratory data analysis, feature selection, regression modelling and interactive data visualisation.

## Project Overview

Food Access in ASEAN is a group data mining project that analyses historical food balance data across six ASEAN countries: Cambodia, Indonesia, Malaysia, Myanmar, the Philippines and Thailand.

The project uses data from the Food and Agriculture Organization (FAO) to investigate food supply patterns, population trends and other indicators related to food availability. Python-based data analysis and machine learning techniques were applied to explore relationships between variables and develop regression models for predicting food supply.

An interactive Tableau dashboard was also developed to present the findings through visualisations, allowing users to explore food supply trends and compare indicators across countries.

**Project Information**
- **Project Type:** Data Mining
- **Course:** CSC4600 – Data Mining
- **Role:** Team Member – Group Project
- **Dataset Period:** 2010–2021
- **Countries:** Cambodia, Indonesia, Malaysia, Myanmar, Philippines and Thailand

## Project Objectives

The project aimed to:

- Explore historical food supply and population data across selected ASEAN countries.
- Identify patterns and relationships among food supply indicators through exploratory data analysis.
- Apply feature selection techniques to identify relevant variables for regression modelling.
- Develop and evaluate machine learning regression models for food supply prediction.
- Visualise food supply trends and related indicators through an interactive Tableau dashboard.

## Dataset

The project uses data derived from the **FAO Food Balance Sheets**, covering six ASEAN countries from 2010 to 2021.

The dataset contains food-related indicators, including food supply, population, protein supply, fat supply and other food balance elements.

The dataset was prepared and transformed to support exploratory analysis, feature selection and machine learning modelling.

**Dataset characteristics:**
- Six selected ASEAN countries
- Historical records from 2010 to 2021
- Multiple food balance indicators
- Country-level food supply and population information

**Data Source:** [FAO – Food Balances](https://www.fao.org/faostat/en/#data/FBS)

*Note: The dataset included in this repository should only be published if its redistribution is permitted. Otherwise, refer to the original FAO source.*

## Methodology

The project followed a data mining workflow consisting of data preparation, exploratory data analysis, feature selection, regression modelling, hyperparameter tuning and model evaluation.

### 1. Data Preparation

The FAO dataset was processed to prepare the data for analysis and modelling.

Activities included:
- Filtering data for the selected ASEAN countries and study period.
- Selecting relevant food balance indicators.
- Organising and transforming the dataset into a suitable format.
- Preparing the variables required for exploratory analysis and regression modelling.

### 2. Exploratory Data Analysis (EDA)

Exploratory Data Analysis was conducted to understand the dataset, investigate distributions and identify relationships among food supply indicators.

Three approaches were involved:

- **Univariate Analysis:** Examining individual variables to understand their distributions and characteristics.
- **Bivariate Analysis:** Investigating relationships between pairs of variables, such as food supply and population.
- **Multivariate Analysis:** Exploring relationships among multiple food-related indicators to identify broader patterns.

These analyses provided an initial understanding of the dataset and supported subsequent feature selection and modelling activities.

### 3. Feature Selection and Engineering

Feature selection techniques were applied to identify relevant input variables for the regression models.

Three approaches were explored:

| Method | Technique | Description |
|---|---|---|
| Filter Method | SelectKBest with F-regression | Selects features based on statistical relationships with the target variable. |
| Wrapper Method | Recursive Feature Elimination (RFE) | Iteratively removes less relevant features using Linear Regression. |
| Embedded Method | Random Forest Feature Importance | Identifies feature importance through a trained Random Forest model. |

The selected features were compared to investigate how different feature selection approaches affected model performance.

### 4. Regression Modelling

Four regression algorithms were considered for predicting food supply:

- Random Forest Regressor
- Linear Regression
- K-Nearest Neighbours (KNN) Regressor
- Support Vector Regression (SVR)

The models were developed using Scikit-learn.

### 5. Hyperparameter Tuning

Hyperparameter tuning was performed to investigate suitable model configurations.

The techniques included:

- Grid Search
- Randomized Search
- Five-fold cross-validation

These techniques were used to evaluate different parameter combinations and support model optimisation.

### 6. Model Evaluation

Model performance was assessed using the following regression evaluation metrics:

| Metric | Purpose |
|---|---|
| Mean Absolute Error (MAE) | Measures the average absolute difference between actual and predicted values. |
| Mean Squared Error (MSE) | Measures the average squared prediction error. |
| R-squared (R²) | Indicates how much variation in the target variable is explained by the model. |

The evaluation results were used to compare the regression models and feature selection approaches.

### 7. Data Visualisation

Tableau was used to develop an interactive dashboard presenting food supply and food security-related indicators across the selected ASEAN countries.

The dashboard explored:
- Population comparisons across countries.
- Food supply and demand patterns.
- Food supply gaps.
- Food import and export trends.
- Rice supply trends.
- Food status indicators and related contributing factors.

## Reported Results

The following results were reported in the project documentation. They are presented as the original project findings and have not been independently reproduced.

### Feature Selection Evaluation

| Feature Selection Method | MAE | MSE | R² |
|---|---:|---:|---:|
| Filter | 2.09M | 1.40 × 10¹³ | 0.999096 |
| Wrapper | 3.06M | 2.01 × 10¹³ | 0.998708 |
| Embedded | 2.51M | 1.66 × 10¹³ | 0.998931 |

The Filter Method recorded the lowest reported MAE and MSE, while the Wrapper Method achieved the highest reported R².

### Regression Model Evaluation

The following table presents the reported validation and test MAE values:

| Regression Model | Validation MAE | Test MAE |
|---|---:|---:|
| Random Forest | 2.21M | 1.96M |
| Linear Regression | 2.29M | 2.58M |
| KNN | 4.26M | 3.12M |

Random Forest recorded the lowest reported test MAE among the three models shown.

*Note: Complete and reliable SVR evaluation results were not available in the reported results. The figures above should therefore not be interpreted as a complete comparison of all four algorithms.*

## Tableau Dashboard

An interactive Tableau dashboard was developed to communicate the project's findings and explore food supply indicators across the selected ASEAN countries.

**Explore the story:**

[View Food Access in ASEAN on Tableau Public](https://public.tableau.com/app/profile/intan.shofe/viz/FoodAccessinASEAN_17979208026740/FoodAccessinASEAN?publish=yes)

![Food Access in ASEAN Tableau Dashboard](images/tableau-dashboard.png)

## My Contributions

As a team member, my contributions covered several stages of the data mining workflow:

- **Exploratory Data Analysis:** Participated in univariate, bivariate and multivariate analysis to explore the dataset, investigate variable distributions and identify relationships among food supply indicators.
- **Feature Selection and Engineering:** Contributed to selecting and preparing relevant features using filter, wrapper and embedded approaches.
- **Machine Learning and Evaluation:** Participated in developing regression models and evaluating their performance using appropriate regression metrics.
- **Data Visualisation:** Contributed to developing the Tableau dashboard to communicate findings through interactive visualisations.
- **Documentation and Reporting:** Contributed to project documentation, analysis interpretation and report preparation.
- **Project Presentation:** Participated in presenting the project methodology, findings and conclusions.

## Technologies and Tools

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Data Manipulation | Pandas, NumPy |
| Machine Learning | Scikit-learn |
| Data Visualisation | Matplotlib, Seaborn, Tableau |
| Development Environment | Google Colab |
| Data Format | CSV, Excel |
| Data Source | FAO Food Balance Sheets |

## Limitations and Future Improvements

Several improvements could strengthen the modelling workflow and reproducibility of the project:

- **Data Leakage Prevention:** Perform feature selection within the training process using pipelines to prevent information from the validation or test data influencing feature selection.
- **Model Evaluation:** Review the evaluation implementation to ensure each model's test metrics and cross-validation results are stored and compared independently.
- **Feature Scaling:** Apply appropriate feature scaling for distance-based and kernel-based algorithms, particularly KNN and SVR.
- **Temporal Validation:** Explore time-based data splitting to assess model performance on later years rather than relying solely on random splitting.
- **Reproducibility:** Improve the documentation of preprocessing steps, model configurations and experimental settings.
- **Model Deployment:** Explore deploying the selected regression model as a separate application or prediction service if future use cases require it.

## Project Information

This project was completed as part of the Data Mining course through a collaborative group assignment.

**Project Focus:** Food supply analysis, exploratory data analysis, feature selection, regression modelling and data visualisation.

**Dashboard:** [Food Access in ASEAN – Tableau Public](https://public.tableau.com/app/profile/intan.shofe/viz/FoodAccessinASEAN_17979208026740/FoodAccessinASEAN?publish=yes)
