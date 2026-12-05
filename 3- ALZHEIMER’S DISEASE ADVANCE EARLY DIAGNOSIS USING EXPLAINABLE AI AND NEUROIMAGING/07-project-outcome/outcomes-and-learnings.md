# Outcomes, Learnings and Next Steps

## Outcome
- Six CNN backbones evaluated under a common setup; ResNet50 selected with 92.92% accuracy on the validation split.
- Grad-CAM visualisations and a prototype risk score produced for sample slices.
- A poster, thesis and conference-format paper written from the work.

## Learnings
- **Aggregate accuracy hides the interesting errors.** The headline 92.92% conceals that the early-stage boundary (Non-Demented vs Very Mild) is where the model is weakest.
- **Explainability is not validation.** A convincing heatmap is evidence of where the network looked, not of correct reasoning.
- **Evaluation design matters as much as the model.** An augmented dataset with a random split can flatter results, so leakage-free evaluation should come first.
- **Consistency in definitions matters.** The risk score was described three ways. One agreed, documented definition would have made it far more credible.
- **Report the setup with the number.** Validation size, dataset version and run count belong beside any accuracy figure.

## Next steps (recommendations, not completed work)
1. Rebuild the split at patient level from un-augmented images and hold out a test set.
2. Validate on an external dataset.
3. Repeat runs across seeds and report intervals.
4. Fine-tune upper layers and re-compare models on identical data.
5. Calibrate confidence and define a single risk-score formula tied to a clinical scale.
6. Review Grad-CAM overlays with a clinician against hippocampal anatomy.

## Future scope proposed in the thesis
Integration with real-time hospital imaging, a web application for upload and results, training on real clinical MRI data, multi-modal data (patient history, cognitive tests, genetics) and cloud or mobile deployment. These were proposed, not implemented.
