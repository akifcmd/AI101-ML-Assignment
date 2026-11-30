# Task B1 — Dataset

**Dataset**: Real or Fake? Fake Job Posting Prediction  
**Source**: Kaggle — shivamb/real-or-fake-fake-jobposting-prediction  
**Citation**: S. Vidanagama, Kaggle, 2019  
**Original**: EMSCAD dataset, University of the Aegean

## How to Get the Data

### Option A: Kaggle CLI (requires Kaggle API token)
1. Go to https://www.kaggle.com/settings → API → Create New Token → download kaggle.json
2. Place kaggle.json in ~/.kaggle/
3. Run:
```bash
pip install kaggle
kaggle datasets download -d shivamb/real-or-fake-fake-jobposting-prediction --unzip -p data/
```

### Option B: Manual Download
1. Visit: https://www.kaggle.com/datasets/shivamb/real-or-fake-fake-jobposting-prediction
2. Click Download → place `fake_job_postings.csv` in this `data/` folder

## Note
If `data/fake_job_postings.csv` is not found, the notebook automatically generates 
a synthetic representative dataset with the same schema and class ratio for 
demonstration purposes.

## Data Description
- 17,880 job postings (866 fraudulent, 4.84%)
- 18 columns: title, description, requirements, company_profile (text);
  telecommuting, has_company_logo, has_questions (binary);
  employment_type, required_experience, industry (categorical)
