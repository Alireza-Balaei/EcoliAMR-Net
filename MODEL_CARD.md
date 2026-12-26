# Model Card — EcoliAMR-Net

## Model details
- Trained PyTorch model for *E. coli* AMR phenotype prediction, 22 antibiotics, categorical (resistant/susceptible; intermediate class empty in evaluation).
- Project EcoliAMR_Project_v2, evaluation v2.1, best epoch 18, best_val_loss 0.8708.
- Trained file `best_model.pt` (78.1 MB) is published in GitHub Release v2.1: https://github.com/Alireza-Balaei/EcoliAMR-Net/releases/tag/v2.1
- Source code is intentionally not published (owner decision).

## Intended use
Research/education only.

## Out of scope
Diagnosis, treatment, stewardship, surveillance, MIC estimation, any clinical action. **Not for clinical use.**

## Training / evaluation data
Owner-stated: PATRIC/BV-BRC genomes/phenotypes, CARD resistance genes; 300 genomes in config. Evaluation: group split, 41 held-out per antibiotic. Raw data not redistributed. Leakage-freedom unverified externally.

## Metrics
See README table and `results/per_antibiotic_metrics_v2_1.csv`. Best AUROC trimethoprim 0.917; highest accuracy ertapenem 0.854 but balanced accuracy 0.473 and VME 100%; weakest cefuroxime 0.561. MIC metrics empty.

## Limitations & risks
Small held-out set, class imbalance, tiny resistant counts, no external validation, possible clonal leakage, not reproducible without code. High VME is dangerous.

## Safe handling
`.pt` = pickle; can execute code on load. Sandbox only, `weights_only=True` where possible.

## License note
Repo documentation: MIT. PATRIC/BV-BRC and CARD data keep their own terms, not redistributed here. Model weights: research use.
