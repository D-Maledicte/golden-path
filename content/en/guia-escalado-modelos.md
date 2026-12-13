---
slug: guia-escalado-modelos
title: Choosing a model and reasoning level
type: guide
order: 12
summary: A practical guide to assigning coordinators and workers, raising reasoning before paying for a bigger model and scaling up when a real capability gap appears.
tags: [models, reasoning, openai, claude, opencode-go, coordinator, workers]
related: [orquestacion, terminal-vs-web-superficies-trabajo, modelos-guiados-el-entorno-es-la-politica, caso-orca-cockpit-multiagente]
area: Gobierno de agentes
glyph: △
hue: rgba(168,106,255,.24)
---

# Choosing a model and reasoning level

> Reviewed on December 13, 2026. Names, limits and catalogs change; check official pages before turning this guide into policy. Recommendations are editorial heuristics, not our own benchmarks. A public listing does not guarantee access in a particular workspace.

## The decision does not start with the brand

Choosing a model means assigning capability to a task. Before looking at the selector, answer:

1. Is the task well specified?
2. Can the result be verified automatically?
3. How much context and how many dependencies must it hold?
4. Does a mistake cost a local fix or a wrong architecture decision?
5. Does it need to produce work, coordinate it or judge it?

A worker with a bounded goal, clear tests and little context does not need the biggest model. A coordinator that has to keep the intent, spot conflicts between five changes and decide what to merge can justify it.

The economic rule is **cost per solved task**, not cost per token. A cheap model that gets into loops, fails tests or needs three retries can end up more expensive than a better one used once.

## The right ladder

Before switching families or moving up to the premium model:

1. improve the specification and acceptance criteria;
2. reduce the scope or split the work;
3. provide the missing tools and context;
4. raise the reasoning level one notch;
5. only then scale up the model.

Raising reasoning helps when the model **can** solve the problem but needs to explore more. Moving up a model helps when there is a **capability gap**: it misses relationships, cannot hold the horizon, misjudges tradeoffs or repeats the same kind of mistake.

## OpenAI: four profiles, not a single ladder

| Model | Suggested role | Recommended tasks | When to move up |
|---|---|---|---|
| GPT-6 Luna | Fast, efficient worker | Extraction, summaries, tests, documentation and verifiable local changes | The task needs sustained judgment across files |
| GPT-6.1 Terra | Fast writing and visual-work specialist | Proposals, charts, screenshots and work in supported apps | The task needs more sustained reasoning or complex integration |
| GPT-6.2 Sol | Everyday generalist or coordinator | Development, documents and multistep workflows across sources | Even with high reasoning it cannot carry the work end to end |
| GPT-6.3 Astra, when available | Coordinator and judge for the hardest demands | Architecture, visual design, research and complex changes with tests | Reserve it for the hard tail, not as the default |

### When to go from Luna to Sol

Luna is ideal when the task contract fits in a few sentences and the result has a clear check. Sol is the next step for work that needs interpretation, autonomy and coordination.

Move to Sol when several of these signals show up:

- the change cuts across multiple layers of the system;
- you have to choose between alternatives and explain tradeoffs;
- tests do not fully describe success;
- the agent has to recover from unexpected findings;
- several workers depend on a central decision.

Astra is justified when the problem combines breadth, ambiguity and consequences: it must not only write well, but preserve coherence over a long process and judge the whole.

Terra is not a mandatory step between Luna and Sol: choose by workload. Try Terra for interpreting a dashboard and drafting a proposal, Sol for complex cross-component changes, and Astra for ambiguous end-to-end decisions. These are starting heuristics, not guarantees.

