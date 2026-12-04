# AI and Agentic Workflow

## Original workflow diagram from the capstone (page 45)

![Original ARGUS Identify, Gather, Grounding Check, Synthesise and Follow-up workflow](argus-original-agentic-workflow-page45.png)



## Model-driven steps

### 1. Identify
Interprets the representative's freeform input and resolves the company and person. If the entity is ambiguous, the product asks for clarification.

### 2. Synthesise
Uses gathered evidence to create the six-section brief. The model must not introduce unsupported factual claims.

### 3. Follow-up
Answers further questions from the same evidence set, with sources. If the evidence cannot answer the question, the product should say so.

## Agentic gathering
The evidence-gathering stage adapts to each company:
- Sources determine whether they apply.
- Applicable sources run concurrently.
- Each source has an independent timeout and fallback.
- A failed source does not fail the entire brief.
- The source list can expand without redesigning the whole workflow.
- Rep-supplied documents can join the evidence set.

## Workflow diagram



## Two-truths content model
- **Sourced claim:** a factual statement about the company/person; must cite evidence or be dropped.
- **Derived guidance:** suggested question, fit hypothesis or meeting angle; must follow from sourced claims and be labelled as reasoning.

## Cost strategy
The report describes a model-provider abstraction and a potential model-tier routing lever. Model-tier routing appears as a cost lever in the strategy, but is listed as To Do in the Jira summary; do not claim it was implemented.
