# Design: AI ops console

"AI operations" can mean two things:

1. **Operating AI systems** (MLOps / LLMOps): everything it takes to run models, agents and tools in production. Most of this doc covers that.
2. **AIOps**: using AI to run IT operations. It is layer 14.

Agents (layer 3) are the actors and MCP (layer 4) is how they reach tools and data. Almost every other layer is a control around those two.

---

## 1 · The fourteen layers

### 1. Model layer
- **Selection and routing:** choose a model per task by cost, speed and quality, with fallback across providers.
- **Versioning:** pin model IDs, track deprecations, and treat a silent model change as a breaking change.
- **Adaptation:** fine-tuning, LoRA adapters and distillation, with their data pipelines.
- **Self-hosting:** GPUs, quantization, batching and the serving stack.

### 2. Prompts and context
- Version prompts and review them like code.
- **Context engineering:** decide what enters the context window, in what order, and when to compact it.
- **Retrieval (RAG):** ingestion, chunking, embeddings, re-ranking, index freshness, and re-embedding when the embedding model changes.
- **Memory:** persistence between sessions, with scope, expiry and privacy.

### 3. Agents
- **Architecture:** a single agent, or an orchestrator with subagents; workflows with fixed steps versus loops the agent drives itself.
- **Tool design:** clear tool contracts, small tool surfaces, and error messages the model can recover from.
- **Planning and control:** step budgets, stopping conditions, detecting when an agent is stuck in a loop, and checkpoints so work can resume.
- **Long-running execution:** durable state, queues, retries mid-task, and pause and resume.
- **Sandboxing:** isolated environments for code execution, file access and browser control.
- **Permissions:** least privilege per tool, approval gates for irreversible actions (send, pay, delete, deploy), and dry-run modes.
- **Human in the loop:** approvals, handoff to a person, escalation, and a way for a human to take over mid-task.
- **Multi-agent coordination:** shared state, handoffs, avoiding conflicting writes, and limiting fan-out so cost stays bounded.
- **Identity:** an agent acts as a user, as a service account, or as its own principal, and this must be auditable.
- **Agent evals:** score whether the task got done, measured over whole trajectories, not single replies. Run them in simulated environments and replay real ones.
- **Agent observability:** traces at the step level, the reasoning behind each tool call, and cost per task rather than per call.
- **Failure modes:** runaway loops, wrong tool picked, made-up tool arguments, and partial side effects that need compensating actions.

### 4. MCP (Model Context Protocol)
- **Server lifecycle:** build, version, deploy and deprecate servers; local (stdio) versus remote (HTTP) transports.
- **Registry and discovery:** an internal catalog of approved servers, their owners, and what each one exposes.
- **Auth:** OAuth for remote servers, scoping each token to a user or a tenant, refreshing and revoking tokens. Keep credentials out of model context.
- **Tool surface hygiene:** tool names, descriptions and schemas are effectively prompts. Too many tools degrade tool selection, so curate them per use case.
- **Security:** tool descriptions can carry injected instructions (tool poisoning), a trusted server can be silently changed later, and one server's tool names can shadow another's. Content a server returns is untrusted. Pin and review servers like dependencies.
- **Data boundaries:** which servers may see which data, isolation between tenants, and controls that stop data leaving.
- **Gateways and proxies:** one central place for auth, rate limits, logging, policy enforcement and redaction.
- **Observability:** logs of each call to each server: caller, arguments, result size, latency and errors.
- **Compatibility:** protocol version negotiation and client-capability differences (resources, prompts, sampling, elicitation).
- **Cost:** tool definitions and large results use up tokens, so paginate and summarize at the server.

### 5. Evaluation and quality
- Offline regression suites that run on every prompt, model or tool change.
- An LLM as the grader, calibrated against human labels.
- Online evals: A/B tests, shadow traffic and canaries.
- Human review and labeling queues.
- Drift detection, both in the inputs and in provider behavior.

### 6. Observability
- End-to-end traces across LLM calls, agent steps and MCP calls, linked to sessions and tenants.
- Quality signals: feedback, edits users make, abandonment.
- Rules for redacting logs and how long to keep them, since prompts and tool results contain personal data.

### 7. Cost and capacity
- Metering tokens and tool calls per tenant, feature, user and agent task.
- Caching, batching and routing to smaller models.
- Budgets, quotas, rate limits and spend alerts, including caps on each agent run.

### 8. Reliability
- Retries, timeouts, and fallback across providers and models.
- Validating and repairing structured output.
- Idempotency and compensating actions for side effects.
- Graceful degradation, so the product still works without the AI path.

