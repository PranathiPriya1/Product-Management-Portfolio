# AI-Powered Alzheimer's Diagnosis System — Explainable Deep Learning on Brain MRI

**Project role:** Team member on a four-member final-year project (model development, explainability and risk scoring, as stated in my résumé; see [individual contribution](07-project-outcome/individual-contribution.md))  
**Project type:** Applied AI / deep learning research prototype (graduation project)  
**Outcome:** Six CNN backbones compared; ResNet50 selected (**92.92% validation accuracy**); Grad-CAM explanations and a prototype 0–100 risk score added  
**Institution:** Shri Vishnu Engineering College for Women, Bhimavaram, Department of Electronics and Communication Engineering  
**Project guide:** Mrs. T. Pavani, Assistant Professor

> **Positioning note.** This is a research and learning prototype. It is **not** a clinically validated diagnostic product, and nothing in this repository should be read as a claim of clinical readiness.

---

## 1. Project at a glance

| Item | Definition |
|---|---|
| Problem | Early-stage Alzheimer's changes are subtle on MRI, and expert reading is slow and can be subjective |
| Input | 2D brain MRI slices (224 × 224) |
| Output | A four-class stage prediction (Non-Demented, Very Mild, Mild, Moderate), a Grad-CAM heatmap and a 0–100 risk score |
| Data | Public Kaggle dataset, augmented and class-balanced version (about 44,000 images) |
| Models compared | ResNet50, VGG16, DenseNet121, InceptionV3, EfficientNetB0, MobileNetV2 |
| Selected model | ResNet50 (ImageNet-pretrained backbone) |
| Headline result | 92.92% accuracy; macro precision 93.06%, recall 93.18% on the 20% validation split (8,840 images) |
| Explainability | Grad-CAM on `conv5_block3_out` |
| Stack | Python, TensorFlow/Keras, Google Colab |
| Key caveat | The headline result is on a validation split of an augmented dataset, with no external test set (see section 7) |

## 2. The problem

Alzheimer's disease is the most common cause of dementia. Diagnosis relies on clinical evaluation and expert reading of brain scans, which is time-consuming, and subtle early changes can be mistaken for normal ageing. Deep learning can classify MRI slices well, but a bare prediction is hard for a clinician to trust. The project therefore asked two questions together:

1. Can a transfer-learning model classify four dementia stages accurately from MRI slices?
2. Can the output be made inspectable, so a reviewer can see which image regions drove the prediction?

## 3. What was built

![System flowchart from the project paper](media/system-flowchart-from-paper.png)

1. MRI slice in, resized to 224 × 224 and scaled to [0, 1].
2. Pretrained ResNet50 backbone extracts features (frozen; only the classification head is trained).
3. Global average pooling and a dense head produce four class probabilities (softmax).
4. Grad-CAM is computed on the last convolutional block and overlaid on the scan.
5. A 0–100 risk score is generated for severity communication.

Detail: [system pipeline](03-solution-design/system-pipeline.md) and [explainability and risk scoring](03-solution-design/explainability-and-risk-scoring.md).

## 4. Model comparison and selection

