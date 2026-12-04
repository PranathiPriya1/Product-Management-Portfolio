# ARGUS — AI Pre-Meeting Intelligence for B2B Sales Representatives

> **Brand promise: Never walk in blind.**

ARGUS turns scattered pre-meeting research into a concise, conversation-ready brief. It is designed for B2B sales representatives who need current account context quickly and need to verify where each claim came from.

**Product:** ARGUS  
**Live product:** https://argusnova.vercel.app  
**MVP demo:** https://youtu.be/DzI5YwuPApA  
**Team source repository:** https://github.com/punyamsingh/ARGUS  
**Jira project board:** https://argusnova.atlassian.net/jira/software/projects/ARGUS/boards/1  
**Figma design:** https://www.figma.com/design/pAKq50ZaYiBnS7oHXhJho9/ARGUSNOVA--UX-UI---Phase-2--Final?node-id=2001-3

> This repository documents the product-management work and the Phase 2 capstone submission. The product name is **ARGUS**. The string `argusnova` appears in the deployment URL and design-file URL; it is not the product name.

---

## 1. Product at a glance

| Item | Definition |
|---|---|
| Category | AI-assisted B2B sales preparation / pre-meeting intelligence |
| Primary user | Account Executive (AE) |
| Secondary user | Sales Development Representative (SDR) |
| Buyer | Sales Manager |
| Beachhead | Mid-market SaaS and consulting sales teams in India, typically 20–200 reps |
| Core job | Prepare a representative for a specific customer conversation |
| Core output | A six-section, source-backed ARGUS Brief |
| Key constraint | A claim without supporting evidence must not appear as fact |
| MVP speed target | Complete brief in under 60 seconds |
| Positioning | Prepare the rep for a conversation; do not merely provide another data dashboard |

## 2. The problem

A B2B sales representative can spend **45–60 minutes** gathering context from **6–10 sources** before a client meeting and still arrive with scattered notes. Existing sales-intelligence tools help users store, search, and retrieve information, but the representative still has to reconcile it, judge what matters, and prepare for the conversation. Reps may also re-check information against another source because data can be stale or difficult to verify.

**Problem statement**

> A B2B sales representative spends 45–60 minutes pulling context from 6–10 places before a client meeting, and still walks in with scattered notes instead of a brief — because the tools available are built to store and search information, not to prepare a person for a conversation.

### Research basis

The discovery work mined public 1–3 star reviews from Google Play, Apple App Store, G2, Capterra, Gartner Peer Insights and Trustpilot, with supplementary 2025–26 review analyses. Products examined included LinkedIn Sales Navigator, ZoomInfo and Apollo.io. Four recurring dissatisfaction patterns emerged:

1. Mobile and desktop experiences do not always match; filters and saved-search states can be lost.
2. Information can be out of date despite verification claims and premium pricing.
3. Commercial friction, including restrictive renewal practices, confusing credit systems and price increases.
4. Reps repeat work by checking tool output against LinkedIn or another source before acting.

The synthesis insight was that the gap was not simply another missing data source. The representative was still doing the hardest part: turning information from several tools into a useful meeting conversation.

## 3. The solution

ARGUS accepts three plain-language inputs:

- Company
- Person
- Meeting context

It identifies the intended company and person, gathers relevant public evidence concurrently, and synthesises the evidence into one brief. The representative can verify claims by opening their sources and ask follow-up questions against the same evidence set.

### The ARGUS Brief

The brief is organised into six sections:

1. **Snapshot** — who the company and person are, with dated context.
2. **Meeting objective** — a concise objective inferred from the supplied context.
3. **Talking points** — 3–5 current, specific openers phrased for conversation.
4. **Decision asks** — what the representative should seek in the meeting.
5. **Risk alerts** — negative or material signals that could catch the representative off guard.
6. **Buying signals** — expansion evidence such as hiring spikes, funding or growth indicators.

A section with insufficient supporting evidence should say so rather than being padded.

