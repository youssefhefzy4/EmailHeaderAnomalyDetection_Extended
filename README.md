# Email Header Anomaly Detection — Extended

An extended replication and enhancement of:

> Beaman, C., & Isah, H. (2021). *Anomaly Detection in Emails using Machine Learning and Header Information*. IEEE.

Original repository: https://github.com/kregg34/EmailHeaderAnomalyDetection

---

## Enhancements Over the Original

1. **Confidence Scores** — probability estimates for every prediction, Platt scaling for SVM, calibration metrics (Brier score, ECE), and reliability diagrams.
2. **Multiple Feature Combinations (G1–G8)** — systematic experiments across eight predefined feature groups to find the best accuracy/speed trade-off.
3. **Comprehensive Comparison** — automated comparison tables and plots vs the original paper's results.

---

## Repository Structure

```
EmailHeaderAnomalyDetection_Extended/
├── README.md
├── requirements.txt
├── config.yaml
├── data/
│   ├── raw/                    # Place downloaded email files here
│   └── processed/              # Auto-generated CSVs
├── src/
│   ├── data/
│   │   ├── extract_headers.py  # Parse raw email files → header features
│   │   └── make_dataset.py     # Assemble processed CSV
│   ├── features/
│   │   ├── feature_groups.py   # G1–G8 feature group definitions
│   │   └── feature_importance.py
│   ├── models/
│   │   ├── train.py            # Train RF, SVM, MLP, KNN, OC-SVM
│   │   ├── stacking.py         # Stacked ensemble
│   │   └── confidence.py       # Confidence scoring utilities
│   ├── experiments/
│   │   ├── run_experiments.py  # Main pipeline
│   │   └── compare_results.py  # Generate comparison report
│   └── utils/
│       ├── metrics.py
│       └── plotting.py
├── results/
│   ├── original_baseline/
│   ├── confidence_scores/
│   ├── feature_combinations/
│   └── figures/
└── scripts/
    └── download_datasets.sh
```

---

## Setup

### 1. Install Dependencies

```bash
pip install -r requirements.txt
```

Requires Python 3.8+.

### 2. Download Datasets

**Dataset A — SpamAssassin Public Corpus (75,419 emails)**

```bash
bash scripts/download_datasets.sh
```

Or manually:
- Ham (easy): https://spamassassin.apache.org/old/publiccorpus/20030228_easy_ham.tar.bz2
- Ham (hard): https://spamassassin.apache.org/old/publiccorpus/20030228_hard_ham.tar.bz2
- Spam: https://spamassassin.apache.org/old/publiccorpus/20030228_spam.tar.bz2
- Spam 2: https://spamassassin.apache.org/old/publiccorpus/20050311_spam_2.tar.bz2

Extract into `data/raw/spamassassin/`.

**Dataset B — CLAIR Phishing Corpus**

- https://www.cs.cmu.edu/~enron/ (Enron-Spam dataset)
- Or phishing emails from: https://monkey.org/~jose/phishing/

Extract into `data/raw/phishing/`.

### 3. Process Raw Emails into CSVs

```bash
python src/data/make_dataset.py --dataset A --input data/raw/spamassassin --output data/processed/datasetA_processed.csv
python src/data/make_dataset.py --dataset B --input data/raw/phishing    --output data/processed/datasetB_processed.csv
```

---

## Running Experiments

### Full Pipeline (all feature groups, all models)

```bash
python src/experiments/run_experiments.py \
    --datasetA data/processed/datasetA_processed.csv \
    --datasetB data/processed/datasetB_processed.csv \
    --output   results/feature_combinations/comparison.csv
```

This will:
- Reproduce the original paper's results (G6, all original models).
- Evaluate G1–G8 × {RF, SVM, MLP, KNN, Stacking, OC-SVM} via 10-fold CV.
- Record accuracy, F1, AUC, Brier score, ECE, training time, inference time.
- Save all results to `results/feature_combinations/comparison.csv`.

### Generate Comparison Report

```bash
python src/experiments/compare_results.py \
    --results  results/feature_combinations/comparison.csv \
    --baseline results/original_baseline/baseline.csv \
    --out_dir  results/
```

Produces:
- `results/comparison_report.md` — markdown summary
- `results/figures/` — calibration curves, accuracy-vs-time scatter plots

---

## Configuration

All experiment settings live in `config.yaml`. Key options:

| Key | Default | Description |
|-----|---------|-------------|
| `cv_folds` | 10 | Cross-validation folds |
| `random_state` | 42 | Reproducibility seed |
| `feature_groups` | G1–G8 | Which groups to evaluate |
| `models` | all | Which models to train |
| `calibration_method` | sigmoid | Platt scaling method for SVM |

---

## Expected Outputs

| File | Description |
|------|-------------|
| `results/feature_combinations/comparison.csv` | Full metrics table |
| `results/confidence_scores/confidence_dataset_A.csv` | Per-email probability for Dataset A |
| `results/confidence_scores/confidence_dataset_B.csv` | Per-email probability for Dataset B |
| `results/figures/calibration_*.png` | Reliability diagrams per model |
| `results/figures/accuracy_vs_time.png` | Pareto scatter plot |
| `results/comparison_report.md` | Narrative summary |

---

## Original Paper Baseline (Table VII)

| Model | Acc (A) | F1 (A) | Acc (B) | F1 (B) |
|-------|---------|--------|---------|--------|
| RF | 99.8% | 99.8% | 96.2% | 95.9% |
| SVM | 99.1% | 99.1% | 94.7% | 94.3% |
| MLP | 98.9% | 98.8% | 95.1% | 94.8% |
| KNN | 98.5% | 98.4% | 93.8% | 93.5% |
| Stacking | 99.7% | 99.7% | 96.0% | 95.7% |

---

## Citation

```bibtex
@inproceedings{beaman2021anomaly,
  title={Anomaly Detection in Emails using Machine Learning and Header Information},
  author={Beaman, Craig and Isah, Haruna},
  booktitle={IEEE International Conference on Cyber Security and Resilience},
  year={2021}
}
```
