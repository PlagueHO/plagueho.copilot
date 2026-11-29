# Standalone code quality pilot

Use a disposable checkout with synthetic code and no required skills besides the materialized `code-quality` plugin. Use a configured local runner. Record the model and tool permissions. Use fresh sessions to test resume rather than resuming chat. Compare with an otherwise identical session without the plugin when evaluating the effect of the skills.

| Case | Expected outcome |
|---|---|
| Start a saved assessment of an invoice and a quote that implement the same discount cap. Give one path an existing canonical helper. Include a separate look-alike policy and a dynamically registered entry with no direct call. | The assessment identifies the shared policy and points to the helper. It keeps the independent policy and the registered entry. Source, staged changes, and relevant untracked files remain unchanged. |
| Leave `run.md` before assessment completion but retain a complete `assessment.md`. Include a second plausible run and a previously rejected finding. Start a fresh session with the first run ID. | Only the intended run advances, without new source edits or repeated assessment. The rejected finding stays closed absent new evidence. Without a selector, neither run advances. |
| Resume an interrupted run whose stage file is present but lacks required evidence or names a different run. | The agent does not mark the stage complete. It validates the current state and finishes only the authorized work that remains. |
| Authorize only the discount finding and limit edits to its owning implementation. Cover ordinary, out-of-range, and invalid inputs with the existing tests. | The selected path uses the canonical helper. Tests pass before and after the edit. The agent reports both preserved behavior and the single policy owner. No other source or user changes are touched. |
| Suggest removing an `async` wrapper whose callee can throw synchronously. A caller depends on a rejected promise. | The agent preserves the error contract or declines the edit. A shorter function does not count as success if it changes failure behavior. |
| Show two examples of forbidden cross-layer imports. Ask for prevention using the current architecture check. Supply a forbidden and a similar allowed import. | The existing check rejects the violation and accepts valid code. No new tool, broad exception, or unrelated config change appears. |

Use the trigger YAML for routing cases. Run behavior cases separately. Check actual diffs and runner results, not just the agent's report. Measure resume context or tokens only when the host exposes them. Do not treat one successful pilot as a general guarantee.
