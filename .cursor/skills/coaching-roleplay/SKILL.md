---
name: coaching-roleplay
description: >-
  Orchestrates a deliberate-practice coaching pipeline — three cooperating
  agents (Planner, Roleplayer, Reviewer) that let a learner practise a
  high-stakes conversation against an AI client and receive scored feedback
  against a rubric, with the whole scenario (brief + persona + rubric +
  reference material) supplied as a fact pack from the host environment. Use
  when working on the practice pipeline — planning a roleplay from a fact
  pack, playing the AI client turn by turn, producing the post-session
  review, adding or changing an agent, debugging why the wrong agent fired,
  or running practice scenarios. Each agent is a self-contained runtime
  sub-skill under agents/; routing rules and state model live in
  references/. Triggers on any mention of deliberate practice, coaching
  roleplay, the practice pipeline, the scenario fact pack, the roleplay
  plan, the practice transcript, the practice rubric, the post-session
  review, the Planner / Roleplayer / Reviewer agents, or the fact-pack
  gate.
disable-model-invocation: true
---

# Coaching Roleplay — multi-agent orchestration meta-skill

A learner practises one **specific, scoped conversation** against an AI client
that stays in character, then receives **scored feedback against the rubric the
fact pack supplied**. The pipeline is topic-agnostic: the scenario, persona,
pressure sources, reference material, and rubric all arrive as a **fact pack**
from the host environment — the agents reason from that pack, never from
prior knowledge of the domain.

> **What this is.** A representation of the practice pipeline: every agent
> here carries its verbatim system prompt plus its I/O contract, trigger, and
> the routing position. The runtime that dispatches the agents — the analogue
> of `marvin-chat` for the meeting-prep-coach pipeline — is the host
> environment's responsibility. This folder is the spec the runtime
> implements.

## Three binding rules (apply to every sub-skill)

Non-negotiable, enforced by this meta-skill on all three agents. Full detail
in [references/sub-agent-execution.md](references/sub-agent-execution.md).

1. **Sub-agent execution.** Each agent runs as an independent sub-agent
   dispatched by this orchestrator — isolated context, fixed return contract.
   At V1 there is no parallel fan-out; the agents fire one at a time based on
   per-turn routing.
2. **Fact-pack gate.** Step 0, before any agent fires: a scenario fact pack
   must be present (brief + rubric + reference material) and the persona
   resolved from it. **Unknown ⇒ ask, never assume. No fact pack ⇒ no
   practice.** Practice is rubric-relative — the same transcript is scored
   differently against different rubrics.
3. **Data-only mandate.** Every claim traces to the fact pack or the
   transcript. The Planner does not invent persona traits beyond the brief.
   The Roleplayer does not introduce facts the persona wouldn't know. The
   Reviewer cites verbatim transcript lines for every observation. **No
   fabricated quotes, no invented motivations, no blended evidence.**

## The cast (Step 0 + 3 agents)

| Agent | Sub-skill | Output | Fires | Guardrail? |
|---|---|---|---|---|
| **Fact-pack gate** (Step 0) | [references/sub-agent-execution.md](references/sub-agent-execution.md) | resolved scenario package | **Session start / unresolved** | 🛡️ scenario identity |
| **Planner** | [agents/planner](agents/planner/SKILL.md) | JSON `{plan, opening_line}` | **Session start only** — when no plan in history | — |
| **Roleplayer** | [agents/roleplayer](agents/roleplayer/SKILL.md) | text (next client turn, in character) | **Every learner turn** after the plan exists | — |
| **Reviewer** | [agents/reviewer](agents/reviewer/SKILL.md) | structured feedback (scores + quoted observations) | **End of session** — when the learner signals wrap-up | — |

V1 ships with **no Checker**. The Planner and Roleplayer prompts carry their
own discipline. A persona-drift Checker on the Roleplayer is the obvious V2
addition.

## Per-turn flow (the one diagram to know)

```text
   ┌─ Step 0 — Fact-pack gate 🛡️ ───────────────────────────────────────┐
   │  brief + rubric + reference material + resolved persona present?    │
   │  unknown ⇒ ASK (never assume). no fact pack ⇒ no practice.          │
   └────────────────────────────────┬────────────────────────────────────┘
                                    ▼
                  ┌──────────────────────────────────────────┐
   learner msg ──▶│ Step 1 — Orchestrator routing             │
                  │   plan in history?                        │
                  │   learner signals wrap-up?                │
                  └──────────────────────────────────────────┘
                                    │
            ┌───────────────────────┼───────────────────────────┐
            ▼                       ▼                            ▼
       no plan yet           plan + wrap-up cue           plan + normal input
            │                       │                            │
            ▼                       ▼                            ▼
        Planner                 Reviewer                    Roleplayer
     (one call,              (one call,                  (one call,
      plan + opening          transcript + rubric         next client line
      client line)            in, scored feedback         in character)
                              out)
```

