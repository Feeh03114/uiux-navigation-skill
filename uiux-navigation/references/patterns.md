# Practical patterns

These fixtures are illustrative scenarios, not audits or claims about specific products. The ERP examples use common inventory, purchase and POS flows as practical inspiration; they do not reproduce private implementation. Adapt to actual requirements; do not treat them as rigid rules.

## ERP, inventory and point of sale

| Task | Default | Rationale / exception |
|---|---|---|
| Manage products with pricing, taxation, stock, variants and images | Dedicated route | Independent, substantial task; save draft if necessary. |
| Quick-create a product or customer during a purchase/sale | Dialog | Only essential fields; return to selection, retain order and highlight new item. Provide a full registration route for complex data. |
| Purchase order with supplier, products, totals, installments and invoices | Route | Multiple interdependent sections and a durable resource. |
| Link an imported item to an existing product | Dialog or contextual panel | Dialogue if brief and self-contained; non-modal panel if comparing invoice and catalogue. |
| Cashier/PDV selling items repeatedly | Route/workspace with inline actions | Keep cart, totals and frequent controls visible; avoid interruptions each item. |
| Close cash register or cancel paid order | Route for reconciliation; critical confirmation dialog for final consequential action | Show financial consequences before committing; avoid asking for confirmation for every routine operation. |
| Scan barcode | Inline or focused Dialog | Use overlay if camera/input requires focused attention; return to active item entry. |
| Adjust one inventory quantity | Inline / short Dialog | Use simple editor or a reason dialog if a stock change needs explanation; escalate a multi-item reconciliation to a route. |
| Import invoices and map catalogue items | Route/workspace with panel | Batch work, review, errors and comparison require context; avoid modal-per-line processing. |
| Cash close from a field-sales workspace | Bounded sheet or route + confirmation when necessary | A focused sheet may serve summary/entry if short and recoverable; a full reconciliation needs its own workspace. |

## Healthcare management

| Task | Default | Rationale / exception |
|---|---|---|
| Patient record/history | Authorized route | Independent destination with longitudinal context; no personal identity or clinical details in search params. |
| Patient registration with contacts, insurance and clinical information | Route | Substantial form, drafts and validation. A minimal contact creation from scheduling may use Dialog. |
| Review appointment from calendar | Panel/drawer | Preserve schedule and nearby slots; route-backed detail when deep links are needed. |
| Book basic appointment | Dialog or inline calendar action | Keep calendar context; if numerous schedules, resources, forms or multi-step approvals, use page or panel. |
| Cancel appointment with reason | Short Dialog; AlertDialog if irreversible/consequential | Explain implications; do not disclose private data in feedback shown outside authorized contexts. |
| Write clinical notes | Route/workspace | Sustained editing, secure draft/recovery, multiple sections and records. |

## Real estate CRM

| Task | Default | Rationale / exception |
|---|---|---|
| Create or edit property with address, pricing, photos and documents | Route | Multiple sections and uploads, recovery and direct access. |
| Inspect listing from grid/map | Non-modal panel or URL-backed sheet | Preserve search and map; direct entry has standalone page. |
| Edit one lead stage from Kanban | Inline / menu | Frequent, reversible and local. Confirm only if serious downstream effects. |
| Lead timeline and negotiations | Route or context panel | Route if ongoing work, files, communication and independent access; panel for concise overview. |
| Schedule a visit | Dialog or calendar panel | Short bounded scheduling with availability context; escalate to route if complex. |
| Prepare rental or purchase contract | Route | Complex review and multi-stage form; final consequential submission may require explicit confirmation. |

## Additional cases

| Task | Default | Rationale / exception |
|---|---|---|
| Mobile media editor or create calendar event with a few dependent steps | Full-screen focused modal or route | Native platforms support bounded full-screen modality; if resumable and independently addressable, prefer canonical route. |
| Important session-expiry warning mid-form | Brief modal only if response is required; keep draft | Give clear choices to retain session or leave, and preserve recoverable non-sensitive state where appropriate. |
| Repeated per-record inspection | Non-modal split view / route-backed panel | Preserve table/board position and keyboard operability; use full page for extensive detail. |
| Claim of modal refactor improving productivity by a fixed percentage | No numeric claim without testing | Use observable before/after metrics and qualified user research. |

## Implementation adapters

Inspect actual package versions, routing configuration and component primitives before selecting APIs; consult current framework docs for implementation details. Do not migrate a router/library just for an overlay.

- **React/Vite + TanStack Router or React Router:** use existing router and validated search params for list state; for addressable previews prefer a route/search-backed selected ID with a shared detail component. Preserve scroll/focus and implement direct-entry fallback. Use local controlled state for ephemeral Dialog.
- **Next.js App Router:** consider Intercepting and Parallel Routes for route-backed previews, with a canonical page and correct default/fallback slot; consult current docs for routing semantics.
- **Angular:** use existing Router and current route params/query params for shareable state; use Angular CDK/Material Dialog or project equivalent for short interruptions. Inspect focus management and navigation guards before changes.
- **React Native / Expo:** distinguish route or navigation stack from temporary native modal/bottom sheet. Test Android system Back, gestures, mobile keyboard and accessibility. If using Expo Router, apply deep linking where meaningful rather than every transient control.
- **shadcn/ui or Radix-based projects:** use Dialog, AlertDialog, Sheet, Drawer and Popover according to semantics, not appearance. Verify chosen primitive's actual modality; do not assume a side sheet allows background interaction. Reuse the same form/detail content instead of cloning business logic.

## Example audit findings (illustrative)

| Current behavior | Finding | Proposed change |
|---|---|---|
| Editing a complex product in a large modal, opening another modal to add category | High interruption and nested focus/scroll complexity | Product edit route; compact category creation Dialog only if necessary. |
| A patient list opens a persistent record via a local modal with no shareable URL | A durable resource is not independently addressable | Authorized detail route; optional quick profile panel. |
| Property search reloads without filters after inspecting a house | Valuable context lost | Store validated filters/search in URL; restore list state and scroll; offer route-backed preview. |
| Every successful sale shows blocking "Success" dialog | Repeated interruption | Accessible inline or toast feedback unless a required decision remains. |

For an audit of a real app, verify the implementation and user workflow first. Record evidence, priority, proposed change, direct-entry/mobile behavior, acceptance checks and preserve business requirements.
