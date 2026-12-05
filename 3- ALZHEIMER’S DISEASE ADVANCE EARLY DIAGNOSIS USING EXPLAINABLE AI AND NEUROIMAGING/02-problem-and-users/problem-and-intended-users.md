# Problem and Intended Users

## Problem statement
Early Alzheimer's changes in brain structure are subtle, and diagnosis depends on clinical evaluation and expert reading of scans, which can be slow and vary between readers. Accurate classifiers exist, but when a model gives no reason for its output, clinicians have little basis to trust it.

## Why explainability matters here
In a medical setting an unexplained prediction is hard to act on. The project's design choice was to pair every prediction with a visual explanation (Grad-CAM) and a simple severity score, so a reviewer can check the output rather than accept it.

## Intended users (hypotheses, not researched)
The project did not interview clinicians. The users below are assumptions drawn from the project's framing.

| Possible user | Hypothesised need | Status |
|---|---|---|
| Radiologist or neurologist reviewing scans | A second look that shows its reasoning | Assumption |
| Memory-clinic or screening team | Faster first-pass triage of many scans | Assumption |
| Researchers and students | A reproducible baseline for XAI on MRI | Closest to actual use in this project |

## What the project did not do
It did not run user research, clinician interviews or usability tests. Claims about clinical usefulness are therefore proposals, not findings.
