# Evidence and Trust Framework

## Principle: citation-or-drop
A factual claim without a resolvable supporting source does not reach the brief.

## Evidence lifecycle
1. Determine which sources apply to the company.
2. Query applicable sources concurrently.
3. Apply independent time limits and failure handling.
4. Consolidate returned evidence.
5. Generate candidate brief content only from the evidence set.
6. Attach source references to factual claims.
7. Drop unsupported claims.
8. Label derived guidance as judgement rather than fact.
9. If evidence is thin, return a shorter brief and state the gaps.

## Failure behaviour
A source timeout or failure should reduce coverage, not cause the entire brief to fail. The report treats a thin brief as a first-class outcome, not an error state.

## Quality controls
- Automated grounding checks on every change.
- Resilience tests with broken and timed-out sources.
- Fixed golden-account checks: rich public evidence, thin private-company evidence and ambiguous company names.
- Per-brief records of duration, cost and contributing sources.

## Quality metric
The PRD target is fewer than 2 hallucination reports per 1,000 briefs. This is a target, not a measured result in the report.
