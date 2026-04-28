# Loan Default Prediction

## 📌 Objective

The goal of this project is to predict whether a loan applicant will be approved or rejected based on financial and demographic features. The focus is not just on accuracy, but on minimizing risky loan approvals.

---

## 📊 Dataset

The dataset used is the **Loan Prediction Dataset (Kaggle)**, which includes applicant details such as:

* Income (Applicant & Co-applicant)
* Loan Amount & Term
* Credit History
* Education, Employment Status, and Property Area

---

## 🧠 Approach

### 1. Data Cleaning

* Removed irrelevant column (`Loan_ID`)
* Handled missing values:

  * Categorical features → mode
  * Numerical features → mean
* Converted inconsistent values (e.g., `Dependents = '3+' → 3`)

---

### 2. Exploratory Data Analysis (EDA)

* Analyzed distribution of loan approvals
* Studied relationship between:

  * Income and loan approval
  * Credit history and approval status
* Identified that **credit history is a dominant factor**

---

### 3. Data Preprocessing

* Applied **One-Hot Encoding** for categorical variables
* Split data into training and testing sets
* Applied **feature scaling** for Logistic Regression

---

### 4. Model Training

Two models were implemented:

* **Logistic Regression**
* **Decision Tree Classifier**

Additionally:

* Applied **class balancing** to handle bias
* Tuned **decision threshold (0.6)** to reduce risky approvals

---

### 5. Evaluation

Models were evaluated using:

* Accuracy Score
* Confusion Matrix

Special focus was given to:

* **False Positives (risky approvals)**
* **False Negatives (missed approvals)**

---

## 📈 Results & Insights

* Logistic Regression achieved ~75–78% accuracy after preprocessing.
* Decision Tree showed similar accuracy but produced **more false approvals**, making it less reliable.
* Default models were biased toward approving loans due to class imbalance.
* Adjusting the classification threshold reduced **false approvals significantly**, improving model safety.
* **Credit History emerged as the most influential feature** in determining loan approval.

---

## 💡 Key Takeaway

In real-world financial systems, **minimizing risk is more important than maximizing accuracy**.
A slightly lower accuracy model with fewer false approvals is more valuable for banking applications.

---

## 🛠️ Tools & Technologies

* Python
* Pandas, NumPy
* Matplotlib, Seaborn
* Scikit-learn

---

## ▶️ How to Run

```bash
pip install -r requirements.txt
jupyter notebook
```

---

## 👤 Author

**Aun Ali Kazi**