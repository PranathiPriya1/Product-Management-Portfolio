# Product Requirements Document

## Problem
B2B sales reps spend 45–60 minutes assembling pre-meeting context from 6–10 sources, re-verifying stale data and still walk into meetings with fragments.

## Goals
- Reduce median preparation time to under five minutes.
- Keep hallucination reports below 2% per 1,000 briefs.
- Have 70%+ of active users open their briefs.
- Achieve signup-to-first-brief in under five minutes for 60%+ of signups.

## Personas
Rhea (AE, primary); Karan (SDR, secondary); Sudha (Sales Manager, buyer).

## Functional requirements

| ID | Requirement | Priority |
|---|---|---|
| FR-1 | Accept exactly three freeform inputs: company, person, meeting context | Must |
| FR-2 | Resolve to a specific company/person and surface ambiguity | Must |
| FR-3 | Gather applicable public sources concurrently | Must |
| FR-4 | Sources self-determine applicability and skip cleanly when irrelevant | Must |
| FR-5 | Independent source timeout; one source failure does not fail the brief | Must |
| FR-6 | Six-section brief on one screen | Must |
| FR-7 | Every claim has a resolvable source; one-click verification | Must |
| FR-8 | Drop claims without sources | Must |
| FR-9 | Thin evidence produces shorter brief with gaps stated | Must |
| FR-10 | Brief in under 60 seconds | Must |
| FR-11 | Follow-up Q&A from same evidence; honest “not found” otherwise | Should |
| FR-12 | Per-brief record of steps, timing and cost | Should |
| FR-13 | Report-a-claim control on each brief line, same-day route | Should — next release |
| FR-14 | Shareable read-only brief with attribution footer | Should — next release |
| FR-15 | Rep-supplied documents as cited evidence | Should |
| FR-16 | Optional sign-in; saved briefs owned and retrievable by one account | Should |

## Brief content contract
- Snapshot
- Meeting objective
- Talking points (3–5 current, specific openers)
- Decision asks
- Risk alerts
- Buying signals

Rules: factual claims must come from gathered evidence; neutral framing; sections without support should state that rather than being padded.

## Non-functional requirements
- Performance: under 60 seconds; show source progress.
- Reliability: graceful degradation on partial source failure.
- Privacy: public professional sources and rep-supplied documents; account ownership and deletion controls.
- Cost: per-brief AI cost observable.
- Quality: grounding checks block release; wrong-brief report is Priority 1.

## Non-goals for the release
CRM integration, calendar-triggered delivery, LinkedIn/social signals, team workspace, bulk briefs, mobile app, voice mode and billing.
