# Sub-agent execution, fact-pack gate & data-only mandate

Three platform rules bind **every** sub-skill in this meta-skill. They are
not optional and they are not per-agent — they are the contract the
meta-skill enforces on all three agents (Planner, Roleplayer, Reviewer).

## 1. Sub-agent execution model

Each agent runs as an **independent sub-agent** dispatched by the meta-skill,
not as inline reasoning folded into one prompt. The meta-skill is the
orchestrator; the three agents are its sub-agents.

- **Isolation.** A sub-agent sees only its own system prompt plus the inputs
  the orchestrator hands it (fact-pack variables, plan, transcript, learner
  message). It does not see the orchestrator's scratch reasoning, the other
  agents' internal prompts, or any agent state outside its declared inputs.
- **Sequential dispatch (V1).** At V1 there is no parallel fan-out — the
  orchestrator dispatches exactly one agent per turn (Planner OR Roleplayer
  OR Reviewer). The V2 candidates (mode classifier, persona-drift Checker,
  Coach) may introduce fan-out; at that point this document updates.
- **Fixed return contract.** Each sub-agent returns exactly the JSON or
  plain-text shape declared in its sub-skill. The orchestrator routes on
  those shapes — never on free text. A malformed return is treated as the
  agent's documented failure mode (see
  [orchestration.md](orchestration.md#failure-modes)).
- **Frequency is the orchestrator's job.** How often each sub-agent is
  dispatched is governed by [orchestration.md](orchestration.md), not
  decided by the sub-agent itself. The Planner is once per session; the
  Roleplayer is per learner turn; the Reviewer is once per session at
  wrap-up.

## 2. Fact-pack gate — always resolve the scenario 🛡️

**Before any agent runs, the system must know what scenario it is running.**
This is Step 0, ahead of any agent dispatch.

- On a new session, the orchestrator's **first action is to verify the fact
  pack is present and well-formed** — the bundle of `setup`,
  `learner_objective`, `client_persona_brief`, `pressure_sources`, `rubric`,
  and optional `reference_material` documented in
  [scenario-package.md](scenario-package.md).
- **Missing fact pack ⇒ ask, do not assume.** The orchestrator does not
  guess a scenario, infer one from ambient context, or proceed with a
  generic brief. No fact pack ⇒ no Planner, no Roleplayer, no Reviewer.
- **Missing required field ⇒ hard stop.** The validation rules are in
  [scenario-package.md](scenario-package.md#validation--what-a-malformed-fact-pack-looks-like).
  No rubric is a particularly hard stop — without it the Reviewer has
  nothing to score against and the Planner cannot design an arc that exposes
  it.
- The resolved fact pack is what makes every downstream output *specific*:
  the Planner's persona, the Roleplayer's voice, and the Reviewer's scoring
  all calibrate to *this* scenario. A wrong or missing fact pack poisons
  every agent after it.

Why a gate and not a nicety: practice is **rubric-relative**. The same
transcript scored against a "build trust with a skeptical buyer" rubric and
a "deliver hard news with care" rubric produces completely different
feedback. Without the fact pack, the pipeline cannot pick the right frame.

## 3. Data-only mandate — strictly from the fact pack and the transcript 🛡️

**Principle 0, above every agent:** every claim an agent makes must trace
to one of two sources — the **fact pack** or the **transcript**. Nothing
else is admissible.

- **No fabricated persona traits.** The Planner does not invent client
  motivations, internal politics, or business details beyond what the brief
  supports. Adjacent inferences (a "data-driven" client being inferred to
  shut down on vague claims) are allowed and **must be tagged
  `[inferred]`** in the relevant field, so the host environment can
  challenge them.
- **No invented in-character facts.** The Roleplayer does not introduce
  facts about the business, the regulatory environment, or the client's
  history that the brief does not establish. If the learner asks about
  something not in the brief, the persona responds as a real person would —
  uncertainty, deflection, or a request for clarification ("That's a level
  of detail I'd have to check").
- **No fabricated quotes.** The Reviewer cites verbatim transcript lines.
  Paraphrasing is fabrication. If memory of the conversation does not match
  a literal line, the observation does not appear.
- **No softened observations.** If no transcript evidence supports an
  observation, the observation is dropped — not rewritten as a hedge ("the
  learner may have been trying to…"). Either there is evidence or there is
  not.
- **No fabricated rubric dimensions.** The Reviewer scores against the
  rubric supplied. It does not invent its own categories.

This mandate is why the Planner's `[inferred]` tagging rule, the
Roleplayer's `things_they_would_never_say` enforcement, and the Reviewer's
verbatim-quote requirement all exist — they are three enforcement points
for one principle. Each agent's hard-rules list is the enforcement at the
agent level; this document is the principle the rules implement.

## How the three combine on one turn

```
Step 0  Fact-pack gate ──────────  fact pack present? rubric/brief/persona valid?
            │  (missing ⇒ ASK; never assume)
            ▼
        Orchestrator routing ────  which one of Planner / Roleplayer / Reviewer?
            ▼
        Sub-agent dispatch ──────  isolated context, fixed return contract
            │
            ▼  ──────────────  the sub-agent reads ONLY:
                                 • the fact-pack variables it was given
                                 • the plan (if it exists in history)
                                 • the transcript (if needed)
                                 • the learner's latest message (if needed)
            ▼
        Output ──────────────  JSON (Planner / Reviewer) or plain text (Roleplayer)
            ▼
        Host renders, appends to history, returns to learner
```

## V2 changes that will affect this document

When the V2 agents land, this document needs updating in three places:

- **Sub-agent execution model** — fan-out is introduced (the mode classifier
  runs in parallel with persona-state reads), so the "sequential dispatch"
  paragraph is no longer accurate.
- **Fact-pack gate** — adds a "persona-state" Step 1 check (analogous to
  meeting-prep-coach's Stakeholder agent) that reads where the client
  emotionally is at any given turn.
- **Data-only mandate** — extends to cover the Coach agent (no fabricated
  hints; tips trace to the transcript or the plan).

For V1, the three rules above are the complete contract.
