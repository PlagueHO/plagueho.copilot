# Code Quality Plugin

Assess maintainability, apply selected behavior-preserving repairs, and prevent demonstrated problems from recurring. The four skills work without HVE Core or RPI. Install the plugin as a unit so the skills can read their shared instructions.

## Installation

```bash
copilot plugin install code-quality@plagueho-copilot
```

## Skills

| Skill | Example request |
|---|---|
| `improve-code-quality` | “Improve code quality in the billing package” or “Resume quality run `billing-01`.” |
| `assess-code-quality` | “Find harmful duplication in the billing package without editing source.” |
| `refactor-code-safely` | “Apply `CQ-2` in run `billing-01` without changing behavior.” |
| `encode-code-quality-rules` | “Prevent the recurring cross-layer import using our current lint setup.” |

A broad improvement request starts with assessment, not edits. Use the other skills directly for a precise request. A refactor reports behavior preservation separately from the maintenance improvement.

For multi-stage work, save evidence under `.copilot-tracking/code-quality/<start-date>/<short-slug>-<run-id>/` if Git already ignores the record paths. Otherwise, approve a persistent location outside the checkout or arrange ignore protection before starting the saved run. Resume with the run ID or path. Saved records do not authorize new edits.

An assessment can be shared as evidence with another workflow, including HVE Core's `rpi-plan`. That handoff is optional and user-directed.