### 9. Safety, security and guardrails
- Defense against prompt injection, both typed in directly and arriving through documents, web pages, tool results and MCP servers.
- Input and output filtering: PII, toxicity, staying on topic.
- Least privilege, secrets kept out of context, and tenant isolation in retrieval and tools.
- Red-teaming, including agent-specific attacks (goal hijacking, getting data out through tool calls).
- Abuse monitoring.

### 10. Governance, risk and compliance
- An inventory of models, agents and MCP servers, with owners and risk tiers.
- Subprocessor lists, data flow maps and DPAs.
- Regulatory classification: EU AI Act, sector rules (insurance, finance, health), state laws.
- Audit trails: who, which agent, which model version, which tools, and what action was taken.
- Disclosure and consent for AI-generated content and automated decisions.
- Policies on IP and training data.

### 11. Data operations
- Turning feedback into eval sets and training sets.
- Synthetic data, including simulated tool environments for agents.
- Lineage from data to models and indexes.
- Deletion requests that also reach embeddings, caches, memory and fine-tunes.

### 12. Product and UX
- Designing for wrong answers: citations, confidence cues, undo.
- Showing what an agent is doing as it works, with a way to interrupt it.
- Feature flags and staged rollouts.
- Support playbooks for "the AI did something weird."

### 13. Organization and process
- Ownership and on-call for model quality, agent behavior and MCP servers, as distinct from uptime.
- Incident response for AI failures: harmful output, an agent acting wrongly, cost spikes.
- Managing several AI vendors.
- Internal enablement: approved tools and servers, usage policy, training.
- Measuring ROI.

### 14. AIOps (AI applied to IT operations)
- Anomaly detection, alert correlation and root-cause hints.
- Incident summaries and remediation that runs from runbooks, increasingly done by agents through MCP access to monitoring and deploy tools.

---

## 2 · The console in one sentence

A single control plane where every model, agent and MCP server is **registered, observed, evaluated, governed and paid for**. Today those jobs are spread across five to ten tools: tracing, evals, a gateway, a cost dashboard, a secrets manager, a policy engine and a ticket queue.

## 3 · Data model (the spine)

```
Tenant → App/Feature → Agent → Run → Step → ( LLM call | Tool call → MCP server )
```

Every node carries **version, owner, cost, latency, quality score and policy decisions**. If the spine is right, every screen is a query over it.

| Entity | Key fields |
|---|---|
| Tenant | id, tier (pooled, dedicated, own account), budget, residency, retention, allowed models, allowed MCP servers |
| App / feature | id, tenant, owner, risk tier |
| Agent | id, version, model pin, prompt version, tool scopes, step budget, cost cap, approval rules |
| Run | id, agent@version, tenant, user, trigger, status (running, waiting approval, done, failed, killed), cost, steps, eval score |
| Step | run, n, kind (llm, tool, approval, handoff), input/output (redacted), tokens, latency, cost, policy decisions |
| Model | provider, id, pinned version, price, deprecation date, fallback |
| MCP server | id, transport, version, pinned hash of tool definitions, owner, auth mode, tools[], granted to (agents × tenants) |
| Eval set / eval run | cases, grader, target version, score, pass/fail gate |
| Release | object (prompt, agent, model pin, server), from→to version, rollout %, status |
| Approval | run, step, action, requested by agent, decided by, decision, time |
| Prompt | id, versions (author, date, note, eval score), live version, used by agents, size in tokens |
| Index | source, embedding model, documents/chunks, last ingested, freshness target, failures, read by agents |
| Dataset | kind (eval, fine-tune), cases by origin (promoted run, hand-written, synthetic), last labeled, feeds eval set |
| Deletion request | tenant, subject, status per store (logs, traces, memory, embeddings, caches, eval sets) |
| Policy | rule as code, scope, action (allow, block, require approval, redact) |
| Audit event | append-only: actor (user or agent), action, object, version, time |
| Incident | kind (quality, safety, cost, tool, provider), severity, affected tenants, linked runs, timeline |

## 4 · Screens

The navigation is grouped by the question you're asking, not by discipline: **Operate** (Overview, Runs, Trace, Approvals, Incidents), **Quality** (Evals, Releases), **Build** (Inventory, Prompts, Gateway, MCP hub), **Data** (Data), **Govern** (Guardrails, Audit, Tenants) and **Spend** (Cost).