## 4. Product experience

### End-to-end user flow

![Original ARGUS user flow from the capstone, page 39](03-product-design/argus-original-user-flow-page39.png)

**Scope note:** the Phase 2 report states that export and brief history shipped, while a public shareable brief link was a next-release item. The final sharing step in the flow is therefore a planned growth-loop capability, not a claim that public sharing was already live.

### Three model-driven steps and the evidence-gathering system

![Original ARGUS agentic workflow from the capstone, page 45](04-ai-and-technical-understanding/argus-original-agentic-workflow-page45.png)

### Evidence-source behaviour

The report describes independent source applicability, concurrent collection, timeouts and failure handling in text. It does not provide a separate source-orchestration diagram.

The report identifies seven public evidence-source categories: public reference data, company websites, public job postings, news coverage, public company filings, financial market data and open-source footprint. Representative source applicability varies by company; for example, public filings may not apply to a private company. Rep-supplied documents such as an RFP, buyer-shared deck or prior-call notes can also be attached and treated as evidence.

### Evidence and trust model

The report's evidence rule is documented in prose: factual claims need resolvable sources or are dropped; derived guidance must follow from sourced claims and be labelled as reasoning. No separate claim-verification flowchart is provided.

ARGUS separates two kinds of content:

- **Sourced claims:** statements about the company or person. Each must cite the evidence it came from or be dropped.
- **Derived guidance:** suggested questions, fit hypotheses and meeting angles. These must follow from sourced claims and be presented as reasoning rather than factual claims.

The product principle is **citation-or-drop**. Thin evidence should produce a shorter, transparent brief, not invented completeness.

## 5. Personas and user needs

| Persona | Role | Need / motivation | Product relevance |
|---|---|---|---|
| Rhea Nair | Primary user; Senior Account Executive, mid-market SaaS | Prepare for important meetings quickly; trust the information enough to use it | Speed, evidence visibility, useful talking points |
| Karan Bhatt | Secondary user; Sales Development Representative | Prepare at higher volume without repeating manual research | Fast activation and repeatable brief generation |
| Sudha Iyer | Buyer; Regional Sales Manager | Understand adoption and whether the tool improves team preparation | Usage visibility, team value and eventual workspace capability |

The Phase 1 ICP describes B2B organisations with 20+ quota-carrying reps, average contract value of ₹10 lakh or above and multiple meetings per opportunity. The beachhead is mid-market SaaS and consulting sales teams in India, typically 20–200 reps.

## 6. Product strategy and positioning

**Positioning statement**

> For B2B sales reps who have to walk in prepared, ARGUS is the pre-meeting intelligence agent that turns 45 minutes of scattered research into one conversation-ready brief in under a minute — unlike CRM AI add-ons and data platforms, every claim in an ARGUS brief shows its source.

### Why this segment

| Segment | Profile | Fit |
|---|---|---|
| S1 — Enterprise field sales | 200+ reps, long cycles, large accounts | Strong potential, but slower procurement |
| S2 — Mid-market SaaS and consulting | 20–200 reps, consultative selling, CRM in place | Strongest beachhead |
| S3 — SMB / founder-led | Small teams selling themselves | Useful freemium audience; weaker revenue fit |
| S4 — High-velocity transactional sales | Short calls, thin deals, volume-led | Poor fit because preparation matters less |

### Lean Canvas summary

