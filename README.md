# 🌾 Agricultural Data Mining Mini Project

## 📌 Overview
This project aims to analyze factors affecting crop yield using data preprocessing, data mining techniques, and exploratory data analysis (EDA).

## 📊 Dataset
The dataset consists of the following variables:
- Temperature (suhu)
- Humidity (kelembaban)
- Rainfall (curah_hujan)
- Land Area (luas_lahan)
- Crop Yield (hasil_panen)
- Yield Category (kategori_hasil)

## ⚙️ Methods
- Data Preprocessing (handling missing values & normalization)
- Classification using Decision Tree
- Model Evaluation (accuracy & confusion matrix)
- Exploratory Data Analysis (EDA)

## 📈 Results
- Rainfall has the strongest correlation with crop yield in this dataset (r ≈ 0.90)
- Temperature, humidity, and land area have low correlation with yield (r < 0.10)
- The Decision Tree scored 100% on 20 test samples, but this is not a valid measure of performance: crop yield was included as an input, and the yield category follows directly from it (target leakage)
- After removing crop yield from the inputs, accuracy is **75%** on the same 20 test samples and **76%** in repeated 5-fold cross-validation, against a 34% baseline from always guessing the largest class

## 📊 Visualization
- Data visualization using Matplotlib & Seaborn
- Additional dashboard created using Tableau

## 🚀 Key Insights
- Within this dataset, rainfall is the variable most closely associated with crop yield
- Other variables show only weak linear relationships with yield
- These are correlations, not proof of cause and effect

## ⚠️ Limitations
- Small practice dataset (100 samples) with values that appear to be computer-generated, so the findings should not be applied to real farms
- Limited features (no soil quality, fertilizer, etc.)
- The corrected model is a simple Decision Tree without hyperparameter tuning

## 👤 Author
Ardiansah

## 📊 Dataset
The dataset used in this project was provided for academic purposes and is not publicly available.
Access to the dataset can be provided upon request.
