---
slug: caso-orca-cockpit-multiagente
title: Case study — Orca as a multi-agent cockpit
type: case-study
order: 9
summary: The evolution from one coordinator to separate direction, integration and packages, with cross-family auditing and verifiable acceptance.
tags: [orca, case-study, multi-agent, worktrees, orchestration]
related: [orquestacion, workspaces-y-worktrees, continuidad-y-observabilidad]
area: Orca
glyph: ◈
hue: rgba(236,95,189,.24)
---

# Case study — Orca as a multi-agent cockpit

## Starting point

A digital transformation project combined integrations, data, APIs, security and production operations. A single conversation could hold the context, but it became a bottleneck as soon as several fronts opened in parallel.

Launching agents without structure did not work either: it increased the risk of overlapping changes, contradictory decisions and lost context when switching sessions.

## The initial model

### Coordinating agent

A higher-capability agent operates on the main workspace. Its job is to:

- review the overall state;
- keep current decisions and constraints;
- prepare the plan;
- split the work into verifiable units;
- review implementations and audits;
- decide the next front.

The coordinator does not exist to implement everything. It exists so every task starts with enough context and comes back with comparable evidence.

### Implementers and reviewers

Bounded tasks are assigned according to cost, availability and each agent’s strengths. Different models and CLIs can coexist without changing the methodology.

Each worker gets:

- its own worktree and branch;
- an explicit scope;
- operational constraints;
- completion conditions;
- an expected way of delivering evidence.

Review agents are kept separate, when appropriate, from those who did the implementation.

## Initial operational flow

1. The coordinator inspects the project and prepares a task.
2. A worktree is created from a known base.
3. The implementer works within its scope.
4. It delivers changes, tests, risks and open items.
5. Another agent or the coordinator reviews the result.
6. Merging and any production action stay behind a human gate.

## Case evolution: V4, October 2026

