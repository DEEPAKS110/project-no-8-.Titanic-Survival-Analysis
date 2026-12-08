# Titanic Survival In-Depth Analysis

## Project overview

The sinking of the RMS Titanic on April 15, 1912, is one of history’s most infamous maritime disasters. Although survival involved some luck, passenger characteristics such as age, sex, and socioeconomic class were associated with different chances of survival.

This project explores the Titanic passenger data and builds machine-learning models to investigate the question:

> **What sorts of people were more likely to survive?**

The project is based on the [Titanic: Machine Learning from Disaster](https://www.kaggle.com/competitions/titanic) competition. It uses passenger information—including names, ages, sex, and passenger class—to analyze survival and make predictions.

## Project objectives

- Load, clean, and preprocess the passenger data.
- Explore and analyze patterns in the data.
- Visualize relationships between passenger features and survival.
- Train and evaluate multiple machine-learning models.
- Use `GridSearchCV` to tune model hyperparameters.

## Libraries and tools

- **NumPy** and **Pandas** — data manipulation and analysis
- **Matplotlib** and **Seaborn** — data visualization
- **Scikit-learn** — machine-learning models, model evaluation, and `GridSearchCV`
- **Jupyter Notebook** — interactive analysis and experimentation

## Analysis workflow

1. Load and inspect the dataset.
2. Explore passenger features and survival patterns.
3. Clean and preprocess the data for modeling.
4. Train and compare machine-learning models.
5. Tune model parameters with `GridSearchCV`.
6. Use the resulting models to predict passenger survival.

## Getting started

Open the project notebook in Jupyter Notebook or JupyterLab and run its cells to follow the analysis. Install the libraries used by the notebook if they are not already available in your Python environment:

```bash
pip install numpy pandas matplotlib seaborn scikit-learn jupyter
```

Download the Titanic competition data from Kaggle if the notebook requires local dataset files. Follow the notebook’s data-loading paths when placing the files.

## Dataset

The dataset contains passenger attributes such as name, age, sex, and passenger class. The prediction target is whether a passenger survived.

## Project context

This is an educational data-analysis and machine-learning project. Its goal is to explore the dataset and build predictive models; it should not be interpreted as a complete historical account of the disaster.
