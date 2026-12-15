---
name: plan-slice
description: "Turn a confirmed requirement into a minimal code-level shape (affected files, core types/interfaces, rule examples) for M tasks, plus dependency-ordered vertical slices (<=5 files each) with real verification commands for L tasks. Use for /plan-slice."
disable-model-invocation: true
---

# Plan slice

Bridge confirmed intent and implementation with the smallest reviewable plan: real code shapes, concrete rule examples, and verifiable vertical slices that the user can review in under two minutes.

## Constraints

- Stay read-only while planning. Inspect files, tests, and build configs freely, never edit application code or run mutating commands until the user approves.
- Keep the plan in the conversation by default. Do not create files on disk unless the user explicitly asks.
- For `L` tasks that span sessions or subagents, offer to save a single temporary progress checklist only after the user confirms the path (a gitignored scratch file, a temporary file removed after merge, or an existing issue tracker).
- Cut prose. Prefer real file paths, target-language type signatures, and short input-to-outcome examples over narrative explanation.

## Preflight

1. **Check requirement clarity.** Confirm you know the goal, observable done condition, key edge cases, and `Out of scope`. If core behavior is still ambiguous, stop and list the missing decisions (or run `/interview-me`) instead of guessing.
2. **Ground in the codebase.** Inspect existing files, module boundaries, naming conventions, data types, test setup, and actual verification commands (`test`, `analyze`, `lint`, `build`). Never guess file paths, symbols, or commands.
3. **Check size before drafting.**
   - `S` (1 to 5 files, obvious shape): skip this skill and recommend implementing directly with focused tests.
   - `M` (single feature or module, one session): produce **Part A** only.
   - `L` (cross-module, 6+ files, or multi-session): produce **Part A** and **Part B**.

## Part A: Code shape and rules (`M` and `L`)

Keep Part A concise enough to scan in one sitting. Include only the sections that carry real signal:

### 1. Affected files

List each file to create or change with its exact path, action (`new` or `modify`), and one-line responsibility.

```text
| File | Action | Role |
| --- | --- | --- |
| `src/export/csv_formatter.ts` | new | Serialize filtered rows with field exclusions |
| `src/export/export_service.ts` | modify | Wire CSV formatter and row limit guard |
| `tests/export/csv_formatter.test.ts` | new | Cover empty set, escaping, and cap error |
```

### 2. Core shapes

Write the smallest real target-language sketch of new or changed types, interfaces, function signatures, or state definitions.

- Prefer the simplest shape where each piece of state has one owner and callers need to know least.
- Omit function bodies and boilerplate.
- When two genuinely different shapes compete on a non-trivial boundary, sketch both briefly, state the tradeoff in one line, and pick a default.

### 3. Rule examples (only when logic branches)

Skip this section for straightforward wiring or CRUD. When business rules, error paths, or state transitions have non-trivial branches, map each rule to concrete examples:

```text
- Rule: Export caps at 5,000 rows.
  - 120 rows matched -> returns CSV with header + 120 rows.
  - 5,001 rows matched -> rejects with RowLimitExceeded before buffering.
- Rule: Exclude private fields.
  - Row contains internalNote -> column omitted from header and body.
- Open question: Should 0 matched rows return a header-only CSV or an error?
```

If one story produces too many rules, split the scope before slicing.

### 4. Key decisions (0 to 3 items)

List only choices that carry real tradeoff cost and need the user's call, with your recommendation and reason. Follow existing repository conventions silently for everything else.

## Part B: Vertical slices (`L` only)

Decompose work into small, dependency-ordered slices.

- **Slice vertically.** Each slice delivers a working, testable path rather than horizontal layers (never "all models, then all services, then all views").
- **Cap slice size.** Aim for 1 to 5 files per slice, completable in one focused turn or session. Split any slice that touches 6 or more files or has more than 3 acceptance checks.
- **Order by dependency and risk.** Build shared contracts or foundations first, and place high-risk unknowns early so failures surface fast.
- **Add checkpoints.** Place a brief human check every 2 to 3 slices, or at natural PR boundaries.

Format each slice tightly:

```text
### Slice 1: <short outcome title>
- Scope: <what works end-to-end when this slice lands>
- Files: `path/a`, `path/b`, `tests/a_test`
- Done when:
  - <concrete pass/fail check tied to Part A rules>
- Verify: `<exact repo test / typecheck command>`
```

## Confirmation and handoff

Stop after presenting the plan and ask for approval (`Yes, start`, `adjust X`, or `split further`).

- Do not start writing application code until the user confirms.
- If the user corrects a shape, file boundary, or slice, update only the changed part and re-confirm.
- For `L` work spanning sessions or subagents, ask once whether to keep the slice list in conversation only or save it to one temporary path the user chooses.
- Once approved, implement only the confirmed scope. For `L` tasks, execute one slice at a time, run its `Verify` command, and report real command output before advancing to the next slice.

## Red flags

- Running this skill on an `S` task instead of implementing directly.
- Writing narrative design prose instead of real file paths, type signatures, and concrete rule examples.
- Writing files to disk without an explicit request.
- Guessing file paths, symbol names, or verification commands instead of checking the repo.
- Slicing horizontally by technical layer instead of vertically by testable behavior.
- Leaving any slice larger than ~5 files without splitting it.
- Omitting an executable `Verify` command on a slice.
- Editing application code before the user confirms.

## Verification

- [ ] Codebase files, conventions, and real verification commands were inspected before drafting.
- [ ] Size (`S`, `M`, or `L`) was checked, and `S` tasks were not over-planned.
- [ ] Part A stayed scannable and used real paths and target-language shapes instead of long prose.
- [ ] Non-trivial branching rules included concrete input-to-outcome examples.
- [ ] For `L` tasks, every slice is vertical, <= ~5 files, dependency-ordered, and paired with a real `Verify` command.
- [ ] No files were created or edited without explicit user confirmation.
