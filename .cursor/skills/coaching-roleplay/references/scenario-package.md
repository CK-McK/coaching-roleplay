# Scenario package — the fact-pack schema

The **scenario package** (also called the **fact pack**) is the bundle the host
environment supplies for one practice session. It is the **only** source of
ground truth for the three agents — every persona trait, every objection,
every rubric dimension, every score traces back to this bundle. If it is not
in the fact pack, it does not exist.

This document is the canonical schema. All three agents (Planner, Roleplayer,
Reviewer) parse against it. Change the schema here and update the agent
prompts in lockstep — drift between this doc and the agent prompts will cause
ungrounded outputs.

## The bundle, top-level

A fact pack is a structured object with six sections. Five are required; one
is optional.

| Section | Required | Used by | Purpose |
|---|---|---|---|
| `setup` | ✅ | Planner | Who is the learner, who is the client, what is the meeting, what happened just before |
| `learner_objective` | ✅ | Planner, Reviewer | What the learner is trying to achieve in this conversation |
| `client_persona_brief` | ✅ | Planner | The persona description the Planner uses to construct the full persona |
| `pressure_sources` | ✅ | Planner | The hard moments the host wants this session to test |
| `rubric` | ✅ | Reviewer | The dimensions the learner is scored against |
| `reference_material` | ⬜ | Planner, Reviewer | Optional grounding documents that contextualise the scenario |

## Field-by-field

### `setup`

Prose, 3–8 sentences. Plain language. Establishes:

- Who the learner is (role, seniority, context — but not their name; the host
  separately knows that).
- Who the client is at the highest level (organisation, role, history with the
  learner).
- What this meeting is — a first introduction, a follow-up, a recovery, a
  decision conversation.
- What just happened — the most recent interaction or signal that brought
  this meeting into existence.

Example:
> A senior consultant is meeting with the Chief Risk Officer of a multinational
> retail and commercial bank. They have spoken twice before — both
> introductory — and have a developing rapport. The CRO recently mentioned at
> a panel that she is "watching the AI space carefully but cautiously." The
> consultant requested this thirty-minute meeting to introduce the firm's
> approach to AI in non-financial risk management. The meeting starts in
> ninety seconds.

### `learner_objective`

One or two sentences. What the learner is trying to achieve in this
conversation. Not what they want to *say* — what they want to *land* by the
end.

Example:
> Lead a client conversation on using AI in non-financial risk that results in
> a follow-up meeting with at least two additional stakeholders in the room.

### `client_persona_brief`

A structured object that gives the Planner enough to construct the full
persona. The Planner will expand this into the richer plan structure (with
`what_opens_them_up`, `things_they_would_never_say`, etc.) — this is the
seed.

```json
{
  "name": "Jennifer",
  "role": "Chief Risk Officer",
  "organisation": "Multinational retail and commercial bank",
  "communication_style": ["diplomatic", "big-picture"],
  "relationship_depth": "developing rapport",
  "what_they_care_about": "...",
  "what_they_are_protecting": "...",
  "what_they_are_skeptical_of": "...",
  "notable_recent_context": "..."
}
```

- `communication_style` — 1–2 tags from a known vocabulary (`direct`,
  `diplomatic`, `data-driven`, `big-picture`, `relationship-first`, etc.).
  The host chooses the vocabulary.
- `relationship_depth` — one of `first-engagement`, `developing-rapport`,
  `trusted-advisor`, `thought-partner`, `strategic-confidant`.
- `what_they_care_about` / `what_they_are_protecting` /
  `what_they_are_skeptical_of` — short prose. These are the seeds the Planner
  uses to infer `inner_logic`, `what_opens_them_up`, and
  `what_shuts_them_down`.
- `notable_recent_context` — any signal from recent interactions, public
  statements, or internal intelligence that the persona is aware of.

### `pressure_sources`

A list of 2–5 hard moments the host wants this session to test. Each is one
sentence describing a concern or theme the client carries. Plain language;
the Planner converts these into `pressure_design` items (with triggers and
escalations).

