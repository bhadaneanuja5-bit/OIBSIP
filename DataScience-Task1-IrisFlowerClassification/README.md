
# Iris Flower Classification 🌸

## 1. Project Introduction

The Iris Flower Classification project uses Machine Learning algorithms to classify iris flowers into three different species:

- Setosa
- Versicolor
- Virginica

The classification is based on four physical measurements of iris flowers.

## 2. Objective

To build and evaluate Machine Learning classification models using the Iris dataset and predict the species of iris flowers accurately.

## 3. Dataset Information

The project uses the built-in Iris dataset from Scikit-learn.

- Total Samples: 150
- Features: 4
- Target Classes: 3

### Features

- Sepal Length
- Sepal Width
- Petal Length
- Petal Width

### Target Classes

- Setosa
- Versicolor
- Virginica

## 4. Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## 5. Project Workflow

1. Import required Python libraries.
2. Load the Iris dataset.
3. Perform Exploratory Data Analysis (EDA).
4. Check missing values and statistical information.
5. Visualize data using pair plots and box plots.
6. Select features for model training.
7. Split the dataset into training and testing sets.
8. Train Machine Learning models.
9. Evaluate model performance.
10. Compare model accuracy.

## 6. Machine Learning Algorithms

Two classification algorithms were implemented:

### 1. Logistic Regression

A classification algorithm used to predict the probability of different flower species.

### 2. K-Nearest Neighbors (KNN)

A classification algorithm that predicts the class based on the nearest data points.

## 7. Model Performance

Both models were evaluated using the test dataset.

| Model | Accuracy |
|---|---:|
| Logistic Regression | 93.33% |
| K-Nearest Neighbors (KNN) | 93.33% |

Both models achieved the same accuracy of 93.33%.

## 8. Evaluation Metrics

The models were evaluated using:

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix
- Classification Report

## 9. Key Observations

- Petal length and petal width are useful features for distinguishing iris species.
- Setosa is easily distinguishable from the other two species.
- Versicolor and Virginica have some overlapping feature values.
- Both classification models performed well on the test dataset.

## 10. Conclusion

The Iris Flower Classification project successfully demonstrates the application of Machine Learning classification algorithms.

Both Logistic Regression and K-Nearest Neighbors achieved 93.33% accuracy.

This project provided practical experience in data preprocessing, exploratory data analysis, data visualization, model training, and model evaluation.

## 11. How to Run the Project

1. Clone the repository:

   ```bash
   git clone https://github.com/bhadaneanuja5-bit/OIBSIP.git
   ```

2. Open the project folder:

   ```bash
   cd OIBSIP/DataScience-Task1-IrisFlowerClassification
   ```

3. Install the required libraries:

   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn jupyter
   ```

4. Launch Jupyter Notebook:

   ```bash
   jupyter notebook
   ```

5. Open `Iris_Flower_Classification.ipynb` and run all cells.

---

## Internship Information

**Internship Program:** Oasis Infobyte

**Domain:** Data Science

**Project:** Iris Flower Classification

**GitHub:** [bhadaneanuja5-bit](https://github.com/bhadaneanuja5-bit)

**Repository:** [OIBSIP](https://github.com/bhadaneanuja5-bit/OIBSIP)
