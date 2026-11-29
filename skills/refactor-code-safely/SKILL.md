---
name: refactor-code-safely
description: >-
  **WORKFLOW SKILL** — Apply a bounded, authorized refactor and verify behavior and maintenance gains separately.
  WHEN: "refactor without changing behavior", "simplify this function", "apply these code quality findings", "safely remove this unused code".
  INVOKES: local source editing and configured project checks.
  FOR SINGLE OPERATIONS: Make a precise edit and run its focused regression checks.
---

# Refactor Code Safely

## Step 1 — Establish authority and behavior

Read the [shared contract](../improve-code-quality/references/workflow.md). Accept explicit finding IDs from a selected run or a precise direct request. Recheck the affected paths and current changes. If a finding is stale, determine whether current evidence supports it without expanding the scope.

Trace existing inputs, outputs, errors, side effects, order, compatibility, and relevant UI states. For UI work, use the [React and TypeScript profile](../assess-code-quality/references/react-typescript.md).

Establish the baseline with focused checks. If existing tests miss a material contract, add a focused characterization test within authorized scope or use an authorized equivalent. If neither is possible, record the gap and stop before the risky edit.

## Step 2 — Apply the smallest useful change

Check why code exists. Look up history only when current code, callers, and tests do not explain a material constraint. Prefer subtraction or direct reuse when appropriate. Keep clear names and useful boundaries. Do not extract only to reduce a score, merge separate policies, add a dependency, or change behavior to make tests pass. A verified no-change outcome is valid.

Before editing, stop if the repair requires a broader scope, a contract change, or a contested edit to user work. Explain the decision needed. Otherwise, edit one coherent batch and preserve unrelated work.

## Step 3 — Verify and record the result

Run the relevant checks on the final state. Inspect the actual runner result and compare it with the baseline. Verify the affected behavior, including error or ordering cases where relevant. Then verify the maintenance claim separately: for example, one owner now controls the repeated policy, or a reader no longer has to trace an unnecessary wrapper. Check that the problem did not move elsewhere.

After running the checks, compare the actual changed paths against the starting worktree and permitted scope, including relevant untracked files. If a repair or check wrote outside scope, do not mark the stage complete. Report the affected paths and preserve unrelated work.

For a saved run, write `changes.md` before advancing `run.md`. Otherwise, report inline. State what changed, what behavior was verified, what improved, and what remains unverified. Do not label an unverified edit as fixed.
