# React and TypeScript Assessment Profile

## Find the owner before extracting

Trace repeated component behavior through props, state, hooks, and design tokens. Look for an existing component, hook, variant, or direct composition that already owns it. Prefer direct composition when the repeated markup is only visual. Extract shared policy or interaction only if both uses need the same changes and accept the same contract. Do not create a component library for a local finding.

Distinguish source data, derived data, transient UI state, and external state. If two states represent one fact, identify the authoritative owner and the code that keeps them in sync.

Removing state or an effect is safe only when the remaining path preserves transitions and synchronization. Effects that synchronize a browser API, subscription, or other external system are not redundant just because their inputs also exist in render.

## Check behavior at the boundary

| Area | Preservation questions |
|---|---|
| State and identity | Does the same edit preserve reset versus retention behavior, component position, list keys, and controlled versus uncontrolled state? |
| Effects and async work | Does dependency, cleanup, cancellation, retry, or ordering change? Could a synchronous throw replace a rejected promise? |
| Interaction | Do event order and propagation, focus, refs, keyboard behavior, and accessible names still work in the supported states? |
| Rendering and data | Do loading, empty, error, disabled, and success states still work? Check server and client boundaries when they exist. |
| Types and public APIs | Does the change preserve exported types, accepted inputs, narrowing, error contracts, and callers outside this module? |

Prefer configured type checks plus focused behavior tests that drive the real UI or API. If tests cannot exercise a material interaction, use an authorized manual runtime check or defer the change. A snapshot of markup alone does not prove focus, transitions, or data flow. State which cases were actually verified.
