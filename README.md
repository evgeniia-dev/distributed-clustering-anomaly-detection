# Distributed Clustering for Anomaly Detection

**A small-scale experimental project accompanying a bachelor's thesis on distributed clustering algorithms for outlier detection in cybersecurity.**

## Overview

Clustering can help identify unusual observations when labelled examples are limited or unavailable. However, an outlier is not necessarily a cyberattack or a fraudulent transaction. This project explores that distinction through practical experiments with **K-means** and **DBSCAN**, comparing centralized implementations with distributed approaches using **Apache Spark**.

The experiments complement a literature review and they do not represent a production-ready fraud detection or large-scale cluster performance.

## Dataset

The project uses the [Credit Card Fraud Detection dataset on Kaggle](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud), which contains **284,807 transactions**, including **492 labelled fraudulent transactions** (approximately **0.17%**).

The dataset includes anonymized PCA-transformed features (`V1`–`V28`), `Time`, `Amount`, and the evaluation label `Class`.

**The dataset is not included in this repository.** Download `creditcard.csv` from Kaggle and place it in the project directory before running the notebooks. The notebooks may use paths relative to their working directory; check the data-loading cell if necessary.

## Project notebooks

| Notebook | Focus | Status |
| --- | --- | --- |
| `01_data_exploration.ipynb` | Dataset structure, quality, class imbalance, and feature exploration | Available |
| `02_centralized_kmeans.ipynb` | K-means clustering and distance-based anomaly detection | Available |
| `03_distributed_kmeans.ipynb` | Distributed K-means experiments with Spark | In progress |
| `04_centralized_dbscan.ipynb` | Density-based clustering and anomaly detection | In progress |
| `05_distributed_dbscan.ipynb` | Distributed DBSCAN experiments | In progress |
| `06_final_comparison.ipynb` | Comparison of detection results and computational trade-offs | In progress |

Only completed notebooks are published. This table will be updated as development continues.

## Research focus

The practical experiments explore three questions:

1. How do K-means and DBSCAN identify unusual transactions using different definitions of an anomaly?
2. How do their anomaly-detection results differ, particularly in a highly imbalanced dataset?
3. What changes when clustering is performed in a distributed setting, and what are the computational and methodological limitations?

The fraud labels are used to **evaluate** detection outcomes; they are not treated as labels for training an unsupervised clustering model.

## Tools

- Python and JupyterLab
- pandas and NumPy for data preparation and analysis
- scikit-learn for centralized clustering and evaluation
- Matplotlib for visualization
- PySpark / Apache Spark for distributed experiments

## Getting started

Clone the repository:

```bash
git clone https://github.com/evgeniia-dev/distributed-clustering-anomaly-detection.git
cd distributed-clustering-anomaly-detection
```

Create and activate a virtual environment:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

Install the main Python dependencies:

```bash
python -m pip install jupyterlab numpy pandas scipy scikit-learn matplotlib pyspark
```

Download `creditcard.csv` from the Kaggle link above, then launch JupyterLab:

```bash
jupyter lab
```

Open the available notebooks in numerical order. The dependency list above is a starting point, not yet a tested, version-pinned environment; a reproducible requirements file will be added when the notebooks are finalized.

## Limitations

- The data represents credit-card fraud rather than direct network intrusion events. It is used as a **risk-related anomaly-detection case study**, not as a substitute for cybersecurity traffic data.
- Fraud is extremely rare in this dataset, so precision and recall matter more than overall accuracy.
- Unusual observations are not automatically fraudulent; some fraud may resemble normal activity.
- Small-scale or local Spark experiments do not establish scalability on a real multi-node cluster.
- Detection performance depends on preprocessing, algorithm parameters, and how anomaly scores or noise points are evaluated.

## Development status

🚧 **Work in progress.*
* The data exploration and centralized K-means notebooks are available. Distributed K-means, DBSCAN experiments, and the final comparison will be added as they are revised and validated.

## Author

**Evgeniia Makhalina**  
University of Eastern Finland  
Bachelor's thesis companion project