| Block | ARGUS definition |
|---|---|
| Problem | 45–60 minutes of scattered research, stale data and repeated verification |
| Customer segments | Primary: B2B AEs at organisations with 20+ quota-carrying reps and ₹10 lakh+ ACV. Secondary: SDRs and Sales Managers |
| Unique value proposition | Turn 45 minutes of scattered research into a conversation-ready brief in under a minute, with every claim sourced |
| Solution | Three inputs, cited six-section brief, evidence-grounded follow-up, honest sparse brief, separated derived guidance, rep-supplied documents |
| Channels | Product-led freemium, founder-led LinkedIn, sales communities, shared-brief loop; later CRM marketplaces and direct enterprise |
| Revenue streams | Freemium; Professional ₹1,000–2,500/user/month; Enterprise ₹3,500–5,000 negotiated annual |
| Cost structure | AI inference, data/API access, hosting, database and document storage, monitoring, team time |
| Key metrics | Briefs actively used per rep per week; time-to-first-brief; retention; free-to-paid conversion; hallucination reports per 1,000 briefs |
| Unfair advantage | Trust architecture and citation-or-drop checks, plus rep-supplied documents that enrich the evidence base |

Pricing and launch targets in the capstone are proposed business-model assumptions, not demonstrated commercial performance.

## 7. MVP scope and prioritisation

### MVP hypothesis

> A rep will trust and use an AI-written brief if — and only if — every claim in it can be checked at a glance.

### Original feature prioritisation matrix (capstone page 15)

![Original ARGUS feature prioritisation matrix](03-product-design/argus-original-feature-prioritisation-page15.png)

### MoSCoW prioritisation

| Priority | Scope |
|---|---|
| Must | Three inputs; identify company/person; gather relevant sources concurrently; write only from gathered evidence; source on every claim; one-screen six-section brief; under-60-second target; survive source failure; honest sparse brief |
| Should | Follow-up questions; monitoring; more evidence sources; export and history; derived guidance |
| Could | Shareable brief link; in-product feedback; seller profile |
| Won't this release | CRM integration; calendar trigger; LinkedIn/social signals; team workspace; mobile app; voice mode; billing |

The capstone's release history states that follow-up Q&A, monitoring, additional sources, export and history, derived guidance, seller profile, optional sign-in and rep-supplied attachments were added after the MVP was validated. Do not retroactively describe all later additions as original MVP scope.

### Prioritisation rationale

- CRM integration was deferred because it adds cost and tests coverage before the core trust hypothesis is settled.
- Calendar-triggered briefs were deferred because automated delivery should follow evidence that users value the brief.
- LinkedIn/social signals were excluded because the team identified no legitimate free data route and considered behind-login scraping too fragile and legally risky.
- Team workspace was gated on evidence of team demand.
- Voice mode was closed as a Won't Do because a spoken claim is harder to inspect and verify at the moment it is consumed.

## 8. Requirements and success metrics

### Product goals

| Goal | Metric | Target stated in PRD |
|---|---|---|
| Reduce preparation time | Median time from input to brief read | Under 5 minutes, from 45–60 minutes |
| Earn trust | Hallucination reports per 1,000 briefs | Under 2% |
| Build a habit | Briefs actively used per rep per week (North Star) | 70%+ of active users open their briefs |
| Prove activation | Signup to first brief | Under 5 minutes for 60%+ of signups |

These are stated targets, not measured outcomes.

### Functional requirements

| ID | Requirement | Priority in PRD |
|---|---|---|
| FR-1 | Accept exactly three freeform inputs: company, person and meeting context | Must |
| FR-2 | Resolve inputs to a specific company and person; surface ambiguity for confirmation | Must |
| FR-3 | Gather evidence from all applicable public sources concurrently | Must |
| FR-4 | Each source self-determines applicability and is skipped cleanly when irrelevant | Must |
| FR-5 | Each source has an independent time limit; one source failure does not fail the brief | Must |
| FR-6 | Produce a six-section brief on one screen | Must |
| FR-7 | Every claim carries a resolvable source reference; one-click verification | Must |
| FR-8 | Drop claims without a source | Must |
| FR-9 | Thin evidence produces a shorter brief with gaps stated | Must |
| FR-10 | Complete brief returned in under 60 seconds | Must |
| FR-11 | Follow-up questions answered from the brief's own evidence; honest “not found” otherwise | Should |
| FR-12 | Per-brief record of steps, timing and cost for quality review | Should |
| FR-13 | “Report a claim” control on every brief line, routed same day | Should — next release |
| FR-14 | Shareable read-only brief with attribution footer | Should — next release |
| FR-15 | Accept rep-supplied documents as evidence; cite supported claims and drop unsupported ones | Should |
| FR-16 | Optional sign-in; briefs can be generated without an account; saved briefs are account-owned | Should |

