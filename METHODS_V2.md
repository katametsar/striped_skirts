# Estonia–England comparison v2: method note

This document describes the inspected project notebook `eesti_inglise_vordlus_v2-2.ipynb` and corresponding output tables supplied by the researcher. The cleaned notebook is deposited at [notebooks/eesti_inglise_vordlus_v2.ipynb](notebooks/eesti_inglise_vordlus_v2.ipynb). The exported outputs are provided at [results/](results/).

## Research design

Two comparison methods were applied to **690 Estonian textile-image samples** using a reference of **3,246 English textile-image samples**. For each Estonian sample the notebook outputs the five best English matches for each method.

- `old_width`: earlier method combining ResNet50 visual similarity, colour similarity and stripe-width/ratio information.
- `new_local_profile`: revised method combining broader visual/colour cues with a *locally aligned stripe profile*. The local profile routine compares potentially shifted fragments and reversed directions so that differences in crop position do not force unrelated stripe boundaries to align.

The notebook preprocesses image samples, uses a pretrained ResNet50 to calculate embeddings, calculates palette and stripe descriptors, builds or loads saved feature indices, ranks candidate matches and exports CSV results. For efficiency the revised method applies its expensive stripe-profile checks to a preselected shortlist, not all 690 × 3,246 pairs at full detail.

## Interpreting output scores

Scores are **ranking measures**, not probabilities of common provenance. Their interpretation depends on the method and normalization. Scores from different methods should not be treated as directly interchangeable without evaluation. A high ResNet50 score with a lower stripe-profile score is not a verified historical match.

## Output tables supplied with the later analysis

- `results/results_estonia_england_v2.csv`: **6,900 rows**, with `estonian_fabric`, `estonian_size`, `method`, `rank`, `english_fabric`, `english_size`, `score`, `cnn`, `color`, `ratio`. The two methods each contribute 3,450 rows (690 × top 5). The supplied original included an `english_dir` local Google Drive path column; **that column has been removed in the public copy**.
- `results/global_top10_estonia_england_v2.csv`: **10 rows**, representing the highest-scoring unique-pair visual examples (individual images are not repeated). Columns include overall score, CNN, colour and profile scores.
- The notebook also specifies `summary_estonia_england_v2.csv` as an output. It was not among the files reviewed and should not be claimed as deposited.
- A separate older pair of results files (`tulemused_sarnasus_v2.csv` and `tulemused_vaikesed_pildid.csv`) each contains 3,450 rows but represents different prior scoring approaches. They should not be merged into the v2 outputs without a method-level reconciliation.

## What remains to be verified

- Whether all stages of the v2 notebook complete from a clean environment with suitable authorized input photos and feature indices.
- Whether its saved outputs reflect the exact final execution and model versions.
- Whether the newer and older rankings have been assessed by a textile researcher; ranked candidates are not historical conclusions.

**Terminology:** Estonian *triibuprofiil* = English *stripe profile*.
