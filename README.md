# CROP-RECOMMENDATION-SYSTEM-USING-ENSEMBLE-LEARNING
A machine learning-based crop recommendation system that predicts the most suitable crop based on soil nutrients, weather conditions, and environmental parameters using ensemble learning algorithms. The project aims to improve agricultural productivity by providing accurate and data-driven crop recommendations.
# 🌱 Crop Recommendation System Using Ensemble Learning

## 📌 Project Overview

The Crop Recommendation System is a Machine Learning project that recommends the most suitable crop based on soil nutrients and environmental conditions. This system helps farmers make informed decisions by predicting the best crop to cultivate using supervised machine learning algorithms.

Although the project is titled **"Ensemble Learning"**, it compares the performance of multiple machine learning algorithms including:
- K-Nearest Neighbors (KNN)
- Support Vector Machine (SVM)
- Gaussian Naive Bayes (GaussianNB)

The model predicts the most appropriate crop based on agricultural parameters.

---

## 🎯 Objectives

- Recommend the best crop based on soil and climatic conditions.
- Compare the performance of different machine learning algorithms.
- Improve crop productivity through data-driven recommendations.
- Assist farmers in selecting suitable crops for cultivation.

---

## 📂 Dataset

**Dataset Name:** Crop Recommendation Dataset

### Features

| Feature | Description |
|---------|-------------|
| N | Nitrogen content in soil |
| P | Phosphorus content in soil |
| K | Potassium content in soil |
| Temperature | Temperature (°C) |
| Humidity | Relative Humidity (%) |
| pH | Soil pH value |
| Rainfall | Rainfall (mm) |

### Target

- Crop Name

Examples include:
- Rice
- Wheat
- Maize
- Cotton
- Mango
- Banana
- Coffee
- Chickpea
- Lentil
- Apple
- Orange
- Grapes
- and more.

---

## 🛠 Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

---

## 🤖 Machine Learning Algorithms

### 1. K-Nearest Neighbors (KNN)

- Distance-based classification algorithm.
- Classifies crops based on nearest neighbors.
- Simple and effective for structured datasets.

### 2. Support Vector Machine (SVM)

- Finds the optimal decision boundary.
- Effective for high-dimensional datasets.
- Provides high classification accuracy.

### 3. Gaussian Naive Bayes

- Probabilistic classification algorithm.
- Assumes Gaussian distribution of features.
- Fast and efficient for prediction.

---

## ⚙️ Workflow

1. Load Dataset
2. Data Preprocessing
3. Exploratory Data Analysis (EDA)
4. Feature Selection
5. Train-Test Split
6. Train Machine Learning Models
7. Evaluate Models
8. Compare Performance
9. Predict Suitable Crop

---

## 📊 Model Evaluation

Evaluation metrics used:

- Accuracy Score
- Precision
- Recall
- F1-Score
- Confusion Matrix

The performance of KNN, SVM, and Gaussian Naive Bayes models is compared to identify the best-performing model.

---

## 📁 Project Structure

```
Crop-Recommendation-System/
│
├── Dataset/
│   └── Crop_recommendation.csv
│
├── notebooks/
│   └── Crop_Recommendation.ipynb
│
├── models/
│
├── images/
│
├── requirements.txt
│
├── README.md
│
└── LICENSE
```

---

## 🚀 Installation

Clone the repository:

```bash
git clone https://github.com/yourusername/Crop-Recommendation-System.git
```

Move into the project folder:

```bash
cd Crop-Recommendation-System
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Run the notebook:

```bash
jupyter notebook
```

---

## 📌 Sample Input

```
Nitrogen : 90
Phosphorus : 42
Potassium : 43
Temperature : 20.87
Humidity : 82.00
pH : 6.5
Rainfall : 202.93
```

### Output

```
Recommended Crop:
Rice
```

---

## 📈 Future Enhancements

- Ensemble Voting Classifier
- Random Forest Classifier
- XGBoost
- LightGBM
- Web Application using Flask or Django
- Mobile Application
- Real-time Weather API Integration

---

## 👩‍💻 Author

**Lakshmisravya Chiruvella**

B.Tech Student

Machine Learning & Data Science Enthusiast

---

## 📄 License

This project is developed for educational and academic purposes.
