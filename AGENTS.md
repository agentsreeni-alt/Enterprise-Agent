# Project coding instructions


## Focused, verification-driven coding

Adapted from [multica-ai/andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills). Use these principles as flexible guidance, with judgment appropriate to the task. They are not a mandatory checklist; retain project-specific requirements and approval boundaries.

- **Think before coding.** Inspect the requirements and existing behavior. State material assumptions and tradeoffs, use evidence to resolve ambiguity, and ask about decisions that materially affect the result or risk.
- **Simplicity first.** Implement the smallest reliable solution that meets the request. Avoid speculative features, unnecessary abstractions, dependencies, and configuration.
- **Surgical changes.** Match the existing style and preserve unrelated behavior. Every changed line must serve the task. Remove only imports or code made unused by your own changes; report unrelated findings separately.
- **Goal-driven execution.** Define checkable success criteria. Reproduce defects with failing tests where practical, implement the focused fix, rerun relevant regressions, and verify the actual user-facing path. Record tests run, failures, limitations, commit and deployment status accurately. Do not claim unverified success.

## Premium product interfaces and presentation design

Design reference: [The Last Boring Slide](https://www.evalcases.com/cases/the-last-boring-slide) (original public Claude presentation by @fluxxrider). Adapt its visual storytelling, not its content, music or exact visual assets. This is a preferred quality bar, not a requirement to use 3D or animation in every deliverable.

- **Design for the audience and decision.** Investor/founder decks should lead with the problem, solution, product demonstration, evidence, economics, risks and clear ask. Operational dashboards should lead with decisions and actionable exceptions; preserve discoverability, speed, data density and existing workflows.
- **Make the presentation feel premium.** Use a distinct design system with strong typography, purposeful whitespace, consistent spacing, restrained color, meaningful visuals, charts with accurate scales, and clear hierarchy. Use visual progression, subtle depth/3D, motion or interactive scenes when they communicate a concept better than flat slides. Avoid decorative chart distortion, gimmicky transitions, excessive gradients, visual overload and generic card grids.
- **Show evidence honestly.** Label sample, pilot, connected and forecast data; show source dates, units, assumptions and missing values. Do not invent traction, customers, financial returns, integrations or live status. Keep investor-facing examples sanitized and private operating data isolated.
- **Ship usable output.** Make HTML and apps responsive, keyboard-accessible, legible and fast on desktop/mobile; support reduced motion and a static fallback. Keep slides editable when requested, with an offline/PDF fallback for pitching. Test the actual user-facing flow, data integrity, keyboard/touch, mobile layout, readability, animation preference and performance. Preserve approved branding, links, permissions and working features; no live deployment or audience change without applicable authorization.
