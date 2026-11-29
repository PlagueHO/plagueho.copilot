---
name: improve-code-quality
description: >-
  **WORKFLOW SKILL** — Route standalone code-quality work and resume saved quality runs.
  WHEN: "improve code quality", "clean up this codebase", "start a code quality run", "resume quality run".
  INVOKES: the matching code-quality task skill using the host's skill loader or local file reader.
  FOR SINGLE OPERATIONS: Invoke the assessment, refactor, or prevention skill directly.
---

# Improve Code Quality

## Step 1 — Resolve intent and scope

Read the [shared contract](references/workflow.md). Resolve the repository, target, required outcome, and permitted writes. Separate the outcome from the user’s proposed mechanism. Check whether no change, removal, or existing code can meet the outcome before proposing new code.

| Intent | Route |
|---|---|
| Broad improvement or cleanup with no specific edit selection | Bound the initial review and route to [assessment](../assess-code-quality/SKILL.md). Do not edit source. |
| Review code and propose changes | Route to [assessment](../assess-code-quality/SKILL.md). |
| Apply selected findings or perform a precise behavior-preserving edit | Route to [refactor](../refactor-code-safely/SKILL.md) within the stated authority. |
| Prevent a demonstrated recurring problem | Route to [prevention](../encode-code-quality-rules/SKILL.md). |
| Resume a saved run | Select the run as described in the shared contract. Follow the next eligible action only if current evidence and authority support it. |
| Change required behavior, add a feature, or perform a security audit | Use the appropriate workflow outside this suite. Do not recast it as a refactor. |

## Step 2 — Dispatch only the eligible task

Load the selected skill with the host's skill mechanism if available. Otherwise, read its linked `SKILL.md` from this plugin and apply its instructions in the current session. If the file is unavailable, name the missing resource and stop. Do not substitute a different installed skill by name.

Pass the resolved scope, current authority, and any selected run path and finding IDs. Do not load all task bodies. The task skill owns its own evidence. The active session owns the shared run index; do not let concurrent workers overwrite it.

## Step 3 — Return the outcome

Update the run index only after the stage evidence exists and has been checked. Report what completed, what remains, and the next eligible action. A request to improve code quality does not authorize applying all findings or adding prevention rules. No HVE Core, RPI, external service, or subagent is required.
