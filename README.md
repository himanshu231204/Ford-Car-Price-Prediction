
# Ford Car Price Prediction 🚗💰

Predict Ford car prices using **Linear Regression** in Python. This project demonstrates how to preprocess data, train a regression model, and save it for future predictions.  

---

## 🔹 Features

- Handles categorical features using **One-Hot Encoding**  
- Splits dataset into **train and test sets**  
- Trains a **Linear Regression** model  
- Evaluates model using **R² score**  
- Saves the trained model using **pickle** for easy reuse  

---

## 🔹 Dataset

The dataset includes Ford car features (numerical and categorical) required to predict car prices.  

---

## 🔹 How to Use

1. Clone the repository:  
```bash
git clone https://github.com/yourusername/Ford-Car-Price-Prediction.git
````

2. Install dependencies:

```bash
pip install -r requirements.txt
```

3. Run the notebook or script to train and predict:

```bash
python ford_car_model.py
```

4. Load the saved model for predictions:

```python
import pickle

with open("linear_regression_model.pkl", "rb") as file:
    model = pickle.load(file)

predictions = model.predict(X_test)
print(predictions)
```

---

## 🔹 Results

* **Model:** Linear Regression
* **R² Score:** 0.84 ✅
* Predictions are now ready to use for new Ford car data.

---

## 🔹 Tech Stack

* Python 🐍
* Pandas & NumPy
* scikit-learn
* pickle

---

## 🔹 License

This project is open-source and available under the [MIT License](LICENSE).




