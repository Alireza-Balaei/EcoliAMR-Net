# Results — EcoliAMR-Net v2.1

Full table: README.md. Machine-readable: `results/per_antibiotic_metrics_v2_1.csv`. Trained model: GitHub Release v2.1 asset `best_model.pt`.

## Key findings
- n=41 held-out per antibiotic; intermediate class empty (effectively binary).
- Trimethoprim strongest credible: AUROC 0.917, balanced accuracy 0.804, accuracy 0.756.
- Ertapenem accuracy 0.854 is a class-imbalance artifact: balanced accuracy 0.473, VME 100%.
- Cefuroxime (0.561) and ciprofloxacin (0.585) near chance at this n.
- High VME for several drugs — unsafe pattern if clinical, which it is not.
- MIC metrics empty (`mic_n=0`).
- Best epoch 18, best_val_loss 0.8708.

## Uncertainty
At n=41, 0.75 accuracy Wilson 95% CI roughly 0.60–0.86. No external validation or calibration available.

## Leakage / reproducibility
Group split claimed leakage-free but grouping key, code, seeds unpublished — cannot be audited.

## Bottom line
Mixed, preliminary, internal-only. Not clinical.
