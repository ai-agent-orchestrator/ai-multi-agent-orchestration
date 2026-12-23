# AI Multi-Agent Orchestration

<p align="center"><b>Run three multi-agent systems as one.</b><br>
The goal is simple: spend less time on mechanical work and more on research, strategic planning, decisions and action, across a wide and deep range of areas. I run these systems on myself first and measure what they change before offering them to anyone else.</p>

[![Three agents that turn together: Multi-Agent Orchestrator, Researcher, NightCoder](assets/diagrams/three-gears-dark.png)](assets/diagrams/three-gears-dark.svg)

| Year | Goal |
| --- | --- |
| 2026 | 1. **Researcher** finds and decides, **NightCoder** builds overnight, **Life Organizer + Life Balancer** turn it into daily action.<br>2. Develop **commercial Legal and Medical AI multi-agent programs** on the same engine. |
| 2027 | Advance and commercialize: deeper domain-specific agents (legal, medical) and function-specific components with improved agents, taken to market. |

| | Agent 1 · Researcher | Agent 2 · NightCoder Relay | Agent 3 · Life Organizer + Life Balancer |
| --- | --- | --- | --- |
| Job | turn feeds and long AI-chat drafts into reviewed research and decisions | build code overnight from specs and verify it | turn results into daily and weekly action, keep life areas in balance |
| Agents | local Llama · Google AI · Claude (verification) | Claude (CTO, specs) · Codex CLI | owner · Google AI · Claude |
| Core idea | a free local filter first; paid search only on what survives | never trust the coder's report: re-run tests, guard the diff, never push | three clear roles, one checklist, a weekly look back |
| Human step | approve what leaves the device, decide | review and merge | set priorities, act |
| Status | pipeline built and offline-tested; engine being rebuilt | in daily use; v2.2 in development | concept design, private |

[![Development workflow and 1.0 runtime: Spring Boot API, FastAPI, basic keyword filter, vector RAG, model API call](assets/diagrams/orchestration-architecture-dark.png)](assets/diagrams/orchestration-architecture-dark.svg)

*Development workflow and the public 1.0 runtime.*

A portfolio hub for designing, building and verifying **multi-agent system harnesses**: role separation between models, a basic input filter and a simple retrieval layer. The designs below are in active development. Status labels in each table state what is implemented, what is a design, and what is an extension.

## Who am I

```text
Medical background
+ Legal dispute structuring experience
+ Ontology-driven thinking
+ AI-native PM / backend orchestration
= Legal/Medical AI Technical PM
```

## Three Multi-Agent Systems

### Agent 1 · Researcher (Draft to Done)

Long brainstorming drafts and feeds are summarized for owner review. The public version uses a basic single vector RAG (LangChain + one vector store): it searches the draft, builds a short brief for the model and leaves the decision to the owner.

