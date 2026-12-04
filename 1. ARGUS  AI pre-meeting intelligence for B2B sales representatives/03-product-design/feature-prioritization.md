# Feature Prioritisation

## Original impact-versus-effort matrix from the capstone (page 15)

![Original ARGUS feature prioritisation matrix](argus-original-feature-prioritisation-page15.png)



## Method: MoSCoW
MoSCoW was selected to define the MVP boundary: what must exist to test the trust hypothesis, and what can wait. The project did not have reliable reach/impact data to justify a precision-scored ranking.

| Priority | Features |
|---|---|
| Must | Three inputs; entity identification; concurrent evidence gathering; evidence-bounded synthesis; citations; six-section one-screen brief; under-60-second target; source-failure resilience; honest sparse brief |
| Should | Follow-up Q&A; monitoring; additional evidence sources; export/history; derived guidance |
| Could | Shareable brief link; in-product feedback; seller profile |
| Won't this release | CRM integration; calendar trigger; LinkedIn/social signals; team workspace; mobile app; voice; billing |

## Rationale
- CRM integration: expensive and tests coverage before the trust question is answered.
- Calendar trigger: automates delivery before value is proven.
- LinkedIn/social signals: no legitimate free data route identified; behind-login scraping creates fragility and legal exposure.
- Team workspace: requires evidence of team demand.
- Voice: weakens inspectability of claims at the point of use.

## Release integrity
The capstone explicitly separates the MVP from later additions. Follow-up Q&A, monitoring, export/history, derived guidance, seller profile, optional sign-in and attachments were added after MVP validation. The roadmap should not be rewritten as though these were all in the initial MVP.
