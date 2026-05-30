# 🏎️ F1 Pit Stop Strategy Prediction (Kaggle Competition)

This project is my solution to a Formula 1 machine learning competition focused on **pit stop strategy prediction**.

The objective is to predict the probability that a driver will make a pit stop on the next lap based on race conditions, tire information, driver performance, and race dynamics.

---

## 📌 Problem Description

This is a **binary classification problem**:

- **Target variable:** `PitNextStop`
- **Task:** Predict the probability that a driver will pit on the next lap.

Pit stop decisions are critical in Formula 1 strategy and depend on multiple factors such as tire degradation, race progress, track position, and driver performance.

The model outputs a probability score between 0 and 1 for each observation.

---

## 📊 Dataset Overview

The dataset contains lap-by-lap race information for Formula 1 drivers.

### Main Features

- Driver
- Race
- Year
- Compound
- PitStop
- LapNumber
- Stint
- TyreLife
- Position
- LapTime
- LapTime_Delta
- Cumulative_Degradation
- RaceProgress
- Position_Change

### Target

- `PitNextStop`
  - 0 → Driver will not pit
  - 1 → Driver will pit

---

## 🧠 Approach

The project follows a complete machine learning workflow:

### 1. Data Cleaning

- Handling missing values
- Removing irrelevant features
- Verifying data consistency
- Checking class distribution

---

### 2. Feature Engineering

Several race strategy features were engineered to improve predictive performance:

- Tire degradation indicators
- Race progression metrics
- Position evolution features
- Lap time variation features
- Stint-related information

Examples:

- LapTime_Delta
- Cumulative_Degradation
- RaceProgress
- Position_Change

---

### 3. Data Preprocessing

- Label encoding categorical variables
- One-hot encoding race information
- Feature selection
- Train-validation split
- Class imbalance handling

---

### 4. Model Training

Several machine learning models were evaluated:

- Logistic Regression
- Random Forest
- LightGBM
- CatBoost
- XGBoost

The best results were achieved using:

- **XGBoost Classifier**

---

## 🚀 Final Model

The final solution is based on:

- **XGBoost Classifier**
- Hyperparameter optimization using Optuna
- Probability prediction
- AUC-based evaluation

### Optimized Hyperparameters

- Learning Rate Optimization
- Tree Depth Optimization
- Column Sampling
- Row Sampling
- Regularization Tuning
- Gamma Optimization
- Child Weight Optimization

---

## 📈 Evaluation Metric

The competition evaluation metric is:

- **ROC-AUC Score**

Additional metrics used during experimentation:

- Accuracy
- Precision
- Recall
- F1-Score
- Log Loss

---

## 🏆 Results

### Best Model

- Model: **XGBoost Classifier**
- Validation ROC-AUC: **0.943**
- Hyperparameter tuning performed using **Optuna**

### Competition Goal

- Generate calibrated probabilities for pit stop prediction
- Improve model performance through advanced feature engineering and optimization

---

## 🛠️ Technologies Used

- Python 🐍
- Pandas
- NumPy
- Scikit-learn
- XGBoost
- LightGBM
- CatBoost
- Optuna
- Matplotlib
- Seaborn

---

## 📌 Key Learnings

- Feature engineering contributes more than model complexity.
- Tire degradation is a major predictor of pit stop decisions.
- Race context and position changes provide valuable strategic information.
- Gradient boosting methods outperform traditional machine learning algorithms on structured racing data.
- Hyperparameter optimization significantly improves model performance.

---

## 🔮 Future Improvements

- Advanced tire degradation modeling
- Driver-specific behavioral features
- Team strategy modeling
- Time-series feature engineering
- Ensemble learning (XGBoost + LightGBM + CatBoost)
- Probability calibration
- Race-aware cross-validation
- Deep learning approaches for sequential race data

---

## 👤 Author

- Data Scientist & AI Engineer
- Focused on Machine Learning, Deep Learning, Reinforcement Learning, and Predictive Analytics

---

## 📎 Acknowledgements

- Competition organizers
- Formula 1 data providers
- XGBoost documentation
- Optuna documentation
- Scikit-learn documentation
- Kaggle community and open-source contributors