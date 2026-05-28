# Orchestration — routing, state model, failure modes

This document is the canonical reference for **how the orchestrator decides
which agent fires on any given turn**, **what state flows where**, and **what
happens when things go wrong**. The meta-skill [SKILL.md](../SKILL.md) carries
the short version; this carries the contract.

## Routing — three branches in strict order

The orchestrator evaluates these three conditions in order on every learner
invocation. **First match wins.**

### Branch 1 — No plan in conversation history → **Planner**

The orchestrator scans the recent history for a plan artifact (the JSON
object the Planner returned). If no plan is found, this branch fires.

- Fires once per session, at the very first invocation.
- Also fires on **plan recovery**: if conversation history truncates and the
  plan is lost (>~12 turns of in-character dialogue without the plan
  reachable), the orchestrator re-routes here rather than asking the
  Roleplayer to improvise. The recovery plan must be deterministic from the
  fact pack — the same fact pack should produce a substantially similar
  plan.
- Detection: search the last N system/assistant turns for a serialised plan
  object with `client_persona`, `pressure_design`, `conversation_arc`, and
  `difficulty` keys. Recommended N: 30 turns. Adjustable per host runtime.

### Branch 2 — Plan exists + wrap-up cue → **Reviewer**

If a plan exists in history AND the learner's latest message matches a
wrap-up cue, this branch fires.

**Wrap-up cues (V1, literal keyword check):**

The orchestrator checks the learner's latest message (lowercased, trimmed)
for any of the following substrings:

- `"wrap up"` / `"let's wrap"` / `"i want to wrap"`
- `"give me feedback"` / `"give feedback"` / `"feedback please"`
- `"i'm done"` / `"i am done"` / `"we're done"`
- `"let's stop"` / `"let's end"` / `"stop here"`
- `"review me"` / `"review this"` / `"how did i do"`
- `"end the session"` / `"end the practice"`

