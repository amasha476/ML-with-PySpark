#  PySpark Machine Learning Project

##  Overview
This project demonstrates the implementation of **Machine Learning models using PySpark** for various predictive tasks — **Classification**, **Regression**, and **Multi-class Classification**.  
All steps — from data preprocessing to model evaluation — are executed within the **PySpark MLlib** framework, leveraging the power of distributed data processing.

---

## ⚙️ Key Objectives
- Perform **classification**, **regression**, and **multi-class classification** using PySpark.
- Build and evaluate multiple ML models.
- Apply complete data preprocessing using Spark DataFrames.

---

##  Machine Learning Models Used
### 🔹 Classification Models
- Logistic Regression  
- Random Forest Classifier  
- Decision Tree Classifier  
- Gradient Boosted Trees (GBT Classifier)  
- Multinomial Logistic Regression  

###  Regression Models
- Linear Regression  
- Decision Tree Regressor  
- Random Forest Regressor  
- Gradient Boosted Tree Regressor  

###  Multi-class Classification
- Multinomial Logistic Regression  
- Random Forest Classifier  

---

##  Data Preprocessing
All preprocessing and transformation steps are performed using **PySpark DataFrame APIs**.  

Key preprocessing steps include:
- **Handling Missing Values:** Imputation or removal using Spark functions.  
- **Handling Duplicates:** Identified and removed using DataFrame operations.  
- **Label Encoding:** Applied `StringIndexer` for categorical variables.  
- **Feature Vectorization:** Combined all features into a single vector using `VectorAssembler`.  
- **Data Splitting:** Train-test split performed using `randomSplit()`.

---

##  Model Training & Evaluation
Each model was trained and evaluated using PySpark’s built-in ML methods.  
Evaluation metrics vary by task type:

###  Classification
- Accuracy  
- Precision  
- Recall  
- F1 Score  

###  Regression
- Root Mean Squared Error (RMSE)  
- Mean Absolute Error (MAE)  
- R² Score  

###  Multi-class Classification
- Weighted Precision  
- Weighted Recall  
- F1 Score  

---

##  Tools & Technologies
- **Language:** Python  
- **Framework:** PySpark (Spark MLlib)  
- **Libraries Used:**  
  - `pyspark.ml.classification`  
  - `pyspark.ml.regression`  
  - `pyspark.ml.feature`  
  - `pyspark.sql`  
  - `pyspark.ml.evaluation`  

---


