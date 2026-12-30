# Distributed Clustering for Anomaly Detection

**A hands-on research project accompanying my bachelor's thesis on distributed clustering algorithms for outlier detection in cybersecurity at the University of Eastern Finland.**

**Author:** Evgeniia Makhalina · University of Eastern Finland

## About the project

My thesis is a literature review, so experimental work was not required. I developed this small-scale project to explore the algorithms in practice and investigate the challenges of preserving clustering results when computations are split across partitions.

I compare **K-means** and **DBSCAN**, using scikit-learn for centralized experiments, Spark MLlib for K-means, and a custom partition-based PySpark prototype for DBSCAN. I examine three questions:

1. Can the partition-based implementations reproduce centralized clustering and anomaly predictions?
2. How do execution times and partition configurations affect the observed performance?
3. What trade-offs do K-means and DBSCAN show when detecting unusual credit card transactions?

This is an experimental learning project, **not** a production fraud-detection system or a benchmark of a multi-machine Spark cluster.

## Dataset

I use the [Credit Card Fraud Detection dataset](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud), containing **284,807 transactions**, of which **492 (approximately 0.17%)** are labelled fraudulent. The data includes 28 anonymized PCA features (`V1`–`V28`), `Time`, `Amount`, and the `Class` label.

I use 28 PCA features and a log-transformed transaction amount for clustering. Fraud labels are **not used to fit the unsupervised models**; they are used for evaluating anomaly predictions. The experiments reuse saved train, validation, and test splits and feature-scaling parameters.

**The dataset is not included in this repository.** Download `creditcard.csv` from Kaggle and place it in the project root.

## Notebooks

| Notebook | What I investigate |
| --- | --- |
| [`01_data_exploration.ipynb`](01_data_exploration.ipynb) | Data quality, class imbalance, feature distributions, and preparation. |
| [`02_centralized_kmeans.ipynb`](02_centralized_kmeans.ipynb) | Centralized K-means and centroid-distance anomaly detection. |
| [`03_distributed_kmeans.ipynb`](03_distributed_kmeans.ipynb) | Spark MLlib K-means, partition counts, clustering agreement, and runtime. |
| [`04_centralized_dbscan.ipynb`](04_centralized_dbscan.ipynb) | DBSCAN parameter exploration, sample stability, and core-point-based anomaly detection. |
| [`05_distributed_dbscan.ipynb`](05_distributed_dbscan.ipynb) | Partition-boundary problems, global neighbourhood connectivity, Union-Find, and Spark benchmarks. |
| [`06_final_comparison.ipynb`](06_final_comparison.ipynb) | Consolidated correctness, execution-time, and fraud-detection comparisons. |

## Selected findings

### Clustering correctness

- Spark K-means produced the same test-set anomaly classifications as the centralized K-means experiment under the evaluated configurations, despite small differences in fitted clustering costs and centers.
- Independently running DBSCAN on four partitions of a synthetic dataset broke global density connectivity: **8 clusters and 8 noise points**, compared with **2 clusters and 5 noise points** centrally.
- A global-neighbourhood, compact Union-Find Spark DBSCAN prototype reproduced the centralized DBSCAN result on the fixed **10,000-transaction** training sample: **9,927 core points, 1 cluster, 57 noise points**, and **ARI = 1.0**. Its core points also generated identical anomaly predictions on all **56,962 test transactions** using the same *centralized* nearest-core-point prediction procedure.

### Training performance

| Experiment | Centralized | Spark | Interpretation |
| --- | ---: | ---: | --- |
| K-means, 170,883 training transactions | 0.5178 s | 0.6766 s (4 partitions) | Means from repeated runs; 4 partitions was the fastest Spark setting tested. |
| DBSCAN, 10,000 training transactions | 0.7434 s | 6.9795 s | Single-run comparison of distinct implementations. |
| DBSCAN, 5,000 training transactions | 0.1868 s | 1.6826 s | Means from five runs of each implementation. |

Spark was slower in these local-mode experiments. This **does not establish that distributed versions of the algorithms are inherently slower**: the implementations use different neighbourhood-search strategies, sample sizes, and runtime overheads. In particular, scikit-learn DBSCAN uses optimized neighbour searches, whereas my Spark prototype performs explicit pairwise distance calculations. K-means performance also varied with partition count; more partitions were not always faster.

### Fraud detection on the reserved test set

**56,962 transactions, including 98 fraudulent transactions.** The selected centralized models and their equivalent distributed clustering outputs were evaluated with the same respective anomaly rules.

| Metric | K-means | DBSCAN |
| --- | ---: | ---: |
| Precision | 0.4750 | 0.2226 |
| Recall | 0.1939 | 0.6633 |
| F1-score | 0.2754 | 0.3333 |
| Fraudulent transactions detected | 19 | 65 |
| False positives | 21 | 227 |

Under these configurations, DBSCAN detected **46 more fraudulent transactions** but generated **206 more false alarms**. These are **not equal-alert-budget comparisons**: K-means uses a threshold on distance to its nearest centroid; DBSCAN uses a distance-to-nearest-core-point rule with a radius chosen during validation.

## Implementation notes and limitations

- **Local Spark only:** All Spark tests ran on one machine, with partitions rather than separate physical cluster nodes. Network costs and multi-node scalability were not measured.
- **Correctness before scalability:** The custom DBSCAN approach broadcasts data or core-point collections, computes explicit pairwise distances, and reconstructs some connectivity on the driver. Compact Union-Find edges reduce transferred graph information but do not remove these costs.
- **Different data sizes:** K-means used 170,883 training observations; DBSCAN used a fixed 10,000-observation training sample. Cross-algorithm runtime comparisons are therefore inappropriate.
- **Out-of-sample DBSCAN:** The standard scikit-learn DBSCAN implementation does not have a native `predict()` method. I classify unseen transactions by their distance to the nearest fitted training core point. Test-time searches were performed centrally for both the centralized and Spark-derived core points.
- **Application scope:** Credit card fraud is a risk-related anomaly-detection case study, not network-traffic intrusion detection. Unusual observations are not automatically fraudulent.
- **Exploratory analysis:** Results depend on preprocessing, sample composition, parameter selection, and the chosen anomaly rules. They should not be generalized to other datasets or production environments.

## Tools

Python · JupyterLab · pandas · NumPy · SciPy · scikit-learn · Matplotlib · Apache Spark / PySpark

## Getting started

Clone the repository and create an environment:

```bash
git clone https://github.com/evgeniia-dev/distributed-clustering-anomaly-detection.git
cd distributed-clustering-anomaly-detection
python3 -m venv .venv
source .venv/bin/activate
python -m pip install jupyterlab numpy pandas scipy scikit-learn matplotlib pyspark
```

Download `creditcard.csv` from the Kaggle dataset linked above and place it in this directory. Launch:

```bash
jupyter lab
```

Work through notebooks **01–06** in order. Later notebooks reuse locally generated train/test indices, fitted scalers, model outputs, and benchmark files from earlier notebooks. These generated artifacts are not necessarily part of the repository, so running an individual later notebook in isolation may fail. The dependency installation above is a starting point, **not a tested, version-locked environment**.

## Next steps

I would like to explore more efficient distributed neighbourhood search, spatial partitioning, distributed connected-component algorithms, and experiments on a physical multi-node cluster. A fairer fraud-detection comparison would also use a common alert budget or false-positive rate.
