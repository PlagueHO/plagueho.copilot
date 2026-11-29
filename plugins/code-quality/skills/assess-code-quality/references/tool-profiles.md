# Tool Profiles

Use commands from the target repository. Check the manifest, tool configuration, and test documentation first. Do not install tools or assume a named tool is present. If a relevant tool is missing, state which evidence it would provide and use a safe available check or defer the change.

| Area | Existing signals to look for | Review limit |
|---|---|---|
| React and TypeScript | Type checking, configured lint rules, component tests, browser tests, and configured unused-export or clone reports | Check dynamic use and ownership separately. Render-output tests alone do not prove interactive behavior. |
| C# | Build diagnostics, configured analyzers, and focused project tests | Check reflection, dependency injection, serialization, and public compatibility before deleting apparently unused code. |
| Python | Configured lint, type checks, and focused tests | Check imports, entrypoints, decorators, plugins, and runtime registration. |
| PowerShell | PSScriptAnalyzer if configured, Pester, and module manifests | Check exported commands, parameter sets, pipeline behavior, and terminating versus nonterminating errors. |
| Rust | Configured Cargo checks, Clippy, and tests for relevant features or targets | Check conditional compilation, public API, and ownership or drop behavior. |
| Go | Configured vet or lint and focused package tests | Check build tags, interface contracts, error wrapping, and cancellation. |

Formatters flag style drift. Clone tools flag text similarity. Complexity tools flag code that may merit inspection. None establishes a maintenance problem without context. Use the actual runner and its documented configuration; do not prescribe a universal output string.