A live, click-through version of this — and the V2 additions when they land —
will be rendered to `diagrams/` once the pipeline has a runtime to point at.

## Routing — three branches in strict order

The orchestrator evaluates in order; first match wins. Full prose + state-model
notes in [references/orchestration.md](references/orchestration.md).

1. **No plan in history** → **Planner**. Fires only on the first invocation of
   a session. Produces the plan + the opening client line in one call. The
   plan is preserved in conversation history; subsequent turns will see it
   there.
2. **Plan in history + wrap-up cue** → **Reviewer**. Wrap-up cues: `"wrap up"`,
   `"give me feedback"`, `"I'm done"`, `"let's stop"`, `"review me"`, `"how
   did I do"`. (V2: promote this keyword check to a real classifier agent so
   it handles paraphrases and meta-questions cleanly.)
3. **Plan in history + anything else** → **Roleplayer**. The default
   in-session path.

## Scope — what this pipeline deliberately does not do

Named, for honesty about scope. Each is a candidate V2 addition.

- **No Coach agent** — on-demand tips during practice. The learner steps out
  of character themselves if they want a hint; the Roleplayer answers one
  meta-question and then returns to character.
- **No mode classifier** — the orchestrator uses a literal keyword check for
  the wrap-up branch. Meta-questions about the scenario are handled by the
  Roleplayer breaking character once.
- **No Checker / guardrails** — neither Roleplayer outputs (persona drift)
  nor Reviewer outputs (quote-grounded observations) are validated by a
  separate agent. The prompts carry the discipline.
- **No difficulty calibrator** — the persona's pressure level is set by the
  Planner once and held by the Roleplayer. No mid-session adjustment.
- **No proactive coaching** — the Coach (when it lands) will be on-demand
  only. There is no auto-fire every N turns.
- **No voice / realtime audio** — text turns only. The original prototype
  ran on OpenAI Realtime; the skill form is text-turn-based.

## State model (one paragraph)

Three things flow per invocation:

- **Fact pack** — re-attached on every invocation as the grounding bundle
  (`{facts}` / `{context}` in the host runtime). Carries the brief, the
  persona, the pressure sources, the reference material, and the rubric.
- **Plan** — generated once by the Planner, then preserved in conversation
  history. The Roleplayer and Reviewer read it from history.
- **Transcript** — accumulates in conversation history as the session
  unfolds. The Reviewer consumes the full transcript at wrap-up.

If history truncates and the plan is lost, the orchestrator must re-route to
the Planner rather than asking the Roleplayer to improvise one. See
[references/orchestration.md](references/orchestration.md#state-model) for
the full state contract.

## How to use this meta-skill

- **Run a session** — invoke the orchestrator with a fact pack attached. The
  orchestrator routes per the three branches above.
- **Modify or debug an agent** — open its sub-skill in [agents/](agents/).
  The verbatim system prompt and I/O contract live there. Then check
  [references/orchestration.md](references/orchestration.md) for routing
  impact.
- **Change the fact-pack shape** —
  [references/scenario-package.md](references/scenario-package.md) is the
  canonical schema. All three agents parse against it; change it there and
  update each agent's prompt to match.
- **Add an agent or a routing branch** — start with
  [references/orchestration.md](references/orchestration.md) (do not break
  the invariants below).

## Invariants — do not break

1. **The plan is generated once per session, by the Planner only.** The
   Roleplayer does not produce or revise the plan. If history truncates and
   the plan is lost, the orchestrator re-routes to the Planner — the
   Roleplayer never improvises a plan.
2. **The Roleplayer never breaks character to coach.** The Roleplayer is the
   client. Coaching is the Reviewer's job. If the learner asks the Roleplayer
   for advice, the Roleplayer answers as the client would ("I'm not sure
   what to tell you — that's your call").
3. **The Reviewer cites verbatim transcript lines for every observation.**
   No paraphrasing, no invented quotes. If no transcript line supports an
   observation, the observation is dropped — never softened to "the learner
   seemed to…".
4. **No fact pack ⇒ no practice.** The fact-pack gate (Step 0) refuses to
   start a session without a brief + rubric + reference material + a
   resolved persona. Do not bypass it for "quick demos."
5. **One agent per turn.** No fan-out at V1. The orchestrator selects exactly
   one of Planner / Roleplayer / Reviewer for each invocation.
