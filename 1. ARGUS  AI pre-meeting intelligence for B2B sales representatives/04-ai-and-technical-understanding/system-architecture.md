# System Architecture — Source-Based Notes

The capstone describes a three-step model-driven product flow — Identify, Synthesise and Follow-up — supported by an agentic evidence-gathering system. The submission explains the product's three-step split and evidence-gathering design in prose, but it does not provide a separate, detailed system-architecture diagram. To avoid inventing an architecture and presenting it as a project artefact, this file records only the components explicitly described in the report.



## Components described in the report
- Web application and three-field input.
- Entity identification.
- Evidence orchestrator.
- Public evidence-source integrations.
- Rep-supplied document ingestion.
- Shared evidence set.
- Grounding/evidence guardrail.
- Brief synthesis.
- Follow-up Q&A using the same evidence.
- Per-brief observability for time, sources and cost.
- Swappable model-provider layer.

## Important limitation
The capstone does not specify every infrastructure vendor, database technology, service boundary, API contract or deployment topology. This diagram must not be represented as a verified implementation architecture or used to infer unnamed technologies.


## Diagram status

No standalone implementation architecture diagram is reproduced here because the capstone does not provide one with verified infrastructure boundaries, services, databases or API connections. The original product workflow diagram is included in `ai-agent-workflow.md` and should not be relabelled as a system architecture diagram.
