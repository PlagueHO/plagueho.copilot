---
name: encode-code-quality-rules
description: >-
  **WORKFLOW SKILL** — Turn a demonstrated recurring code-quality problem into a narrow check or explicit review rule.
  WHEN: "prevent this code quality issue recurring", "encode a code quality rule", "enforce this code ownership boundary".
  INVOKES: existing repository tests, type checks, or lint tools.
  FOR SINGLE OPERATIONS: Extend the existing check that owns the invariant.
---

# Encode Code Quality Rules

## Step 1 — Establish the recurrence and authority

Read the [shared contract](../improve-code-quality/references/workflow.md). Identify the demonstrated failure, its recurrence evidence, the invariant, and the project owner. Check existing rules, exceptions, and the tool that can observe the violation. If the request lacks evidence or permission to write a rule, propose a bounded option without changing configuration.

## Step 2 — Choose the smallest reliable check

Prefer an existing type or schema, configured lint rule, architecture check, or regression test at the boundary that owns the invariant. Reuse an existing entrypoint. Make diagnostics identify the violation and the expected alternative.

Test a known violation that must fail and a similar valid case that must pass. Check relevant existing exceptions and the configured check's normal execution path. Do not suppress failures, rewrite the baseline, or introduce a new tool without separate authority.

If the check cannot distinguish both cases reliably, document a manual review point and why an automatic check would be brittle. Add a drift check only for a named drift risk.

## Step 3 — Record evidence of prevention

Record recurrence, invariant, owner, rule or review point, examples, check command, actual results, and remaining gaps. For a saved run, write `prevention.md` before advancing `run.md`. Otherwise, report inline. Distinguish proposed guidance from a verified enforced rule.
