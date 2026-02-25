#  Sleep Quality Predictor – Machine Learning Project

##  Project Overview
Sleep plays a crucial role in overall health and well-being. Poor sleep quality is linked to stress, obesity, cardiovascular diseases, and reduced productivity. 

This project presents a **Machine Learning-based Sleep Score Prediction System** using **Random Forest Regression** to predict an individual's sleep quality based on lifestyle and physiological attributes.

The system is designed to be accurate, interpretable, and suitable for integration into wellness applications and healthcare monitoring systems.



##  Objective
To design and implement a predictive model that:
- Learns relationships between health/lifestyle factors and sleep quality
- Accurately predicts a numerical **Sleep Score**
- Identifies the most influential factors affecting sleep quality



##  Machine Learning Model Used
- **Algorithm:** Random Forest Regression
- **Hyperparameter Tuning:** GridSearchCV (5-fold cross-validation)
- **Evaluation Metrics:**
  - Mean Squared Error (MSE): ≈ 11.3
  - R² Score: ≈ 0.937

The tuned model achieved strong predictive performance and generalization capability.



##  Dataset
The model is trained on a structured sleep health dataset containing:

- Age  
- Gender  
- Sleep Duration  
- Physical Activity Level  
- Stress Level  
- BMI Category  
- Heart Rate  
- Daily Steps  
- Sleep Disorder (Insomnia / Sleep Apnea / None)  
- Sleep Score (Target Variable)



##  Key Features Identified
Feature importance analysis revealed the most influential factors:

1. Sleep Duration  
2. Physical Activity Level  
3. Stress Level  
4. Daily Steps  
5. Heart Rate  



##  Technologies Used
- Python 3.8
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Jupyter Notebook



##  Project Workflow
1. Data Collection
2. Exploratory Data Analysis (EDA)
3. Data Preprocessing (Encoding + Scaling)
4. Train-Test Split (80:20)
5. Model Training (Random Forest)
6. Hyperparameter Tuning
7. Model Evaluation
8. Feature Importance & Visualization
9. Prediction on New Data



##  How to Run the Project

### 1️. Install Required Libraries
```bash
pip install pandas numpy scikit-learn matplotlib seaborn