| Screen | What you see and do | Layers |
|---|---|---|
| **Overview** | Runs today, error rate, spend against budget, pending approvals, open incidents, eval gate status. | all |
| **Inventory** | One registry of models, prompts, agents, MCP servers, datasets and indexes, with owner, version, risk tier and which tenants use each. | 1, 2, 10 |
| **Runs (live)** | Active and recent runs, stuck or looping runs flagged, filter by tenant and agent, kill a run. | 3, 6 |
| **Trace explorer** | Replay a run step by step: context, tool chosen, arguments, result, cost. Promote a run to an eval set. | 3, 6, 11 |
| **Evals** | Eval sets, latest scores per version, the gate that blocks a release, a human review queue. | 5 |
| **Releases** | Versions of prompts, model pins, agent configs and servers; canary percentage; promote or roll back; deprecation calendar. | 1, 8, 12 |
| **Cost** | Spend by tenant, agent and model; cost per completed task; budgets and caps; anomalies. | 7 |
| **Prompts** | Every prompt with its live version, the agents using it, size and eval score; version history, a diff against the previous version, and set live. | 2, 5 |
| **Data** | Retrieval indexes with freshness and ingestion failures, eval and fine-tune sets by origin, lineage (source → index or dataset → agent), deletion requests tracked across every store, and data quality checks. | 2, 9, 10, 11 |
| **Gateway** | Route per feature, fallback chain, caching, rate limits, provider key status. | 1, 7, 8 |
| **MCP hub** | Approved servers, connections per tenant, tool curation per agent, pinned definitions with an alert when one changes, call log. | 4, 9 |
| **Approvals** | Inbox of irreversible actions agents want to take; approve or deny; take over the run. | 3, 9 |
| **Guardrails** | Injection detections, PII hits, blocked outputs, policy rules with a test bench, red-team log. | 9 |
| **Audit** | Append-only log, filterable, exportable for compliance. Data-flow map generated from real traffic. | 10 |
| **Incidents** | AI incidents with kind, blast radius by tenant, timeline, linked runs, runbook actions. | 13, 14 |
| **Tenants** | Per-tenant keys, models, MCP connections, budgets, residency and retention. | 7, 10 |

### MLOps, LLMOps and DataOps

These are lenses over the same console, not separate sub-consoles. Separate consoles would each need their own registry, permissions and audit log, which is the tool sprawl the console exists to remove.

| Lens | Covered by | Notes |
|---|---|---|
| **LLMOps** | Prompts, Gateway, Trace, Evals, Releases, Cost | Most of the console. |
| **DataOps** | Data, plus Evals for labeling | Indexes, datasets, lineage, deletions, quality checks. |
| **MLOps** | Inventory (models), Releases | **Deferred.** Out of scope until a connected system trains or self-hosts models. Then add training runs, an artifact registry and a GPU serving view under Build, and a training → eval → promote path in Releases. |
| **AgentOps** | Runs, Trace, Approvals, MCP hub | Layers 3–4. |

## 5 · Main workflows

1. **"Why did this happen?"** Start from a complaint, open the run, replay it, find the bad step, and promote it to the eval set.
2. **"Is it safe to ship?"** Change a prompt or model, run evals, compare scorecards, release to a 5% canary, watch it, then promote or roll back.
3. **"Why is the bill up?"** Spot a cost anomaly, trace it to the agent and tenant, find the loop or bloated context, then cap or fix it.
4. **"Can this agent do that?"** Check its scopes, look at the approval queue, and review the audit trail.
5. **"Add a new tool."** Register an MCP server, review its tool descriptions, pin the version, grant it to specific agents and tenants, and watch its calls.
6. **"Is the knowledge current?"** Spot a stale index on Data, see which agents read it, re-ingest, and check the eval scores of those agents.
7. **"Forget this person."** Open a deletion request and follow it until logs, traces, memory, embeddings, caches and eval sets are all cleared.

## 6 · What it is not

- **Not tied to any one system.** It has its own store, sign-in and tenant records. Systems connect through a documented ingest API and the gateway.
- **Not the runtime.** It observes and configures the gateway, agents and MCP servers, but stays out of their hot path beyond a thin gateway. A console outage must not take down production.
- **Not an agent builder.** Building agents is a separate concern; the console operates them.
- **Not a BI tool.** Export to a warehouse for deep analysis.

## 7 · MVP

The smallest version that is useful:

1. **Gateway with tracing** on every LLM and MCP call, tagged with tenant, run, step and cost.
2. **Trace explorer and cost view.**
3. **Registry** of agents and MCP servers, with version pinning.
4. **Approval inbox** for irreversible actions.
5. **Eval runner** that gates releases.

With those you can debug quality problems, control spend and say who is accountable. Everything else layers on top.

The prototype covers all sixteen screens with fake data so the scope can be judged. Only the five MVP pieces would be built first.

## 8 · Data handling

- Payload logging is opt-in per tenant. When it is off, only counts, costs and timings are stored.
- Payloads are redacted before they are written, not when they are displayed.
- Credentials never enter model context, traces or the audit log.
- Retention is set per tenant, and deletion requests cover every store.

## 9 · Open questions

1. Build or adopt tracing and evals.
2. Which gateway to use, and what runs in front of it for tenant tagging and policy.
3. Where payloads and metadata are stored, and default retention.
4. How operators and tenants sign in.
