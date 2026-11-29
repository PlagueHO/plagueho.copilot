# Code Quality Plugin

Assess maintainability, apply selected behavior-preserving repairs, and prevent demonstrated problems from recurring. The four skills work without HVE Core or RPI. Install the plugin as a unit so the skills can read their shared instructions.

## Installation

```bash
copilot plugin install code-quality@plagueho-copilot
```

## Choose a skill

Start with `improve-code-quality` when you want general improvement or need to resume a run. Invoke a task skill directly when you already know which step you need.

| Skill | When to use it | Example request |
|---|---|---|
| `improve-code-quality` | Route a broad request or resume saved work. | "Improve code quality in the billing package." |
| `assess-code-quality` | Find and rank problems without editing source. | "Find harmful duplication in billing and show the evidence." |
| `refactor-code-safely` | Apply an authorized finding or make a precise edit without changing behavior. | "Apply `CQ-2` from run `billing-01`. Edit only `invoice.ts` and preserve error behavior." |
| `encode-code-quality-rules` | Prevent a demonstrated recurring problem. | "Prevent this recurring cross-layer import using our existing lint setup. Keep the allowed API import working." |

## Work through a quality run

1. **Assess a bounded area.** Name the package, files, or behavior to review. The assessment looks for unnecessary code, duplicate policy or state, missed reuse, and costly complexity. It can write findings, but it does not edit source. Similar code may serve separate purposes, and an apparently unused entry point may still run through configuration or registration.
1. **Select the repair.** Use the finding IDs to authorize only the changes you want. State any file or behavior limits. The refactor checks whether removing code, reusing an existing helper, or making no change can meet the goal.
1. **Verify two outcomes.** Check that required behavior stays the same and that the code is easier to maintain. For example, boundary tests can show that a discount still works, while the diff shows that one helper now owns the policy. A lower complexity score alone proves neither.
1. **Prevent recurrence only when needed.** Reuse an existing check if it can reject a known violation and accept a similar valid case. If it cannot reliably distinguish the two, document what a reviewer should check.

### Save and resume

Ask for a saved run when the work spans several steps or sessions. Keep all records for that run together:

```text
.copilot-tracking/code-quality/<start-date>/<short-slug>-<run-id>/
  run.md          Run index: scope, baseline, selected findings, and next action
  assessment.md   Findings, evidence, and behavior to preserve
  changes.md      Authorized repair and its verification
  prevention.md   Recurring problem and the check or review rule
```

The skills write only the records for stages you use. A one-off task can report inline. In a Git checkout, the saved record paths must already be ignored and untracked. Otherwise, approve a persistent location outside the checkout or arrange ignore protection first. Records inside a worktree do not survive its deletion.

In a new session, say "Resume quality run `billing-01`" or supply the run path. The skill checks the selected records against the current source before continuing. It does not need the old chat. Saved findings and next actions do not authorize new edits.

An assessment can be shared as evidence with another workflow, including HVE Core's `rpi-plan`. That handoff is optional and user-directed.

## How the plugin was researched and built

The research started with a question: what makes code harder to change, regardless of who wrote it? [Google's review guidance][google-review] and [Fowler's definition of refactoring][fowler] gave us a baseline. We compared it with [SlopCodeBench v2][slopcodebench] and a [taxonomy of AI-generated code issues][taxonomy].

We compared what each source could support. The benchmark shows how some structural problems accumulate across changes to Python programs. The taxonomy describes selected real cases. Neither tells us how common those problems are in every repository. The plugin looks for concrete maintenance problems, not signs that AI wrote the code.

We read existing skill instructions and selected workflow and test code. We did not run those workflows or compare their performance.

| Source | Design choice |
|---|---|
| [Impeccable][impeccable] | Use a router that loads only the task the user needs. |
| [Ponytail Ultra][ponytail] | Check whether the proposed work is necessary before adding code. |
| [Trail of Bits Code Improver][code-improver] | Keep finding IDs stable. Reopen rejected findings only when new evidence addresses the rejection. |
| [Awesome Copilot Harness Engineering][harness] | Tie a recurring problem to a specific check or manual review point. |

We wrote four skills around one shared workflow contract. The split keeps assessment, source edits, and changes to checks under separate authority. The router loads only the relevant task. React and TypeScript have a detailed profile. C#, Python, PowerShell, Rust, and Go have shorter tool guides. The plugin does not bundle an analyzer or require an upstream workflow.

A standalone Copilot CLI pilot used synthetic code to check assessment without source edits, fresh-session resume, one bounded repair, and a prevention check with allowed and forbidden cases. The pilot demonstrates those cases only. See [issue #61](https://github.com/PlagueHO/plagueho.copilot/issues/61) for the research and design context.

[google-review]: https://google.github.io/eng-practices/review/reviewer/looking-for.html
[fowler]: https://martinfowler.com/bliki/RefactoringMalapropism.html
[slopcodebench]: https://arxiv.org/abs/2603.24755v2
[taxonomy]: https://arxiv.org/abs/2611.32676v1
[impeccable]: https://github.com/pbakaus/impeccable/tree/9e460a87ef338ee9d12c7beed8fedc597a5af5f7
[ponytail]: https://github.com/DietrichGebert/ponytail/blob/ebd8654c2c627f721eb8f9c0d1bd4090a29f9e10/skills/ponytail/SKILL.md#levels
[code-improver]: https://github.com/trailofbits/skills/tree/149d7b21f4067765b82e67029730b42d228ef4b4/plugins/code-improver
[harness]: https://github.com/github/awesome-copilot/blob/93fc8b9ee3ef56b9b5e7261e6ce92d314cb2c1cf/skills/harness-engineering/SKILL.md
