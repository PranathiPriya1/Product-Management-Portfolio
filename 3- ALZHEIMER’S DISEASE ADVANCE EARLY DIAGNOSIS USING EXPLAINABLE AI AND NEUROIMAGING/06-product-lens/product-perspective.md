# Product Perspective

> **Label.** This is a retrospective product analysis written for this portfolio. It is not part of the original academic submission, and every metric and roadmap item below is a proposal, not an achieved result.

## Framing the product
The project is best framed as **explainable decision support for scan review**, not automated diagnosis. The value hypothesis: a reviewer who can see why the model made a call will trust and use it appropriately, and can catch it when it is wrong.

## Users and jobs (hypotheses, not researched)
| User | Job to be done | Evidence |
|---|---|---|
| Radiologist or neurologist | "Give me a fast second opinion I can check" | None, assumption |
| Memory-clinic coordinator | "Help me prioritise scans that need attention first" | None, assumption |

## Product decisions made in the project and their trade-offs
| Decision | Why | Trade-off |
|---|---|---|
| Four-class stage prediction instead of binary | Reflects the clinical question of progression | Harder task; the Non-Demented vs Very Mild boundary is the weakest point |
| Pair every prediction with Grad-CAM | Trust needs inspectability | Heatmaps can create false confidence and are coarse |
| Pick ResNet50 over VGG16 on a one-point gap | Best accuracy and a standard Grad-CAM target | Margin not proven significant; VGG16 trains fewer parameters |
| Add a 0–100 risk score | Simple communication of severity | Uncalibrated and inconsistently defined; risks being read as a clinical measure |
| Use a public augmented dataset | Large and balanced, quick to start | Possible leakage and no external validity |

## What a real team would measure (proposed)
| Metric | Why |
|---|---|
| Recall and false-negative rate on Very Mild vs Non-Demented | The early-stage boundary is the product's purpose |
| Calibration (does 90% confidence mean about 90% correct) | Needed before showing confidence to users |
| Clinician agreement with highlighted regions | Tests whether explanations are useful, not just attractive |
| Reviewer time per scan and override rate | Tests whether the tool actually helps |
| Performance by site, scanner and demographic group | Guards against hidden bias |

## What stands between this prototype and clinical use
1. Patient-level, leakage-free evaluation and external validation.
2. Calibrated confidence and a defined, validated risk score.
3. Clinician-in-the-loop evaluation of the explanations.
4. Regulatory review for medical-device software, clinical governance and data-protection compliance.
5. Workflow integration with imaging systems, with audit trails and a clear "review required" posture.

## Proposed phases
| Phase | Scope |
|---|---|
| 1. Make the evidence sound | Clean split, repeated runs, external validation, calibration |
| 2. Make the explanation useful | Clinician review of Grad-CAM, anatomical overlap checks, single documented risk definition |
| 3. Pilot as a reviewer aid | Retrospective study with clinicians, then a supervised pilot |

## What this project shows about product thinking
It treats trust as a requirement rather than an accuracy afterthought, and this documentation separates what the data supports from what is only plausible, which is the same discipline a medical-AI product would need.