### Non-functional requirements

- **Performance:** under 60 seconds; per-source progress makes waiting legible.
- **Reliability:** graceful degradation; reduced coverage is stated rather than turning a partial source failure into a blank error.
- **Privacy and ethics:** public professional sources and rep-supplied documents; no personal-life data; account ownership and deletion rules apply to saved briefs and attachments.
- **Cost:** per-brief AI cost is observable; model-tier routing was described as a cost lever but remained on the To Do board in the report.
- **Quality:** grounding checks block releases; a wrong-brief report is a Priority-1 issue.

## 9. AI, agentic behaviour and technical understanding

### Where generative AI is used

| Step | Model responsibility | Why it is useful |
|---|---|---|
| Identify | Interpret freeform meeting input and resolve company/person | People describe meetings naturally; the product maps that wording to specific entities |
| Synthesise | Turn gathered evidence into the six-section brief | Converts collected information into something usable in a conversation |
| Follow-up | Answer further questions from the same evidence and show sources | Enables deeper exploration without starting another research cycle or going beyond the evidence |

### What makes the gathering agentic

- Sources determine whether they are relevant for the specific company.
- Applicable sources are consulted concurrently.
- Each source has its own time limit and fallback; one failure does not bring down the brief.
- The evidence set can expand by adding a source with its applicability conditions.
- Rep-supplied documents can enter the same evidence store as public sources.

### High-level system view

No standalone implementation architecture diagram is included in the submission. The original workflow diagram is shown above; it should not be relabelled as a system architecture.

**Diagram interpretation:** this is a conceptual architecture reconstructed from the report's described components and flow. It is not a source-code-level deployment diagram and does not assert specific cloud services, databases, model vendors or API implementations not named in the report.

### Model and evidence guardrails

- The model provider is behind a swappable layer, avoiding a product-level commitment to one provider.
- The brief-writing step can only use the evidence gathered for that brief.
- Unsupported factual claims are dropped.
- Derived guidance is labelled as judgement and must follow from sourced claims.
- A thin evidence set produces a short, honest brief.
- Automated grounding checks and resilience tests run on every change.
- The product records per-brief timing, sources and cost for review.

## 10. Delivery, Scrum and Jira

The report describes Scrum with short iterations and continuous delivery. Work was planned against a shared prioritised backlog, with releases made when changes were ready and checks passed rather than being held until the end of an iteration.

### Delivery timeline

| Phase | Window | Milestone | Reported status |
|---|---|---|---|
| A — Discovery and problem definition | 6 Apr–19 Apr | Review mining, problem statement, ICP, value proposition and business model; Phase 1 submitted | Done |
| B — Design and technical specification | 1 Jun–14 Jun | Architecture, evidence sources, trust constraint and brief contract specified | Done |
| C — Build and release | 15 Jun–28 Jun | Product built and released; stable 2.0 on 28 Jun | Done |
| D — Phase 2 submission and GTM | 29 Jun–6 Aug | Phase 2 document, demo, launch assets | In progress in report |
| E — Pilot and iterate | 7 Aug–31 Oct | Design-partner teams, feedback, calendar-trigger beta, paid-tier decision | Planned in report |

### Iteration history

