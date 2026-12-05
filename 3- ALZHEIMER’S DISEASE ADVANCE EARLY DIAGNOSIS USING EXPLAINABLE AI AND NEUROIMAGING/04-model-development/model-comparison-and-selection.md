# Model Comparison and Selection

![Model comparison chart](../media/derived/model-comparison-chart.png)

## Setup
All six models used an ImageNet-pretrained backbone with the backbone **frozen** and only a small head trained, for 10 epochs, on the same dataset family with an 80/20 split. This is feature extraction, not full fine-tuning.

| Model | Accuracy | Macro precision | Macro recall | Macro F1 | Macro specificity | Validation images |
|---|---|---|---|---|---|---|
| ResNet50 | 92.92% | 93.06% | 93.18% | 93.11% | 97.61% | 8,840 |
| VGG16 | 91.88% | 92.00% | 92.29% | 92.12% | 97.26% | 8,800 |
| DenseNet121 | 89.78% | 90.28% | 90.04% | 90.11% | 96.51% | 8,800 |
| InceptionV3 | 88.05% | 88.33% | 88.47% | 88.38% | 95.98% | 8,800 |
| EfficientNetB0 | 85.00% | 85.84% | 85.16% | 85.26% | 94.87% | 8,800 |
| MobileNetV2 | 59.94% | 61.32% | 60.24% | 60.53% | 86.65% | 8,800 |

Recomputed from each confusion matrix (see `media/other-models-confusion-matrices/`). A few macro-average rows in the original results notebook differ slightly (for example EfficientNetB0's macro F1 is listed as 0.88 but its class rows average about 0.85), so recomputed values are used here.

## Decision: ResNet50
**Chosen because** it had the highest accuracy and macro F1, a strong balance between depth and compute, and a well-understood residual design that suits Grad-CAM on a standard last convolutional block.

**Trade-off accepted:** VGG16 was close (about one point lower) and has far fewer trainable parameters in this setup. ResNet50 was chosen on accuracy, not on a proven significant difference.

## How much weight the ranking deserves
- **Single run per model.** No repeated seeds or confidence intervals, so a one-point gap is within plausible run-to-run variation.
- **Slightly different data versions.** ResNet50 used 44,203 images and the others 44,000.
- **Not converged.** Validation accuracy was still rising at epoch 10 for the leading models, so a longer schedule or fine-tuning could change the order.
- **MobileNetV2's 59.94%** looks like an under-trained or mis-configured run (accuracy plateaued near 60%), not evidence that the architecture is unsuitable. The cause was not investigated.
- **Frozen backbones** favour architectures whose ImageNet features transfer well to these slices, which may not match the ranking under fine-tuning.

## Next steps to make the comparison stronger
Repeat each run with several seeds, use the same data version for all, unfreeze the top blocks, report intervals, and test on a held-out patient-level split.
