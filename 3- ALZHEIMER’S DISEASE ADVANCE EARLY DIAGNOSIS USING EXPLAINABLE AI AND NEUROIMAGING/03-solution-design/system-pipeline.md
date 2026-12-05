# System Pipeline

![System flowchart from the project paper](../media/system-flowchart-from-paper.png)

## Flow
Input MRI → load dataset → preprocessing → split (80% train, 20% validation) → select ResNet50 → modify head → train → evaluate on validation data → if acceptable, run classification, then Grad-CAM overlay and risk output → final prediction.

## Model architecture (ResNet50 variant)

| Layer | Output | Notes |
|---|---|---|
| Input | 224 × 224 × 3 | MRI slice resized |
| ResNet50 backbone | 7 × 7 × 2048 | ImageNet-pretrained, frozen; last block `conv5_block3_out` |
| Global average pooling | 2048 | Compresses spatial maps |
| Dense head | — | Trainable |
| Softmax | 4 | Class probabilities |

**Parameter counts from the training log:** total 24,113,284; trainable 525,572; non-trainable 23,587,712. The trainable count is consistent with a 256-unit hidden dense layer before the 4-class output (2,048 × 256 + 256 + 256 × 4 + 4 = 525,572). That is my inference from the arithmetic; the paper's layer table lists only a 4-neuron output.

## Training configuration
Adam optimiser, learning rate 0.0001, batch size 16, 10 epochs, 2,211 steps per epoch, sparse categorical cross-entropy loss, fixed random seed for the split.

## Why ResNet50 (project rationale)
Residual connections ease training of deep networks and the model balances accuracy against compute, compared with heavier VGG-style or more complex DenseNet and Inception designs. Empirically it also scored highest in the comparison (see [model comparison](../04-model-development/model-comparison-and-selection.md)).
