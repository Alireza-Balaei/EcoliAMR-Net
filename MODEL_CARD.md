# Model Card — EcoliAMR-Net

## Model details
- Trained PyTorch model for *E. coli* AMR phenotype prediction, 22 antibiotics, categorical (resistant/susceptible; intermediate class empty in evaluation).
- Project EcoliAMR_Project_v2, evaluation v2.1, best epoch 18, best_val_loss 0.8708 (note: training history epoch-18 val_loss differs slightly — inconsistency in source artifacts).
- Trained file `best_model.pt` (78.1 MB, MD5 beginning 8057c11e, ending 74a4; full hash in `best_model.md5` in the Drive folder) is hosted in Google Drive, not in git: https://drive.google.com/drive/folders/1_4PGBfXFyGfB6f6vC2SiFF0Cb-l0C7Y9
- Source code is intentionally not published (owner decision).

## Intended use
Research/education only: exploring genome-based AMR prediction and its failure modes.

## Out of scope
Diagnosis, treatment, stewardship, surveillance decisions, MIC estimation, any clinical or public-health action.

## Training / evaluation data
Owner-stated: PATRIC/BV-BRC genomes/phenotypes, CARD resistance genes; 300 genomes in config. Evaluation: group split, 41 held-out per antibiotic. Raw data not redistributed. Grouping key and split membership are not published, so leakage-freedom is unverified externally.

## Metrics
Accuracy, balanced accuracy, F1-macro, MCC, AUROC, VME%, ME% per antibiotic (see README table and `results/per_antibiotic_metrics_v2_1.csv`). MIC metrics empty. Headlines: best AUROC trimethoprim 0.917; highest accuracy ertapenem 0.854 but balanced accuracy 0.473 and VME 100% (failure, not success); weakest accuracy cefuroxime 0.561.

## Limitations & risks
Small held-out set (n=41/antibiotic), severe class imbalance for some drugs, tiny resistant counts, no external validation, no calibration analysis published, possible clonal leakage, CARD-feature/label correlation, not reproducible without code. VME (resistant called susceptible) is clinically dangerous; several antibiotics show high VME.

## Safe handling
`.pt` = pickle; can execute code on load. Sandbox only, `weights_only=True` where possible, verify checksum, trust source. Without architecture code the checkpoint may not load into a usable model.

## License note
Repo documentation: MIT. PATRIC/BV-BRC and CARD data keep their own terms and are not redistributed here. Model weights: research use; contact owner for other uses.
