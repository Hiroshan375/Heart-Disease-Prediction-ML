# 🫀 Heart Disease Prediction using Machine Learning

A machine learning project that predicts whether a person has heart disease based on clinical features, using **Logistic Regression** trained on the UCI Heart Disease dataset.

---

## 📌 Project Overview

Heart disease is one of the leading causes of death worldwide. Early detection is critical for effective treatment. This project builds a predictive system using supervised machine learning to classify patients as either having heart disease or being healthy, based on 13 clinical input features.

---

## 📂 Project Structure

```
Heart-Disease-Prediction-ML/
│
├── Heart_Disease_Prediction.ipynb   # Main Jupyter Notebook
├── heart_disease_data.csv           # Dataset (303 records, 14 columns)
└── README.md                        # Project documentation
```

---

## 📊 Dataset

- **Source:** UCI Heart Disease Dataset
- **Records:** 303 patients
- **Features:** 13 input features + 1 target variable

| Feature     | Description                                              |
|-------------|----------------------------------------------------------|
| `age`       | Age of the patient                                       |
| `sex`       | Sex (1 = male, 0 = female)                               |
| `cp`        | Chest pain type (0–3)                                    |
| `trestbps`  | Resting blood pressure (mm Hg)                           |
| `chol`      | Serum cholesterol (mg/dl)                                |
| `fbs`       | Fasting blood sugar > 120 mg/dl (1 = true, 0 = false)   |
| `restecg`   | Resting electrocardiographic results (0–2)               |
| `thalach`   | Maximum heart rate achieved                              |
| `exang`     | Exercise-induced angina (1 = yes, 0 = no)                |
| `oldpeak`   | ST depression induced by exercise                        |
| `slope`     | Slope of the peak exercise ST segment                    |
| `ca`        | Number of major vessels colored by fluoroscopy (0–3)     |
| `thal`      | Thalassemia type (0–3)                                   |
| `target`    | **Target** — 1 = Heart Disease, 0 = Healthy             |

---

## 🧠 Machine Learning Pipeline

### 1. Data Collection & Preprocessing
- Load CSV data into a Pandas DataFrame
- Inspect shape, data types, and missing values
- Analyze the distribution of the target variable

### 2. Feature Engineering
- Separate features (`X`) from target (`Y`)
- Split data into training (80%) and testing (20%) sets using stratified sampling

### 3. Model Training
- **Algorithm:** Logistic Regression (from `scikit-learn`)
- Trained on the training set with `random_state=2` for reproducibility

### 4. Model Evaluation
- Evaluated using **Accuracy Score** on both training and test sets

### 5. Predictive System
- Takes a set of 13 clinical values as input
- Outputs whether the person **has** or **does not have** heart disease

---

## 🔬 Example Prediction

```python
input_data = (41, 0, 1, 130, 204, 0, 0, 172, 0, 1.4, 2, 0, 2)
# Output: The Person does not have a Heart Disease
```

---

## 🛠️ Tech Stack

| Tool / Library    | Purpose                          |
|-------------------|----------------------------------|
| Python 3.x        | Programming language             |
| NumPy             | Numerical computations           |
| Pandas            | Data manipulation                |
| Scikit-learn      | ML model training & evaluation   |
| Jupyter Notebook  | Interactive development          |

---

## 🚀 Getting Started

### Prerequisites
```bash
pip install numpy pandas scikit-learn jupyter
```

### Run the Notebook
```bash
git clone https://github.com/Hiroshan375/Heart-Disease-Prediction-ML.git
cd Heart-Disease-Prediction-ML
jupyter notebook Heart_Disease_Prediction.ipynb
```

> ⚠️ Update the dataset path in the notebook:
> ```python
> heart_data = pd.read_csv('heart_disease_data.csv')
> ```

---

## 📈 Results

| Dataset       | Accuracy  |
|---------------|-----------|
| Training Data | ~85%      |
| Test Data     | ~82%      |

> *Actual accuracy may vary slightly depending on the environment.*

---

## 🤝 Contributing

Contributions are welcome! Feel free to open issues or submit pull requests to improve the model, add visualizations, or extend the predictive system.

---

## 📄 License

This project is open-source and available under the [MIT License](LICENSE).

---

## 👤 Author

**Hiroshan** — [GitHub Profile](https://github.com/Hiroshan375)
