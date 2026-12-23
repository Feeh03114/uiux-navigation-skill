# Audit and evaluation protocol

Use for code reviews, UI audits, disagreements about presentation, migration plans, and review of evidence. This is a practical heuristic synthesis, not a validated UX score.

## 1. Observe before judging

- List user roles, top tasks, entry points and frequency, desktop/mobile/keyboard requirements, risk and recovery needs. Ask only for missing information that materially changes the result.
- Inspect the router/route tree, link triggers, Dialog/AlertDialog/Sheet/Drawer usages, shared forms, nested overlays, state and permissions. When available, exercise the live interface with representative data.
- Record exact path/component and reproducible interaction; distinguish code observation, runtime observation, user-research evidence, and inference. Source code alone does not establish usability or accessibility.
- In a multi-tenant system, inspect data isolation and authorized deep-link entry; never copy private code, records or proprietary design when producing a public report.

## 2. Decision record

| Question | What to inspect |
|---|---|
| Goal | Is this a primary destination, temporary subtask, inspection, confirmation, or feedback? |
| Context | Does the user need to see, compare, or operate the current screen at the same time? |
| Complexity | Dependencies, steps, related entities, upload, tabs, scroll, validation, error recovery |
| Navigation | Direct links, refresh, Back/Forward, multiple tabs, redirection, canonical URL |
| Consequences | Reversibility, side effects, authorization, unsaved changes, async operation |
| Frequency | Repeated actions, bulk work, shortcuts and time spent resuming prior task |
| Devices and access | Screen width, touch/keyboard, focus, screen reader, zoom, safe area |
| Evidence | Actual workflow, corroborating source, observed versus suspected impact |

Write the selected combination of addressability, surface and modality. If uncertain, give two feasible alternatives, state what would distinguish them, and recommend a comparison. Do not produce fake precision with field-count limits, arbitrary weightings or invented conversion gains.

## 3. Prioritize remediation

Use severity bands based on **observed or reasonably foreseeable impact**, not a numeric score:

- **P0/blocker:** users unable to finish critical tasks, keyboard trap, unauthorized access, serious irreversible data loss, or inaccessible required controls. Verify priority against actual impact.
- **P1/high:** recurrent disruption in a core workflow, lost context/edits, major error/recovery friction, inaccessible navigation or direct entry to an important resource.
- **P2/medium:** avoidable modal, drawer with insufficient space, inconsistent presentation or confusing Back behavior with a workaround.
- **P3/low:** minor inconsistency or optimization proposal without substantial observed effect.

Report confidence separately from severity: **observed**, **inferred**, or **needs testing**. Do not call a hypothetical issue a confirmed defect.

Suggested audit table: flow | observed surface/evidence | recommended URL + presentation + modality | why | impact/severity | confidence | affected files | acceptance checks.

## 4. Compare alternatives with users

- Define representative tasks with success criteria. Include routine tasks and edge cases: quick add, complex edit, compare against source, refresh/direct entry, cancellation, async error, touch and keyboard.
- Compare candidate experiences with equivalent data, requirements and access. Where practical, vary presentation order to reduce learning effects; recruit users representative of the task and devices.
- Define metrics before testing (e.g., accurate tasks completed per minute vs elapsed time per completed task); record completion, errors, time-to-complete, resumptions/repeated navigation, abandoned or lost input, and qualitative confusion. Record accessibility observations separately; use manual tests and automated checks, not automation alone.
- Do not claim performance, statistical significance or user preference without suitable measurement. Treat informal walkthroughs and small formative tests as discovery, not population evidence.
- Iterate selectively: fix blockers first; retain successful existing patterns. Do not redesign all CRUD flows based on personal preference.

## 5. Real-world pattern benchmarking

Use documented product behavior as a comparison, not authority: SAP Fiori object pages vs contextual creation/editing, Odoo list/form views, Salesforce focused modals, Microsoft Power Apps side panes, and native Apple/Material full-screen dialogs. Consult the actual docs listed in [sources.md](sources.md).

For a project's own ERP/POS, compare the full product registration flow to quick creation during a purchase/sale, line-item linking, order creation, stock movement and cash closing. A compact form may need a dialog; comparing an invoice to the product catalogue may instead warrant an interactive panel. These patterns are illustrative; verify the actual implementation before making recommendations.
