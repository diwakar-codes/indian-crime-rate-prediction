# 🕵️‍♂️ Crime Rate Prediction in India — Machine Learning Project

## 📖 Overview
This project focuses on predicting the **crime rate in India** using various machine learning regression techniques.  
The model learns from socio-demographic and situational features such as:
- Victim Age  
- City  
- Hour of Crime  
- Weapon Used  
- Police Deployed  
- Crime Domain  
- Victim Gender  

The goal was to achieve **over 80% accuracy**, and the final Lasso Regression model achieved a **99.9% R² score** 🎯

---

## 📂 Files in this Repository
| File | Description |
|------|--------------|
| `crime_dataset_india.csv` | The dataset used for training and testing the models |
| `crime_rate_prediction.ipynb` | Jupyter Notebook containing all preprocessing, training, and evaluation steps |

---

## 🧠 Machine Learning Models Used
| Model | R² Score | MAE | RMSE |
|-------|-----------|-----|------|
| Lasso Regression | **0.9997** | 0.84 | 1.39 |
| XGBoost | 0.996 | 3.93 | 5.51 |
| Linear Regression | 0.991 | 6.63 | 8.41 |
| Gradient Boosting | 0.991 | 5.65 | 8.51 |
| Ridge Regression | 0.976 | 11.41 | 13.85 |
| Random Forest | 0.964 | 9.13 | 16.98 |
| Decision Tree | 0.954 | 9.87 | 19.31 |

✅ **Best Model:** Lasso Regression  
🎯 **Accuracy:** 99.9%

---

## 🧩 Steps Performed
1. **Data Cleaning:**  
   - Handled missing values  
   - Removed unnecessary columns  
2. **Feature Selection:**  
   - Focused on the most influential features (Victim Age, City, Hour, Police Deployed, Weapon Used, etc.)  
3. **Model Training:**  
   - Trained multiple regression models  
4. **Evaluation:**  
   - Compared R², MAE, RMSE  
   - Visualized model performances and confusion matrix  
