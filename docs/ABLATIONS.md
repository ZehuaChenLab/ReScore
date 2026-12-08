# Ablation Studies

Values below are transcribed from the author-confirmed manuscript; no new runs are introduced. B4 denotes BLEU-4, C denotes CIDEr, and SM is the arithmetic mean of BLEU-4, METEOR, ROUGE-L, and CIDEr.

## Module configurations

| Setting | DAE | SAA | CSM | LEVIR-CC B4 | LEVIR-CC CIDEr | LEVIR-CC SM | WHU-CDC B4 | WHU-CDC CIDEr | WHU-CDC SM |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Baseline | — | — | — | 63.31 | 128.27 | 74.90 | 73.55 | 153.74 | 88.45 |
| w/ DAE | ✓ | — | — | 63.67 | 134.10 | 78.09 | 76.55 | 157.10 | 90.70 |
| w/ SAA | — | ✓ | — | 63.30 | 134.20 | 77.41 | 75.22 | 156.90 | 90.23 |
| w/ CSM | — | — | ✓ | 63.85 | 131.00 | 76.01 | 74.10 | 154.00 | 88.88 |
| w/ DAE, SAA | ✓ | ✓ | — | 64.75 | 137.80 | 79.31 | 74.42 | 158.00 | 90.30 |
| w/ DAE, CSM | ✓ | — | ✓ | 65.45 | 137.50 | 79.24 | 77.10 | 159.50 | 92.30 |
| w/ SAA, CSM | — | ✓ | ✓ | 64.81 | 136.22 | 79.02 | 75.83 | 157.89 | 90.85 |
| Full | ✓ | ✓ | ✓ | 65.67 | 139.12 | 80.27 | 77.40 | 160.28 | 92.66 |

## Fusion resolution

| Resolution | LEVIR-CC B4 | LEVIR-CC CIDEr | LEVIR-CC SM | WHU-CDC B4 | WHU-CDC CIDEr | WHU-CDC SM |
| --- | --- | --- | --- | --- | --- | --- |
| 64 × 64 | 65.02 | 137.62 | 79.42 | 75.93 | 158.46 | 91.49 |
| 32 × 32 | 65.21 | 138.21 | 79.69 | 76.14 | 158.87 | 91.74 |
| 16 × 16 | 65.67 | 139.12 | 80.27 | 77.40 | 160.28 | 92.66 |
| 8 × 8 | 64.58 | 136.93 | 79.00 | 75.41 | 157.55 | 90.91 |

## Discrepancy measures in CSM

| Measure | LEVIR-CC B4 | LEVIR-CC CIDEr | LEVIR-CC SM | WHU-CDC B4 | WHU-CDC CIDEr | WHU-CDC SM |
| --- | --- | --- | --- | --- | --- | --- |
| L2 only | 65.12 | 138.25 | 79.70 | 76.20 | 158.80 | 91.78 |
| Cosine only | 65.05 | 138.05 | 79.60 | 76.10 | 158.50 | 91.64 |
| L2 + Cosine | 65.67 | 139.12 | 80.27 | 77.40 | 160.28 | 92.66 |

## CSM selection threshold

| tau | BLEU-4 | CIDEr | SM | Mean K | Retained (%) |
| --- | --- | --- | --- | --- | --- |
| 0.50 | 64.85 | 138.03 | 79.46 | 92.07 | 35.96 |
| 0.60 | 65.12 | 138.45 | 79.75 | 115.35 | 45.06 |
| 0.70 | 65.40 | 138.78 | 80.02 | 140.77 | 54.99 |
| 0.80 | 65.67 | 139.12 | 80.27 | 168.99 | 66.01 |
| 0.90 | 65.58 | 138.92 | 80.16 | 201.90 | 78.87 |
| 0.95 | 65.60 | 138.88 | 80.16 | 221.96 | 86.70 |

The selection-threshold sweep varies only tau at inference using one fixed LEVIR-CC checkpoint. Mean K excludes the pooled background token; retained percentage equals 100 × Mean K / 256. Other experiment controls should be checked against the original run records before making causal comparisons.