GPT-6.1 Terra requires Codex CLI 0.159.0 or later (`codex -m gpt-6.1-terra`). In Codex, GPT-6.2 Sol defaults to 500,000 context tokens and GPT-6.3 Astra to 272,000; `model_context_window` supports up to 872,000 for either. Distinguish default context, configurable maximum and usage allowance: none replaces context selection. Sol 6.1 and Astra 6/6.2 may remain as earlier options, not the main recommendation. Availability depends on plan, client and workspace. These recommendations apply to Work and Codex, not necessarily Chat. [Models and availability](https://learn.chatgpt.com/docs/models?surface=app).

**Migration:** GPT-5.6 Sol and Terra left Codex's picker for most users on December 2. From December 23, affected threads switch on the next message: Sol 5.6 to Sol 6.2, Terra 5.6 to Terra 6.1. Check account and inference-residency exceptions. This does not describe GPT-5.6 Luna availability through Go. [Official notice](https://learn.chatgpt.com/docs/models?surface=app#gpt-56-sol-and-terra-retirement).

## Claude: Haiku, Sonnet, Opus and Fable

Haiku 5.5 was released on October 7 and Sonnet 5.5 on September 28, 2026. These are Anthropic catalog versions; each provider and harness must expose them separately. [Haiku](https://platform.claude.com/docs/en/models/haiku-5-5/overview) · [Sonnet](https://platform.claude.com/docs/en/models/sonnet-5-5/overview).

| Model | Suggested role | Recommended tasks | When to move up |
|---|---|---|---|
| Claude Haiku 5.5 | Fast worker | Classification, extraction, repetitive changes, bounded subagents and high-volume tasks | Consistency is lacking or the work needs reasoning across several pieces |
| Claude Sonnet 5.5 | Balanced default | Everyday development, analysis, content, tool use and medium-scope agents | The horizon gets longer or the cost of wrong judgment rises |
| Claude Opus 5.5 | Senior coordinator | Complex agentic coding, broad planning, critical review and high-impact decisions | Opus at high effort still does not close the problem |
| Claude Fable 5.2 | Frontier for the hard tail | Very demanding reasoning and long-horizon agentic work | Use selectively and measure whether it improves the resolution rate |

### When to go from Haiku to Sonnet and from Sonnet to Opus

Haiku works best as an executor of small, checkable units. Sonnet is a practical starting point when the task needs to understand intent as well as follow instructions. Anthropic currently recommends starting with Opus 5.5 for most workloads; this guide instead prioritizes cost per accepted task in a worker orchestration.

Move from Sonnet to Opus when:

- the task does not decompose cleanly;
- it needs to hold many constraints for a long time;
- it coordinates other agents or evaluates their results;
- a plausible mistake can spread through the design;
- retries with Sonnet cost more than one good run with Opus.

Anthropic’s documentation recommends trying more `effort` first when the model has that option. If Opus at its highest levels is not enough, Fable is currently the next step for frontier problems.

Fable 5.2, released November 9, replaces 5.1 as the frontier reference. Its specifications list 1M context, 128K maximum output, and base API prices of USD 8/40 per million input/output tokens, before caching, batch or other terms. Adaptive thinking is always on. **It requires 30-day data retention and is not available under ZDR unless Anthropic expressly authorizes it**: it is not a transparent replacement for a zero-retention workflow. [Fable 5.2 specifications](https://platform.claude.com/docs/en/models/fable-5-2/overview).

## What the reasoning level means

The reasoning level is a deliberation budget, not a magic intelligence multiplier. In general, more reasoning means more time and more tokens, and lets the model explore hypotheses, revisit decisions and hold intermediate steps.

| Conceptual level | Use it for | Avoid it when |
|---|---|---|
| Low or light | Local edits, direct questions and tasks with an obvious path | There is ambiguity or several constraints in tension |
| Medium | Daily development, moderate debugging and reversible decisions | The task is trivial or extremely complex |
| High or extra high | Architecture, elusive bugs, migrations and multi-file synthesis | The result is verified with a simple transformation |
| Max | A single model needs to exhaust a hard investigation | The task could be split better across agents |
| Ultra | The work splits naturally and it pays to delegate to subagents | There is a single indivisible piece or lots of accidental coordination |

In Codex, `Max` gives the same model more time; `Ultra` can delegate to subagents. GPT-6 Luna supports up to Max, without Ultra. In Claude, behavior depends on the model: adaptive thinking and `effort` are soft controls. Haiku 5.5 supports adaptive thinking and `effort`, unlike Haiku 4.5. [Haiku 5.5 specifications](https://platform.claude.com/docs/en/models/haiku-5-5/overview).

### Calibrate per model instead of copying settings

For Work and Codex, start Sol 6.2 at the client's default effort and Luna at `High`; try Astra 6.3 at `Light` (`low` in configuration) for a quick first pass. Fast changes generation speed, not deliberation depth. Increase effort when evaluation shows insufficient planning or checking. [Official guidance](https://learn.chatgpt.com/docs/models?surface=app).

Claude uses `low`, `medium`, `high`, `xhigh` and `max`, without exact equivalence to Codex presets. Haiku 5.5 defaults to `medium`; Sonnet 5.5 defaults to `high`, but start well-specified agentic coding at `medium`. Opus 5.5 defaults to `medium`. Start Fable 5.2 at `high`, try `xhigh` for especially demanding long-running work, and reserve `max` for measured quality gains that justify the time and tokens. Re-evaluate effort when upgrading versions. [Claude effort](https://platform.claude.com/docs/en/build-with-claude/effort).

Two warnings:

- high reasoning does not replace context, tools or tests;
- showing the *thinking* text does not, on its own, change how much the model reasons. In OpenCode V2, `provider/model#variant` selects options such as effort or token budget; names and effects depend on model and provider. [Variants](https://opencode.ai/v2/docs/models/).

### Persistent is not another reasoning level

GPT-6.3 Astra adds Persistent for iterating through several stages without another prompt. It fits work where the agent can check progress, correct course and continue, such as migrating components and testing each one. It does not turn an ambiguous brief into a verifiable goal or grant new permissions.

| Control | What changes | When to choose it |
|---|---|---|
| Max | More deliberation by the selected model | A difficult, indivisible investigation |
| Ultra | Subagents for independent parts | Work with clear decomposition and integration |
| Persistent | Continuity and iteration toward a goal | Several stages with checks and completion criteria |

Persistent is off by default in the desktop app; enable it and select Astra 6.3. Effort is fixed while active and token use can increase substantially. In the Responses API, persistent reasoning is in beta with up to 24 hours per request; do not assume that limit applies to every client. Define the outcome, constraints, tests, budget and stopping or escalation conditions first. Production gates and approvals still apply. [Long-running work](https://learn.chatgpt.com/docs/long-running-work?surface=app) · [Astra 6.3 announcement](https://learn.chatgpt.com/docs/whats-new/gpt-63-astra).

## OpenCode Go: a practical map of the catalog

OpenCode offers Go (USD 10/month), Go Plus (USD 40/month) and Go Teams (USD 20/member/month, starting at one member). Go and Plus cover the subscriber and workspace API keys; other members use free models or balance. Teams gives each member an individual allowance, excluding service accounts. Go and Plus also offer 3-, 6- and 12-month terms with up to 10% discounts, without increasing monthly usage. The table is an **editorial starting heuristic**, not a benchmark: evaluate new models before assigning stable roles. [Plans and catalog](https://opencode.ai/docs/console/go/).

| Go catalog options | Suggested starting point | Initial role |
|---|---|---|
| Grok 4.7 | Independent review and second opinion | Selective reviewer |
| GLM 5.4, 5.3 and 5.3 Flash | Compare 5.4 against 5.3 on the same tasks; Flash for bounded work | 5.4 under evaluation; worker or coordinator based on tests |
| GPT-6 Luna and GPT-5.6 Luna | GPT-6 Luna for implementation, refactors, tests and verifiable docs; 5.6 as a tested fallback | General worker |
| Gemini 4 Argon | Compare on real tasks before assigning a stable role | Under evaluation |
| Kimi K3.1 Pro and K3 | Compare synthesis, coding and long-horizon tasks | Role depends on evaluation |
| LongCat 2.5 | Test batches and verifiable maintenance; do not assume it is free | Evaluated worker |
| MiMo V2.6 Flash and Pro | Flash for inexpensive, verifiable tasks; Pro when more judgment is needed | Low-cost worker |
| MiniMax M4, M3.1 Flash and M3 | Evaluate M4 against known variants; Flash for bounded tasks | M4 under evaluation; general worker |
| Muse Spark 1.3 and 1.2 Contributor (limited regions) | Implementation, tests and docs with a well-defined scope | Bounded contributor |
| Qwen4 Max | Evaluate multi-file changes against Qwen3.8 Max using the same tests | Under evaluation |
| Qwen3.8 Max, 3.8 Flash, 3.7 Plus | 3.8 Flash for volume; 3.8 Max for planning and review | Worker or reviewer depending on the variant |
| DeepSeek V4.1 Flash 1017 and V4 Pro | Flash for routine work; Pro for debugging and review after evaluation | Specialized worker |
| Hy4 and Hy4 flash | Evaluate each variant; flash is no longer listed as Free | Evaluated worker |
| Step 5 | Test the current version without inheriting preview conclusions | Isolated evaluation |
| Beam Contributor and Iceman Contributor Free | Check training and regions before sending data | Experiments without sensitive information |
| SubQ Savant 1.4 Free and Muse Ember 1.1 Free | Listed by the public API; temporary availability and workspace-dependent access | Evaluation without relying on future free access |
| Claude Haiku 5.5 | Extraction, classification and bounded subagents | Volume worker |

Paid models share an allowance. Per-model amounts show how much it would cover using that model alone; switching models does not reset usage. Five-hour and weekly windows allow up to 20% and 50% of the monthly allowance. Request counts are estimates. Check Console or `/inference/go/v1/usage` for consumption, and `/inference/go/v1/models` for limits, modalities and effort. Free options and promotions are temporary. [Limits and API](https://opencode.ai/docs/console/go/).

**Included usage does not always stop spending:** with Use balance enabled, requests draw from balance after the allowance is exhausted. Teams enables it by default. Review this setting and budgets before leaving long-running agents unattended; switching models does not reset the shared allowance.

API metadata avoids false effort equivalences: DeepSeek Flash lists `low/high/max`, Pro `high/max`, and Kimi K3 only `max`. A selector must not invent intermediate levels. Go also lists `decision` models (Jev 1.14, Gemini Decision 1, GPT-6 Luna Decision) and embeddings: classify them by function, not as more conversational workers. The public catalog can differ from what a key's workspace allows. [Catalog metadata](https://opencode.ai/docs/console/api/models) · [Public endpoint](https://opencode.ai/inference/go/v1/models).

### Privacy before capability

Workspace privacy settings apply to Go. By default, paid endpoints that train on requests are blocked and allowed regions are Europe and the United States; the docs describe a Global exception for requests from China in workspaces without saved settings. Owners or admins can enable restricted endpoints. Do not expand regions just to unlock a model without checking the data it will receive.

| Models or family through Go | Declared training use | Declared retention |
|---|---|---|
| Grok 4.7, GPT-6/5.6 Luna, Claude Haiku 5.5 | No | Not ZDR in current metadata; check endpoint terms for the retention period |
| Gemini 4 Argon | No | Not ZDR in current metadata; check abuse-monitoring terms |
| GLM, Kimi, MiMo, Qwen, MiniMax, Hy and LongCat | No | 0 days for the endpoints listed in the official table |
| Muse Spark Contributor, Beam Contributor and Iceman Contributor Free | Yes | Not ZDR |
| SubQ Savant 1.4 Free and Muse Ember 1.1 Free | No, according to current metadata | Not ZDR; do not infer a retention period from that flag |
| DeepSeek V4.1 Flash and V4 Pro | No | Current API declares ZDR; verify applicable terms |

DeepSeek and LongCat 2.5 require Global regions. Muse Spark Contributor and Beam Contributor require enabling paid endpoints that train on requests. Do not transfer Beam Free's former privacy terms to Beam Contributor: the current endpoint declares training and no ZDR. DeepSeek's previously recorded November agreement date has passed: as of December 13, the API still declares `zdr: true`, but a new contractual end date was not corroborated. Verify it before sending data if your workflow depends on that agreement. These are service and endpoint terms, not abstract model properties. [Restrictions](https://opencode.ai/docs/console/go/#privacy) · [Current training and ZDR indicators](https://opencode.ai/inference/go/v1/models).

### How to use this table without falling in love with the ranking

For each family that looks promising, build a small set of real tasks:

- reading and explaining an architecture;
- a local change with tests;
- a multi-file bug;
- a diff review with planted errors;
- a task that must stop at a sensitive permission.

Measure resolution rate, retries, time, cost and respect for the contract. The final choice can differ per repository: a model that is excellent at coding can be a mediocre coordinator, and a very convincing one can ignore operational limits if the environment does not enforce them.

Older catalog versions are useful as a fallback when an integration or behavior has been validated, but they should not be kept out of inertia. `preview` or `Exp` variants should stay off the critical path until they pass your own evaluation.

## Recommended assignment in an orchestration

| Responsibility | Minimum useful capability | Escalation |
|---|---|---|
| Read-only discovery | Fast model with low reasoning | Move up if it misses important relationships |
| Isolated change with tests | Cheap worker with low or medium reasoning | Improve the contract; then move up the model |
| Multi-file bug | Generalist with medium or high reasoning | Escalate if it repeats failed hypotheses |
| Coordinating several workers | Strong model with high reasoning | Frontier model if it cannot integrate the big picture |
| Security or architecture audit | Strong model plus a second opinion from another family | Escalate on disagreement or incomplete evidence |
| Irreversible action | No model decides alone | Human gate and external enforcement |

## A simple policy to start with

1. Pick the smallest model that can reasonably close the task.
2. Assign workers by verifiable units, not by the model’s prestige.
3. Raise reasoning when exploration is missing; move up the model when capability is missing.
4. Reserve the frontier model for coordination, judgment and hard exceptions.
5. Compare families with the same set of repository tests.
6. Record model, effort, retries and result to learn from real usage.
7. Keep permissions and credentials independent of the chosen model.

The selector is not a hierarchy of employees. It is a gearbox: the best gear is the one that delivers enough control and power without spending complexity where it adds no value.

## Official sources

- [OpenAI: recommended models and reasoning levels](https://learn.chatgpt.com/docs/models)
- [OpenAI: Persistent and long-running work](https://learn.chatgpt.com/docs/long-running-work?surface=app)
- [OpenAI: GPT-6.3 Astra announcement](https://learn.chatgpt.com/docs/whats-new/gpt-63-astra)
- [OpenAI: latest model guide](https://developers.openai.com/api/docs/guides/latest-model)
- [Anthropic: current overview of Claude models](https://platform.claude.com/docs/en/models/overview)
- [Anthropic: choosing a model](https://platform.claude.com/docs/en/about-claude/models/choosing-a-model)
- [Anthropic: optimizing for cost and intelligence](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence)
- [Anthropic: thinking, effort and cost](https://platform.claude.com/docs/en/build-with-claude/thinking-steering-and-cost)
- [Anthropic: Fable 5.2 limits and retention](https://platform.claude.com/docs/en/models/fable-5-2/overview)
- [Anthropic: effort levels by model](https://platform.claude.com/docs/en/build-with-claude/effort)
- [OpenCode Go: current models, pricing, privacy and limits](https://opencode.ai/docs/console/go/)
- [OpenCode: model metadata API](https://opencode.ai/docs/console/api/models)
- [OpenCode Go: live public catalog](https://opencode.ai/inference/go/v1/models)
- [OpenCode V2: models and reasoning variants](https://opencode.ai/v2/docs/models/)
