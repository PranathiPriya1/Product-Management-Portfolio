# Intended Use and Responsible AI

## Intended use
A research and learning prototype that demonstrates transfer learning, explainability and a severity-style output on a public dataset. **It is not a diagnostic device** and has not been clinically validated.

## Risks and how the project (and this documentation) treat them

| Risk | Stance |
|---|---|
| Over-reliance on a prediction | Present output as decision support to be reviewed, never as a diagnosis |
| Misleading explanations | Heatmaps can look convincing without being correct. State this and avoid anatomical claims that were not verified |
| Misread risk score | The 0–100 score is uncalibrated. Do not describe it as a severity measure |
| False reassurance | Early-stage errors (Non-Demented vs Very Mild) mean a "Non-Demented" output cannot rule out early disease |
| Fairness | The dataset lacks demographic information, so performance across age, sex, ethnicity or scanner types is unknown |
| Data privacy | The team used a public, de-identified dataset and collected no patient data. Do not publish any patient-level data |
| Overstated claims | Report the validation setup alongside the headline accuracy |

## Language to avoid
"Diagnoses Alzheimer's," "clinically validated," "accurate for early detection," "identifies the hippocampus," and "measures severity."

## Language that is supported
"Classifies four dementia stages on a public augmented MRI dataset at 92.92% validation accuracy," "produces Grad-CAM explanations for each prediction," and "includes a prototype 0–100 risk score."