| Built or measured | Extension |
| --- | --- |
| Draft to Done pipeline: inputs, redaction, local summaries, tiers, tables, AI Mode pack, board, Calendar and Tasks (offline tests) | Real-account runs |
| Basic vector retrieval on a synthetic set ([legal-intake-fastapi-lab](https://github.com/ai-agent-orchestrator/legal-intake-fastapi-lab)) | |

### Agent 2 · NightCoder Relay

Claude or the owner writes specs. The relay hands them to a coder CLI one by one through the risk and cost gateway, re-checks everything the coder claims, and returns patches with a report.

**Concept design**

[![Relay concept: specs, the agent risk and cost gateway, coder lanes, verification, outbox and owner merge](assets/diagrams/agent1-relay-concept-dark.png)](assets/diagrams/agent1-relay-concept-dark.svg)

**Current prototype**

[![Relay prototype: what is built and tested offline, and the extension steps](assets/diagrams/agent1-relay-prototype-dark.png)](assets/diagrams/agent1-relay-prototype-dark.svg)

| Built (offline tests) | Extension |
| --- | --- |
| Start-plan wizard and credit-aware scheduler (N9b–d) | N8 Codex ⇄ Claude Code builder-reviewer loop through the gateway |
| Spec headers, parallel lanes, `after:` dependencies (N5–N6) | Claude coder with a verified subscription login (runs use `coder: codex` today) |
| Subscription-only coders, clean environment, unsafe-spec refusal, hard caps, screen guard (N9a–f) | Two unattended nights on real accounts |
| Gates 1–4, one fix round, rollback, outbox, status page (N1–N7) | Agent Risk Gateway extracted as a shared module |

### Agent 3 · Life Organizer + Life Balancer (CEO-CTO-Coder)

Not more agents, but three clear roles, one controlled axis in the middle, and a weekly look back. The **Life Organizer** turns ideas into small tasks, filters research before it reaches a coder, keeps every agent on a checklist. The **Life Balancer** compares, per life area, what the person did and what AI did; AI work counts only after the person approves it.

**Concept design**

[![CEO-CTO-Coder: human CEO, Life Organizer middle axis, CTO and Coder execution, Life Balancer weekly mirror](assets/diagrams/agent3-ceo-cto-coder-concept-dark.png)](assets/diagrams/agent3-ceo-cto-coder-concept-dark.svg)

| Part | Role |
| --- | --- |
| CEO · person + Google AI | think, research, decide; approve anything irreversible |
| Life Organizer | Action Plan (ideas → tasks) · basic keyword filter · Checklist + Alarm |
| CTO · Claude / Coder · Codex via NightCoder Relay | specs and review / gated, capped overnight implementation (agent 2) |
| Life Balancer | weekly mirror of human vs AI activity per life area, against the person's own weights |

**Status:** concept design for personal use. Some guard pieces already exist in agent 2 (masking, hard caps, stop file, test gates); the rest is design. Implementation is kept private..

The earlier research-harness flow ([diagram](assets/diagrams/research-harness-flow-dark.svg)) is the intake and review shell that this design keeps.


## Implementation and Extension Plan

The foundation below is implemented at demo scope. Everything under "Extension" is in active design or development, and each row links to its repository.

| Stage | Track | Scope | Status |
| --- | --- | --- | --- |
| Foundation | API and persistence | Java 21 · Spring Boot · REST · JSON contracts · JPA / SQL | Implemented (demo scope), [legal-ai-intake-system](https://github.com/ai-agent-orchestrator/legal-ai-intake-system) |
| Foundation | Concurrency | Virtual Threads · asynchronous HTTP calls · SSE | Implemented (demo scope) |
| Foundation | Client and operations | React · Vite · Actuator · Prometheus | Implemented (demo scope) |
| Foundation | Application controls | Authentication · basic keyword filter · audit log | Implemented (demo scope) |
| Extension | Async execution | Spring Boot virtual threads with bulkhead and circuit breaker; FastAPI asyncio with cancel-safe billing; measured before and after | Design and phase specs, measurements pending, [spring-fastapi-async-refactor](https://github.com/ai-agent-orchestrator/spring-fastapi-async-refactor) |
| Extension | Memory layer | Spring authorizes, FastAPI executes, memvid remembers: case-level memory files, authorization before file access, source-linked evidence | Architecture proposal, integration and production security not yet validated, [spring-memvid-ai-backend](https://github.com/ai-agent-orchestrator/spring-memvid-ai-backend) |
| Extension | Agent 1 · Researcher (Draft to Done) | Local intake, masking, cost ledger, local cards, reviewed research packs (see above) | In development, [nightcoder](https://github.com/ai-agent-orchestrator/nightcoder) |
| Extension | Agent 1 · Retrieval | Single vector RAG (LangChain + one vector store) | Prototype |
| Extension | Agent 2 · NightCoder Relay | Spec inbox, lanes, scheduler, gates, subscription-only coding agents, hard daily caps | In development, [nightcoder](https://github.com/ai-agent-orchestrator/nightcoder) |
| Extension | Legal intake product | Spring Boot + FastAPI hybrid with memvid memory; commercialization as an extension | In development, [legal-ai-intake-system](https://github.com/ai-agent-orchestrator/legal-ai-intake-system) |
| Extension | Agent 3 · Life Organizer + Life Balancer | Life Organizer (Action Plan, filter chain, Checklist + Alarm, exception routing, weekend→weekday context bridge) and Life Balancer (weekly human vs AI review) | Concept design, private repository |
| Extension | Shared harness core | Extract the common layer (role contracts, basic filter, memory boundary) so new domain modules attach to it | Extension |
| Extension | Agent execution security | NVIDIA NemoClaw / OpenShell for supported agent runtimes | Extension |
| Extension | Inference workers | Meta Llama | Model version and hosting to be selected and validated |

The inference-worker model for this extension is [Meta Llama](https://github.com/meta-llama/llama-models). The exact model version and hosting option remain to be selected and validated. A basic input filter stays in front of the model regardless of model choice.

## Direction

Going forward, my work concentrates on **multi-agent system harness engineering**: a reusable core for role separation, a basic filter and memory, with domain modules (research, overnight development, legal intake) attached to it. Each design is built in small steps, written down with its limits, and checked by tests and measurements before it is described as working.

## More in this repository

| Document | What it covers |
| --- | --- |
| [AI-assisted development playbook](AI_ASSISTED_DEVELOPMENT_PLAYBOOK.md) | Lessons from building with AI assistance: AI output becomes useful once it is tested against real workflow, feedback and documentation |
| [AI ecosystem stack watch](AI_ECOSYSTEM_STACK_WATCH.md) | The multi-agent development and control stack in practice |
| [Portfolio projects](portfolio) | Selected projects connecting backend engineering, AI-assisted development and architecture learning |