| Iteration | Dates | Increment |
|---|---|---|
| 0 | 6 Apr–19 Apr | Discovery, review mining, problem statement, ICP, competitive landscape and business model |
| 1 | 15–17 Jun | Three-field input, provider-agnostic model layer, company/person identification |
| 2 | 18–21 Jun | Parallel gathering, self-routing sources, soft failure, six initial evidence sources; five source-access bugs fixed |
| 3 | 22–24 Jun | Six-section brief, citations, dropping unsupported claims, sparse-brief behaviour, sub-minute budget; three synthesis bugs fixed |
| 4 | 25–26 Jun | Grounding checks, resilience tests, golden-account checklist, live preview and progress streaming |
| 5 | 27 Jun | Follow-up Q&A, timing/cost recording, two-truths content model, derived guidance, seller profile and seventh evidence source |
| 6 | 28 Jun | Export, recent-brief history, documentation and setup guide; stable 2.0 |
| 7 | 29 Jun–6 Aug | Phase 2 submission, interviews, wireframes, demo, PRD and web-presence/UI polish |

### Jira summary

The report records **9 epics, 95 work items and 8 sprints (0–7 plus backlog)**, with 13 bugs found and fixed during the build. Workflow: Idea → To Do → In Progress → Testing → Done.

The nine epics cover discovery/problem definition; brief engine; evidence sources; trust and quality; follow-up Q&A and observability; release engineering/documentation; go-to-market and Phase 2 submission; web presence/UI polish; and pilot/roadmap.

These are team-level project execution facts. They should not be represented as work personally completed by one team member unless that ownership is independently evidenced.

## 11. User journey

![Original Rhea user journey map from the capstone, page 40](03-product-design/argus-original-user-journey-page40.png)

The journey illustrates the intended experience, not measured user behaviour or validated retention.

## 12. Original wireframes and UI design

The original wireframe sheet from the Phase 2 submission is included below. It covers input, progress, brief, source panel, sparse state, follow-up thread and share view.

![Original ARGUS wireframes from capstone page 44](03-product-design/argus-original-wireframes-page44.png)

## 13. Testing and validation

Testing is designed around the trust constraint.

| Test layer | What is checked | Cadence |
|---|---|---|
| Build and behaviour | Product builds and behaves consistently | Every change |
| Grounding | No brief claim is unsupported by gathered evidence | Every change |
| Failure behaviour | Broken or timed-out sources lead to thinner, honest briefs | Every change |
| Speed | Brief stays within time budget; new sources fit remaining budget | Every change / review |
| Preview | A live, shareable version is available before release | Every change |
| Golden accounts | Rich public company, low-footprint private company and ambiguous company | Before release |
| Observability | Time, cost and contributing sources are recorded per brief | Continuous |

### Demo evidence

The recorded demo walks through one brief end to end: three inputs, source collection, a six-section brief arriving within a minute, one-click claim verification, a second company with little public footprint producing a shorter brief, and a follow-up answer grounded in the same evidence.

The `/demo` experience uses a fixed store of real, clickable public sources; the brief is generated live by the model over that evidence. Demo records are explicitly labelled as demo data.

## 14. Ethical considerations

| Risk | Product stance / mitigation described in the report |
|---|---|
| Privacy of the person being researched | Use public professional sources and rep-supplied documents; no personal-life sources or behind-login scraping; on-demand briefs; no cross-account dossier |
| False claims | Citation-or-drop; automated grounding checks; short honest briefs when evidence is thin |
| Bias in synthesis | Neutral framing; claims link to sources so users can judge the source context |
| Misuse outside sales | Business-context framing, terms prohibiting non-business profiling and volume limits |
| Transparency | Make AI-generated nature and coverage gaps visible; one-click claim verification |
| Respect for sources | Summarise and link out rather than reproducing source material wholesale; honour access terms |
| Over-reliance | Position brief as preparation, not a script; keep sources visible and the rep responsible for judgement |
| Confidential attachments | Account ownership checks; attachments used for the brief they were supplied for, not for model training or cross-account sharing; deletion with the brief |

## 15. Go-to-market and growth

### Launch plan described in the capstone

The creative concept is the **60-Second Brief Challenge**: invite sales reps to name an upcoming meeting and receive a live-generated brief. It demonstrates the product, tests the speed promise and creates content.

