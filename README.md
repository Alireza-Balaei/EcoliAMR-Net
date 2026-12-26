![EcoliAMR-Net banner](assets/ecoliamr-net-cyberpunk-v2.png)

# EcoliAMR-Net

> **NOT FOR CLINICAL USE.** Research proof-of-concept only. Do not use for diagnosis, treatment, or antimicrobial stewardship decisions. Use certified susceptibility testing (CLSI/EUCAST methods).

## What this is
A trained **PyTorch** model that predicts antimicrobial resistance (AMR) phenotypes of *Escherichia coli* across **22 antibiotics** from genome-derived features, released as **trained model + evaluation results only**.

Per the owner's decision, **source code is not published** in this repository. Raw genomes, raw data, and CARD database files are also not published. This makes the work **not reproducible from this repo alone** — stated plainly so nobody is misled.

**Download the trained model:** [Release v2.1](https://github.com/Alireza-Balaei/EcoliAMR-Net/releases/tag/v2.1) — asset `best_model.pt` (78.1 MB).

| Item | Value |
|---|---|
| Project | EcoliAMR_Project_v2 (v2.1 evaluation) |
| Organism | *Escherichia coli* (taxid 562, owner-stated) |
| Genomes in config | 300 |
| Data sources (owner-stated) | PATRIC / BV-BRC phenotypes & genomes; CARD resistance genes |
| Antibiotics | 22 (table below) |
| Evaluation | Group split, **41 held-out samples per antibiotic** |
| Best epoch | 18 (checkpoint metadata; best_val_loss 0.8708) |
| Trained file | `best_model.pt`, 78.1 MB, in Release v2.1 |

## What this is NOT
- Not a diagnostic device; no regulatory clearance; no external validation.
- Not an MIC predictor (MIC metrics are empty, `mic_n = 0`).
- Not reproducible here: no code, seeds, feature pipeline, or split definition published.
- Not uniformly accurate: performance is **mixed**, and some headline accuracies hide failure on resistant isolates (see flags).

## Results (held-out, n = 41 per antibiotic)
VME = very major error (resistant called susceptible — the dangerous error). ME = major error (susceptible called resistant). Machine-readable: `results/per_antibiotic_metrics_v2_1.csv`.

| Antibiotic | Accuracy | Balanced acc. | AUROC | VME % | ME % |
|---|---:|---:|---:|---:|---:|
| ampicillin | 0.756 | 0.517 | 0.723 | 9.1 | 87.5 |
| aztreonam | 0.707 | 0.709 | 0.791 | 28.6 | 29.6 |
| cefazolin | 0.634 | 0.655 | 0.725 | 25.0 | 44.0 |
| cefepime | 0.805 | 0.765 | 0.819 | 33.3 | 13.8 |
| cefotaxime | 0.634 | 0.644 | 0.667 | 66.7 | 43.5 |
| cefoxitin | 0.732 | 0.555 | 0.660 | 71.4 | 17.6 |
| ceftazidime | 0.732 | 0.746 | 0.730 | 18.8 | 32.0 |
| ceftriaxone | 0.683 | 0.695 | 0.721 | 23.5 | 37.5 |
| cefuroxime | 0.561 | 0.555 | 0.705 | 19.0 | 70.0 |
| chloramphenicol | 0.756 | 0.778 | 0.878 | 12.5 | 32.0 |
| ciprofloxacin | 0.585 | 0.604 | 0.640 | 31.3 | 48.0 |
| doxycycline | 0.707 | 0.695 | 0.710 | 27.6 | 33.3 |
| ertapenem | 0.854 | 0.473 | 0.818 | 100.0 | 5.4 |
| gentamicin | 0.707 | 0.672 | 0.807 | 61.1 | 4.3 |
| imipenem | 0.829 | 0.673 | 0.897 | 50.0 | 15.4 |
| levofloxacin | 0.756 | 0.746 | 0.749 | 28.6 | 22.2 |
| meropenem | 0.805 | 0.588 | 0.833 | 66.7 | 15.8 |
| streptomycin | 0.756 | 0.601 | 0.758 | 9.7 | 70.0 |
| sulfamethoxazole | 0.683 | 0.685 | 0.739 | 32.1 | 30.8 |
| tetracycline | 0.659 | 0.632 | 0.679 | 26.9 | 46.7 |
| tobramycin | 0.707 | 0.552 | 0.761 | 66.7 | 22.9 |
| trimethoprim | 0.756 | 0.804 | 0.917 | 28.1 | 11.1 |

### Honest reading — read before quoting any number
- **Best accuracy 0.854 (ertapenem) is misleading**: balanced accuracy 0.473 (below chance) and **VME 100%** — every resistant held-out isolate was called susceptible, on a very small resistant count. Do not present ertapenem as a success.
- **Best AUROC ~0.917 (trimethoprim)**, accuracy 0.756, balanced accuracy 0.804 — the most credible result, still n=41.
- Weakest: cefuroxime 0.561 and ciprofloxacin 0.585 accuracy; at n=41 their confidence intervals include chance.
- Overall: **mixed, preliminary, internal-only** performance.

## Methods (as documented)
Genome-derived features with CARD resistance-gene information; phenotypes/genomes from PATRIC/BV-BRC (owner-stated). Best checkpoint at epoch 18. Evaluation used a group split intended to be leakage-free with 41 held-out samples per antibiotic. Exact grouping key, architecture, hyperparameters, and seeds are not published, so leakage-freedom cannot be independently verified from this repo.

## Model file
`best_model.pt` (78.1 MB) is published as a **GitHub Release v2.1 asset**: https://github.com/Alireza-Balaei/EcoliAMR-Net/releases/tag/v2.1

**Security:** PyTorch `.pt` files are Python pickles and can execute code on load. Only load in a sandbox, preferably with `torch.load(..., weights_only=True)`. Without the (unpublished) architecture code, the checkpoint alone may not be directly usable.

## Repository contents
- `README.md`, `MODEL_CARD.md`, `RESULTS.md`
- `results/per_antibiotic_metrics_v2_1.csv`
- `config.json`, `.gitignore`, `assets/` (banner)
- Release v2.1: `best_model.pt`

Excluded on purpose: source code (owner decision), raw/processed data, CARD database files, cache.

## Citation
Balaei, A. *EcoliAMR-Net: a genome-based AMR prediction model for Escherichia coli (research release).* GitHub: Alireza-Balaei/EcoliAMR-Net.

## License
Documentation in this repo: MIT (see MODEL_CARD.md). Underlying PATRIC/BV-BRC and CARD data remain under their own terms; they are not redistributed here.