Example:
```json
[
  "Concerned about upfront costs versus measurable ROI on a multi-year horizon.",
  "Worried about regulatory exposure if AI decisions affect risk classification.",
  "Skeptical of vendor pitches after two failed pilots in the last eighteen months.",
  "Under board pressure to be seen as a measured, governance-first leader."
]
```

The Planner is allowed to add adjacent pressure items if the persona logic
demands them (and tags those `[inferred]`), but the host-supplied list is the
core.

### `rubric`

The dimensions the learner is scored against. 2–5 dimensions. Each dimension
has a name + a description of what good looks like at the top of the scale.

```json
[
  {
    "dimension": "Opportunity framing",
    "description": "Did the learner frame the opportunity in terms the client actually cares about, anchored to their stated constraints rather than the firm's capabilities?"
  },
  {
    "dimension": "Value case and evidence",
    "description": "Did the learner ground claims in concrete evidence — case studies, peer examples, measurable outcomes — rather than asserting value abstractly?"
  },
  {
    "dimension": "Buy-in and next-step design",
    "description": "Did the learner design a next step that is genuinely valuable to the client, not just convenient for the firm — and did they secure buy-in or surface the actual obstacle to it?"
  }
]
```

The rubric is **rubric-relative scoring** — the same transcript scored against
a different rubric produces different feedback. The Reviewer scores against
exactly the dimensions supplied, in the order supplied, without adding or
dropping any.

### `reference_material` (optional)

A list of grounding documents that contextualise the scenario. Each item has
a title + text. The Planner uses these for richer persona construction; the
Reviewer may cite them as context for scoring.

```json
[
  {
    "title": "Industry briefing — AI in non-financial risk (2025)",
    "text": "..."
  },
  {
    "title": "Prior interaction notes — meetings 1 and 2",
    "text": "..."
  }
]
```

Optional, but a fact pack with no reference material relies entirely on the
Planner's adjacent inferences (tagged `[inferred]`) to colour the persona.
Recommended for high-stakes or unfamiliar-domain scenarios.

## How the bundle maps to agent inputs

Each agent's prompt references specific template variables. The host runtime
is responsible for decomposing the fact pack into these variables before
dispatching each agent.

| Agent | Template variable | Bundle source |
|---|---|---|
| Planner | `{{SCENARIO_BRIEF}}` | `setup` |
| Planner | `{{LEARNER_OBJECTIVE}}` | `learner_objective` |
| Planner | `{{CLIENT_PERSONA_BRIEF}}` | `client_persona_brief` |
| Planner | `{{PRESSURE_SOURCES}}` | `pressure_sources` |
| Planner | `{{RUBRIC}}` | `rubric` |
| Planner | `{{REFERENCE_MATERIAL}}` | `reference_material` (or empty string) |
| Roleplayer | `{{CLIENT_PERSONA}}` | from plan in history (Planner output) |
| Roleplayer | `{{PRESSURE_DESIGN}}` | from plan in history |
| Roleplayer | `{{CONVERSATION_ARC}}` | from plan in history |
| Roleplayer | `{{DIFFICULTY}}` | from plan in history |
| Reviewer | `{{RUBRIC}}` | `rubric` |
| Reviewer | `{{PLAN}}` | from plan in history |

Note: the Roleplayer does **not** re-read the original `client_persona_brief`
from the fact pack — it reads the richer `client_persona` block from the
plan the Planner produced. The plan is the canonical persona reference
mid-session.

## Validation — what a malformed fact pack looks like

The fact-pack gate (Step 0) rejects sessions with:

- No `rubric` ⇒ hard stop. There is nothing to score against.
- No `client_persona_brief` ⇒ hard stop. There is no one to play.
- No `learner_objective` ⇒ hard stop. The Planner cannot calibrate difficulty
  or arc without it.
- Empty `pressure_sources` ⇒ hard stop. A session with no designed pressure is
  not a practice session.
- Empty `setup` ⇒ hard stop.
- Empty `reference_material` ⇒ allowed (optional field).

The gate asks the host environment to supply what is missing; it does not
fabricate. See
[sub-agent-execution.md](sub-agent-execution.md#2-fact-pack-gate--always-resolve-the-scenario)
for the gate's full contract.
