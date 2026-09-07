# data-science-notebooks

Analysis notebooks from my Data Science and AI undergraduate coursework at
PUC-Campinas, revised for publication.

Each notebook opens with the question it asks and the data it uses, and closes with
what the data showed and what the analysis does not support. Where a method was chosen
by convention rather than by a criterion, that is stated rather than dressed up.

## Contents

| Notebook | Question | Data |
|---|---|---|
| [`01-rbnn-kernel-weighted-neighbours`](notebooks/01-rbnn-kernel-weighted-neighbours.ipynb) | How should the kernel width of a distance-weighted nearest-neighbour rule be chosen, and how much of its error is miscalibration rather than noise? | UCI Iris (53), UCI Abalone (1) |
| [`02-ev-range-vs-acceleration`](notebooks/02-ev-range-vs-acceleration.ipynb) | Is the relationship between an electric car's 0–100 km/h time and its declared range linear, and do the regression assumptions hold? | [ev-database.org](https://ev-database.org) via Kaggle |
| [`03-breast-cancer-mlp`](notebooks/03-breast-cancer-mlp.ipynb) | How well does a small MLP separate malignant from benign tumours, and what does the error look like on the axis that matters clinically? | UCI Breast Cancer Wisconsin Diagnostic (17) |
| [`04-fuzzy-c-means-iris`](notebooks/04-fuzzy-c-means-iris.ipynb) | What do soft cluster memberships look like where classes genuinely overlap, and how does the fuzzifier control the width of that boundary? | UCI Iris (53) |

Notebooks 01 and 04 implement their algorithms from scratch in NumPy. 03 uses
scikit-learn's `MLPClassifier`. 02 uses `scipy.stats`.

## What is in here worth reading

- **01** finds that the flattening in its observed-vs-predicted plot is *not*
  miscalibration, which is the opposite of what the plot suggests and of what an
  earlier draft of the notebook concluded. Isotonic recalibration recovers 0.007 of
  R². The section on why the attenuation slope and the calibration slope mean
  different things is the point of the notebook.
- **02** declines to compare R² across differently-transformed responses, and explains
  why that comparison is invalid. It argues for the transformed model on the grounds
  that the linear one predicts negative range, not on a fit statistic — and then notes
  that its own reported Shapiro-Wilk p-value is optimistically biased, because the model
  was selected as the maximum p across five candidates.
- **03** measures the standardise-before-cross-validation leak instead of asserting it:
  +0.44 percentage points, which is smaller than the fold-to-fold noise on this
  dataset but in the direction theory predicts.
- **04** shows that the number of "ambiguous" samples is roughly a restatement of the
  fuzzifier *m*, so any claim of the form "N samples are on the boundary" is
  meaningless until *m* is fixed and justified.

## Running them

```sh
python -m venv .venv
.venv/bin/pip install -r requirements.txt
.venv/bin/jupyter lab
```

Or execute everything non-interactively:

```sh
.venv/bin/jupyter nbconvert --to notebook --execute --inplace notebooks/*.ipynb
```

Notebooks 01, 03 and 04 download their data from the UCI repository at runtime and need
network access. 04 falls back to the copy of Iris bundled with scikit-learn if that
fetch fails. 02 reads a local spreadsheet from `data/`.

Outputs are committed so the notebooks render on GitHub without being run.

## Data

All datasets are public. Column names and category values are left exactly as the
source provides them, including where they are in Portuguese — renaming them would
break the code and misrepresent the source.

`data/carros_eletricos.xlsx` is redistributed here for reproducibility. It is the
*Electric Vehicle Dataset* published on Kaggle, scraped from
[ev-database.org](https://ev-database.org) around 2020–21, with the column headers
translated to Portuguese and the values unchanged. Credit for the data belongs to
ev-database.org; the licence in this repository covers my analysis, not their data.

The other three notebooks fetch from the [UCI Machine Learning
Repository](https://archive.ics.uci.edu) at runtime and redistribute nothing.

## Language

The datasets and their column names are as published. Everything written by me —
markdown, comments, plot labels — is in English.