![Model comparison chart, derived from the project's confusion matrices](media/derived/model-comparison-chart.png)

| Model | Accuracy | Macro precision | Macro recall | Macro F1 | Validation images | Trainable params |
|---|---|---|---|---|---|---|
| **ResNet50** | **92.92%** | 93.06% | 93.18% | 93.11% | 8,840 | 525,572 |
| VGG16 | 91.88% | 92.00% | 92.29% | 92.12% | 8,800 | 133,380 |
| DenseNet121 | 89.78% | 90.28% | 90.04% | 90.11% | 8,800 | 265,476 |
| InceptionV3 | 88.05% | 88.33% | 88.47% | 88.38% | 8,800 | 529,668 |
| EfficientNetB0 | 85.00% | 85.84% | 85.16% | 85.26% | 8,800 | 331,524 |
| MobileNetV2 | 59.94% | 61.32% | 60.24% | 60.53% | 8,800 | 331,524 |

All values are recomputed from each model's confusion matrix in the results notebook. Every model used a frozen pretrained backbone and 10 epochs. **ResNet50 led, but its margin over VGG16 is about one percentage point from single runs**, and the two were run on slightly different dataset versions (44,203 vs 44,000 images). Treat the ranking as indicative, not definitive. See [model comparison and selection](04-model-development/model-comparison-and-selection.md).

## 5. ResNet50 results

![ResNet50 confusion matrix](media/resnet50-confusion-matrix.png)

| Class | Precision | Recall | F1 | Specificity |
|---|---|---|---|---|
| Mild Demented | 92.40% | 94.38% | 93.38% | 97.72% |
| Moderate Demented | 99.46% | 99.90% | 99.68% | 99.84% |
| Non Demented | 91.52% | 90.50% | 91.01% | 96.53% |
| Very Mild Demented | 88.85% | 87.92% | 88.38% | 96.36% |

**What the numbers say.** Moderate dementia is almost perfectly separated. The hardest pair is **Non-Demented versus Very Mild Demented** (171 and 181 cross-errors out of 8,840), and Very Mild has the lowest recall (87.92%). That is the clinically important early-stage boundary, so the aggregate accuracy overstates how well the model handles the hardest case.

![ResNet50 training and validation curves over 10 epochs, derived from the training log](media/derived/resnet50-10-epoch-curves.png)

Validation accuracy was still rising at epoch 10, so the model had not clearly converged. Full detail: [training and evaluation](04-model-development/training-and-evaluation.md).

## 6. Explainability and risk scoring

![Grad-CAM overlays for 12 validation MRI slices with predicted and true labels](media/resnet50-gradcam-12-samples.png)

Grad-CAM heatmaps were generated for samples of each class and overlaid on the scan, with confidence bars alongside.

![Prediction confidence for 12 sample slices](media/resnet50-confidence-distribution.png)

**Honest reading of the heatmaps.** The project materials describe the highlighted regions as hippocampal. That interpretation has **not** been checked against anatomical segmentation or by a clinician, and ResNet50's last block is only 7 × 7, so the maps are coarse. They show where the network looked, not proof that it looked at the right anatomy.

**Risk score.** The 0–100 score is a prototype communication aid. The project documents describe it in more than one way (heatmap-based in one chapter, probability-based in another), and the final notebook version behaves largely like a function of the predicted class. It is uncalibrated and not validated against any clinical severity measure. Detail and sample outputs: [explainability and risk scoring](03-solution-design/explainability-and-risk-scoring.md).

## 7. What this evidence does and does not show

| Supported by the evidence | Not shown by the evidence |
|---|---|
| A frozen-backbone ResNet50 classifies four stages of this dataset at about 93% on its validation split | Performance on unseen patients, scanners or hospitals |
| ResNet50 outperformed five other backbones in this setup | That ResNet50 is better than VGG16 in general (single run, small gap) |
| Grad-CAM can be produced and inspected for each prediction | That the highlighted regions are clinically meaningful |
| A 0–100 score can be produced from model output | That the score tracks real disease severity |

The main validity risks are the augmented dataset with a random image-level split (possible leakage between train and validation), no separate test set, and no external validation. Full list: [limitations and validity](05-validity-and-responsible-ai/limitations-and-validity.md).

## 8. Product perspective

The academic submission is a model project. I added a retrospective product analysis (users, decisions, trade-offs, metrics a real team would track, and what stands between this prototype and clinical use) in [product perspective](06-product-lens/product-perspective.md). It is labelled as portfolio analysis, not as part of the original submission.

## 9. My role and contribution

This was a team project of four final-year students under a faculty guide. My stated contribution is building and evaluating the model comparison, selecting ResNet50, integrating Grad-CAM and designing the risk-scoring approach. The supplied project documents do not include a contribution table assigning work to individuals, so this describes involvement in a team effort and does not claim sole authorship. See [individual contribution](07-project-outcome/individual-contribution.md), including portfolio-safe wording.

## 10. Project materials

- [Project poster (PDF)](media/project-poster.pdf) and [preview](media/project-poster-preview.png)
- Figures extracted from the project results notebook and conference-format paper: [media](media/)
- Derived charts built from logged values: [media/derived](media/derived/)
- Not included in this repository: the full thesis (long and largely repeated here), the conference-format paper and the review presentation. They are held by the project team.

## 11. Repository contents

- `01-project-overview/` — context, scope, objectives
- `02-problem-and-users/` — problem framing and intended users
- `03-solution-design/` — pipeline, Grad-CAM and risk scoring
- `04-model-development/` — dataset, comparison, training and evaluation
- `05-validity-and-responsible-ai/` — limitations, validity and intended use
- `06-product-lens/` — retrospective product analysis
- `07-project-outcome/` — contribution, outcomes, learnings and next steps
- `media/` — original and extracted figures, poster, derived charts

## Source and accuracy note

Based on the team's thesis, poster, review presentation, conference-format paper and the results notebook output. Where those sources disagree (dataset size, validation size, risk-score definition), this documentation says so rather than choosing silently. Metrics were recomputed from the confusion matrices; small differences from the paper (for example macro F1) come from that recomputation. Charts marked "derived" are built from logged numbers and are not original project figures. Do not publish patient data, credentials or restricted project information.
