# Dataset: Real or Fake Job Postings — EMSCAD (Task B1)

- **Source:** Kaggle (`shivamb/real-or-fake-fake-jobposting-prediction`) / Employment Scam Aegean Dataset (EMSCAD)
- **URL:** https://www.kaggle.com/datasets/shivamb/real-or-fake-fake-jobposting-prediction
- **Hugging Face Mirror:** `victor/real-or-fake-fake-jobposting-prediction`
- **Citation:** S. Vidros, C. Kolias, G. Kambourakis, and L. Akoglu, "Automatic Detection of Online Recruitment Frauds: Characteristics, Methods, and a Public Dataset," *Future Internet*, vol. 9, no. 1, p. 6, 2017.

## How to Download

### Option A: Kaggle CLI (requires `~/.kaggle/kaggle.json`)
```bash
kaggle datasets download -d shivamb/real-or-fake-fake-jobposting-prediction --unzip -p B1_Fake_Job_Postings/data/
```

### Option B: Automatic Download via Hugging Face `datasets` (used in `B1_notebook.ipynb`)
The notebook checks for `B1_Fake_Job_Postings/data/fake_job_postings.csv`; if not found locally, it loads the unmodified dataset directly via:
```python
from datasets import load_dataset
ds = load_dataset("victor/real-or-fake-fake-jobposting-prediction")
df = ds["train"].to_pandas()
```
