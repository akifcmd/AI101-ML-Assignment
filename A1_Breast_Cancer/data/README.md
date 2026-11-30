# Task A1 — Dataset

**Dataset**: Breast Cancer Wisconsin (Diagnostic)  
**Source**: UCI ML Repository (id=17)  
**Citation**: W.H. Wolberg, W.N. Street, O.L. Mangasarian (1995)

## How to Get the Data

This dataset is included in scikit-learn — **no download needed**:

```python
from sklearn.datasets import load_breast_cancer
data = load_breast_cancer()
```

Alternatively, download from UCI:
```
https://archive.ics.uci.edu/dataset/17/breast+cancer+wisconsin+diagnostic
```

## Data Description
- 569 samples × 30 numeric features
- Target: 0 = malignant (212), 1 = benign (357)
- No missing values
