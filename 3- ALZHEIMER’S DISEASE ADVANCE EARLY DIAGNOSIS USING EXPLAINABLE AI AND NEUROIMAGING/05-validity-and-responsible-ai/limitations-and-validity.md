# Limitations and Validity

Listing these openly is part of the work. Each item says what was observed and what it implies.

| # | Limitation | Evidence | Implication |
|---|---|---|---|
| 1 | Validation set used as the test set | Reported metrics come from the 20% validation split; no separate held-out test | Results are not a clean estimate of performance on unseen data |
| 2 | Augmented, up-sampled dataset with a random image-level split | Dataset described as augmented and balanced; split is random by image | Augmented copies of the same source image may appear in both train and validation, which can inflate accuracy. Not tested |
| 3 | No patient-level separation or external validation | 2D Kaggle slices; patient identifiers and scanner details unknown; single dataset | Cannot claim generalisation to other hospitals, scanners or populations |
| 4 | Inconsistent dataset and validation counts | 44,000 vs 44,203 images; 8,800 vs 8,824 vs 8,840 validation images | Numbers should be cited with their source. This repository uses 8,840 for ResNet50 |
| 5 | Single run per model, no intervals | One training run each | A one-point gap between ResNet50 and VGG16 is not established as significant |
| 6 | Frozen backbones, 10 epochs, not converged | Validation still improving at epoch 10 | Ranking could change with longer training or fine-tuning |
| 7 | Hardest class pair is the clinically important one | Non-Demented ↔ Very Mild confusion; Very Mild recall 87.92% | Aggregate accuracy overstates early-stage performance |
| 8 | Grad-CAM is coarse and unvalidated | 7 × 7 feature grid; no segmentation overlap or clinician review | "Hippocampal focus" is an interpretation, not a finding |
| 9 | Risk score defined inconsistently and uncalibrated | Three descriptions across thesis and poster; behaves like a function of predicted class | Do not present as a clinical severity measure |
| 10 | Paper's training curve covers epochs 1–3 only | Figure axis ends at epoch 3 | "No overfitting" statements rest on a partial curve; full curve rebuilt from the log |
| 11 | Not comparable to published benchmarks | Surveyed papers report 95–99% on other datasets and splits | The project does not claim to beat published results |

## What would address the largest risks
1. Rebuild the split from original, un-augmented images at patient level and keep a held-out test set.
2. Evaluate on an independent dataset such as ADNI or OASIS (access terms apply).
3. Repeat runs with several seeds and report intervals.
4. Measure calibration and early-stage recall explicitly.
5. Have a clinician or radiologist review Grad-CAM overlays and compare against hippocampal segmentation.
6. Define the risk score once, calibrate it against a clinical scale, and document the formula.
