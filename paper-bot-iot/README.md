# Smart feature selection for IoT intrusion detection (Bot-IoT)

*A Lightweight and Adaptive Intrusion Detection Framework for IoT Using Smart Feature Selection.*
Omer Kamal, Raj Vikram, Mhamad Bakro (corresponding author), Hussein Dawod.
IC2NS² 2026, Springer Lecture Notes in Networks and Systems, **in press**.

Case study with diagrams: <https://omer123tt.github.io/research/iot-ids/>

**In one line:** a Logistic Regression detector reads only 10 traffic features, chosen where Random Forest, Ant Colony Optimization and Grey Wolf Optimizer agree, and classifies IoT traffic at 0.087 ms per 1,000 flows.

## Code status

The original experiment notebooks were lost. A clean re-implementation is planned and will be added here. There is no code in this folder yet, and nothing here claims results from code that was not run.

## Workflow

```mermaid
flowchart TD
  A["Bot-IoT (UNSW 2018)<br/>rebuilt as 1 attack per 100 normal flows"] --> B["Preprocessing<br/>cleaning, ordinal encoding, z-score scaling"]
  B --> F["Filter: chi-square, mutual information, ANOVA F-test<br/>35 → 13 features"]
  F --> E["Embedded: L1 Logistic Regression, Random Forest importance<br/>13 → 12 features"]
  E --> RF["Random Forest"]
  E --> ACO["Ant Colony Optimization"]
  E --> GWO["Grey Wolf Optimizer"]
  RF --> V{"Consensus vote<br/>kept by at least 2 of 3<br/>Top-10 features"}
  ACO --> V
  GWO --> V
  V --> M["Logistic Regression<br/>SAGA solver, L2 penalty"]
  M --> O(["Normal / Attack"])
```

## Data

- **Dataset:** UNSW IoT Botnet 2018 (Bot-IoT), about 17.5 GB and more than 72 million flow records. Not included here; it is public at <https://research.unsw.edu.au/projects/bot-iot-dataset>.
- **The trap:** the dataset is almost all attacks (DDoS, DoS, reconnaissance). Only 7,550 benign flows were in the window used. On the original 1:400 data a model can label everything as an attack: accuracy looks like 99.9%, but ROC-AUC is 50%, so it learned nothing useful.
- **Rebalancing to 1:100:** benign flows were expanded to 400,000 with bootstrap resampling plus small Gaussian jitter N(0, 0.01) on scaled features. Attacks were downsampled to 4,000 in their original proportions (DoS 2,745, DDoS 1,213, reconnaissance 42). Total: 404,000 flows.
- **Split:** stratified 70 / 10 / 20 (train / validation / test), with the 1:100 ratio kept in every part.

## Preparation

- Removed incomplete, illogical and duplicated flows (invalid timestamps, negative durations); filtered outliers with the IQR rule.
- Processed in chunks of 200k–300k rows to fit in 12 GB of RAM on Google Colab.
- Ordinal encoding for `proto`, `flgs`, `state`, `subcategory` (instead of one-hot) to keep the search space small for the swarm methods.
- Z-score and robust scaling for wide-range values (`bytes`, `pkts`, `dur`, `rate`).
- Four engineered features: `payload_ratio`, `byte_rate`, `sum`, `min`.

## Feature selection

| Stage | Methods | Features |
|---|---|---|
| Start | all features | 35 |
| Filter | chi-square, mutual information, ANOVA F-test | 13 |
| Embedded | L1-regularised Logistic Regression, Random Forest importance | 12 |
| Consensus | kept if at least 2 of Random Forest, ACO and GWO choose it | 10 |

- **ACO:** ants build feature subsets, guided by pheromone on good choices and by how useful each feature looks on its own.
- **GWO:** candidate solutions follow the three best "wolves" (alpha, beta, delta) toward a compact subset.
- PSO was also tried but was unstable on the ordinal-encoded space, so it was left out of the final method.

**Top-10 features:** `dpkts`, `spkts`, `proto`, `dur`, `byte_rate`, `flgs`, `dbytes`, `sbytes`, `sum`, `min`.
`dpkts`, `spkts`, `proto` and `sum` were chosen by every method tested.

Why a vote: no single selector is reliable on its own. Requiring two votes filters out features that only one method happened to like.

## Model

Logistic Regression with the SAGA solver and an L2 penalty, on the 10 features. Compared on the same features with LightGBM and Random Forest. Hardware: Google Colab Pro, CPU only, 12 GB RAM, no GPU, to match edge constraints.

## Results

1:100 test set, 80,800 flows.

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

Logistic Regression's real win is efficiency: the smallest model and the fastest inference. LightGBM trains faster.

The paper also reports a multi-class test (normal, DoS, DDoS, reconnaissance) on a balanced 7K subset with near-perfect separation, and an ablation with 3, 5, 7 and 10 features: 7 and 10 give the same accuracy, and 10 trains fastest.

## Limitations

- Bot-IoT has very little normal traffic and only three attack families, so the benign class had to be rebuilt with bootstrap resampling. That limits how far the results generalise.
- One testbed only: no cross-device or cross-time validation yet.
- Hyperparameters were set by hand, not by a systematic search.
- Attack recall is 76.92%. Precision is perfect (no false alarms), but about one in four attacks in the test set was missed. Accuracy is high mainly because 99% of the test traffic is normal.

## What I would do differently

- Split the original normal flows into train and test before bootstrapping, so no resampled copy of a test flow is seen in training.
- Tune the decision threshold for attack recall, and report per-class recall next to accuracy.
- Validate on a second dataset (for example CICIoT2023, used in the [B.Tech project](../dl-ciciot2023/)) and on traffic from a different time window.

## Citation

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

Next: [the deep learning extension on CICIoT2023](../dl-ciciot2023/)
