---
name: uiux-navigation
description: Decide and audit when an interface should use a dedicated route/page, Dialog/modal, AlertDialog, Sheet/drawer, popover, inline edit, or a URL-driven overlay. Use for UI/UX decisions, CRUD flows, SaaS dashboards, ERP/PDV, healthcare and real-estate apps, navigation architecture, React/Next.js/Vite/TanStack/Angular/React Native implementations, reviewing pull requests, and refactoring oversized or unnecessary modals. Optimize for task context, cognitive effort, accessibility, responsive behavior, deep linking and state preservation.
---

# UI/UX — Navigation and dialogs (v2.0)

## Objective

Choose the least interruptive surface that supports the user's actual task. Do not choose a modal just because it is faster to implement, or a route just because the operation is CRUD.

Evaluate three independent design decisions:
- **Addressability:** ephemeral local state, URL/search state, or canonical resource/workflow route.
- **Presentation:** page, split workspace, drawer/sheet, centered dialog, popover or inline.
- **Modality:** whether the rest of the UI is available, inert, or temporarily replaced. A drawer can be modal; a full-screen modal can still be a modal; a URL-backed overlay can be non-modal.

Use the combination that serves the task; do not conflate a component name with its behavior.

## Workflow

1. Inspect the actual workflow, entry points, user goals, existing route tree and UI components. Identify primary vs secondary task, complexity, risk, frequency, relevant background content, interruption cost, and mobile behavior. Do not assume a project's current implementation is good UX.
2. Evaluate the decision gates below in order; choose a default and explain trade-offs. Inspect adjacent flows and keep analogous interactions consistent unless user needs differ.
3. Read [examples and implementation guidance](references/patterns.md) when evaluating domain-specific flows or implementing a chosen surface. Read [research and standards](references/sources.md) for evidence, nuance, limitations and source links. For audits or uncertain trade-offs, use [audit and evaluation protocol](references/audit.md).
   - Start with accessible semantics and direct user/task evidence. Consult empirical HCI/usability research and established design guidance; use books for broad interaction principles and vendor docs for actual platform patterns. Use forums, videos, posts and visual portfolios as hypotheses or illustrations, not proof. Do not treat popularity, aesthetics or a single app's implementation as research.
   - If a source conflicts with another, explain which context differs (web vs native, short vs sustained task, need for background access, accessibility). Prefer local evidence and platform requirements over generic rules; never invent studies, numbers, practitioner opinions or observed UI.
4. For an audit, inspect routes and overlays as they exist, identify friction and evidence (file paths/observed behavior), then propose the smallest useful changes. Prioritize accessibility/data loss, workflow blockers, and repeated interactions over cosmetic changes.
5. Implement only if requested. Preserve established design tokens, component library, accessibility conventions, permissions, and business rules. Test with actual data, keyboard and narrow viewports.

## Decision gates

**Override:** if the task requires interacting with or comparing background content, do not block that content with a modal. Keep the relevant context accessible in the same workspace, panel or dedicated page. On narrow screens, preserve access and state across compact or switchable views; simultaneous columns are not mandatory if users can compare and resume without losing context.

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

A focused full-screen modal can be appropriate for a distinct, bounded native/mobile flow (e.g., media editing or calendar entry), or a focused temporary web workflow with explicit return semantics. Prefer a dedicated route for long-lived navigable resources; record why a full-screen modal is preferable and how progress/recovery works. Do not use mobile fullscreen as a blanket justification for oversized desktop dialogs.

Do not set an arbitrary maximum number of fields, seconds, or pixels as a pass/fail rule. A few interdependent fields may require a page; a short cohesive form may fit a dialog. Consider the cost of interruption, scrolling, errors and recovery.

### 3. Is the source context still needed?

Prefer a **non-modal side panel/drawer** for inspection, comparison, quick editing, or repeated selection while viewing the original list/table/map/calendar. Use a modal sheet only when background interaction must be blocked or a temporary focused experience genuinely benefits from modality. When visibility alone is insufficient, choose an actual non-modal panel; verify the background remains operable. A Sheet/drawer can be modal or non-modal; explicitly choose and test the behavior.

For long or linkable details, combine a route with contextual preview and an explicit full-page action. A drawer is not a loophole for putting a complex workflow into an overlay.

### 4. Can the task happen in place?

