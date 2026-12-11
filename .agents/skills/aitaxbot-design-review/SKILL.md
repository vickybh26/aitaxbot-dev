---
name: aitaxbot-design-review
description: Plan, prototype, critique and review AiTaxBot homepage and public UI changes. Use for design direction, anti-generic AI aesthetics, accessibility, responsive layout, and evidence-based UX prioritisation; not for tax or business logic.
---

# AiTaxBot design review

Read the root DESIGN.md, the ui-ux guidance in AGENTS.md, client/src/index.css, and the relevant existing components before proposing changes. Existing project rules take precedence over third-party suggestions.

1. Identify the visitor's primary task and existing route. Use real aggregate analytics if authorised and available, otherwise label assumptions explicitly.
2. Audit the current screen with screenshots and source citations. Record actual accessibility and layout measurements rather than inventing findings.
3. Propose 2–3 distinct design directions, each with a rationale, real component or task flow, and mobile layout. Do not generate variations that merely swap colours.
4. Apply the anti-slop checklist in DESIGN.md and critique each direction independently. Remove anything that does not improve clarity, trust or task completion.
5. Obtain owner approval before implementing a chosen direction. Make the smallest scoped changes on the isolated branch. Preserve existing tax logic and routes.
6. Verify responsive screenshots, computed contrast, keyboard access, and the relevant tests in DESIGN.md. Report the changed files, evidence, remaining risks, and any blocked verification. Do not merge or publish without explicit owner approval.

## Further research
The following upstream projects are useful references, not installed dependencies:
- UI/UX Pro Max — https://github.com/nextlevelbuilder/ui-ux-pro-max-skill — design-system research.
- Taste Skill — https://github.com/Leonxlnx/taste-skill — creative direction and composition.
- Impeccable — https://github.com/pbakaus/impeccable — critique and refinement.
- Hallmark — https://github.com/Nutlope/hallmark — anti-generic design review.

Review the upstream skill, supporting files, license and executable scripts at a pinned revision before importing anything. Do not automatically run third-party installers or hooks, introduce runtime dependencies, or override existing brand decisions.
