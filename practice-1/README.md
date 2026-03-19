# KDD Process & Weka-Style Data Mining — Python Practice

A hands-on Python implementation of the **KDD (Knowledge Discovery in Databases)** pipeline,
replicating Weka's core functionality using `scikit-learn`, `pandas`, and `matplotlib`.

---

## KDD Stages

```
Raw Data → Selection → Preprocessing → Transformation → Data Mining → Evaluation → Knowledge
```

## Project Structure

```
kdd-weka-practice/
├── README.md
├── requirements.txt
├── 01_kdd_pipeline.py       # Full end-to-end KDD pipeline
├── 02_preprocessing.py      # Weka Preprocess tab — filters & transformations
├── 03_classification.py     # Weka Classify tab — J48, NaiveBayes, kNN, RF, SVM
├── 04_clustering.py         # Weka Cluster tab — KMeans, EM, DBSCAN, Hierarchical
├── utils.py                 # Shared helper functions
└── outputs/                 # Auto-generated plots and results
```

---

## Stage → Script Mapping

| KDD Stage       | Weka Tab            | Script                                      |
|-----------------|---------------------|---------------------------------------------|
| Selection        | Preprocess         | `02_preprocessing.py`                       |
| Preprocessing    | Preprocess         | `02_preprocessing.py`                       |
| Transformation   | Preprocess         | `02_preprocessing.py`                       |
| Data Mining      | Classify / Cluster | `03_classification.py`, `04_clustering.py`  |
| Evaluation       | Classify           | `03_classification.py`                      |
| Knowledge        | All                | `01_kdd_pipeline.py`                        |

---

## Setup & Run

```bash
# 1. Clone the repo
git clone https://github.com/YOUR_USERNAME/kdd-weka-practice.git
cd kdd-weka-practice

# 2. Create virtual environment (recommended)
python -m venv venv
source venv/bin/activate        # macOS/Linux
venv\Scripts\activate           # Windows

# 3. Install dependencies
pip install -r requirements.txt

# 4. Run each script
python 01_kdd_pipeline.py
python 02_preprocessing.py
python 03_classification.py
python 04_clustering.py
```

---

## Dataset

All scripts use the **Iris dataset** (150 samples, 4 features, 3 classes) — the same default
dataset used in Weka tutorials. Loaded directly from `scikit-learn`; no download needed.

---

## References

- Fayyad, U. et al. (1996). *From Data Mining to Knowledge Discovery in Databases*
- Weka Docs: https://www.cs.waikato.ac.nz/ml/weka/
- scikit-learn: https://scikit-learn.org/
