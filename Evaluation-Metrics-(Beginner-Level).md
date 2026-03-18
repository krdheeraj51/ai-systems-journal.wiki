## 🔷 1. Confusion Matrix

A **Confusion Matrix** is a table used to evaluate the performance of a classification model.

### 👉 Structure (Binary Classification)

|                | Predicted Positive | Predicted Negative |
|----------------|------------------|------------------|
| **Actual Positive** | True Positive (TP) | False Negative (FN) |
| **Actual Negative** | False Positive (FP) | True Negative (TN) |

### 🔑 Key Terms:
- **TP**: Correctly predicted positive  
- **TN**: Correctly predicted negative  
- **FP**: Wrongly predicted positive (False Alarm)  
- **FN**: Missed positive cases  

---

## 🔷 2. Precision

Precision tells us:

👉 *Out of all predicted positives, how many are actually correct?*

### 📌 Formula:
```
Precision = TP / (TP + FP)
```

### 💡 Example:
If model predicts 100 positives:
- 80 correct → TP  
- 20 wrong → FP  

Precision = 80 / (80 + 20) = **0.8 (80%)**

---

## 🔷 3. High Precision

### 👉 Meaning:
- **High Precision = Very few False Positives**
- Model is **very careful** when predicting positive

### 📌 When important?
- Spam detection  
- Fraud detection  
- Medical diagnosis (avoiding false alarms)

### 🧠 Key Idea:
> “When model says YES, it should almost always be correct.”

---

## 🔷 4. F1 Score

F1 Score balances **Precision** and **Recall**.

### 📌 Formula:
```
F1 = 2 * (Precision * Recall) / (Precision + Recall)
```

### 🔑 Why use F1 Score?
- When dataset is **imbalanced**
- When you need balance between:
  - False positives
  - False negatives

### 💡 Interpretation:
- High F1 → Good balance  
- Low F1 → Model is weak in precision or recall  

---

## 🔷 5. Confusion Matrix in Scikit-learn

### 📦 Library:
scikit-learn (Python machine learning library)

### 📌 Code Example:

```python
from sklearn.metrics import confusion_matrix

y_true = [1, 0, 1, 1, 0]
y_pred = [1, 0, 0, 1, 0]

cm = confusion_matrix(y_true, y_pred)
print(cm)
```
📌 Output:
[[TN FP]
 [FN TP]]
💡 Visualization:
```python
from sklearn.metrics import ConfusionMatrixDisplay

ConfusionMatrixDisplay.from_predictions(y_true, y_pred) 
```
## 🔷 6. Classification Report in Scikit-learn

This gives a complete summary of model performance.

📦 Function:
```python
from sklearn.metrics import classification_report

print(classification_report(y_true, y_pred)) 
```
📊 Output Includes:

* Precision

* Recall

* F1-score

Support (number of samples)

📌 Example Output:
              precision    recall  f1-score   support

           0       0.75      1.00      0.86         2
           1       1.00      0.67      0.80         3

    accuracy                           0.83         5
## 🔁 Quick Summary Table

<!--StartFragment--><html><head></head><body>
Metric | Formula | Focus
-- | -- | --
Precision | TP / (TP + FP) | Correct positives
Recall | TP / (TP + FN) | Finding all positives
F1 Score | Harmonic mean | Balance
Confusion Matrix | Table | Full error breakdown
