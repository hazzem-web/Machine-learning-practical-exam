# 🧠 Machine Learning Practical Exam

A practical machine learning project built during an exam, implementing an **Artificial Neural Network (ANN)** to predict whether a user will purchase a product based on their demographic and financial data.

---

## 📌 Problem Statement

Given a social network ads dataset containing user information (gender, age, estimated salary), the goal is to predict whether a user will make a purchase (`1`) or not (`0`).

This is a **Binary Classification** problem.

---

## 📂 Dataset

**File:** `Social_Network_Ads.csv`

| Column | Description |
|--------|-------------|
| `Gender` | Male / Female |
| `Age` | User's age |
| `EstimatedSalary` | User's estimated annual salary |
| `Purchased` | Target label (0 = No, 1 = Yes) |

> Dataset contains **400 records**.

---

## 🏗️ Project Pipeline

```
1. Import Libraries
2. Load Dataset
3. Feature & Label Extraction
4. Label Encoding (Gender)
5. Train/Test Split (80/20)
6. Feature Scaling (StandardScaler)
7. Build ANN Model
8. Compile Model
9. Train Model
10. Evaluate Model
11. Predict on New Data
```

---

## 🧬 Model Architecture

```
Input Layer  →  3 features (Gender, Age, Salary)
Hidden Layer 1  →  6 neurons, ReLU activation
Hidden Layer 2  →  6 neurons, ReLU activation
Output Layer  →  1 neuron, Sigmoid activation
```

| Parameter | Value |
|-----------|-------|
| Optimizer | Adam |
| Loss Function | Binary Crossentropy |
| Epochs | 100 |
| Batch Size | 32 |

---

## 📊 Results

| Metric | Value |
|--------|-------|
| Test Accuracy | **~88.75%** |

---

## 🚀 How to Run

### 1. Install Dependencies

```bash
pip install numpy pandas scikit-learn tensorflow
```

### 2. Run the Script

```bash
python ann_model.py
```

### 3. Predict on New Data

Edit the `new_data` variable in the script:

```python
# Male=1, Female=0
new_data = [[1, 47, 130000]]  # Male, Age 47, Salary 130k
new_data = sc.transform(new_data)

pred = model.predict(new_data)
pred = (pred > 0.5)
print("Prediction =", pred)  # True = Will Purchase, False = Won't Purchase
```

---

## 🛠️ Tech Stack

- **Python**
- **NumPy & Pandas** — Data handling
- **Scikit-learn** — Preprocessing & splitting
- **TensorFlow / Keras** — ANN model

---

## 👨‍💻 Author

**Hazzem Mohamed Anwar**
- GitHub: [@hazzem-web](https://github.com/hazzem-web)
- LinkedIn: [Hazzem Mohammed](https://www.linkedin.com/in/hazzem-mohammed-9133321a5/)