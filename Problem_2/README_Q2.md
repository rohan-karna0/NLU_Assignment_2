# Q2 — `m25mac005_q2.py` (Name Generation with RNN/BiLSTM/Attention) — How to Run

This script is exported from a Google Colab notebook. It trains and compares **three character-level sequence models** for generating Indian full names:

- Vanilla RNN
- Bidirectional LSTM (BiLSTM)
- RNN with causal dot-product self-attention over past hidden states

It also generates sample names and computes two simple metrics:

- **Novelty rate** (generated names not present in training set)
- **Diversity** (fraction of unique names among generated names)

---

## Required input file

The script expects this file in the **same folder** when you run it:

- `TrainingNames.txt` — one name per line (the script title-cases and filters to “first + last” names)

---

## Option A (recommended): Run in Google Colab

1. Open `https://colab.research.google.com/`
2. Create a new notebook.
3. Upload both:
   - `m25mac005_q2.py`
   - `TrainingNames.txt`
4. Run:

```python
!python m25mac005_q2.py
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

### 3) Install dependencies

Install PyTorch (CPU-only is fine). Use the official selector at:
`https://pytorch.org/get-started/locally/`

Typical minimal install:

```powershell
pip install torch
```

The script also uses NumPy:

```powershell
pip install numpy
```

### 4) Run

Make sure `TrainingNames.txt` is present, then:

```powershell
python .\m25mac005_q2.py
```

---

## Runtime notes / troubleshooting

- **Long runtime**: by default it trains 3 models × 80 epochs each. To speed up, reduce:
  - `NUM_EPOCHS` (Vanilla RNN)
  - `epochs_bilstm` (BiLSTM)
  - `epochs_attn` (Attention model)
- **CPU is slow**: Colab GPU can help, but CPU still works for small datasets.
- **Torch install problems**: follow the PyTorch site install instructions exactly for your system/Python version.

