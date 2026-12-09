# Lightweight deep learning for IoT intrusion detection (CICIoT2023)

*A Lightweight Deep Learning-Based Intrusion Detection System for IoT Using Smart Feature Selection.*
Omer Kamal and Abubakar Yusuf, supervised by Dr. Raj Vikram.
B.Tech major project, C.V. Raman Global University, March 2026.

Case study with diagrams: <https://omer123tt.github.io/research/dl-ids/>

**In one line:** on CICIoT2023, five feature-selection methods vote 39 traffic features down to 15, and a compact 1D-CNN classifies 34 traffic classes with 90.72% accuracy and 89.42% weighted F1.

This project extends the [Springer paper](../paper-bot-iot/) to a harder dataset with 34 classes, and tests whether a small neural network can beat a linear model on the same compact features.

## Code status

The code is not published yet. A clean re-implementation is planned and will be added here. There is no code in this folder yet, and nothing here claims results from code that was not run.

## Workflow

```mermaid
flowchart TD
  D["CICIoT2023<br/>63 CSV files, 39 features, 34 classes"] --> R1["Stage I: cap each class at 200,000 samples"]
  R1 --> R2["Stage II: 70% benign, 30% attack<br/>attack families kept in proportion"]
  R2 --> P["Preprocessing<br/>cleaning, label encoding, normalisation, 70/15/15 split"]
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

## Data: two levels of imbalance

- **Dataset:** CICIoT2023, 63 CSV files, 39 numerical features, 34 classes (benign + 33 attack types). Not included here; it is public at <https://www.unb.ca/cic/datasets/iotdataset-2023.html>.
- **Working window:** 712,311 flows. DDoS 72.31%, DoS 17.20%, Mirai 5.57%, benign only 2.33% (16,577 flows). Web-based (320 flows, 0.04%) and brute force (204 flows, 0.03%) are tiny.
- Imbalance sits at two levels: between benign and attack, and inside the attacks, where a few flood types dominate.

## Rebalancing in two stages (real samples only, no synthetic data)

- **Stage I, class cap:** the full dataset has 45,084,957 flows. Each class was capped at 200,000 samples, giving a planned working set of 4,431,023 without dropping rare classes.
- **Stage II, 70:30:** rebuilt so benign traffic is 70% and attacks 30%, with the attack families in their original proportions. Benign went from 2.33% to 70%; attacks from 97.67% to 30%.

Final set, 1,501,961 flows:

| Family | Flows | Share |
|---|---|---|
| Benign | 1,051,373 | 70.00% |
| DDoS | 333,428 | 22.20% |
| DoS | 79,388 | 5.29% |
| Mirai | 25,845 | 1.72% |
| Spoofing | 4,776 | 0.32% |
| Other | 3,665 | 0.24% |
| Recon | 3,112 | 0.21% |
| Web-based | 246 | 0.02% |
| Brute force | 128 | 0.01% |

Preparation: cleaning and outlier handling, label encoding of the 34 classes, normalisation of the numeric features, then a stratified 70 / 15 / 15 split that keeps class proportions.

## Feature selection: three layers, five methods

1. **Filter:** mutual information and ANOVA F-score in one score: MI + ANOVA − redundancy penalty − sparsity penalty (sparsity = share of zero values).
2. **Embedded:** Random Forest importance and L1-regularised Logistic Regression. Features supported by both the filter and the embedded rankings form a pool of 22 candidates.
3. **Metaheuristic search** over the 22 candidates: PSO, ACO and GWO, each scoring subsets by validation macro F1 (not accuracy, which hides weak minority classes).

**Final vote:** each method contributes its Top-15. The vote count is how many methods chose a feature; the weighted Borda score is the sum of (15 − rank + 1) across methods, so a high rank counts more. The final 15 are the top 15 by Borda score.

Chosen by all five methods:

| Feature | Borda score |
|---|---|
| Header Length | 72 |
| Time To Live | 51 |
| Max | 44 |
| ack flag number | 42 |
| UDP | 38 |

Other key selected features: Tot sum, ack count, Number, Rate, IAT.

What the features catch:

| Feature | Group | What it catches |
|---|---|---|
| Header Length | Structure | crafted, abnormal packets |
| Tot sum | Volume | floods and bursts |
| ack count | TCP behaviour | abnormal acknowledgments |
| Number | Flow dynamics | packet density per flow |
| Rate | Timing | aggressive high-rate traffic |
| ack flag number | TCP flags | abnormal TCP control |
| IAT | Timing | attack pacing and burst timing |
| Time To Live | Protocol field | spoofing, bot-like regularity |
| Max | Packet size | large payloads, amplification |
| UDP | Protocol | connectionless floods |

## Models

All three on the same 15 features, trained on Google Colab (GPU when available):

- **Logistic Regression:** the baseline carried over from the paper.
- **MLP:** a fully connected network that learns non-linear combinations.
- **1D-CNN:** treats the 15 features as a short sequence; small convolution kernels learn local combinations of neighbouring features, then dense layers classify the 34 classes. Its internal embeddings were also visualised with t-SNE.

## Results

Test set:

| Model | Accuracy | Macro F1 | Weighted F1 | Train (s) | Inference (s) |
|---|---|---|---|---|---|
| **1D-CNN** | **90.72** | **41.44** | **89.42** | 168.46 | 1.26 |
| MLP | 90.33 | 39.01 | 88.22 | 142.33 | 1.25 |
| Logistic Regression | 88.67 | 33.86 | 86.73 | 229.49 | **0.07** |

Each step from Logistic Regression to MLP to 1D-CNN improves all three scores, so the gain comes from the model as well as the features.

1D-CNN on the original vs the rebalanced data:

| Metric | Original | Rebalanced |
|---|---|---|
| Accuracy | 77.30 | 90.72 |
| Weighted F1 | 74.90 | 89.42 |
| Macro F1 | 51.32 | 41.44 |

t-SNE (qualitative only): the 15 selected features keep a clearer class structure than all 39, and the CNN's learned embeddings separate classes further.

## Honest reading

- Macro F1 is about 41%: the model is strong on the large classes (benign, big floods) and weak on many small attack types. Accuracy and weighted F1 look good because the large classes dominate.
- Macro F1 fell after rebalancing. The report's reading: the rebalanced test set exposes harder distinctions between attack classes. It also means rebalancing alone does not fix minority classes.
- Logistic Regression is by far the fastest at inference (0.07 s vs 1.26 s on the same test set), so the CNN buys accuracy with speed.

## Next steps

- Target the minority classes: class-weighted loss, focal loss, or hierarchical detection (family first, then attack type).
- Report per-class recall and a confusion matrix for the small classes.
- Measure model size and per-flow latency on an edge-class device, not only Colab.
- Cross-dataset check against Bot-IoT from the [paper](../paper-bot-iot/).

Previous: [the Springer paper on Bot-IoT](../paper-bot-iot/)
