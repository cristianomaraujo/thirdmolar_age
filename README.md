## 📌 Age Estimation Using Third Molar Development and Machine Learning

### 📖 Overview  
This project presents a machine learning-based approach to estimate chronological age in adolescents using the developmental stage of third molars. The method is based on radiographic assessment and standardized dental maturity classification, aiming to provide a reproducible and objective framework for age estimation.

---

### 🎯 Objective  
To develop and compare regression-based machine learning models for predicting chronological age from third molar development stages.

---

### 🧪 Study Design  
- Observational, cross-sectional, retrospective study  
- Based on panoramic radiographs of adolescents  
- Ethical approval obtained (Protocol: 2024-100-BO)  
- Fully anonymized dataset  

---

### 📊 Data Description  
- Population: Adolescents aged 10–18 years  
- Input features:
  - Third molar developmental stages (Demirjian method: A–H)  
  - Sex  
- Target:
  - Chronological age (years)  

---

### 🧠 Machine Learning Models  
The following regression algorithms were implemented:

- Linear Regression (baseline)  
- Support Vector Regression (SVR)  
- K-Nearest Neighbors (KNN)  
- Decision Tree  
- Random Forest  
- AdaBoost  
- Gradient Boosting  
- Multilayer Perceptron (MLP)  

---

### ⚙️ Model Development Pipeline  

1. **Train–Test Split**  
   - 70% training set  
   - 30% independent test set  

2. **Preprocessing**  
   - Encoding of categorical variables  
   - Feature scaling when required  

3. **Hyperparameter Optimization**  
   - Grid Search  
   - 5-fold cross-validation with data shuffling  
   - Performed exclusively on the training set  

4. **Model Training**  
   - Final models trained on the full training set using optimal hyperparameters  

5. **Evaluation Strategy**  
   - Performance assessed on an independent test set  
   - Bootstrap resampling (1,000 iterations) for uncertainty estimation  

---

### 📏 Evaluation Metrics  

- Mean Absolute Error (MAE)  
- Mean Squared Error (MSE)  
- Root Mean Squared Error (RMSE)  
- Coefficient of Determination (R²)  

- 95% confidence intervals estimated via bootstrap  

---

### 🔍 Model Comparison  

- Pairwise comparison based on differences in MAE  
- Statistical significance determined by 95% confidence intervals  
- Complementary analysis using error distribution and density plots  

---

### ⚠️ Notes  

- This repository focuses on methodological implementation  
- Intended for research and educational applications in forensic and dental fields  
