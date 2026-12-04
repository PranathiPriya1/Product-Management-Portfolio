# Testing and Validation

## Test strategy

| Layer | Validation | Cadence |
|---|---|---|
| Build integrity | Product builds and behaves consistently | Every change |
| Grounding | No claim appears without evidence | Every change |
| Failure behaviour | Broken/time-out sources produce thinner honest output | Every change |
| Performance | Brief stays within time budget | Every change / review |
| Preview | Live version inspected before release | Every change |
| Golden-account manual checks | Rich public company, low-footprint private company, ambiguous company | Before release |
| Observability | Time, cost and contributing sources recorded | Continuous |

## Demo walkthrough
The recorded demo demonstrates:
1. Three-field input.
2. Applicable sources reporting in and skipping where irrelevant.
3. A cited six-section brief generated within a minute.
4. Clicking a claim to inspect its source.
5. A second company with little public evidence producing a shorter, explicit brief.
6. A follow-up answered from the same evidence and still cited.

## Demo mode
The report states that `/demo` uses a fixed store of real, clickable public sources, while the brief is written live by the model. Demo briefs are labelled as demo data in the header, footer and underlying record.

## What can be claimed
The report documents the test strategy and demo behaviour. It does not provide measured production performance, statistically validated retention or achieved hallucination rates. Treat PRD numbers as targets unless separate analytics validate them.
