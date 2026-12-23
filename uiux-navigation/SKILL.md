---
name: uiux-navigation
description: Decide and audit when an interface should use a dedicated route/page, Dialog/modal, AlertDialog, Sheet/drawer, popover, inline edit, or a URL-driven overlay. Use for UI/UX decisions, CRUD flows, SaaS dashboards, ERP/PDV, healthcare and real-estate apps, navigation architecture, React/Next.js/Vite/TanStack/Angular/React Native implementations, reviewing pull requests, and refactoring oversized or unnecessary modals. Optimize for task context, cognitive effort, accessibility, responsive behavior, deep linking and state preservation.
---

# UI/UX — Navigation and dialogs

## Objective

Choose the least interruptive surface that supports the user's actual task. Do not choose a modal just because it is faster to implement, or a route just because the operation is CRUD.

Separate **navigation state** (does this task need an addressable destination?) from **presentation** (page, panel, dialog, etc.). A URL-backed overlay is valid when both requirements matter.

## Workflow

1. Inspect the actual workflow, entry points, user goals, existing route tree and UI components. Identify primary vs secondary task, complexity, risk, frequency, relevant background content, interruption cost, and mobile behavior. Do not assume a project's current implementation is good UX.
2. Evaluate the decision gates below in order; choose a default and explain trade-offs. Inspect adjacent flows and keep analogous interactions consistent unless user needs differ.
3. Read [examples and implementation guidance](references/patterns.md) when evaluating domain-specific flows or implementing a chosen surface. Read [research and standards](references/sources.md) for evidence, nuance, and source links.
4. For an audit, inspect routes and overlays as they exist, identify friction and evidence (file paths/observed behavior), then propose the smallest useful changes. Prioritize accessibility/data loss, workflow blockers, and repeated interactions over cosmetic changes.
5. Implement only if requested. Preserve established design tokens, component library, accessibility conventions, permissions, and business rules. Test with actual data, keyboard and narrow viewports.

## Decision gates

**Override:** if the task requires interacting with or comparing background content, do not block that content with a modal. Keep the relevant context accessible in the same workspace, panel or dedicated page, including on mobile.

### 1. Does the user need a destination?

Prefer a **route/page** when one or more requirements are central:
- Independent task/resource, detail, report, configuration, or workspace that users deliberately navigate to.
- Direct URL, bookmark, share within authorized users, refresh recovery, new tab, browser history, or independent permissions/navigation.
- Long or complex input, dependent fields, tabs, files, many actions, substantial validation, editing across sections, or a multi-step workflow requiring progress and orientation.
- A full workspace for repeated or sustained work, such as order management or a medical record.

Use a URL-backed overlay if a destination is addressable but the original view is especially useful for a quick preview or contextual edit. Always define direct URL and refresh behavior. Avoid assuming that a URL itself makes a modal a good fit.

### 2. Is it a short, necessary interruption?

Prefer a **Dialog** when a single, bounded task or decision directly supports the current workflow, fits on relevant screen sizes, and can complete without referring to obscured content. Examples: short creation/edit, selecting a reason, linking an existing entity, or resolving a blocking issue.

Prefer an **AlertDialog** for a critical, brief decision needing explicit acknowledgment, e.g. an irreversible deletion, cancelling a paid order with consequences, or discarding unsaved changes. State what will happen; use precise primary and cancel actions; prefer undo for safely reversible low-risk actions. Do not confirm every save, status change, or routine operation.

Do not set an arbitrary maximum number of fields, seconds, or pixels as a pass/fail rule. A few interdependent fields may require a page; a short cohesive form may fit a dialog. Consider the cost of interruption, scrolling, errors and recovery.

### 3. Is the source context still needed?

Prefer a **non-modal side panel/drawer** for inspection, comparison, quick editing, or repeated selection while viewing the original list/table/map/calendar. Use a modal sheet only when background interaction must be blocked. A Sheet/drawer can be modal or non-modal; explicitly choose and test the behavior.

For long or linkable details, combine a route with contextual preview and an explicit full-page action. A drawer is not a loophole for putting a complex workflow into an overlay.

### 4. Can the task happen in place?

Prefer **inline editing**, an inline expandable section, a popover, or a menu for small, reversible, localized actions. Use inline errors near fields, status messages or non-blocking toasts for feedback. Avoid turning simple selection, filter changes, routine success or validation errors into modal interruptions.

