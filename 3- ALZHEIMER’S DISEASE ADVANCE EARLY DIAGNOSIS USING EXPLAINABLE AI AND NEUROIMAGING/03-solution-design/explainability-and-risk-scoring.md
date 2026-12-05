# Explainability and Risk Scoring

## Grad-CAM
Grad-CAM takes the gradients of the predicted class score with respect to the feature maps of the last convolutional block (`conv5_block3_out`), averages them into per-channel weights, combines the weighted maps and overlays the result on the scan.

![Grad-CAM overlays for 12 validation slices](../media/resnet50-gradcam-12-samples.png)

![Grad-CAM per class, with predicted and ground-truth confidence bars](../media/gradcam-per-class-with-ground-truth.png)

### How to read these figures
- The maps are produced from a 7 × 7 feature grid upsampled to 224 × 224, so they are coarse.
- The project text describes the highlighted areas as hippocampal and links them to atrophy. This was **not** verified against anatomical segmentation or by a clinician. Treat it as an interpretation.
- A plausible-looking heatmap does not prove the model used the right evidence.
- An early debugging run produced near-identical central blobs for different scans. It was superseded and is not used as evidence here.

## Risk score (0–100): what the sources say
The project documents describe the score in three different ways:

| Source | Description |
|---|---|
| Thesis, chapter 3 and results | Heatmap-based: sum of heatmap pixel intensities divided by pixel count, times 100; bands 0–30 low, 30–60 moderate, 60–100 high |
| Thesis, section 4.8 | Probability-based: predicted abnormal probability times 100, same bands |
| Poster | Derived from the model's predictions and confidence scores |

The exact formula behind the final notebook output is not stated in the supplied material.

## Sample outputs from the final notebook version
Each row is one validation image (12 images, three per class).

| Image | Risk score | Level | Model confidence | Activation % |
|---|---|---|---|---|
| Non-Demented #2 | 28 | Low | 75.34% | 24.98 |
| Non-Demented #3 | 32 | Mild | 96.41% | 21.22 |
| Non-Demented #1 | 34 | Mild | 98.76% | 26.08 |
| Very Mild #1 | 50 | Mild | 84.30% | 28.76 |
| Very Mild #2 | 52 | Mild | 98.75% | 13.76 |
| Very Mild #3 | 53 | Mild | 95.81% | 25.42 |
| Mild #2 | 74 | High | 86.67% | 17.88 |
| Mild #1 | 78 | Critical | 98.98% | 23.89 |
| Mild #3 | 79 | Critical | 99.31% | 27.64 |
| Moderate #2 | 87 | Critical | 50.40% | 31.49 |
| Moderate #1 | 97 | Critical | 100.00% | 16.27 |
| Moderate #3 | 99 | Critical | 100.00% | 23.87 |

### Observations (hypotheses, not validated)
- The score bands do not overlap across predicted classes (Non-Demented 28–34, Very Mild 50–53, Mild 74–79, Moderate 87–99), while activation percentage varies independently. The score therefore looks largely like a function of the **predicted class**, with little extra information from the heatmap.
- Moderate #2 scores 87 at only 50.40% confidence, so the score does not reflect model uncertainty.
- Labels such as "Critical Risk" for a Mild-stage prediction are a design choice that would need clinical review.
- An earlier version of the score gave Non-Demented images "Moderate Risk" (38–45), which was revised in the later version above. The poster reports the earlier version.

### What the score is, and is not
It is a simple way to express model output as a number for communication. It is not calibrated, not validated against any clinical severity scale, and should not be read as a measure of disease severity.
