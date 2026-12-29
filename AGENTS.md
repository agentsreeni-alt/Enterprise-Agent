# Project coding instructions


## Focused, verification-driven coding

Adapted from [multica-ai/andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills). Apply alongside the existing project-specific guidance and approval boundaries.

- **Think before coding.** Inspect the requirements and existing behavior. State material assumptions and tradeoffs, use evidence to resolve ambiguity, and ask about decisions that materially affect the result or risk.
- **Simplicity first.** Implement the smallest reliable solution that meets the request. Avoid speculative features, unnecessary abstractions, dependencies, and configuration.
- **Surgical changes.** Match the existing style and preserve unrelated behavior. Every changed line must serve the task. Remove only imports or code made unused by your own changes; report unrelated findings separately.
- **Goal-driven execution.** Define checkable success criteria. Reproduce defects with failing tests where practical, implement the focused fix, rerun relevant regressions, and verify the actual user-facing path. Record tests run, failures, limitations, commit and deployment status accurately. Do not claim unverified success.
