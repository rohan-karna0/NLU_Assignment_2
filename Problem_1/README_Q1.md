# Q1 — `m25mac005_q1.py` (IITJ Corpus + Word2Vec) — How to Run

This script is exported from a Google Colab notebook and implements an end-to-end pipeline:

- Crawl IIT Jodhpur web sources (HTML + PDF) within `iitj.ac.in`
- Extract and clean text
- Write per-page cleaned `.txt` files + merged corpus
- Train Word2Vec:
  - a small **scratch numpy Skip-gram + Negative Sampling (SGNS)** demo
  - **Gensim Word2Vec** (CBOW/Skip-gram) over a hyperparameter grid
- Print basic intrinsic comparisons and show PCA / t-SNE visualizations

Because it was exported from Colab, it contains notebook-only lines like `!pip install ...`.  
**Recommended:** run in **Google Colab** (or Jupyter). Local execution is possible with small edits.

---

## Option A (recommended): Run in Google Colab

1. Open `https://colab.research.google.com/`
2. Create a new notebook.
3. Upload `m25mac005_q1.py` (left sidebar → Files → Upload).
4. Run:

```python
!python m25mac005_q1.py
```

---

## Option B: Run locally (Windows)

### 1) Install Python

- Install **Python 3.10+** from the Microsoft Store or from `https://www.python.org/downloads/`.
- Make sure **“Add python.exe to PATH”** is enabled.

### 2) Create and activate a virtual environment (recommended)

From PowerShell in this folder:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
```

### 3) Install dependencies (Q1)

```powershell
pip install requests beautifulsoup4 nltk pdfplumber wordcloud matplotlib pandas tqdm gensim scikit-learn numpy
```

### 4) Remove notebook-only `!pip` lines

In `m25mac005_q1.py`, delete or comment every line that starts with:

- `!pip install ...`

These lines work in Colab/Jupyter, but **cause a SyntaxError** in normal Python execution.

### 5) Run

```powershell
python .\m25mac005_q1.py
```

---

## What the script produces (outputs)

By default, outputs go into `iitj_corpus_txt/` (relative to where you run the script):

- `doc_XXXX_<category>.txt` — one cleaned file per crawled page (duplicates kept if they come from different URLs)
- `metadata.csv` — `doc_id`, category, URL, token count
- `cleaned_corpus.txt` — merged corpus from all per-doc `.txt` files
- `wordcloud.png` — top-frequency word cloud image

---

## Common issues / troubleshooting

- **Slow crawl / too many pages**: adjust `MAX_PAGES_PER_CATEGORY` in `m25mac005_q1.py`.
- **404 / blocked pages**: seed URLs can change; update `SEED_URLS`.
- **NLTK downloads fail**: the script calls `nltk.download(...)`; ensure you have internet access at least once.
- **Plots not showing**: when running as a script locally, matplotlib may open windows; Jupyter/Colab is smoother for plots.

