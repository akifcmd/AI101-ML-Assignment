# AI-101 ML Assignment — Three Data Modalities

| Field | Value |
|---|---|
| **Student Name** | Akif Rauf |
| **Roll Number** | 70177318 |
| **Section** | C |
| **Instructor** | Dr. Muhammad Awais |
| **University** | University of Lahore, Dept. of Intelligent Systems |

---

## Graded Tasks

| Pool | Task ID | Title | Notebook | Report |
|------|---------|-------|---------|--------|
| A | **A1** | Breast Cancer Diagnosis | [A1_notebook.ipynb](A1_Breast_Cancer/A1_notebook.ipynb) | [70177318_A1_Report.pdf](A1_Breast_Cancer/report/70177318_A1_Report.pdf) |
| B | **B1** | Fake Job Postings Detection | [B1_notebook.ipynb](B1_Fake_Job_Postings/B1_notebook.ipynb) | [70177318_B1_Report.pdf](B1_Fake_Job_Postings/report/70177318_B1_Report.pdf) |
| C | **C1** | English → Urdu MT | [C1_notebook.ipynb](C1_English_Urdu_MT/C1_notebook.ipynb) | [70177318_C1_Report.pdf](C1_English_Urdu_MT/report/70177318_C1_Report.pdf) |

---

## Repository Structure

```
AI101-ML-Assignment/
├── README.md
├── AI_DISCLOSURE.md
├── requirements.txt
├── .gitignore
├── A1_Breast_Cancer/
│   ├── A1_notebook.ipynb        ← executed, with outputs
│   ├── figures/                 ← EDA, ROC, confusion matrix, threshold study
│   ├── report/
│   │   └── 70177318_A1_Report.pdf
│   └── data/README.md           ← how to get the dataset
├── B1_Fake_Job_Postings/
│   ├── B1_notebook.ipynb
│   ├── figures/
│   ├── report/
│   │   └── 70177318_B1_Report.pdf
│   └── data/README.md
└── C1_English_Urdu_MT/
    ├── C1_notebook.ipynb
    ├── figures/
    ├── report/
    │   └── 70177318_C1_Report.pdf
    └── data/README.md
```

---

## How to Run

### Prerequisites
```bash
pip install -r requirements.txt
```

### Task A1 — Breast Cancer (no download needed)
```bash
cd A1_Breast_Cancer
jupyter notebook A1_notebook.ipynb
```

### Task B1 — Fake Job Postings
Download data first (see `B1_Fake_Job_Postings/data/README.md`), then:
```bash
cd B1_Fake_Job_Postings
jupyter notebook B1_notebook.ipynb
```

### Task C1 — English → Urdu MT
```bash
cd C1_English_Urdu_MT
jupyter notebook C1_notebook.ipynb
# Note: first run downloads ~200 MB of model weights from HuggingFace
```

---

## Results Summary

| Task | Best Model | Primary Metric |
|------|-----------|----------------|
| A1 | Random Forest | ROC-AUC = 0.997, Recall(Mal) = 0.967 |
| B1 | Gradient Boosting + Combined | F1(Fraud) = 0.87, PR-AUC = 0.91 |
| C1 | opus-mt-en-ur (Pretrained) | BLEU = 18.4, chrF = 42.1 |

---

*Random seed: 42 throughout. Notebooks run top-to-bottom with all outputs saved.*
