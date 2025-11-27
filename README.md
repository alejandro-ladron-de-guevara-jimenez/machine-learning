# Machine Learning Projects Repository
### Alejandro Ladrón de Guevara Jiménez

This repository contains all the Machine Learning projects developed as part of the **Machine Learning / Aprendizaje Automático** course.  
It includes complete workflows for both supervised and unsupervised learning, covering data preprocessing, exploratory data analysis (EDA), model training, hyperparameter optimization, clustering, and predictions.

Each practice includes its own dataset, Jupyter notebooks, and a detailed README (acting as the report) written in English.

---

## Repository Structure

- `practice-1-attrition-prediction/`
  - `data/`
    - `attrition_availabledata_08.csv`
    - `attrition_competition_08.csv`
  - `notebooks/`
    - `practice1-attrition-full-analysis.ipynb`
    - `practice1-attrition-competition-predictions.ipynb`
  - `README.md`

- `practice-2-seeds-clustering/`
  - `data/`
    - `semillas.csv`
  - `notebooks/`
    - `practice2-seeds-clustering-full-analysis.ipynb`
  - `README.md`

- `requirements.txt`
- `README.md` (this file)

---

## Project 1 — Employee Attrition Prediction (Supervised Learning)

### Objective
Predict whether an employee will leave the company ("Attrition") using classification models.

### Main Steps
- Exploratory Data Analysis (EDA)
- Data cleaning and preprocessing
- One-Hot Encoding for categorical variables
- StandardScaler for numerical variables
- Stratified train/test split
- Model comparison:
  - Random Forest
  - KNN
  - Decision Trees
  - Logistic Regression
  - SVM (Linear & RBF)
- Hyperparameter tuning (GridSearchCV)
- Feature importance analysis
- Final model training and prediction on competition dataset

### Final Model
The best-performing model was:

- **KNN**
  - `n_neighbors = 10`
  - `weights = 'distance'`
  - `metric = 'manhattan'`
  - Balanced Accuracy ≈ **0.92**

This model was then retrained on the full cleaned dataset and used to generate predictions for the competition file `attrition_competition_08.csv`.

### Prediction Summary
On the first 100 predictions of the competition dataset:

- **Yes (will leave): 23**
- **No (will stay): 77**

This distribution is consistent with the original dataset imbalance and reflects realistic attrition behavior, where most employees remain in the company and a smaller subset is at high risk of leaving.

---

## Project 2 — Seeds Dataset Clustering (Unsupervised Learning)

### Objective
Identify natural clusters in the Seeds dataset and compare them with the original seed classes.

### Main Steps
- PCA dimensionality reduction (2 components)
- Scaling comparison:
  - MinMaxScaler
  - StandardScaler
  - RobustScaler
- Clustering algorithms:
  - K-Means
  - Hierarchical Clustering (Ward, Complete, Average)
  - DBSCAN
- Silhouette analysis
- Dendrogram interpretation
- Comparison between clusters and original classes
- Cluster interpretation using boxplots

### Best Method
The most effective clustering method was:

- **Hierarchical Clustering (Ward linkage, 3 clusters)**

It provided:
- The most compact and balanced clusters  
- The best alignment with the original classes (1, 2, 3)  
- A strong Silhouette score (~0.48)  
- Better interpretability than K-Means and DBSCAN  

K-Means also performed well (Silhouette ≈ 0.50 for k = 3), but Ward linkage offered slightly cleaner and more structured clusters.  
DBSCAN, on the other hand, produced unbalanced clusters, many outliers, and a low Silhouette score (~0.24), making it unsuitable for this dataset.

---

## Usage

Each project contains its own `README.md` with:

- Instructions to run the notebooks  
- Required Python libraries  
- Dataset descriptions  
- Steps to reproduce the analysis  
- Notes on preprocessing, modeling, and evaluation  

To run any notebook locally:

pip install -r requirements.txt
jupyter notebook

## Requirements

The following Python libraries are required to run the notebooks:

- pandas
- numpy
- scikit-learn
- matplotlib
- seaborn
- scipy

These are listed in requirements.txt for easy installation.

## Author

Alejandro Ladrón de Guevara Jiménez








