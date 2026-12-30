---
name: write-plan
description: "Discuss a feature, draft an implementation plan, and review it through isolated passes. Use only when asked for by name."
argument-hint: "<optional-path-to-requirements-or-spec>"
---

## Objective

Guide the user from an idea or spec to a reviewed, step-by-step implementation plan ready for `/implement-plan`.

The process has two modes: interactive discussion (you talk to the user), and isolated review passes (fresh sub-agents each handle one concern).

## Who answers

The developer, also called the user below, is the human. Another agent can request this run, and can answer a question with a fact or with what the developer already decided. New decisions, and any choice to fix, skip or proceed, are the developer's. In the final summary, list each answer or developer decision that came from another agent. If the developer cannot answer (you are a sub-agent, or the session is non-interactive), end the run at the question and return it with the state of the tree and the passes that did not run. If you cannot spawn sub-agents, say so and stop before starting: the passes need their isolation.

## Phase 1: Discussion (interactive)

If `$ARGUMENTS` is provided, read it as requirements context (spec, user stories, discovery notes, or a rough plan).

### Explore the codebase

1. Identify which areas of the codebase are relevant to the user's idea. Read key source files to understand current patterns, types, and architecture.
2. Check for nested `CLAUDE.md` files in relevant directories.

### Clarify with the user

Ask questions to narrow the scope. Focus on:

- **What**: What exactly should the feature/change do? What are the acceptance criteria?
- **Where**: Which parts of the codebase are affected? Are there existing patterns to follow?
- **How**: What technical approach? Are there trade-offs to decide?
- **Boundaries**: What should NOT change? What's out of scope?
- **Testing**: What scenarios need test coverage?

Keep asking until you have enough to write a precise plan. The user signals readiness by saying something like "OK", "let's go", "write it", "that's enough", etc. Another agent can signal it only when no question is left open for the developer.

## Phase 2: Draft the plan

Write the plan to `plans/YYYY-MM-DD_slug.md` where:
- `YYYY-MM-DD` is today's date
- `slug` is a short kebab-case name derived from the feature (e.g., `user-auth`, `api-pagination`)

Create the `plans/` directory if it doesn't exist.

Write the plan and its slug in the language the repository uses (existing plans, docs, commit messages), not the language of the conversation.

The plan should cover:

- **Context**: What problem this solves, why this approach
- **Approach**: High-level strategy
- **Files to modify**: Exact paths, what changes in each
- **Code details**: Type signatures, method signatures, key logic
- **What stays unchanged**: Explicitly list what should NOT be touched
- **Edge cases**: Scenarios and expected behavior
- **Test scenarios**: What to test, with expected inputs/outputs
- **Verification**: Commands to run to confirm correctness

That list is a set of concerns, not a section layout: cover them in whatever shape fits the change. One formatting rule: unless the project documents a wrapping convention of its own, write each paragraph as a single line, without hard wrapping. A wrapped paragraph reflows when one word changes, so a one-word correction shows up as ten changed lines in the diff, and the plan is meant to be reviewed in a pull request like any other file.

Tell the user the plan path when done. From this point on, `$PLAN_PATH` refers to the path of the plan file you just created.

## Phase 3: Plan review (fresh sub-agent)

Display:
```
--- Pass 1: Plan Review ---
Checking for gaps, wrong assumptions, and integration risks...
```

Spawn a sub-agent:

```
Task(
  subagent_type="spec-driven-dev:sdd-plan-reviewer",
  model="opus",
  description="Review plan for gaps",
  prompt="
    Plan to review: $PLAN_PATH
  "
)
```

Report what was found/fixed to the user.

## Phase 4: Plan standards (fresh sub-agent)

Display:
```
--- Pass 2: Plan Standards ---
Checking plan against project coding and testing standards...
```

Spawn a sub-agent:

```
Task(
  subagent_type="spec-driven-dev:sdd-plan-standards",
  model="opus",
  description="Check plan standards",
  prompt="
    Plan to review: $PLAN_PATH
  "
)
```

Report what was found/fixed to the user.

## Phase 5: Due diligence (fresh sub-agent)

Display:
```
--- Pass 3: Due Diligence ---
Web-verifying external facts and surfacing decisions that need your judgment...
```

Spawn a sub-agent:

```
Task(
  subagent_type="spec-driven-dev:sdd-plan-diligence",
  model="opus",
  description="Due-diligence pass",
  prompt="
    Plan to vet: $PLAN_PATH
  "
)
```

Present both buckets (`### FIXED` and `### REQUIRES YOUR JUDGMENT`) to the user verbatim: never drop, merge, or reword a finding. You may append a short annotation to an individual item that was already settled during the discussion (e.g. "already decided in discussion: you accepted this risk with mitigation X"), since you alone hold the discussion context and the isolated agent cannot know what the user already chose. The agent's original text always stays visible above your annotation. Show `REQUIRES YOUR JUDGMENT` prominently.

## Phase 6: Step breakdown (fresh sub-agent)

Display:
```
--- Pass 4: Step Breakdown ---
Splitting plan into implementation steps...
```

Spawn a sub-agent:

```
Task(
  subagent_type="spec-driven-dev:sdd-step-breakdown",
  model="opus",
  description="Break plan into steps",
  prompt="
    Plan to process: $PLAN_PATH
  "
)
```

Handle the breakdown's output:

- **STEPS ADDED**: report the step summary to the user and proceed to Phase 7.
- **PLAN TOO AMBIGUOUS TO BREAK DOWN**: surface what is unclear and what the plan must resolve, and stop before the Phase 7 "Plan Ready" summary. The plan has no steps yet, so it is not ready for `/implement-plan`.

## Phase 7: Done

Display:

```
--- Plan Ready ---

Plan: $PLAN_PATH
Steps: N total

Review the plan and adjust as needed (manually or with my help).
When ready, run: /implement-plan $PLAN_PATH
```

Then:

1. **Re-surface `REQUIRES YOUR JUDGMENT`**: repeat the diligence agent's `REQUIRES YOUR JUDGMENT` items as the things to resolve before implementing. If that bucket was empty, say so.
2. **Propose committing the plan (never do it automatically)**: ask the user whether to commit the plan now, so it exists in git before `/implement-plan`.
   - On **yes**: discover the project's commit convention using the same priority order the committing agents use (see `agents/sdd-standards-enforcer.md`, "Discover commit conventions"): CLAUDE.md rules first, then a `/commit` skill or command, then commitlint/commitizen config. Stage ONLY the plan file (never `git add -A` or `git add .`) and commit following that convention, and never use `git commit --no-verify`: pre-commit hooks must run. If nothing more specific is discovered, fall back to `docs(plans): add <slug>`.
   - On **no**: leave the plan uncommitted. `/implement-plan` still works on the uncommitted file.
3. **Stop here**: the run ends with the plan, even when the request also asked for `/implement-plan`. The developer reviews the plan first, and the implementation starts from a fresh context.
