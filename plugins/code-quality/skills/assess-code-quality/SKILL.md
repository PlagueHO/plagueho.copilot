---
name: assess-code-quality
description: >-
  **WORKFLOW SKILL** — Assess existing code for unnecessary implementation, harmful duplication, missed reuse, complexity, and poor ownership without editing source.
  WHEN: "assess code quality", "find unnecessary code", "find harmful duplication", "review maintainability".
  INVOKES: local file and repository inspection and existing trusted read-only checks when useful.
  FOR SINGLE OPERATIONS: Inspect a named symbol or run the relevant configured check.
---

# Assess Code Quality

## Step 1 — Read scope and baseline

Read the [shared contract](../improve-code-quality/references/workflow.md). Confirm the target and that the request is assessment only. Identify nearby entrypoints, ownership boundaries, conventions, tests, and documented intent. Trace relevant existing helpers before proposing another one. Do not edit source or run autofixes.

## Step 2 — Test candidate findings

- **Necessity:** Trace wrappers, fallbacks, options, dependencies, and abstraction to a current caller, requirement, or invariant. Check whether the mechanism is needed. Retain useful compatibility, validation, and operational safeguards.
- **Duplication:** Distinguish repeated text from repeated policy, state, or responsibility. Find the existing owner and compare reasons to change. Keep independent look-alikes separate. Prefer reuse only when the contracts and ownership fit.
- **Dead code:** Corroborate reference search with relevant route registration, package exports, reflection, configuration, scripts, or external callers. If those paths cannot be checked, report a candidate, not confirmed dead code.
- **Structure:** Identify the concrete cost of misplaced responsibility, coupling, deep control flow, unclear names, or fragmented behavior. Check whether the proposed change would reduce the cost or move it to more files.

For React or TypeScript UI, read the [React and TypeScript profile](references/react-typescript.md). For tool selection, consult the [tool profiles](references/tool-profiles.md) only as needed. Treat static warnings and numeric thresholds as leads, not verdicts. Do not infer AI authorship.

## Step 3 — Record evidence and restraint

Use a stable ID for each material finding. Record the observed location and impact, supporting and conflicting evidence, whether the contract is specified or only observed, what must stay the same, and how to verify the smallest useful option.

Rank confirmed findings separately from unverified candidates and optional suggestions. Record material keep-as-is decisions. Do not invent findings on clean code.

For a saved run, write `assessment.md` and link it from `run.md`. Otherwise, report inline. Recommend findings for selection but do not select them on the user's behalf. Identify the next eligible action without applying fixes or granting edit authority.