Use persistent filters in the page when repeated comparisons are important. Use a popover or mobile filter sheet for compact filter controls; keep meaningful filter state in URL search params when linkable/reproducible.

## Summary matrix

| User need | Default surface |
|---|---|
| Navigate, explore or work on a resource | Route/page |
| Short self-contained contextual form | Dialog |
| Explicit confirmation of serious consequence | AlertDialog |
| Quick preview while keeping surrounding context | Non-modal panel/drawer |
| Small reversible action or filter | Inline / popover / menu |
| Shareable quick preview with background context | URL-backed overlay + direct entry view |
| Continuous operational workflow | Persistent route/workspace |

## Design and engineering requirements

### Route/page
- Give the destination a meaningful URL/title, appropriate navigation cues, and an obvious return path.
- Encode reproducible, non-sensitive view state (e.g. page, sort, filters, selected tab) in validated route/search params. Never place sensitive payloads, secrets or unnecessary personal/health data in URLs.
- Preserve list filters, pagination, selection when appropriate, scroll and focus on return. Design browser Back/Forward and direct-entry behavior intentionally.
- Guard unsaved changes; allow saving draft/resuming where useful. Choose durable draft storage and conflict handling appropriate to the task, privacy and concurrency requirements. Handle loading, error, empty and unauthorized/not-found states.
- Apply authorization and tenant boundaries on server/API as well as frontend; URL access must not bypass them.

### Dialog and AlertDialog
- Use an accessible tested primitive; label it, move focus inside on open, contain keyboard focus when modal, make background inert, and restore focus (or a logical next target) on close.
- Provide a visible cancel/close path and appropriate Escape behavior; never trap a user in an avoidable flow. Do not silently discard unsaved inputs; ask about loss when appropriate.
- Make the primary action explicit, show validation inline, preserve input on failure, prevent accidental duplicate submissions, and report async progress without closing prematurely.
- Avoid nested overlays, unnecessary automatic opens and competing scroll containers. If the task requires secondary dialogs, extensive scrolling, cross-checking the background, or multiple unrelated actions, reassess the surface.
- Keep action buttons reachable with zoom, keyboard, safe areas, and mobile on-screen keyboard; no horizontal overflow. Do not use a fixed desktop-size dialog on narrow screens.

### Non-modal panel, drawer and inline
- Do not apply modal focus trapping or aria-modal to non-modal surfaces. Keep the main workflow usable and define a predictable focus order.
- Let the user close, navigate or switch records without losing edits. Use a full-page mobile presentation when needed; preserve navigation semantics.
- Keep quick edits discoverable, expose success/error status accessibly, and support cancellation/undo when suitable.

### URL-driven overlay
- Choose canonical resource route or query state plus explicit presentation logic; keep one source of truth for selected resource/open state.
- Opening from list: preserve context; closing: return to the previous in-app view and restore scroll/focus. Direct entry: render an appropriate full page or valid underlying view. Never blindly call browser Back on direct entry if it could leave the app.
- Define refresh, browser Back/Forward, invalid IDs, authorization and mobile behavior. Avoid duplicating form logic across page, drawer and dialog; reuse content independently of presentation.

## Acceptance checks

- Complete the happy path, invalid input, async errors and permission failure.
- Use only keyboard: trigger, focus order, Escape/close, focus restoration, no inaccessible background while modal.
- Test viewport around 320 CSS px, zoom, mobile keyboard, long labels and translated content.
- Test direct URL, refresh, browser Back/Forward, state retention and opening multiple tabs where relevant.
- Test unsaved edits and duplicate submission, slow request and cancellation; verify no accidental data loss.
- Test repeated tasks with representative users or samples when possible: completion, error/recovery, interruptions and time. Do not claim measured UX improvements without real evidence.

## Output format

For a recommendation, state:
- **Decision:** surface and whether URL-backed.
- **Reason:** task/context, complexity, navigation persistence, risk and frequency.
- **Avoid:** alternatives and why they are weaker.
- **Implementation:** routing/state, feedback and accessibility, desktop/mobile.
- **Validation:** observable acceptance checks.

For project audits, provide a prioritized table with module/flow, current evidence, recommended surface, rationale, user impact, affected files (when verified), and migration plan. Distinguish observed behavior from inference; do not invent existing screens. Avoid broad redesign unless asked. Base decisions on research, accessibility and user needs, not on existing implementation or personal taste.
