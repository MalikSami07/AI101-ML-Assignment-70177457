# Dataset: Concrete Compressive Strength (Task A2)

- **Source:** UCI Machine Learning Repository (Dataset ID: 165)
- **URL:** https://archive.ics.uci.edu/dataset/165/concrete+compressive+strength
- **Citation:** I-Cheng Yeh, "Concrete Compressive Strength," UCI Machine Learning Repository, 1998. DOI: 10.24432/C5PK67.
- **License:** CC BY 4.0

## How to Download

The notebook `A2_notebook.ipynb` automatically fetches the dataset using `ucimlrepo` and caches a local CSV copy inside `A2_Concrete_Strength/data/` (ignored by git):

```python
from ucimlrepo import fetch_ucirepo
concrete = fetch_ucirepo(id=165)
X = concrete.data.features
y = concrete.data.targets
```

Alternatively, install `ucimlrepo` (`pip install ucimlrepo`) or download `Concrete_Data.xls` directly from the UCI link above and place it in this `data/` directory.
