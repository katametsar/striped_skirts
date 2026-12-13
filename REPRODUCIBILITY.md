# Reproducibility and deposit checklist

The project code, cleaned v2 notebook and ranked output CSVs can be inspected, but the repository **does not contain the source image corpora or all feature indices needed to rerun the v2 comparison**.

## Dependencies

- Python, Jupyter / Google Colab
- NumPy, pandas, matplotlib, scikit-learn, SciPy, Pillow, OpenCV, PyTorch, torchvision
- `joblib` for precomputed feature indices; should be included when finalizing v2 requirements
- A ResNet50 pretrained model may require a separate weight download and suitable computing resources

The older `requirements.txt` is an unpinned exploratory dependency list, **not an exact environment lockfile**.

## Required inputs (not publicly bundled)

- Authorized JPG/PNG image crops from both collections.
- Organized folders corresponding to `Eesti_10`, `Eesti_20`, `Inglismaa9`, `Inglismaa_20`.
- Precomputed Estonian feature indices for 10 cm and 20 cm crops, or the preceding index-generation procedure.
- The v2 comparison notebook is supplied in `notebooks/`, but its configured data and index locations must be updated for each environment.
- Optional output folders for CSV reports and visualization.

The supplied v2 notebook defines paths under `/content/drive/MyDrive/Kangad` and `/content/drive/MyDrive/Masinõpe_tulemused`. These need editing for another user's environment. **Do not commit personal Drive paths in exported CSVs.**

## Before a fully reproducible release

1. The v2 notebook has been added with execution outputs removed; check remaining code paths and make them configurable.
2. Replace hard-coded Drive paths with a documented user configuration.
3. Verify that every upstream index-generating stage is available and the same feature schemas are used.
4. Pin a working environment and explain model-weight provenance.
5. Run the notebook end-to-end on an authorized sample dataset.
6. Derived CSV result tables have been deposited without the local Drive path column. Review source identifiers and permissions before redistribution beyond this repository; add only licensed example images.
7. Document the expected row counts and a checksum or reproducibility test.
8. Keep historical conclusions separate from algorithmic similarity scores.

Python `joblib` files use pickle-based serialization; never load them from untrusted sources.
