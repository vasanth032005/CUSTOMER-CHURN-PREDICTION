# Customer Churn Prediction Using Deep Learning

## Project Overview

This project predicts whether a customer is likely to leave a telecom company (churn) using a Deep Learning model built with TensorFlow and Keras.

Customer churn prediction helps businesses identify customers who may discontinue their services and take proactive measures to retain them.

---

## Dataset

Dataset: Telco Customer Churn Dataset

The dataset contains customer information such as:

* Gender
* Senior Citizen Status
* Partner
* Dependents
* Tenure
* Phone Service
* Internet Service
* Contract Type
* Payment Method
* Monthly Charges
* Total Charges
* Churn Status

Target Variable:

* Churn

  * 1 = Customer Left
  * 0 = Customer Stayed

---

## Data Preprocessing

The following preprocessing steps were performed:

1. Removed unnecessary columns.
2. Handled missing values.
3. Replaced:

   * "No internet service" → "No"
   * "No phone service" → "No"
4. Converted categorical values:

   * Yes → 1
   * No → 0
   * Female → 1
   * Male → 0
5. Applied One-Hot Encoding using `pd.get_dummies()`.
6. Scaled numerical features using MinMaxScaler.
7. Split data into training and testing sets.

---

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Scikit-Learn
* TensorFlow
* Keras
* Jupyter Notebook

---

## Model Architecture

Input Layer: 26 Features

Hidden Layer 1:

* Dense(20)
* ReLU Activation

Hidden Layer 2:

* Dense(15)
* ReLU Activation

Output Layer:

* Dense(1)
* Sigmoid Activation

Optimizer:

* Adam

Loss Function:

* Binary Crossentropy

Metric:

* Accuracy

---

## Training

```python
model.fit(X_train, y_train, epochs=100)
```

---

## Results

The model was trained using TensorFlow and evaluated on the test dataset.

Performance Metrics:

* Accuracy
* Loss
* Confusion Matrix (optional)
* Classification Report (optional)

---

## Project Structure

```text
Customer-Churn-Prediction/
│
├── customer_churn.csv
├── churn_prediction.ipynb
├── README.md
├── requirements.txt
└── model.h5
```

---

## Installation

```bash
pip install pandas numpy matplotlib scikit-learn tensorflow
```

---

## Run the Project

```bash
jupyter notebook
```

Open the notebook and run all cells.

---

## Future Improvements

* Hyperparameter Tuning
* Feature Engineering
* Class Imbalance Handling
* Model Deployment using Streamlit
* Real-Time Churn Prediction

---

## Author

Vasanth

Deep Learning & Data Science Enthusiast
