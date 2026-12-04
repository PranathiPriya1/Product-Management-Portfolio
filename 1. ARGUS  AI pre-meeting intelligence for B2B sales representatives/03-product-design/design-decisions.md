# Product Design Decisions

| Decision | Rationale | Trade-off |
|---|---|---|
| One brief, not a dashboard | A dashboard hands synthesis back to the representative | Less interactive exploration on the primary screen |
| Three freeform inputs | Keep the request close to how reps describe a meeting | Entity ambiguity must be resolved |
| Concurrent source gathering | Supports the sub-minute goal | Requires independent source timeouts and failure handling |
| Citation-or-drop | Prevents unsupported factual claims | Brief may be shorter when evidence is sparse |
| Honest sparse brief | Absence of evidence is better than invented completeness | Some accounts receive less detailed output |
| Separate derived guidance from sourced claims | Preserve useful judgement without presenting it as fact | Requires clear labelling and disciplined content structure |
| Manual trigger before calendar automation | Test demand before automating | User initiates each brief |
| Exclude voice mode | Spoken claims are harder to verify in the moment | No audio-first experience |
| Public sources plus rep-supplied documents | Keeps sources inspectable and adds private account context | Requires ownership and deletion controls for attachments |

## UI design coverage
The Figma design covers input, gathering state, brief, source verification, sparse-evidence state, follow-up questions, document attachment, signed-in saved-brief library and a planned shared-brief view. These screens should be described as design coverage; feature status should be checked against the release record.
