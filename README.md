# Lightweight intrusion detection for IoT

Two connected research works on one question: **how few traffic features does an intrusion detector need, and how small can the model be, while still catching attacks on IoT networks?**

| | [Springer paper](paper-bot-iot/) | [B.Tech major project](dl-ciciot2023/) |
|---|---|---|
| Dataset | Bot-IoT (UNSW 2018) | CICIoT2023 |
| Classes | 2: normal or attack | 34: benign + 33 attack types |
| Features kept | 10 of 35 | 15 of 39 |
| Feature selection | Random Forest, ACO, GWO; a feature is kept if at least 2 of 3 choose it | Five methods (filter, embedded, PSO, ACO, GWO) combined by a weighted Borda vote |
| Main model | Logistic Regression (SAGA solver, L2) | 1D-CNN, compared with Logistic Regression and an MLP |
| Accuracy | 99.89% | 90.72% |
| Macro F1 | 93.45% | 41.44% |
| Case study | [omer123tt.github.io/research/iot-ids](https://omer123tt.github.io/research/iot-ids/) | [omer123tt.github.io/research/dl-ids](https://omer123tt.github.io/research/dl-ids/) |

The B.Tech project **extends** the paper: same goal, a harder and more recent dataset with many more attack types, and lightweight deep learning models next to the linear baseline. The two sets of numbers come from different datasets and class counts, so they are not a head-to-head comparison.

## Code status

The paper's original experiment notebooks were lost, and the B.Tech project's code is not published yet, so this repository does not contain code yet. A clean re-implementation is planned. Until then, this repository documents the methods and the reported results. It does not include any code that was not actually run for these results.

No datasets are included. Both are public:

- Bot-IoT: <https://research.unsw.edu.au/projects/bot-iot-dataset>
- CICIoT2023: <https://www.unb.ca/cic/datasets/iotdataset-2023.html>

---

## 1. Springer paper: smart feature selection on Bot-IoT

*A Lightweight and Adaptive Intrusion Detection Framework for IoT Using Smart Feature Selection.*
Omer Kamal, Raj Vikram, Mhamad Bakro (corresponding author), Hussein Dawod. IC2NS² 2026, Springer Lecture Notes in Networks and Systems, in press.

```mermaid
flowchart TD
  A["Bot-IoT (UNSW 2018)<br/>rebuilt as 1 attack per 100 normal flows"] --> B["Preprocessing<br/>cleaning, ordinal encoding, z-score scaling"]
  B --> F["Filter and embedded ranking<br/>35 → 13 → 12 features"]
  F --> RF["Random Forest"]
  F --> ACO["Ant Colony Optimization"]
  F --> GWO["Grey Wolf Optimizer"]
  RF --> V{"Consensus vote<br/>kept by at least 2 of 3<br/>Top-10 features"}
  ACO --> V
  GWO --> V
  V --> M["Logistic Regression<br/>SAGA solver, L2 penalty"]
  M --> O(["Normal / Attack"])
```

Results on the 1:100 test set (80,800 flows), all models on the same 10 features, CPU only:

| Model | Accuracy | Macro F1 | Precision | Recall | ROC-AUC | PR-AUC |
|---|---|---|---|---|---|---|
| **Logistic Regression (SAGA-L2)** | **99.89** | **93.45** | 100.00 | 76.92 | 99.93 | 99.56 |
| LightGBM | 99.41 | 90.32 | 99.81 | 81.24 | 99.78 | 98.93 |
| Random Forest | 99.28 | 89.55 | 99.70 | 78.40 | 99.69 | 98.70 |

| Model | Train (s) | Size (MB) | Inference (ms per 1,000 flows) |
|---|---|---|---|
| **Logistic Regression** | 10.0 | **0.50** | **0.087** |
| LightGBM | 3.14 | 30.46 | 0.124 |
| Random Forest | 48.10 | 9.84 | 0.327 |

Details, limitations and next steps: [paper-bot-iot/](paper-bot-iot/)

### Citation

```bibtex
@inproceedings{kamal2026lightweight,
  title     = {{A Lightweight and Adaptive Intrusion Detection Framework for IoT Using Smart Feature Selection}},
  author    = {Kamal, Omer and Vikram, Raj and Bakro, Mhamad and Dawod, Hussein},
  booktitle = {IC2NS$^2$ 2026},
  series    = {Lecture Notes in Networks and Systems},
  publisher = {Springer},
  year      = {2026},
  note      = {In press}
}
```

The DOI will be added once the volume is published.

---

## 2. B.Tech major project: lightweight deep learning on CICIoT2023

*A Lightweight Deep Learning-Based Intrusion Detection System for IoT Using Smart Feature Selection.*
Omer Kamal and Abubakar Yusuf, supervised by Dr. Raj Vikram. B.Tech major project, C.V. Raman Global University, March 2026.

```mermaid
flowchart TD
  D["CICIoT2023<br/>39 features, 34 classes"] --> R["Two-stage rebalancing<br/>cap each class at 200,000, then 70% benign : 30% attack"]
  R --> P["Preprocessing<br/>cleaning, label encoding, normalisation, 70/15/15 split"]
  P --> FI["Filter<br/>mutual information + ANOVA"]
  P --> EM["Embedded<br/>Random Forest + L1 Logistic Regression"]
  FI --> C["Pool of 22 candidate features"]
  EM --> C
  C --> PSO["PSO"]
  C --> ACO["ACO"]
  C --> GWO["GWO"]
  FI --> B{"Weighted Borda vote<br/>Top-15 features"}
  EM --> B
  PSO --> B
  ACO --> B
  GWO --> B
  B --> LR["Logistic Regression"]
  B --> MLP["MLP"]
  B --> CNN["1D-CNN"]
  LR --> O(["34 traffic classes"])
  MLP --> O
  CNN --> O
```

Results on the test set, all models on the same 15 features:

| Model | Accuracy | Macro F1 | Weighted F1 | Train (s) | Inference (s) |
|---|---|---|---|---|---|
| **1D-CNN** | **90.72** | **41.44** | **89.42** | 168.46 | 1.26 |
| MLP | 90.33 | 39.01 | 88.22 | 142.33 | 1.25 |
| Logistic Regression | 88.67 | 33.86 | 86.73 | 229.49 | **0.07** |

Macro F1 near 41% is the honest headline: the model is strong on the large classes and weak on many small attack types. Details: [dl-ciciot2023/](dl-ciciot2023/)

---

## People

- **Omer Kamal**: first author of the paper; co-author of the B.Tech project.
- **Dr. Raj Vikram**: co-author of the paper; supervisor of the B.Tech project.
- **Mhamad Bakro**: co-author and corresponding author of the paper.
- **Hussein Dawod**: co-author of the paper.
- **Abubakar Yusuf**: co-author of the B.Tech project.

The text in this repository is written for it. It does not reproduce the paper's or the report's text or figures.