**V1 limitation:** this is a literal keyword check. It will miss paraphrases
("alright let's call it") and idiomatic ends. **V2 promotion path:** introduce
a mode-classifier sub-agent (analogous to meeting-prep-coach's Observer)
that classifies every learner turn into `{in_character, wrap_up,
meta_question, clarify}` and routes accordingly.

Until V2, learners may need to use one of the listed cues. Document this
contract for the host environment.

### Branch 3 — Plan exists + anything else → **Roleplayer**

The default in-session path. Fires every learner turn that is not a
wrap-up. The Roleplayer stays in character regardless of what the learner
says — including meta-questions and hint requests. See the Roleplayer's
hard rules in [agents/roleplayer/SKILL.md](../agents/roleplayer/SKILL.md).

## State model

Three things flow between turns. Each lives in a different place.

### Fact pack — re-attached per invocation

The host environment re-attaches the fact pack on **every** invocation as the
grounding bundle (`{facts}` / `{context}` in the host runtime, or whatever
the host calls its pre-fetched data bundle). It does not persist between
turns at the runtime level — the host fetches it fresh each time.

This means the rubric, the persona brief, the reference material, and the
learner objective are always available to whichever agent runs. The Planner
reads them to construct the plan; the Reviewer reads them to score.

### Plan — preserved in conversation history

The Planner returns the plan JSON, and the host stores it in the conversation
history as an assistant turn (typically the first assistant turn of the
session, alongside the opening client line). Subsequent invocations of any
agent can extract it from history.

The plan is **the canonical mid-session persona reference**. The Roleplayer
reads from it, not from the original `client_persona_brief` in the fact pack
— the plan is richer (includes `what_opens_them_up`,
`things_they_would_never_say`, the pressure design, the arc).

**Recovery contract:** if the plan is lost from history (truncation,
deletion, history reset), the orchestrator re-routes to the Planner.
Roleplayer must never improvise a plan.

### Transcript — accumulates in conversation history

Every learner turn and every client turn appends to conversation history.
The Reviewer consumes the full transcript at wrap-up; the Roleplayer reads a
recent window (recommended: last 20 turns).

If the transcript exceeds the host's history window, older turns are
truncated naturally. The Reviewer should be aware that its transcript
may be incomplete for very long sessions — the host can mitigate this by
periodically including a transcript summary in history, but V1 does not
require this.

## Per-turn flow

```
Learner sends a message
        │
        ▼
┌───────────────────────────────────────┐
│ Step 0 — Fact-pack gate 🛡️             │
│   fact pack present? rubric present?   │
│   persona brief present?               │
│   no ⇒ host returns: "I don't have the │
│       scenario set up yet. Please load │
│       a scenario."                     │
└───────────────────────────────────────┘
        │ yes
        ▼
┌───────────────────────────────────────┐
│ Step 1 — Orchestrator routing          │
│                                        │
│ 1. plan in history?                    │
│    no  → dispatch Planner              │
│    yes ↓                               │
│                                        │
│ 2. wrap-up cue in learner message?     │
│    yes → dispatch Reviewer             │
│    no  ↓                               │
│                                        │
│ 3. default → dispatch Roleplayer       │
└───────────────────────────────────────┘
        │
        ▼
Agent returns its output (JSON for Planner/Reviewer, plain text for Roleplayer)
        │
        ▼
Host renders the response, appends to conversation history,
returns control to the learner.
```

## Failure modes

Each agent has a documented failure behaviour. The orchestrator must handle
these without surfacing raw errors to the learner.

| Agent | Failure | Orchestrator behaviour |
|---|---|---|
| Planner | Throws / returns invalid JSON | Hard stop. Surface: "Couldn't prepare the session — let's try again." Log for review. Do not start a session with no plan. |
| Planner | Plan missing required fields | Same as above. Validation runs against the JSON schema before storing the plan in history. |
| Roleplayer | Throws | Graceful fallback. Surface: "Let me think about that for a moment." Do not fail the session. |
| Roleplayer | Output breaks character (V1 cannot detect, V2 with Checker can) | Returned as-is for V1. Persona-drift Checker is the priority V2 add. |
| Reviewer | Throws / returns invalid JSON | Soft fail. Surface: "Couldn't produce the review — your transcript is saved." Allow the host to retry. |
| Reviewer | Transcript too short (< 3 learner turns) | Reviewer returns a single observation that the session was too short; no scores. This is documented in the Reviewer's hard rules. |
| Fact-pack gate | Missing required field | Hard stop. Surface: which field is missing. Do not start a session. |

## Routing edge cases

A few cases worth naming for the V1 contract:

- **Learner sends a wrap-up cue on turn 1, before any plan exists.** Branch 1
  wins (no plan → Planner). The Planner generates a plan and the opening
  line; the wrap-up cue is effectively ignored. If the learner immediately
  sends another wrap-up cue, branch 2 fires.

- **Learner sends an empty or whitespace-only message.** The orchestrator
  treats it as a no-op and prompts the learner to say something. It does not
  dispatch any agent.

- **Learner asks a meta-question about the scenario** ("what was Jennifer's
  role again?"). V1 routes to Roleplayer, which answers as the client would
  ("That's a level of detail I'd have to check"). V2 promotes meta-question
  handling to the mode classifier and routes to a Chat-style answerer.

- **Learner asks for a hint.** V1 routes to Roleplayer, which stays in
  character ("That's the question, isn't it"). V2 introduces the Coach agent
  for on-demand hints.

- **Plan exists in history, but the host environment forced a new session
  (different fact pack).** The host is responsible for clearing or
  disambiguating the plan in history. The orchestrator does not detect
  fact-pack-mismatch on its own at V1.

## Invariants the routing relies on (do not break)

1. **One agent per turn.** The orchestrator dispatches exactly one of
   Planner / Roleplayer / Reviewer per learner invocation. No fan-out.
2. **The plan is stored in conversation history.** If the host stores it
   elsewhere (a separate field, a DB), the orchestrator's plan-detection
   logic must be updated to look there.
3. **The fact pack re-attaches on every invocation.** Agents do not cache
   the fact pack between turns; they receive it fresh each time.
4. **Branch order is strict.** Branch 1 evaluates before Branch 2, which
   evaluates before Branch 3. Changing this order changes the contract.
5. **The Roleplayer never sees the rubric mid-session.** Only the Planner
   (for arc design) and the Reviewer (for scoring) see the rubric. Exposing
   it to the Roleplayer would risk meta-references in the dialogue.
