# Crop Recommendation System

## Overview

A Machine Learning-based Crop Recommendation System that predicts the most suitable crop based on soil nutrients and environmental conditions. The project combines exploratory data analysis, clustering, classification, and visualization techniques to assist in agricultural decision-making.

## Features

* Analysis of soil nutrients (N, P, K)
* Weather-based crop recommendations
* Exploratory Data Analysis (EDA)
* K-Means Clustering for crop grouping
* Logistic Regression-based crop prediction
* Interactive crop insights and visualizations
* Statistical summaries of agricultural data

## Dataset Features

The model uses the following parameters:

* Nitrogen (N)
* Phosphorus (P)
* Potassium (K)
* Temperature
* Humidity
* pH Value
* Rainfall

## Technologies Used

* Python
* Pandas
* NumPy
* Scikit-learn
* Matplotlib
* Seaborn
* Jupyter Notebook
* ipywidgets

## Machine Learning Techniques

### Unsupervised Learning

* K-Means Clustering
* Elbow Method for cluster selection

### Supervised Learning

* Logistic Regression for crop prediction

## Project Workflow

1. Load and clean agricultural dataset.
2. Perform exploratory data analysis.
3. Visualize nutrient and weather distributions.
4. Apply K-Means clustering to identify crop groups.
5. Train a Logistic Regression model.
6. Predict suitable crops based on input conditions.
7. Evaluate model performance.

## Results

* Successfully identified crop patterns using clustering.
* Built a crop recommendation model using environmental and soil parameters.
* Generated visual insights for agricultural decision-making.

## Installation

```bash
git clone https://github.com/yourusername/crop-recommendation-system.git
cd crop-recommendation-system
pip install -r requirements.txt
```

## Run

```bash
jupyter notebook
```

Open the notebook and execute all cells.

## Project Structure

```text
Crop-Recommendation-System/
│
├── data.csv
├── Crop_Recommendation.ipynb
├── requirements.txt
├── images/
└── README.md
```