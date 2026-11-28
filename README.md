# GNB From Scratch

A from-scratch Gaussian Naive Bayes classifier built with NumPy and validated against scikit-learn. The project covers the complete workflow: data preparation, model implementation, evaluation metrics, experiments on the model's assumptions, visualization, and reference-model verification.

## What you need before you start

| Requirement | Details |
| --- | --- |
| Python | 3.10 or newer (tested with **Python 3.13.1**). Download it from [python.org/downloads](https://www.python.org/downloads/). On Windows, tick **"Add Python to PATH"** during installation. |
| pip | Comes bundled with Python. Check with `python -m pip --version`. |
| Internet connection | Needed once, to download the libraries below. |
| Git | Only needed if you clone the repository (you can also download it as a ZIP). |

You do **not** need a GPU and you do **not** need to download any dataset: the notebook uses the Breast Cancer dataset that is built into scikit-learn (`sklearn.datasets.load_breast_cancer`).

## Libraries used (installed from `requirements.txt`)

| Library | What it is used for |
| --- | --- |
| `numpy` | All from-scratch math and array operations |
| `pandas` | Tabular data handling / exploration |
| `matplotlib` | Plots and visualizations |
| `scikit-learn` | The built-in dataset and reference model for verification |
| `jupyter` | Jupyter Notebook / JupyterLab, to open and run `GNB_20240686_20242260.ipynb` |

## Step 1 — Get the project on your PC

Clone the repository (or download and unzip it), then open a terminal in the project folder — the folder that contains `GNB_20240686_20242260.ipynb` and `requirements.txt`:

```bash
git clone https://github.com/MohsenAslan/GNB_From_Scratch.git
cd GNB_From_Scratch
```

## Step 2 — Create an isolated Python environment

Creating a virtual environment (`.venv`) keeps this project's libraries separate from other Python projects on your machine. Run one command depending on your system:

```bash
# Windows (Command Prompt / PowerShell)
python -m venv .venv

# macOS / Linux
python3 -m venv .venv
```

> On Windows, if `python` is not recognized, try `py -m venv .venv` instead (the `py` launcher is installed with Python).

## Step 3 — Activate the environment

You must do this in **every new terminal** before running the project.

**Windows PowerShell:**

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
.\.venv\Scripts\Activate.ps1
```

**Windows Command Prompt (cmd):**

```cmd
.venv\Scripts\activate.bat
```

**macOS / Linux:**

```bash
source .venv/bin/activate
```

When it works, you will see `(.venv)` at the beginning of your terminal prompt. To leave the environment later, run `deactivate`.

## Step 4 — Install the required libraries

With the environment activated, upgrade pip and install everything from the requirements file:

```bash
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

> Windows users: if `python` is not recognized, use `py -m pip install --upgrade pip` and `py -m pip install -r requirements.txt`.

Check that the important libraries loaded correctly:

```bash
python -c "import numpy, pandas, matplotlib, sklearn; print('All libraries are ready')"
jupyter --version
```

## Step 5 — Run the notebook

Start Jupyter from the project folder (with `.venv` still activated):

```bash
jupyter lab GNB_20240686_20242260.ipynb
```

or, if you prefer the classic interface:

```bash
jupyter notebook GNB_20240686_20242260.ipynb
```

Jupyter will open in your browser. Then:

1. Open `GNB_20240686_20242260.ipynb` if it is not already open.
2. In the top-right corner, select the Python kernel from your virtual environment (shown as `Python 3` / `.venv`). If it is missing, see the troubleshooting section below.
3. Run all cells: **Kernel → Restart Kernel and Run All Cells** (or **Cell → Run All**).

You can also open the folder in **VS Code**, install the *Python* and *Jupyter* extensions, pick `.venv` as the kernel in the top-right of the notebook, and click **Run All**.

When the first cells run successfully you should see output like:

```text
Dataset Shape: (569, 30)
Labels Shape: (569,)
Classes: [0 1]
Class Counts: [212 357]

Training Shape: (456, 30)
Testing Shape: (113, 30)
```

## Project Summary

### Implementation

- `GaussianNaiveBayes` is implemented entirely with NumPy. `fit` estimates per-class means, variances, and priors with variance smoothing; `predict_proba` computes posteriors in log space for numerical stability; `predict` returns the most likely class.
- A seeded, stratified 80/20 train–test split written from scratch keeps the class proportions identical across both splits.
- Evaluation utilities are also built from scratch: confusion matrix, accuracy, precision, recall, F1, and macro averages, with safe handling of zero denominators.

### Experiments and findings

- **Feature scaling:** Standardizing all 30 features leaves test accuracy unchanged at 93.81%, confirming that scaling is not needed for this classifier.
- **Redundant features:** Duplicating the most informative feature inflates confidence without improving reliability. On a single feature, confidence rises from 0.92 to 0.99 while accuracy drops from 0.93 to 0.91; with all 30 features, accuracy stays around 94% and confidence is already saturated near 0.999. This makes the effect of violating the independence assumption visible.
- **Visualization:** Fitted Gaussian curves for both classes are plotted for all 30 features, together with 2D decision regions built from `worst concave points` and `worst perimeter` (94.69% test accuracy). The decision boundaries are curved because each class has its own variance.
- **Reference verification:** With matching smoothing, means, variances, class priors, and probabilities match `sklearn.naive_bayes.GaussianNB`, with 100% prediction agreement on both the Breast Cancer dataset and a small sanity dataset.

### Results

| Dataset | Accuracy | Macro F1 |
| --- | --- | --- |
| Breast Cancer (test set) | 0.9381 | 0.9346 |
| Sanity dataset | 1.0000 | 1.0000 |

Generated figures (confusion matrices, feature-scaling and duplication experiments, Gaussian fits, and decision regions) are saved in the `images/` folder.

## Troubleshooting

| Problem | Fix |
| --- | --- |
| `python` is not recognized (Windows) | Reinstall Python from python.org and tick **"Add Python to PATH"**, or use the `py` launcher (`py -m ...`). |
| PowerShell says running scripts is disabled | Run `Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass`, then activate again. |
| `pip install` fails / times out | Check your internet connection, then retry `python -m pip install --upgrade pip` followed by `python -m pip install -r requirements.txt`. |
| Notebook opens but "No Kernel" / wrong Python is shown | Register the environment as a kernel: `python -m ipykernel install --user --name gnb --display-name "Python (GNB)"`, then restart Jupyter and select **Python (GNB)**. |
| Package version conflicts | Delete the `.venv` folder, recreate it with Step 2, and reinstall with Step 4. |

## Repository contents

```text
.
├── README.md                         # setup, run guide and project summary
├── GNB_20240686_20242260.ipynb       # the complete notebook
├── requirements.txt                 # Python dependencies
├── .gitignore                       # keeps .venv/, caches and checkpoints out of Git
└── images/                           # generated figures from the experiments
```

The assignment PDF and the local `.venv/` folder are intentionally not tracked in Git.
