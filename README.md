Employee Attrition Prediction

📌 Project Overview

Employee attrition refers to employees leaving an organization voluntarily. High employee attrition can increase recruitment and training costs and affect overall productivity.

This project uses Machine Learning techniques to predict whether an employee is likely to leave an organization based on various factors such as job satisfaction, income, overtime, age, and work experience.

The goal is to help organizations identify employees who may be at risk of leaving and make better employee retention decisions.

🎯 Objectives

- Analyze employee data to understand the factors influencing attrition.
- Perform Exploratory Data Analysis (EDA) to identify important patterns and trends.
- Build Machine Learning models to predict employee attrition.
- Compare model performance using appropriate evaluation metrics.
- Focus on identifying employees who are likely to leave the organization.

📂 Dataset

IBM HR Analytics Employee Attrition & Performance Dataset

The dataset contains employee information, including:

- Age and demographic details
- Job role and department
- Monthly income
- Job satisfaction
- Work-life balance
- Overtime
- Years at the company
- Attrition status

Target variable: "Attrition" (Yes/No)

🛠️ Technologies & Libraries Used

- Python – Programming language
- Pandas & NumPy – Data manipulation and numerical operations
- Matplotlib & Seaborn – Data visualization
- Plotly – Interactive visualizations
- Scikit-learn – Machine Learning models and preprocessing
- Jupyter Notebook – Development environment

⚙️ Project Workflow

1. Data Collection: Load the IBM HR Analytics dataset.
2. Data Preprocessing: Handle categorical variables, encode features, scale numerical data, and address class imbalance.
3. Exploratory Data Analysis: Analyze relationships between employee attributes and attrition.
4. Model Building: Implement and compare:
   - Logistic Regression
   - Gaussian Naive Bayes
   - Random Forest Classifier
5. Threshold Tuning: Adjust the classification threshold to improve the detection of employees likely to leave.
6. Model Evaluation: Evaluate models using accuracy, recall, and confusion matrix.

📊 Results

The threshold-tuned Random Forest model achieved approximately:

- Accuracy: 65%
- Recall (Attrition = Yes): 83%

Recall was given particular importance because identifying employees who are likely to leave is a key objective of this project.

💡 Key Learning

- Understood how class imbalance affects Machine Learning model performance.
- Learned why accuracy alone may not be sufficient for evaluating classification models.
- Explored the importance of recall in employee attrition prediction.
- Gained practical experience with data preprocessing, model training, and evaluation.

⭐ If you find this project interesting, feel free to explore the repository!
