# ReScore

**ReScore: A Change Captioning Method for Remote Sensing via Feature Refinement and Score Matching**

Dongkun Liu<sup>1</sup>, Lianghao Xu<sup>1</sup>, Zhilin Qu<sup>2</sup>, and Zehua Chen<sup>1</sup>  
<sup>1</sup> College of Artificial Intelligence, Taiyuan University of Technology  
<sup>2</sup> School of Computer Science, East China Normal University  
Zhilin Qu: 52305901018@stu.ecnu.edu.cn

[Project repository](https://github.com/ZehuaChenLab/ReScore)

ReScore combines Detail–Semantic Feature Refinement (DSFR) and Change Score Matching (CSM) for remote sensing image change captioning. DSFR refines local details and multi-scale semantic context. CSM scores corresponding bi-temporal tokens, selects change evidence, and pools the remaining tokens into background context.

## Overview

![ReScore architecture](assets/images/overview.png)

The temporal branches processing input images I1 and I2 share the encoder, adapters, and DSFR parameters.

## Motivation diagram

![Motivation diagram](assets/images/motivation.png)

The diagram illustrates Euclidean-distance, cosine-distance, and signed-difference cues. It is a conceptual illustration of candidate change evidence.

## Method

### DSFR

![DSFR](assets/images/dsfr.png)

DSFR consists of detail-aware enhancement (DAE) and semantic-aware aggregation (SAA).

### CSM

![CSM](assets/images/csm.png)

The two distance maps are normalized separately before an MLP and sigmoid produce token scores. CSM ranks the scores, chooses tokens by cumulative-score coverage, restores their spatial order, and pools the complementary weighted tokens into one background token. Here, Score Matching refers to discrepancy scoring between corresponding temporal tokens.

## Main results

SACNet results follow the protocol reported in its paper; the remaining results follow the manuscript's experiment records. These reported protocols should be considered when interpreting comparisons. Reference numbers below match the manuscript; see [references.bib](docs/references.bib). SM is the mean of BLEU-4, METEOR, ROUGE-L, and CIDEr. Scores use a ×100 scale.

### LEVIR-CC

| Method | BLEU-4 | METEOR | ROUGE-L | CIDEr | SM |
| --- | --- | --- | --- | --- | --- |
| Chg2Cap (2023) [2] | 56.24 | 37.45 | 70.55 | 124.86 | 72.28 |
| RSCaMa (2024) [3] | 63.67 | 39.72 | 74.87 | 136.58 | 78.71 |
| SEN (2024) [4] | 63.30 | 38.72 | 73.43 | 132.30 | 76.94 |
| MaskapproxNet (2024) [12] | 64.32 | 39.91 | 75.47 | 137.83 | 79.38 |
| SAGE-CC (2025) [5] | 65.50 | 39.92 | 74.77 | 137.50 | 79.42 |
| SACNet (2026) [7] | 65.57 | 40.30 | 75.68 | 138.34 | 79.97 |
| ReScore (Ours) | 65.67 | 40.41 | 75.88 | 139.12 | 80.27 |

### WHU-CDC

| Method | BLEU-4 | METEOR | ROUGE-L | CIDEr | SM |
| --- | --- | --- | --- | --- | --- |
| Chg2Cap (2023) [2] | 70.43 | 46.65 | 79.87 | 151.74 | 87.17 |
| RSCaMa (2024) [3] | 76.55 | 47.94 | 81.19 | 153.48 | 89.79 |
| SEN (2024) [4] | 75.22 | 47.62 | 81.17 | 153.74 | 89.44 |
| MaskapproxNet (2024) [12] | 67.73 | 43.89 | 75.41 | 135.31 | 80.59 |
| SAGE-CC (2025) [5] | 74.42 | 47.89 | 80.90 | 156.21 | 89.86 |
| SACNet (2026) [7] | 77.30 | 49.51 | 83.43 | 160.09 | 92.58 |
| ReScore (Ours) | 77.40 | 49.53 | 83.41 | 160.28 | 92.66 |

Machine-readable tables are provided in [results/](results/).

## Qualitative results

Columns show T1, T2, and the CSM score map. Colors encode relative token scores. Crosses mark tokens that are not retained individually; their features still contribute through the pooled background token.

### Example 1

![Qualitative example 1](assets/images/qualitative-example-1.png)

- **Reference:** many plants are removed and a line of houses are arranged on the right.
- **Baseline:** some houses are built along the road.
- **ReScore:** some plants are removed and a road with villas built along appears in the right.

### Example 2

![Qualitative example 2](assets/images/qualitative-example-2.png)

- **Reference:** buildings are built on the edge of the scene.
- **Baseline:** a road is built on the bareland.
- **ReScore:** two houses are built on the edge of the bare land.

The captions above reproduce the manuscript outputs verbatim.

## Ablation studies

[Module and design-choice tables](docs/ABLATIONS.md) follow the order: module configurations, fusion resolution, discrepancy measures, and selection threshold.

### DSFR feature responses

![DSFR feature responses](assets/images/dsfr-feature-responses.png)

The upper and lower pairs are from LEVIR-CC and WHU-CDC, respectively. Each pair contains T1 and T2. Columns show RGB inputs, E1–E4, the DAE and SAA variants, and complete DSFR. All response overlays use the same visualization procedure. These are DSFR feature responses, not CSM score maps or ground-truth change masks; the cases differ from the qualitative examples above.

## Acknowledgment

This work was supported by the Shanxi Province Science and Technology Major Special Project (Top Solver Project) under Grant No. 202201100401017.

## Contents of this review package

- `README.md`: editable project-page draft.
- `assets/images/`: web-display PNGs generated from the manuscript figures.
- `assets/pdf/`: original vector/PDF figures.
- `results/`: the five manuscript tables as CSV files.
- `docs/ABLATIONS.md`: editable ablation tables and protocol notes.
- `docs/references.bib`: manuscript references.

This package contains project-page materials for author review. Training code, datasets, and checkpoints are not included.
