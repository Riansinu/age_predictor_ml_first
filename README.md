# Age Prediction using Decision Tree Regressor

## 📌 Project Overview
This project demonstrates how to build a Machine Learning model using a **Decision Tree Regressor** to predict a person's **age** based on medical attributes from a heart disease dataset.

Although age prediction is not a strong real-world use case for this dataset, the project focuses on:
- Data cleaning
- Handling categorical variables
- Model training
- Model evaluation
- Making predictions using a trained ML model

---

## 📂 Dataset
- Source: Kaggle Heart Disease Dataset
- Features include medical attributes such as chest pain type, cholesterol, blood pressure, etc.
- Target variable: **Age**

---

## ⚙️ Technologies Used
- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib / Seaborn (optional for visualization)

---

## 🧠 Model Used
- **Decision Tree Regressor**
- Train-test split: 80/20
- Evaluation Metrics:
  - Mean Absolute Error (MAE)
  - R² Score

---

## 📊 Results
- Mean Absolute Error ≈ 6.58 years
- R² Score ≈ 0.0016

This indicates that age is weakly correlated with the available features, which is expected for this dataset.

---

## 🔮 Sample Prediction
The model can predict age for a given input:

```python
sample = X.iloc[0:1]
predicted_age = model.predict(sample)
print(int(predicted_age[0]))

## 4️⃣ Create `requirements.txt`

```text
pandas
numpy
scikit-learn
matplotlib
seaborn

Author
Rian K Sinu