The V4 documentation, reviewed on October 12, 2026, separated responsibilities previously concentrated in one coordinator. The earlier design remains part of the case history, and so does this section, because [V5](#evolution-v5-december-2026) changed the model allocation. At the time, the allocation distinguished three levels:

| Level | Assignment in this environment | Responsibility |
| --- | --- | --- |
| General direction | Opus | Conversation with the human operator, priorities and cross-cutting decisions |
| Integration | Sol at low effort | Reconstruct state, order dependencies and integrate package evidence |
| Package coordination | Sol at medium effort or Opus at low effort | Lead a bounded capability through acceptance |

These are project assignments, not universal recommendations or model equivalences. LIVE implementation uses Luna at high effort or Sonnet; auditing switches to the opposite model family. The package can use an inverted assignment: Opus coordinates, Sonnet implements, and Sol audits. Review from a different family adds a second perspective alongside the tests.

The current unit is **one capability, one Notion task, one branch, and one worktree**. Implementation, corrections, and audit share that branch and worktree. The reviewer works in read-only mode and records a separate verdict against the candidate. Parallelism happens across capabilities, and the package coordinator keeps ownership through handoff to integration.

**BUILD/LIVE and the three-part gate already existed in V3.** V4 permits narrowly scoped LIVE changes when they cover one section, preserve its contract, involve no deletions, and have a one-step rollback. The gate requires parity with CRM, an executable rollback, and cross-family audit. The Catalyst deployment wrappers require a structured `gate.json` for this LIVE path and reject a pending or incomplete gate. Deletions and tombstones still require explicit human permission.

General direction receives a decision queue grouped by urgency: incidents, unblocking decisions and non-urgent matters. The integrator gathers evidence; it does not interrupt the person for every update or treat a pending decision as implied permission.

### From merge to accepted outcome

A local test, a merged PR, and a production check are evidence of different events. One staged rollout package passed local checks and cross-family audit and was merged with the operational gate and LIVE application still pending. Its handoff preserved the candidate, the checks performed, and the remaining decision for the integrator.

The team tracks local readiness, integration, application, immediate postflight, and acceptance after the agreed operating cycle. The handoff records the latest milestone actually demonstrated, the remaining work, its owner, and the next piece of evidence.

Before resuming, reconcile active workers and worktrees with Git, the task record, and the systems that show what is running. The [continuity guide](/en/entrada/continuidad-y-observabilidad) explains where each piece of evidence lives. These examples come from anonymized project records reviewed on November 17, 2026.

## Evolution: V5, December 2026

As of December 16, 2026, according to the operator, the allocation changed in three ways. Package coordination allows two schemes of equal standing, cross-family audit is concentrated in a single stage with rules based on who implemented, and wildcards without a fixed role appear. The operator reported no changes to the unit of work, the LIVE gate, permissions for deletions, or the decision queue; this revision keeps them as described in V4.

| Level | Assignment in this environment | Responsibility |
| --- | --- | --- |
| General direction | Opus at medium effort | Conversation with the human operator, priorities and cross-cutting decisions |
| Integration (master coordinator) | Sol at low effort; medium only when needed | Reconstruct state, order dependencies and integrate package evidence |
| Package coordination | Sol medium coordinates and Luna high implements, or Opus low coordinates and Sonnet implements | Lead a bounded capability through acceptance |
| Cross-family audit | Depends on who implemented (see below) | Independent verdict at the LIVE gate or on request |
| Wildcards | Fable on the Claude side and Astra on the Codex side | No fixed role; only the operator launches them |

As in V4, these are project assignments, not universal recommendations or model equivalences.

### Two package schemes, one human decision

Neither scheme is the main one or the exception. The human operator chooses each week which one is used, based on how load is spread across the available families. It is a human capacity decision, not an automatic router: no agent switches schemes because it detects low quota or a hard task. The [human quota protocol](/en/entrada/protocolos-humanos-cuota-rct-overdrive) applies the same idea: alerts inform and the person decides.

Fixing the scheme per week rather than per task has a practical consequence that we infer from the design. Packages opened that week share the same allocation, so the auditing family is settled before work starts and is not renegotiated at every handoff.

### Cross-family audit in a single stage

Audit happens once: at the LIVE gate or when someone requests it. The auditing model depends on who implemented:

| Implemented by | Situation | Audited by |
| --- | --- | --- |
| Luna | Regular gate | Sonnet |
| Luna | Large gate | Opus at medium effort |
| Sonnet | Non-critical change | Sol at low effort |
| Sonnet | Critical change | Astra at low effort; medium only on the critical points |

"Critical" has an operational definition: a LIVE change with database migrations or path cutovers. The explicit rule is that no Codex-family model audits another Codex model. With the full table, both branches end up crossing families: Luna's work is reviewed by the Claude side and Sonnet's by the Codex side.

Two things change from V4. The auditor in the inverted scheme is no longer always the same; it depends on how critical the change is. Raising effort is also limited to the critical points instead of applying to the whole audit.

### Wildcards and personal assistant

Fable and Astra have no fixed role in the charter. Only the operator launches them; a coordinator does not add them on its own initiative. Astra also appears in the audit table, but there it fills an explicit assignment for critical changes, not a free wildcard role.

The operator also uses a personal coordination assistant whose model they choose on their own. That assistant sits outside the role charter: it holds none of the levels in the table, and its choice does not change the audit rules.

### Families in the rules, identifiers in one table

The charter's rules name families: Opus, Sonnet, Sol, Luna. Exact model identifiers live in a single table, controlled by an automated guard.

This is a transferable design point. Role rules change when policy changes; the table changes when the provider's catalog does. Separating them avoids rewriting every rule for a new version and reduces the risk of a stale identifier surviving in a forgotten prompt or configuration. It is the same distinction between alias and effective identifier raised in the guide to [routing by model, effort, role and harness](/en/entrada/enrutamiento-modelo-esfuerzo-rol-harness). The guard only covers the table: checking which model actually ran in a session is still a separate verification.

## What Orca contributed

### Understandable parallelism

Fronts stopped being anonymous terminals. Each one was tied to a project, worktree, agent and visible state.

### Vendor freedom

Different CLIs coexisted on the same surface. The model could be chosen per task without losing the overall map of the project.

### Real isolation

Each capability kept its own checkout. Within that checkout, one implementer and a read-only reviewer could work against the same candidate and its evidence.

### Continuity

Separating interface, process, session, worktree and persistent state made it possible to recover work after interruptions without assuming everything was still alive or taking destructive actions by reflex.

### Remote operation

The interface worked as a cockpit while repositories and agents stayed in a central execution environment. Other devices could act as windows onto the same state, without creating divergent copies.

## Benefits

- more simultaneous fronts without sharing working files;
- context continuity even when the implementer changed;
- model selection by cost and task type;
- clearer, reviewable handoffs;
- less dependence on a particular session or interface;
- explicit separation between planning, implementation, auditing and production.

## The transferable lesson

The improvement did not come from “using many models”. It came from designing a system where models can be swapped, tasks stay isolated and the important context does not depend on any of them.

Orca made that architecture visible and operable. The quality of the result still depended on work contracts, Git, validations and human supervision.

> Case based on a real environment. Company names, repositories, infrastructure, identifiable incidents and operational data have been removed.
