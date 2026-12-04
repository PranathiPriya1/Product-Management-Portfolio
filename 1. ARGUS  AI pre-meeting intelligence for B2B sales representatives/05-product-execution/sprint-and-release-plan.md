# Sprint and Release Plan

## Methodology
The capstone describes Scrum with short iterations and continuous delivery. Planning occurred at iteration boundaries, while releases shipped as soon as a change was ready and checks were green.

## Timeline

| Phase | Window | Milestone | Status in report |
|---|---|---|---|
| A — Discovery and problem definition | 6 Apr–19 Apr | Review mining, problem statement, ICP, value proposition, business model | Done |
| B — Design and technical specification | 1 Jun–14 Jun | Architecture, sources, trust constraint, brief contract | Done |
| C — Build and release | 15 Jun–28 Jun | Product built; stable 2.0 on 28 Jun | Done |
| D — Phase 2 submission and GTM | 29 Jun–6 Aug | Submission, demo, launch assets | In progress |
| E — Pilot and iterate | 7 Aug–31 Oct | Design partners, feedback, calendar beta, paid-tier decision | Planned |

## Iteration history

| Sprint | Dates | Increment |
|---|---|---|
| 0 | 6 Apr–19 Apr | Discovery, review mining, problem statement, ICP, competition and business model |
| 1 | 15–17 Jun | Input, model abstraction and entity identification |
| 2 | 18–21 Jun | Parallel evidence gathering, self-routing, soft failure, six source categories; five source-access bugs fixed |
| 3 | 22–24 Jun | Six-section brief, citations, unsupported-claim removal, sparse brief and speed budget; three synthesis bugs fixed |
| 4 | 25–26 Jun | Grounding checks, resilience tests, golden accounts, live previews and progress streaming |
| 5 | 27 Jun | Follow-up, timing/cost, two-truths model, derived guidance, seller profile and seventh source |
| 6 | 28 Jun | Export, history, documentation and stable 2.0 |
| 7 | 29 Jun–6 Aug | Phase 2 report, interviews, wireframes, demo, PRD and web/UI polish |

## Delivery principles
- Short iterations expose drift early.
- Work-in-progress limit: two active items per person.
- Definition of done includes automated checks and live preview.
- Release when ready; do not hold completed work for an iteration boundary.
- Retrospectives should change product or process decisions.

## Learning examples recorded in the report
- Thin evidence on a low-footprint company led to the principle that a short honest brief is preferable to filling gaps.
- News-source rate limiting was traced to concurrency within a source; the resulting rule was to parallelise between sources, not necessarily within one source.
