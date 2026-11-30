# AI-101 Machine Learning Assignment — Three Data Modalities

| Field | Value |
| :--- | :--- |
| **Student Name** | Samiullah |
| **Roll Number** | 70177457 |
| **Section** | C |
| **Course** | Introduction to Artificial Intelligence (AI-101) — Fall 2026 |
| **Instructor** | Dr. Muhammad Awais, AI Architect (Department of Intelligent Systems, The University of Lahore) |
| **Repository** | https://github.com/MalikSami07/AI101-ML-Assignment-70177457 |

---

## Graded Tasks Attempted (One per Pool)

| Pool | Task ID | Task Title | Primary Test-Set Result | Notebook | Report PDF |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Pool A (Numerical)** | **A2** | Predicting Concrete Compressive Strength | Gradient Boosting (Eng.): **RMSE = 4.191 MPa**, MAE = 2.515 MPa, $R^2 = 0.941$ | [A2_notebook.ipynb](A2_Concrete_Strength/A2_notebook.ipynb) | [70177457_A2_Report.pdf](A2_Concrete_Strength/report/70177457_A2_Report.pdf) |
| **Pool B (Numerical + Text)** | **B1** | Detecting Fraudulent Job Postings (EMSCAD) | LinearSVC (Balanced, Combined): **PR-AUC = 0.941**, Fraud F1 = 0.879, ROC-AUC = 0.994 | [B1_notebook.ipynb](B1_Fake_Job_Postings/B1_notebook.ipynb) | [70177457_B1_Report.pdf](B1_Fake_Job_Postings/report/70177457_B1_Report.pdf) |
| **Pool C (Seq2Seq)** | **C1** | English-to-Urdu Neural Machine Translation | BiGRU+Luong (Beam $k=4$): **sacreBLEU = 2.90**, chrF = 15.41; MarianMT: **25.71 BLEU** | [C1_notebook.ipynb](C1_English_Urdu_Translation/C1_notebook.ipynb) | [70177457_C1_Report.pdf](C1_English_Urdu_Translation/report/70177457_C1_Report.pdf) |

Bonus tasks: Not attempted (3 graded tasks completed).

---

## Repository Structure

```text
AI101-ML-Assignment-70177457/
|-- README.md
|-- AI_DISCLOSURE.md
|-- requirements.txt
|-- .gitignore
|-- A2_Concrete_Strength/
|   |-- A2_notebook.ipynb
|   |-- figures/
|   |-- data/README.md
|   `-- report/
|       |-- 70177457_A2_Report.pdf
|       `-- source/70177457_A2_Report.tex
|-- B1_Fake_Job_Postings/
|   |-- B1_notebook.ipynb
|   |-- figures/
|   |-- data/README.md
|   `-- report/
|       |-- 70177457_B1_Report.pdf
|       `-- source/70177457_B1_Report.tex
`-- C1_English_Urdu_Translation/
    |-- C1_notebook.ipynb
    |-- figures/
    |-- data/README.md
    `-- report/
        |-- 70177457_C1_Report.pdf
        `-- source/70177457_C1_Report.tex
```

---

## How to Reproduce

1. **Install dependencies** (Python 3.11+):
   ```bash
   pip install -r requirements.txt
   ```
2. **Download datasets**: Raw datasets and large checkpoints (`*.pt`) are excluded via `.gitignore`. Each folder's `data/README.md` documents the data source, and each notebook automatically downloads/caches its dataset on first run (`ucimlrepo` for A2, Hugging Face `datasets` for B1 and C1).
3. **Run notebooks top-to-bottom** (all notebooks use fixed seed `RANDOM_SEED = 42`):
   ```bash
   cd A2_Concrete_Strength && jupyter nbconvert --to notebook --execute --inplace A2_notebook.ipynb
   cd ../B1_Fake_Job_Postings && jupyter nbconvert --to notebook --execute --inplace B1_notebook.ipynb
   cd ../C1_English_Urdu_Translation && jupyter nbconvert --to notebook --execute --inplace C1_notebook.ipynb
   ```
4. **Compile reports** (MiKTeX / TeX Live):
   - A2 & B1: `pdflatex` inside `report/source/`
   - C1: `xelatex` inside `report/source/` (for RTL Urdu script rendering via `fontspec`)
