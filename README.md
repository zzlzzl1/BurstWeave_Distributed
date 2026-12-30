# BurstWeave_Distributed

**Cross-Client Encrypted-Traffic Classification for Distributed Website Threat Monitoring**

BurstWeave is a hierarchical multi-relational burst-graph learning framework for visit-level classification of encrypted HTTPS traffic, designed for distributed website-threat monitoring across heterogeneous clients.

This repository accompanies the manuscript *Cross-Client Encrypted-Traffic Classification for Distributed Website Threat Monitoring*, prepared for submission to **IEEE International Conference on Distributed Computing Systems (ICDCS 2027)**.

---

## Overview

HTTPS encryption prevents passive network monitors from directly inspecting webpage contents and application-layer payloads. However, packet-level characteristics, including transmission directions, packet sizes, and relative packet ordering, remain observable and provide useful information for website-visit classification.

BurstWeave leverages these characteristics to distinguish three categories of website visits: **phishing, malware, and benign**.

The framework represents each encrypted traffic trace as a hierarchical multi-relational burst graph. Consecutive packets with the same transmission direction are aggregated into bursts, and three complementary types of relationships are constructed among burst representations:

- **Sequential Relations:** Preserve the progression and ordering of traffic exchanges during a website visit.
- **Similarity Relations:** Capture recurring burst patterns appearing at different positions within a traffic trace.
- **Local-context Relations:** Characterize local dependencies among nearby but non-adjacent bursts.

A relation-aware graph attention mechanism with learnable gated fusion integrates information from different relationships. Prototype-guided classification and auxiliary traffic-statistic supervision further enhance class discrimination and preserve complementary traffic characteristics. Unlike methods relying on explicit packet timing, BurstWeave primarily uses packet direction, size, and relative ordering.

Beyond classification, we develop a distributed website-threat monitoring architecture that combines centralized orchestration with client-side inference. Independent clients perform local traffic processing and classification, while a central server maintains model coordination and global monitoring records. This design reduces raw-traffic communication and centralized processing overhead while supporting parallel monitoring across multiple collection points.

---

## Code

The source code and experimental materials are currently being prepared for public release.

The complete release will include:

- The implementation of BurstWeave, including hierarchical traffic representation, multi-relational burst graph construction, and relation-aware graph learning.
- Prototype-guided classification and auxiliary traffic-statistic supervision.
- Client-balanced training and model optimization.
- Distributed monitoring components for client-side inference and centralized coordination.
- Data preprocessing, network-profile configuration, and dataset partitioning.
- Evaluation scripts for classification, cross-client generalization, network robustness, and distributed system performance.

The complete source code, configuration files, and reproduction instructions will be made available in this repository when the public release is ready.

---

## Repository Structure

The planned repository structure is as follows:

```text
BurstWeave/
├── README.md
├── requirements.txt
├── configs/
│   ├── data/
│   ├── model/
│   └── experiments/
├── data/
│   ├── raw/
│   ├── processed/
│   └── splits/
├── preprocessing/
│   ├── packet_processing.py
│   ├── burst_construction.py
│   └── graph_construction.py
├── models/
│   ├── packet_encoder.py
│   ├── burstweave.py
│   ├── relation_aware_graph.py
│   ├── prototype_classifier.py
│   └── auxiliary_heads.py
├── training/
│   ├── train.py
│   ├── losses.py
│   └── client_balanced.py
├── distributed/
│   ├── client.py
│   ├── server.py
│   ├── model_repository.py
│   └── result_aggregation.py
├── evaluation/
│   ├── classification.py
│   ├── network_robustness.py
│   ├── cross_client.py
│   ├── system_performance.py
│   └── metrics.py
├── scripts/
│   ├── train.sh
│   ├── evaluate.sh
│   └── reproduce.sh
├── checkpoints/
└── results/
```

