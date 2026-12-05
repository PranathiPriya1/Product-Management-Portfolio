# Training and Evaluation (ResNet50)

## Configuration
Adam, learning rate 0.0001, batch size 16, 10 epochs, sparse categorical cross-entropy, 224 × 224 input, 80/20 split (35,363 train / 8,840 validation).

## Training log summary

| Epoch | Train acc | Val acc | Train loss | Val loss |
|---|---|---|---|---|
| 1 | 55.21% | 78.94% | 1.1655 | 0.5137 |
| 3 | 78.63% | 86.35% | 0.5057 | 0.3640 |
| 5 | 84.00% | 88.79% | 0.3881 | 0.2946 |
| 7 | 87.58% | 90.92% | 0.3192 | 0.2470 |
| 10 | 90.98% | **92.92%** | 0.2357 | 0.1976 |

![ResNet50 10-epoch curves, derived from the training log](../media/derived/resnet50-10-epoch-curves.png)

**Notes.** Training was run in chunks (epochs 1–3, then 4–10), with checkpointing on validation loss. The training-curve figure in the paper plots only epochs 1–3, so this repository uses the full 10-epoch curve rebuilt from the log. Validation accuracy sits above training accuracy throughout, which is common when training-time regularisation or augmentation is active; the cause was not verified. The curves do not support a claim of convergence because validation was still improving.

## Evaluation
![ResNet50 confusion matrix](../media/resnet50-confusion-matrix.png)

| Class | Support | Precision | Recall | F1 | Specificity |
|---|---|---|---|---|---|
| Mild Demented | 2,010 | 92.40% | 94.38% | 93.38% | 97.72% |
| Moderate Demented | 2,047 | 99.46% | 99.90% | 99.68% | 99.84% |
| Non Demented | 2,589 | 91.52% | 90.50% | 91.01% | 96.53% |
| Very Mild Demented | 2,194 | 88.85% | 87.92% | 88.38% | 96.36% |
| Macro average | 8,840 | 93.06% | 93.18% | 93.11% | 97.61% |

Support values are the confusion-matrix row sums. The results notebook's table lists supports of 2,004 / 2,037 / 2,576 / 2,183 (8,800), which are the VGG16 counts and do not match the ResNet50 matrix.

## Error analysis
- Moderate Demented is almost perfectly classified (2,045 of 2,047).
- The largest error block is **Non-Demented ↔ Very Mild Demented**: 171 Non-Demented predicted as Very Mild, and 181 Very Mild predicted as Non-Demented.
- Very Mild has the lowest recall (87.92%). This is the early-stage boundary that matters most for the project's stated goal.
- Near-perfect Moderate performance may reflect how distinct that class is in this dataset, or dataset artefacts. Not investigated.

## Confidence view
![Confidence distribution for 12 sample slices](../media/resnet50-confidence-distribution.png)

Confidence bars were shown for 12 slices. Most are near 100%. Softmax confidence from an uncalibrated network is not a reliable probability of being correct, and calibration was not measured.
