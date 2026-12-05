# Dataset and Preprocessing

## Dataset
A public Kaggle dataset, the **augmented and class-balanced version** of an Alzheimer's multiclass MRI dataset, stored as 2D grayscale brain slices in four classes.

| Class | Images (paper, Table I) |
|---|---|
| Non Demented | 12,800 |
| Very Mild Demented | 11,200 |
| Mild Demented | 10,000 |
| Moderate Demented | 10,000 |
| **Total** | **44,000** |

![Sample MRI slices](../media/dataset-sample-mri-slices-a.png)
![Sample MRI slices](../media/dataset-sample-mri-slices-b.png)

## Size discrepancies in the sources
| Source | Total images | Validation images |
|---|---|---|
| Paper table and thesis | 44,000 (text also says 44,203) | 8,800 in thesis; **8,824** in paper |
| Training logs, five other models | 44,000 | 8,800 |
| Training log, ResNet50 | 44,203 | 8,840 |
| ResNet50 confusion matrix | — | 8,840 (sums exactly to 8,840) |

This documentation uses **8,840** for ResNet50 because the confusion matrix and the log agree on it. The paper's 8,824 does not match either.

## Preprocessing
- Resize to 224 × 224 to match ResNet50 input.
- Scale pixel values to [0, 1].
- Fixed random seed for an 80/20 train/validation split (35,363 / 8,840 for ResNet50).
- Batch size 16.
- The paper reports noise reduction and contrast enhancement, and says no further augmentation was applied because the dataset was already augmented. The thesis describes augmentation more generally. The source dataset itself is augmented.

## Why the dataset choice matters
The dataset was augmented and balanced upstream. If augmented copies of one source image fall on both sides of a random image-level split, validation accuracy can be inflated. This was not tested. See [limitations and validity](../05-validity-and-responsible-ai/limitations-and-validity.md).
