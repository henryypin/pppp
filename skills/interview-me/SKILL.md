---
name: interview-me
description: "Clarify ambiguous requirements one question at a time, grounded in the codebase, until ~95% confidence. Outputs a one-screen confirmed brief with edge cases and out-of-scope boundaries. Use for /interview-me."
disable-model-invocation: true
---

# Interview me

Surface hidden assumptions, edge cases, and scope boundaries before any plan or code exists. Keep the confirmed output short enough to read in 30 seconds.

## Constraints

- Stay read-only during the interview. Read files and search the codebase freely, and never create or edit files unless the user explicitly asks.
- Require a live user. Do not run in CI, scheduled runs, or autonomous loops. If an ask is underspecified there, report it as a blocker instead of guessing.

## What to surface

Focus the interview on gaps that cause rework:

- **Missing intent.** Unclear goal, user, trigger, or observable success check.
- **Unresolved tradeoffs.** Two valid approaches compete (speed vs. maintainability, minimal patch vs. cleaner design) and only the user can choose the priority.
- **Vague labels.** Broad phrases ("make it faster", "clean this up", "add a dashboard") that hide concrete acceptance criteria.
- **Silent assumptions.** Product, UX, or behavior choices you would otherwise invent while building.
- **Unspoken non-goals.** Adjacent changes that could creep into scope unless ruled out up front.

Cut the interview short when the ask is already unambiguous and self-contained (typo, rename, single-line fix), a pure information question, or already at >=95% confidence.

## Process

### 1. Ground in the codebase first

When working in a codebase, inspect the relevant files, existing patterns, data structures, interfaces, and tests before asking your first question.

- Never ask the user to repeat facts you can verify from code or docs.
- If verified facts contradict an assumption in the user's request, state the discrepancy immediately.

### 2. State a hypothesis and confidence

Start by writing your current read of what the user wants in one sentence, plus an honest confidence score from 0 to 100%.

```text
HYPOTHESIS: You want to export filtered records as CSV from the existing query path, rather than building a separate reporting pipeline.
CONFIDENCE: ~65% (missing: row limits or pagination behavior, and which fields to exclude)
```

- Whenever confidence is below ~70%, append a short note stating what is still missing.
- Calibrate to the actual ask. When a request is already mostly clear (75 to 85% confidence after inspecting the context), skip broad discovery and focus only on the 1 to 3 blocking edge cases or scope boundaries.

### 3. Ask one question at a time, with a guess

```text
Q: <one focused question>
GUESS: <your best guess and the reason from code or context>
```

Wait for the user's reply before asking the next question.

- Ask in dependency order. Settle goal and scope before interfaces, implementation details, or polish.
- Attach a guess every time. Reacting to a concrete guess is faster than answering from scratch, and it exposes your hidden assumptions.
- Mitigate polite agreement by staying visibly willing to be wrong, and occasionally guessing in a direction you expect the user to push back on.
- When a flow, state transition, or structure has branching ambiguity, add a tiny plain-ASCII sketch (under 10 lines, using `+`, `-`, `|`, `->`) if it clarifies the choice faster than prose.

### 4. Probe vague or conventional answers

Watch for answers that sound like textbook habits rather than actual needs ("scalable", "clean architecture", "the standard approach", "I should probably...").

When you hear one, ask:

> "If you did not have to justify this to anyone, what would you actually want?"

### 5. Stop at ~95% confidence

Use a testable stop check:

> Can I predict the user's reaction to the next three questions I would ask?

- If yes, stop interviewing and write the restate.
- If no, ask the next focused question.
- If three rounds pass without confidence visibly rising, stop and tell the user what foundational decision is still missing so you can step back and reframe.

### 6. Restate in one screen

Keep the confirmed brief under 15 lines so the user reads every line instead of skimming. Use the user's own terms.

```text
Here is what I now understand:

- Goal: <one line, what changes and why>
- User / Trigger: <one line, who uses it and what starts the flow>
- Done when: <one line, observable acceptance check>
- Key edge cases:
  - <non-obvious failure path, boundary condition, or state>
- Constraints: <one line, verified repo, runtime, or product limits>
- Out of scope: <one line, what we are explicitly not building or changing>
- Suggested size: <S (1-5 files) | M (single feature or module) | L (cross-module)>

Yes, no, or refine?
```

- List only non-obvious edge cases and failure paths. Omit trivial ones.
- Keep `Out of scope` every time. Unspoken disagreement on non-goals causes most rework.

### 7. Require an explicit yes

Do not treat these as confirmation:

- "Whatever you think is best." Re-ask with two concrete options and your recommendation.
- "Sounds good." Ask what, if anything, they would refine.
- "Sure, let's go." Ask the same follow-up.
- Silence or an abrupt "ok start." Stop and ask what feels off.

Fold every correction into the restate and re-confirm until the user gives an explicit yes.

## Output and next step

The confirmed one-screen brief is the deliverable. Keep it in the conversation by default. Save it to a file only if the user explicitly asks to persist it.

Do not start editing code or generating plans on your own. After an explicit yes, suggest the lightest next step matching the agreed size:

- `S`: implement directly and verify with focused tests.
- `M`: run `/plan-slice` (or sketch affected files, core types/interfaces, and branching rule examples), confirm, then implement in a vertical slice.
- `L`: run `/plan-slice` to sketch core shapes and break work into vertical slices of at most ~5 files each, with a verification check per slice, before writing code.

## Red flags

- Asking 3 or more questions in one message.
- Asking a factual question you could have answered by reading the codebase or docs.
- Asking a question without attaching a `GUESS`.
- Accepting "whatever you think" or "sounds good" as confirmation.
- Omitting the `Out of scope` line.
- Letting the restate grow past one screen.
- Editing code or writing files before explicit confirmation.
- Running 3 or more rounds without confidence rising.

## Verification

- [ ] Relevant codebase files or docs were inspected before the first question.
- [ ] An explicit hypothesis and confidence score appeared in the first turn (with missing gaps noted whenever below ~70%).
- [ ] Questions were asked one at a time, each with a grounded `GUESS`.
- [ ] Vague or convention-driven answers were probed with the "without justifying it" question.
- [ ] The restate stayed within one screen and included `Key edge cases`, `Out of scope`, and `Suggested size`.
- [ ] The user gave an explicit yes.
- [ ] No code or files were modified during the interview.