- **configs/** contains dataset, model, and experiment configurations.
- **data/** stores raw and processed HTTPS traffic data and dataset partitions.
- **preprocessing/** contains packet processing, burst construction, and graph generation procedures.
- **models/** contains the BurstWeave implementation, relation-aware graph learning, prototype classification, and auxiliary prediction components.
- **training/** contains model optimization procedures, loss functions, and client-balanced training.
- **distributed/** contains client-side inference, centralized model coordination, and result aggregation components.
- **evaluation/** contains scripts for classification, cross-client generalization, network robustness, and distributed system performance evaluation.
- **scripts/** provides entry points for training, evaluation, and experiment reproduction.
- **checkpoints/** stores trained model parameters.
- **results/** stores experimental outputs, evaluation metrics, and generated figures.

*Note: This is the planned repository layout. Directory and file names may be updated to match the final public implementation.*

---

## Dataset

The BurstWeave dataset consists of encrypted HTTPS traffic collected from visits to phishing, malware, and benign websites.

The dataset contains **67,492 website-visit traffic traces** collected from six independent computers between October 2025 and June 2026.

The dataset includes three categories:

| Category | Number of Visits |
|---|---:|
| Phishing | 15,641 |
| Malware | 9,918 |
| Benign | 41,933 |
| **Total** | **67,492** |

Each sample represents an individual website visit and preserves the chronological ordering of observed packets.

The packet-level features used by BurstWeave include:

- **Packet Direction:** Distinguishes upstream and downstream traffic.
- **Packet Size:** Represents the size of each retained packet.
- **Relative Packet Order:** Preserves the sequential structure of traffic exchanges.

Pure TCP acknowledgment packets with zero payload are removed during preprocessing. Explicit packet timestamps and inter-packet intervals are not used as model inputs.

Consecutive packets with identical transmission directions are grouped into bursts, which serve as the nodes of the subsequent multi-relational graph representation.

### Network Profiles

To evaluate robustness under different network conditions, the dataset includes a reference profile and four controlled network perturbation profiles.

| Profile | Description |
|---|---|
| P0 | Reference network profile without additional network-shaping rules. |
| P1 | Temporal jitter with delay variation within ±200 ms. |
| P2 | Packet loss with a configured loss rate of 5%. |
| P3 | Packet loss with a configured loss rate of 10%. |
| P4 | Mixed network profile combining P0–P3 at a ratio of 7:1:1:1. |

### Dataset Partitioning

The primary classification evaluation uses domain-grouped stratified splitting with an approximate 8:1:1 training, validation, and test ratio.

All visits belonging to the same registrable domain are assigned to the same partition to prevent domain-level data leakage. Client and network identifiers are retained for cross-client and network-robustness evaluation.

### Dataset Download

The dataset and download instructions will be provided in this repository upon public release.

**Dataset Download:** To be announced.

---

## Implementation Environment

The experiments are conducted using the following software and hardware environment:

- **Deep Learning Framework:** PyTorch 2.8.0
- **CUDA:** 12.8
- **GPU:** NVIDIA GeForce RTX 4090

For additional software dependencies and package versions, please refer to `requirements.txt`, which will be included in the public release.

---

## Experimental Evaluation

The experiments comprehensively evaluate BurstWeave in terms of classification effectiveness, cross-client generalization, network robustness, and distributed system performance.

### Classification Performance

BurstWeave is compared with 16 representative website-fingerprinting baselines adapted to the three-class website-threat classification task:

- AWF
- DF
- Var-CNN
- Tik-Tok
- TF
- Holmes
- BAPM
- TMWF
- ARES
- Oscar
- PBC-MWF
- RF
- NetCLR
- LASERBEAK
- Swallow
- CountMamba

Under the reference network profile, BurstWeave achieves an **Accuracy of 99.29%** and a **Macro-F1 of 98.74%**, tying for the highest Macro-F1 among the evaluated methods.

### Network Robustness

The robustness evaluation considers four controlled network perturbation profiles, including temporal jitter, different packet-loss rates, and mixed network conditions.

Across the four perturbed profiles, BurstWeave achieves:

- **Mean Macro-F1:** 97.84%
- **Worst-case Macro-F1:** 97.55%

Both results are the highest among the evaluated methods, exceeding the corresponding results of the strongest baseline by 2.73 and 7.31 percentage points, respectively.

### Cross-Client Generalization

Cross-client generalization is evaluated using a six-fold Leave-One-Client-Out (LOCO) protocol, in which each client is held out for testing while the remaining clients are used for training.

With client-balanced training, BurstWeave achieves:

- **Mean per-client Macro-F1:** 97.85%
- **Standard Deviation:** 0.60 percentage points
- **Pooled Out-of-Fold Macro-F1:** 98.54%

These results demonstrate consistent classification performance across heterogeneous collection clients.

### Distributed System Performance

The distributed monitoring architecture is evaluated in terms of communication overhead, computational resource consumption, throughput, and end-to-end latency.

Key results include:

- **Communication Volume:** Reduced by 95.18% compared with centralized execution.
- **Central-server CPU Utilization:** Reduced by 97.94%.
- **Cluster-wide CPU Utilization:** Decreased by only 1.54%, indicating that computation is primarily redistributed from the central server to client nodes.
- **Memory Consumption:** Total peak RSS across the server and clients reduced by 14.35%.
- **Throughput:** At an offered load of 60 visits/s under balanced workloads, distributed execution improves throughput by 34.50%.
- **P95 Latency:** Under the same balanced workload, distributed execution reduces P95 latency by 23.50%.

The results demonstrate the benefits of client-side parallel inference in reducing centralized processing overhead while maintaining overall system processing efficiency.

---

## Reproducing Experiments

The complete source code, dataset, configurations, and experiment scripts will be released to support reproducibility.

The reproduction materials will cover the following procedures:

1. **Dataset Preparation:** Downloading and preparing HTTPS traffic traces and dataset partitions.
2. **Traffic Preprocessing:** Packet filtering, feature encoding, burst construction, and multi-relational graph generation.
3. **Model Training:** Training BurstWeave with prototype-guided classification, auxiliary supervision, and client-balanced optimization.
4. **Classification Evaluation:** Comparing BurstWeave with representative baseline methods under the reference network profile.
5. **Network Robustness Evaluation:** Evaluating classification performance under temporal jitter, packet loss, and mixed network conditions.
6. **Cross-Client Evaluation:** Reproducing Leave-One-Client-Out experiments and client-balanced training comparisons.
7. **Distributed System Evaluation:** Deploying the monitoring architecture and measuring communication overhead, resource consumption, throughput, and end-to-end latency.

Detailed commands and experiment configurations will be added when the source code is publicly released.

---

## Citation

If you find this work useful, please cite our paper.

The complete BibTeX entry and publication information will be added after the manuscript's bibliographic details are finalized.

---

## Contact

For questions, comments, or issues related to BurstWeave, please open an issue in this repository.

We welcome feedback and discussions on encrypted-traffic classification, cross-client generalization, and distributed website-threat monitoring.