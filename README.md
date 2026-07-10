# Concrete Strength Prediction using Artificial Neural Network (ANN)

## 📌 Project Overview

This project predicts the compressive strength of concrete using an Artificial Neural Network (ANN). The model is trained on a dataset containing different concrete ingredients and the age of the concrete to estimate its compressive strength.

The project demonstrates the complete machine learning workflow, including data preprocessing, feature scaling, model training, evaluation, and model saving using TensorFlow/Keras.

---

## 🎯 Problem Statement

Concrete compressive strength is an important factor in construction and civil engineering. Laboratory testing is accurate but requires time and resources.

The objective of this project is to build a machine learning model that can predict concrete compressive strength based on its material composition and curing age.

---

## 📊 Dataset

The dataset contains information about the following input features:

- Cement
- Blast Furnace Slag
- Fly Ash
- Water
- Superplasticizer
- Coarse Aggregate
- Fine Aggregate
- Age

### Target Variable

- Concrete Compressive Strength (MPa)

---

## 🛠 Technologies Used

- Python
- TensorFlow
- Keras
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Jupyter Notebook

---

## 🧠 Machine Learning Workflow

1. Load the dataset
2. Explore and understand the data
3. Check for missing values
4. Perform data preprocessing
5. Split the dataset into training and testing sets
6. Apply feature scaling using StandardScaler
7. Build an Artificial Neural Network (ANN)
8. Train the model
9. Evaluate model performance
10. Save the trained model and preprocessing objects
11. Predict concrete compressive strength

---

## 🏗 Model Architecture

The neural network consists of multiple fully connected (Dense) layers with Dropout regularization to reduce overfitting.

Architecture:

Input Features

↓

Dense (64)

↓

Dropout (0.2)

↓

Dense (32)

↓

Dense (16)

↓

Dense (1 Output)

---

## 📁 Project Files

```
Concrete-Strength-Prediction/
│
├── concrete_data.csv
├── concrete_model.ipynb
├── concrete_model.h5
├── scaler.pkl
├── feature_names.pkl
├── requirements.txt
├── .gitignore
└── README.md
```

---

## 📈 Model Evaluation

The trained model is evaluated using common regression metrics, including:

- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- R² Score

These metrics help assess how accurately the model predicts concrete compressive strength.

---

## ▶ How to Run

1. Clone the repository

```
git clone https://github.com/yourusername/Concrete-Strength-Prediction.git
```

2. Install dependencies

```
pip install -r requirements.txt
```

3. Open the notebook

```
jupyter notebook
```

4. Run all notebook cells.

---

## 📚 Learning Outcomes

Through this project, I gained practical experience in:

- Data preprocessing
- Feature scaling
- Regression using Artificial Neural Networks
- TensorFlow/Keras model development
- Machine learning model evaluation
- Saving trained models for future predictions

---

## 👨‍💻 Author

**Muhammad Asad Anwar**

BS Computer Science

Federal Urdu University of Arts, Science & Technology (FUUAST)

GitHub: https://github.com/asad-anwar6

LinkedIn: linkedin.com/in/muhammadasadanwar

---

## ⭐ Note

This project was developed as part of an academic machine learning study to understand neural networks, regression models, and the end-to-end machine learning workflow.