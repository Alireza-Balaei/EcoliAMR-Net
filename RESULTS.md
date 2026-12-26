# Results — EcoliAMR-Net v2.1

Source artifacts: `results/per_antibiotic_metrics_v2_1.csv`, `results/final_results_v2_1.json`, `logs/training_v2_1.log`, `checkpoints/checkpoint_meta.json` in the project Drive folder. Independent review (Arena Agent, Dec 2026) fetched the Drive files, verified all 22 rows CSV-vs-JSON, and flagged the issues below. Full table: README.md. Machine-readable: `results/per_antibiotic_metrics_v2_1.csv` in this repo.

## Key findings
- n=41 held-out per antibiotic; intermediate class empty for every antibiotic (effectively binary).
- Trimethoprim is the strongest credible result: AUROC 0.917, balanced accuracy 0.804, accuracy 0.756.
- Ertapenem accuracy 0.854 is a class-imbalance artifact: balanced accuracy 0.473, VME 100%.
- Cefuroxime (0.561) and ciprofloxacin (0.585) accuracy are near chance at this n.
- High VME for several drugs (cefoxitin 71%, cefotaxime/meropenem/tobramycin 67%, gentamicin 61%) — unsafe pattern if this were clinical, which it is not.
- MIC metrics empty (`mic_n=0`): no MIC claim.
- Checkpoint metadata: best epoch 18, best_val_loss 0.8708; training-history epoch-18 val_loss ~0.899 — small inconsistency in artifacts, noted not hidden.
- Config contains no identity/coverage thresholds and no taxid; earlier drafts claiming those were corrected. Taxid 562 and PATRIC/BV-BRC + CARD sourcing are owner-stated.

## Uncertainty
At n=41, a 0.75 accuracy has a Wilson 95% CI roughly 0.60–0.86. Per-class counts are far smaller for resistant isolates of some drugs, so VME/ME are unstable. No external validation, calibration, or subgroup analysis is available.

## Leakage / reproducibility
Group split is claimed leakage-free but grouping key, split lists, code, seeds, and feature pipeline are unpublished, so this cannot be audited. Risks include clonal duplicates across splits and features built before splitting.

## Bottom line
Mixed, preliminary, internal-only. Not clinical.
