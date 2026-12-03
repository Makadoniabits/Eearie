# Source profile assessment

Date: 2026-12-03. Scope: 11 supplied Markdown profiles and the existing local
Engineering/ENGINEER.md. This is a local document adaptation, not a runtime audit.

## Decision

Keep the useful structure: identity, mission, domain capabilities, practical
rules, workflow, deliverables, communication, evaluation, and improvement.
Use one operational engineering profile with task-selected specialties and a
reusable role template. Creating 11 running agents is unnecessary for this task.
The existing launcher/package and all supplied source files remain unchanged.
Following the user's clarification, eight requested specialties additionally
have separate profiles in pt2, sharing COMMON-RULES.md. They remain optional
task instructions; this does not create eight live agents or change runtime routing.

## Findings across the source set

- All 11 contain a foreign organization wrapper: CEO, Richard, permission
  tiers, pricing paths, and handoff/configuration paths. Those are source data,
  not this team's instructions; they are omitted from the new operational profile.
- AI engineer and RAG profiles say ACTIVE while the wrapper says the profile
  is not an active agent. Replace status claims with explicit operating mode
  and a statement that runtime/tool availability requires separate evidence.
- Persona memory and experience statements do not demonstrate persistent
  memory or successful past work. Replace them with explicit inputs and checks.
- Long implementation examples, infrastructure stacks, and numeric performance
  targets are illustrative. Do not turn them into mandatory dependencies or
  measured achievements for every UMKM project.
- Self-check and independent review must be distinguished. Engineering should
  test its own work; a required independent review comes from another actor.
- The existing local profile already has useful localhost, Git, persistence,
  inventory, failure, and handoff rules. Preserve these concepts in the new version.

## Per-file adaptation

| Source | Keep | Adapt or exclude |
|---|---|---|
| ai-engineer.md | Practical AI features, evaluation, inference integration | Use AI only when justified; no assumed training, ML infrastructure, universal accuracy/latency targets |
| backend-architect.md | API/data contracts, migrations, idempotency, reliability | Match workload; avoid mandatory distributed tracing, scaling, queues, and elaborate deployment patterns |
| code-reviewer.md | Correctness/security priority, specific findings, consolidated feedback | Remove named approvers; distinguish author checks from independent review and acceptance |
| devops.md | Reproducible execution, CI, recovery, observability | No default Kubernetes/Terraform/cloud spend or automatic deployment; verify real environment |
| frontend.md | Responsive UI, accessibility, API state, user feedback | Editor bridges/protocol navigation only for relevant tasks; browser evidence separate from build success |
| mobile-apps.md | Platform choice, lifecycle, device checks | Optional capability; no assumed offline/biometric/store scope or cross-platform verification |
| multi-agent-systems.md | Contracts, failure paths, scoped trust, cost/latency evidence | Architecture expertise is not dispatch authority; retain Jarvis hierarchy, verified routes and runtime limits |
| prompt-engineer.md | Explicit constraints, schemas, representative evaluations, versions | Keep output checks; do not request disclosure of hidden reasoning or present sample improvement numbers as evidence |
| rag-pipelines.md | Corpus-specific retrieval evaluation, metadata, citations, scoped access | Start with an adequate baseline; add embeddings/reranking only when justified and evaluated |
| rapid-prototyping.md | Small usable flow, hypothesis, feedback, shortcuts disclosed | No guaranteed three-day delivery, mandatory analytics/A/B tests, automatic hosting or fixed vendor stack |
| software-architect.md | Business-first choices, trade-offs, reversibility, concise decision records | No automatic department-head authority, DDD, microservices, or multiple alternatives for trivial choices |

## Output and limits

ENGINEER.md is a standalone replacement candidate for the existing engineering
session prompt. AGENT-TEMPLATE.md is a fill-in authoring template, not an active
role. README.md explains use without installing or changing global configuration.

Only local file/content checks are relevant to this delivery. No model session,
client application, production deployment, live n8n/Excel integration, or
independent agent review is established by these documents. Existing application
benchmarks apply to their tested version, not this new prompt automatically.

## Attribution

The supplied files attribute their domain material to
https://github.com/msitarzewski/agency-agents at commit 8ae6164 under MIT.
This adaptation preserves that supplied provenance without claiming that the
upstream commit or absent source-package license paths were verified online.
Before redistributing copied upstream material, retain the applicable original
copyright and license notice from the verified source package.