Prefer **inline editing**, an inline expandable section, a popover, or a menu for small, reversible, localized actions. Use inline errors near fields, status messages or non-blocking toasts for feedback. Avoid turning simple selection, filter changes, routine success or validation errors into modal interruptions.

Use persistent filters in the page when repeated comparisons are important. Use a popover or mobile filter sheet for compact filter controls; keep meaningful filter state in URL search params when linkable/reproducible.

### 5. Is a system interruption actually necessary?

Do not automatically open informational overlays during critical user work. Prefer inline status, notices, a toast, a persistent banner, or a queued interruption at a natural task boundary. For a genuine blocker (session expiration, irreversible commitment or required decision), explain the consequence, provide a safe exit/recovery and preserve progress where feasible. Do not downgrade important safety or data-loss warnings merely to reduce interruptions.

### Tie-breakers

When several surfaces fit:
- Compare how often the action occurs, how much state the user must remember/rebuild, what information must remain visible or operable, whether opening another tab or returning later matters, and what failure costs.
- Prefer the less disruptive reversible interaction, but never trade off accessibility or necessary protection for fewer clicks.
- Choose a compact inline action or panel for repeated operations; keep a full, canonical resource view for comprehensive work. Reuse underlying form/domain logic.
- Use performance and usability observations to revisit the choice. Treat unresolved trade-offs as testable hypotheses rather than scoring every form by a fixed numeric threshold.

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
| Temporary focused mobile multi-step experience | Full-screen modal or route, based on addressability and recovery |
| Routine result / corrective information | Inline status or toast |

## Design and engineering requirements

### Route/page
- Give the destination a meaningful URL/title, appropriate navigation cues, and an obvious return path.
- Encode reproducible, non-sensitive view state (e.g. page, sort, filters, selected tab) in validated route/search params. Never place sensitive payloads, secrets or unnecessary personal/health data in URLs.
- Preserve list filters, pagination, selection when appropriate, scroll and focus on return. Design browser Back/Forward and direct-entry behavior intentionally.
- Guard unsaved changes; allow saving draft/resuming where useful. Choose durable draft storage and conflict handling appropriate to the task, privacy and concurrency requirements. Handle loading, error, empty and unauthorized/not-found states.
- Apply authorization and tenant boundaries on server/API as well as frontend; URL access must not bypass them.

### Dialog and AlertDialog
- Use an accessible tested primitive; label it, move focus inside on open, contain keyboard focus when modal, make background inert, and restore focus (or a logical next target) on close. Use alertdialog only for an interruptive important message requiring response; not every generic confirmation needs it. Ensure accessible name, meaningful button labels and Escape behavior; for destructive decisions initially prioritize a safe action when appropriate.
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
- Use only keyboard: trigger, focus order, Escape/close, focus restoration, background is inert and not exposed as interactive while modal; background remains usable for non-modal panels.
- Test reflow at 320 CSS px equivalent (WCAG 1.4.10 where applicable), zoom, mobile keyboard, long labels and translated content. Ensure focused controls are not entirely obscured (WCAG 2.4.11 AA); aim for full visibility regardless of conformance target.
- Test direct URL, refresh, browser Back/Forward, state retention and opening multiple tabs where relevant.
- Test unsaved edits and duplicate submission, slow request and cancellation; verify no accidental data loss.
- Test repeated tasks with representative users or samples when possible: completion, error/recovery, interruptions and time. Do not claim measured UX improvements without real evidence.

## Output format

For a recommendation, state:
- **Decision:** surface and whether URL-backed.
- **Reason:** task/context, complexity, navigation persistence, risk and frequency.
- **Avoid:** alternatives and why they are weaker.
- **Implementation:** routing/state, feedback and accessibility, desktop/mobile.
- **Evidence:** relevant source(s) and verified local observation; explicitly label inference or unresolved evidence.
- **Validation:** observable acceptance checks.

For project audits, provide a prioritized table with module/flow, current evidence, recommended surface and URL/modality behavior, rationale, user impact, affected files (when verified), confidence, and migration plan. Use the severity bands and comparison method in [audit protocol](references/audit.md). Distinguish observed behavior from inference; do not invent existing screens. Avoid broad redesign unless asked. Base decisions on research, accessibility and user needs, not on existing implementation or personal taste.
