🌸 Iris  Classification with Decision Tree

This project demonstrates supervised machine learning using the Iris dataset to classify iris flowers into their species (Setosa, Versicolor, Virginica) based on four measurable attributes.

📋 Problem Statement

Manually identifying flower species based on measurements can be slow and prone to error. Automating this process with machine learning allows faster and more reliable classification.

🎯 Objectives

Train a Decision Tree Classifier to learn feature patterns.

Evaluate model accuracy and performance metrics.

Visualize feature relationships.

Predict species for new input samples.

⚙️ Project Workflow

The notebook guides you step by step:

Setup & Environment Check

Install required libraries (pandas, numpy, scikit-learn, matplotlib, seaborn).

Print library versions for reproducibility.

Load Dataset

Load the Iris dataset from scikit-learn.

Convert to a Pandas DataFrame.

Map numeric labels to species names.

Data Exploration

Check data shape, types, and missing values.

Display descriptive statistics.

Visualization

Pairplot of all feature combinations.

Correlation heatmap.

Boxplots of features by species.

Data Preparation

Split features (X) and labels (y).

Create train-test splits (80%-20%) with stratification.

Model Training

Train a Decision Tree Classifier.

Model Evaluation

Accuracy score.

Confusion matrix heatmap.

Classification report.

Model Visualization

Display the decision tree structure.
Interactive Prediction


Prompt user to input new flower measurements.

Predict species.

📊 Visualizations

The notebook generates:

Pairplot: to understand feature separation.

Heatmap: correlation between features.

Boxplots: feature distributions by species.

Confusion Matrix: classification performance.

Decision Tree Plot: model structure.

💻 How to Run the Project


1️⃣ Clone this repository:

https://github.com/Ps6203453577/iris_classifiactio/edit/main/README.md
-cd irisflower_classification

2️⃣ Install Requirements
Make sure you have Python ≥3.7 installed.

Install dependencies:

-pip install -r requirements.txt

Launch Jupyter Notebook:

-jupyter notebook iris.ipynb

🧪 Example Prediction

When you run the final prediction cell, you’ll be prompted:

Enter the 4 measurements one by one:

Sepal Length (cm):

Sepal Width (cm):

Petal Length (cm):

Petal Width (cm):

Example input:

5.1

3.5

1.4

0.2

Output:

Predicted Species: setose

📂 Project Structure

iris.ipynb # Jupyter Notebook with full workflow

README.md # Project documentation

requirements.txt

📈 Evaluation

This project satisfies criteria such as:

Clean data pipeline

Correct ML model application

Performance metrics and visualization

Interactive prediction

Clear notebook structure
