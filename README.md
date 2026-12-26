

hr_ML_Project_QUESTIONS.ipynb
Code
GET README FILE OF THIS FOR GETHUB
Created a GitHub-ready 
README.md
 based on your notebook. It covers the project goals, algorithms, workflow, and setup instructions.

The README also notes that the notebook still has TODO cells, so it doesn’t claim model results that haven’t been generated. 


README.md




HR Employee Attrition & Forward Performance Modelling
A machine learning capstone project focused on predicting employee attrition and forecasting next-year performance scores for HR decision-making.

Project objectives
Identify employees at risk of leaving.
Forecast next-cycle performance scores.
Explore factors associated with attrition and performance.
Compare models and assess their suitability for deployment.
Project files
hr_ML_Project_QUESTIONS.ipynb — capstone question notebook and implementation exercises.
hr_attrition_performance.csv — required dataset (not included in this upload).
Machine learning algorithms
Logistic Regression
Linear Regression
Decision Tree
Random Forest
K-Nearest Neighbors (KNN)
Naive Bayes
Soft Voting Ensemble
Project workflow
Load and inspect the dataset.
Audit anomalies, duplicates, missing values and outliers.
Clean data, extract date features and engineer features.
Perform exploratory data analysis and categorical encoding.
Split data for classification and regression.
Train and compare models.
Tune hyperparameters and check cross-validation stability.
Examine feature importance, class imbalance and robustness.
Save final models and develop business recommendations.
Targets
Classification: attrition
Regression: performance_score_next_year
Evaluation metrics
Classification: accuracy, precision, recall, F1-score and ROC-AUC.
Regression: R², RMSE and MAE.
Requirements
Python 3 and Jupyter Notebook or JupyterLab, with the following packages:

pip install pandas numpy matplotlib seaborn scikit-learn joblib jupyter
How to run
Clone or download this repository.
Place hr_attrition_performance.csv in the same directory as the notebook.
Install the dependencies above.
Start Jupyter Notebook with jupyter notebook.
Open hr_ML_Project_QUESTIONS.ipynb, complete the TODO cells and run them in order.
Project status
The uploaded notebook is a question-based capstone template with TODO cells. Model results, saved models and final recommendations must be generated after completing and running the notebook. No performance results are claimed here.

Deployment considerations
Check for data leakage, fairness across employee groups, data drift and availability of features at prediction time. Use predictions to support, not replace, human HR review. Keep employee data private and do not publish identifiable HR records in a public repository.

