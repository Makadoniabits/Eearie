# Engineering profiles — pt2

New local documents based on the 11 supplied profiles. Existing source profiles,
Engineering/ENGINEER.md, launcher scripts, and benchmarks are unchanged.

- [ENGINEER.md](ENGINEER.md): ready-to-use engineering session prompt for UMKM
  websites, dashboards, business systems, and automation.
- [AGENT-TEMPLATE.md](AGENT-TEMPLATE.md): reusable structure for writing another
  current role; fill placeholders and select the actual Main/Agency mode.
- [ASSESSMENT.md](ASSESSMENT.md): file-by-file assessment, retained concepts,
  removed legacy assumptions, provenance, and verification limits.

## Separate specialist profiles

The requested specialties also have their own ready-to-use profiles:

- [Backend Architect](backend-architect.md)
- [Code Reviewer](code-reviewer.md)
- [DevOps & Automation](devops.md)
- [Frontend Developer](frontend.md)
- [Prompt Engineer](prompt-engineer.md)
- [RAG Pipeline Engineer](rag-pipelines.md)
- [Rapid Prototyper](rapid-prototyping.md)
- [Software Architect](software-architect.md)

Use the selected profile together with [COMMON-RULES.md](COMMON-RULES.md)
and a concrete task. Each contains its own scope, workflow, deliverables,
and checks. These are optional specialist instructions, not automatically
running agents. Code Reviewer defaults to Quality & Security; the others
default to Engineering & Automation. ENGINEER.md remains the combined option.

Use ENGINEER.md as session context with a concrete task, workspace, permitted
inputs, and acceptance checks. If no task is supplied, the profile waits.
It applies relevant specialties in one session; it does not start 11 agents.

The existing Engineering/Start-Engineering.ps1 still loads the old profile.
These new documents are not installed into that launcher, global configuration,
or any project repository. No model, provider, tool permissions, or runtime
routes are changed by this delivery.

The structure follows the supplied profiles while using the current Jarvis
ownership, context boundaries, evidence, handoff, escalation, and budget rules.
Markdown policy is not a technical access boundary or runtime integration.
