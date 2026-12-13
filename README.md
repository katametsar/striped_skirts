# Computational analysis of Estonian striped skirt patterns

Research workflow developed at the **Estonian National Museum (ERM)** by **Kata Maria Metsar** (computational analysis) in collaboration with **Tiina Kull** (historical-textile research and interpretation).

The project compares digitised Estonian striped folk-skirt textiles with historical **Norwich callimanco** fabric samples. **A high image-similarity score is not evidence of a shared historical origin.** Historical interpretation requires textile expertise, dating, provenance and other sources.

## Status — two generations of analysis

- **Original workflow (available in this repository):** [Triibuanalyys.ipynb](Triibuanalyys.ipynb) and [triibuanalyys.py](triibuanalyys.py), with colour analysis, stripe measurements, ResNet50 image embeddings and visual searches.
- **Later Estonia–England v2 workflow:** additionally tests **local stripe-profile matching** (*triibuprofiil*) that searches for a matching stripe segment even when two images have different crop positions, scales or reversed stripe directions. The original and revised methods are compared side by side.
- The **cleaned v2 notebook** is available at [notebooks/eesti_inglise_vordlus_v2.ipynb](notebooks/eesti_inglise_vordlus_v2.ipynb), and derived tables are deposited in [results/](results/). The original workflow remains available separately.

The v2 comparison used **690 Estonian image samples** and **3,246 English image samples**. These are counts of the working image samples, not necessarily distinct objects. The v2 results file contains **6,900 ranked rows**: five English matches for each Estonian sample with each of two methods (690 × 5 × 2). A separate ten-row summary presents ten high-scoring Estonia–England pairs with non-repeated images. These are computational candidates, not historically verified links.

## Research question

Can methods for comparing colours, relative stripe widths, stripe rhythm and deep visual image features support the discovery of potentially relevant similarities between digitised museum textile collections?

## Data and access

- **Estonian material:** museum records and photographs accessible at [MuIS](https://www.muis.ee). Images were downloaded individually and manually prepared.
- **English material:** photographs of historical Norwich textile samples in surviving factory dispatch/sample books, identified through textile research. These photographs were also collected individually.
- Photographs are JPG/PNG. Researchers crop, rotate and standardise them before comparison.
- **Source photographs are not included in this repository.** Permission to redistribute the English photographs has not been obtained. Publicly viewable images are not automatically licensed for redistribution.
- Derived feature indices (`.joblib`) may be large and are not deposited here; do not load untrusted serialized Python objects.

See [DATA_ACCESS.md](DATA_ACCESS.md) for rights, provenance and access limitations.

## Methods at a glance

1. Select and manually standardise relevant stripe-image crops.
2. Extract colour characteristics, stripe widths and stripe profiles.
3. Extract ResNet50 visual features.
4. Calculate and rank image similarities; compare weighting and profile-matching methods.
5. Present best-match candidates to the researcher for review.
6. Interpret candidates using historical and ethnological sources; **do not infer provenance solely from the ranking**.

For the known v2 procedure and its limitations, see [METHODS_V2.md](METHODS_V2.md).

## Repository contents

| File | Purpose |
| --- | --- |
| `Triibuanalyys.ipynb` | Earlier full analysis and exploratory workflow |
| `triibuanalyys.py` | Earlier Python implementation |
| `requirements.txt` | Python dependency list for earlier workflow |
| `notebooks/eesti_inglise_vordlus_v2.ipynb` | Later v2 notebook, with stored execution outputs removed |
| `results/results_estonia_england_v2.csv` | 6,900 ranked top-5 comparisons, with personal Drive paths removed |
| `results/global_top10_estonia_england_v2.csv` | Ten non-repeated high-scoring Estonia–England pairs |
| `METHODS_V2.md` | Documented comparison between original and revised v2 methods |
| `DATA_ACCESS.md` | Image access and reuse-rights notes |
| `REPRODUCIBILITY.md` | Execution prerequisites, missing files and limits |
| `.gitignore` | Avoids accidentally adding data, cache and serialized model files |

## Reproducing the work

The repository is **not yet a fully self-contained, independently executable research package**. Some stages depend on manually curated images, Google Drive folders, saved feature indices and model weights. See [REPRODUCIBILITY.md](REPRODUCIBILITY.md). Do not assume the documented sample counts prove the entire analysis can be run from this repository alone.

## Research documentation

[HUMAL — Pattern analysis of striped skirts](https://www.etkad.ee/en/humal/toovood/triibuseelikute-mustrianaluus/).

## Rights and citation

The original README indicated **CC BY 4.0**, but that statement should not be read as a licence for the source images, third-party textile photographs or independently rights-controlled materials. Please review rights for each reused component; see [DATA_ACCESS.md](DATA_ACCESS.md). Source-code licensing should be clarified separately before describing the code as CC BY licensed.