| Stage | Actions |
|---|---|
| Pre-launch | Recruit 10 design-partner teams; publish founder posts with real briefs; open waitlist; prepare Product Hunt assets and community AMAs |
| Launch week | Product Hunt launch; run the challenge on LinkedIn and sales communities; publish brief teardowns; activate waitlist users with a pre-filled first brief |
| Post-launch, weeks 2–5 | Build weekly habit through a Monday briefing email; publish design-partner case studies; ship in-product feedback |
| Post-launch, weeks 6–13 | Open Professional billing; run sales-leader webinar; test shared-brief loop; review go/no-go against mission targets |

The report's 90-day mission targets are 500 signups, 100 weekly active brief users, 10 design-partner teams and the first 20 Professional conversions. These are planned targets, not achieved results.

### Growth loop

![Original ARGUS growth loop from the capstone, page 43](02-product-strategy/argus-original-growth-loop-page43.png)

**Status:** the report describes the public shareable brief link as a next-release item. Treat this as a proposed growth mechanism until the share feature is confirmed live.

## 16. Roadmap and open questions

### Next release / later opportunities

| Item | Status in report |
|---|---|
| Report a claim | Next release |
| Shareable read-only brief | Next release |
| First-activation polish / pre-filled example | Next |
| Calendar-triggered brief beta | Phase E |
| Bulk briefs for SDRs | Later |
| Team workspace | Later; gated on enterprise demand |
| CRM integration | Deferred pending trust validation |
| Social activity source | Blocked: no compliant free route identified |
| Voice mode | Closed as Won't Do |
| Model-tier routing | Designed cost lever but still To Do in the Jira summary |

### Open questions in the PRD

1. What free-tier brief limit is generous enough to activate SDRs while leaving a reason to upgrade?
2. Would calendar-triggered briefs need read access only or write access as well?
3. As non-India signups arrive, should pricing localise or remain in INR?

## 17. Individual contribution and collaboration

The capstone contribution table credits **Potu Pranathi Priya** with **user research — competitive review mining, problem definition, personas and user interviews**.

The broader project was collaborative. Other team members were credited with product build and architecture; design and UI; customer discovery and quality validation; and business model, competitive positioning, prioritisation and go-to-market.

This portfolio documentation therefore distinguishes the documented individual research contribution from team-level product, design, architecture and execution outcomes. It does not claim that the individual contributor personally coded the product, built the architecture or owned all Jira delivery.

## 18. Project reflection

ARGUS demonstrates a product decision shaped by a clear user problem and a non-negotiable trust constraint. The most important product choice was not simply adding generative AI to sales research; it was structuring the workflow so that evidence gathering, synthesis and follow-up remain bounded by what can be verified.

The central trade-off is deliberate: a shorter brief with visible gaps is preferable to a complete-looking brief containing unsupported claims. That principle influenced the MVP boundary, source orchestration, content model, testing strategy and roadmap.

---

## Repository contents

The supporting Markdown files below expand the key sections of this README. The diagrams shown here are the original figures extracted from the Phase 2 submission. No independently designed Mermaid diagrams are presented as project artefacts.

- `01-product-discovery/` — problem, research, personas, interviews and value proposition
- `02-product-strategy/` — vision, market positioning, Lean Canvas and metrics
- `03-product-design/` — journey, flows, requirements, prioritisation and design decisions
- `04-ai-and-technical-understanding/` — conceptual architecture, AI workflow, trust and responsible AI
- `05-product-execution/` — roadmap, delivery plan, Jira summary and contribution
- `06-product-evaluation-and-future-scope/` — validation, risks and future opportunities
- `07-product-demo/` — demo walkthrough and evidence notes

## Source and accuracy note

This portfolio is based on the 51-page ARGUS Phase 2 capstone submission. Targets, planned work, proposed pricing, roadmap items and conceptual diagrams are labelled as such. Product links and external project resources may require permissions. Do not publish interview recordings, personal data, private credentials or restricted project information.
