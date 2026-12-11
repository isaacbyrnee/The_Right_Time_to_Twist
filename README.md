
# The Right Time to Twist

A contextual analysis of Rubik's Cube solving performance.

**Massive Data Mining | Universitat Pompeu Fabra**

## Overview

This project investigates how contextual factors and practice
relate to Rubik's Cube solving performance using personally
collected speedcubing data.

The main objectives are to:

- Analyse performance evolution across and within sessions.
- Identify contextual conditions associated with better solving
  performance.
- Investigate how these conditions relate to recognition and
  execution.

## Data Collection

The dataset consists of 750 attempts collected across 30
sessions of 25 attempts each using a Giiker i3SE smart cube
connected to Cubeast.

Performance measurements include solving time, recognition
time, execution time, turns per second, number of turns and
unfinished attempts (DNFs).

Contextual measurements include baseline heart rate, smartwatch
stress, subjective stress, sleep quality, mental and physical
readiness, algorithm learning and music.

## Repository Structure

```text
the-right-time-to-twist/
├── data/
│   ├── raw/
│   │   ├── solves.csv
│   │   ├── context_descriptions.txt
│   │   └── context.csv
│   └── processed/
│       ├── solves_processed.csv
│       └── sessions_processed.csv
├── notebooks/
│   ├── 01_preprocessing.ipynb
│   └── 02_analysis.ipynb
├── figures/
├── .gitignore
├── requirements.txt
└── README.md
```

## Data Preparation

The Cubeast export and manually recorded contextual measurements
are stored in `data/raw/`. Session identifiers were corrected
where necessary to align the datasets, preserving recorded
timestamps and solving measurements.

The preprocessing notebook converts the contextual TXT file
into CSV format, selects relevant features, standardises data
types and units, merges both datasets and generates two
analytical datasets:

- `solves_processed.csv`: attempt-level dataset (750 rows).
- `sessions_processed.csv`: session-level dataset (30 rows).

Unfinished attempts are retained for reliability analysis but
excluded from time-based performance calculations. Missing
smartwatch stress measurements are not imputed.

## Analysis

The analysis includes:

- Long-term and within-session performance evolution.
- Contextual group comparisons.
- Spearman and practice-adjusted partial rank correlations.
- Relationships between recognition and execution.
- Exploratory analysis of mental readiness and algorithm learning.
- Sensitivity analysis excluding sessions with uncertain
  contextual alignment.

All generated visualisations are stored in `figures/`.

## Reproducing the Results

### 1. Install dependencies

From the repository root, run:

```bash
pip install -r requirements.txt
```

### 2. Run the notebooks

Execute the notebooks in the following order:

1. `notebooks/01_preprocessing.ipynb`
2. `notebooks/02_analysis.ipynb`

The first notebook generates the processed datasets, while
the second performs the analysis and saves the figures.

The notebooks use relative paths and should be executed
with `notebooks/` as their working directory.

## Main Findings

- Mean solving time decreased by approximately 16% between
  the first and last five sessions.
- Improvements were observed in turning speed, recognition
  time, solving efficiency and consistency.
- Mental and physical readiness showed potentially relevant
  associations with solving performance.
- The initial hypothesis that higher stress is associated
  with faster turning but slower recognition was not clearly
  supported.

## Limitations

This is a single-participant observational study with 30
sessions. The results describe personal performance patterns
and associations rather than causal relationships.
