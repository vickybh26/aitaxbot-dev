# AiTaxBot homepage design brief

Status: exploratory; not approved for production. Scope: public homepage only unless separately authorised.

## Product and audience
AiTaxBot is an Indian tax and financial utility platform. The homepage should help visitors reach the appropriate existing tool quickly, understand what it does, and trust the calculation methodology. Design for a first-time taxpayer in a hurry, including mid-range Android devices, and returning users. Verify current feature availability in client/src/App.tsx and the relevant implementation; do not advertise roadmap items as shipped.

## Brand
Preserve the existing Warm Ledger visual identity unless the owner approves a change. client/src/index.css and the ui-ux section of AGENTS.md govern the shipped design; if documentation and tokens disagree, inspect the actual implementation and report the discrepancy. Use semantic tokens, navy for primary actions, warm paper for the homepage, interactive blue for links/secondary actions, and profit green only for sanctioned success/money outcomes or the existing hero typography exception. Purple is retired. Use existing typefaces and tabular figures for monetary values. Do not alter global tokens simply to make one page look different.

## Creative direction
- An editorial financial tool, not a generic AI SaaS landing page. Strong hierarchy, plain-language copy, intentional whitespace, and a clear primary task.
- Show real product interactions, e.g. a compact, accurate tax comparison or an existing tool preview. Never invent charts, balances, usage numbers, ratings, awards, CA endorsements, media logos, deadlines, or data security guarantees.
- Use typography, alignment, and section rhythm to distinguish content. Avoid decorative gradients, glowing effects, mascot robots, floating devices, meaningless illustrations, excessive pills, repetitive identical card grids, and gratuitous animation.
- Make tools discoverable with task-based labels. Keep navigation, existing destinations, legal links, and important static content accessible. Do not hide content or break SEO, analytics consent, or accessibility for aesthetic reasons.
- Distinguish hypothetical content and proposed features explicitly in prototypes. Do not surface private admin analytics or personal financial data publicly.

## Evidence before prioritisation
Review aggregate admin dashboard metrics for tool reach, active and repeat users, registration and profile completion, plus occupation/state breakdown where relevant. Use authenticated access supplied by the owner, never bypass authentication. Record measurement window, metric definition, any cap or missing data, and whether a sample counts users or events. Treat popularity rankings as unverified until actual figures are supplied. Compare at least three real reference products (e.g. Groww, Stripe, Linear, Razorpay, ClearTax), focusing on the applicable interaction patterns rather than copying a brand. Create two or three meaningfully different compositions before selecting one.

## Acceptance criteria
- Review screenshots at 360x800, 390x844, 768px, and 1440px; no horizontal overflow, clipped text, or overlapping controls.
- Primary interactive targets at least 44x44 CSS px. Keyboard navigation, visible focus, reduced motion, and accessible names must work. Compute contrast with code (WCAG AA: 4.5:1 normal text, 3:1 large text and applicable non-text UI); record measured ratios.
- Confirm navigation, first-use journey, returning-user journey, and existing links. Preserve calculator logic, authentication, admin access, tracking/consent, and existing SEO metadata/static fallback.
- For any implementation, run npm run typecheck, npm run build, npm run test:routes and npm run test:seo. Run npm run test:calc if calculation-related components or logic change; run npm run test:security if security-sensitive paths change. Report actual output or blockers, never imply tests passed when not run.
- Work only in the design branch. Do not merge or release until the owner approves the selected design and verification results. main auto-deploys to Railway per AGENTS.md.
