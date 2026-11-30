# Dataset: OPUS-100 English–Urdu Parallel Corpus (Task C1)

- **Source:** Hugging Face Datasets (`Helsinki-NLP/opus-100`, config `en-ur`)
- **URL:** https://huggingface.co/datasets/Helsinki-NLP/opus-100
- **Pretrained Comparison Model:** https://huggingface.co/Helsinki-NLP/opus-mt-en-ur
- **Citation:** B. Zhang, P. Williams, I. Titov, and R. Sennrich, "Improving Massively Multilingual Neural Machine Translation and Zero-Shot Translation," *ACL*, 2020.

## How to Download

The notebook `C1_notebook.ipynb` automatically downloads the dataset splits (`train`, `validation`, `test`) using the Hugging Face `datasets` library:

```python
from datasets import load_dataset
en_ur = load_dataset("Helsinki-NLP/opus-100", "en-ur")
```

Raw/cached files are stored outside git tracking (`**/data/*` is ignored via `.gitignore`).
