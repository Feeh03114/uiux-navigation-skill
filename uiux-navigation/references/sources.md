# Research and standards

Use these public references as evidence, not as universal numerical rules. Consult the current versions when technical behavior or official guidance might change. The framework's domain examples and decision gates are practical synthesis; they are not measurements or proof about individual products.

- [Nielsen Norman Group — Modal & Nonmodal Dialogs: When (& When Not) to Use Them](https://www.nngroup.com/articles/modal-nonmodal-dialog/): modal interruption is justified when important information or action needs attention; non-modal and inline feedback preserve the primary workflow. Additional modal steps increase interruption cost.
- [IBM Carbon Design System — Modal guidelines](https://www.carbondesignsystem.com/building-blocks/core/components/modal/guidelines): use modals sparingly for bounded tasks; consider on-page interaction for repeated tasks and full pages if content needs more space.
- [U.S. Web Design System — Modal](https://designsystem.digital.gov/components/modal/): prefer concise, single-task modals; avoid long forms and abundant information; account for small screens.
- [W3C WAI-ARIA APG — Modal Dialog Pattern](https://www.w3.org/WAI/ARIA/apg/patterns/dialog-modal/): accessible labels, initial/restored focus, keyboard containment, Escape and inert underlying content. Follow actual semantics rather than styling.
- [W3C WAI-ARIA APG — Alert Dialog Pattern](https://www.w3.org/WAI/ARIA/apg/patterns/alertdialog/): use alert dialogs for important messages requiring response and provide accessible title/message.
- [MDN — History API](https://developer.mozilla.org/en-US/docs/Web/API/History_API): use navigation history intentionally for addressable views and correct Back/Forward behavior.
- [Next.js — Intercepting Routes](https://nextjs.org/docs/app/api-reference/file-conventions/intercepting-routes): demonstrates that route and overlay are orthogonal; canonical destination and contextual modal can coexist.

For new or unusual UX decisions, seek relevant sources from recognized design systems and accessibility standards, inspect competing product patterns only as secondary evidence, and validate against user tasks. Prefer observed research, accessible semantics and measurable workflow outcomes over rigid field-count heuristics or stylistic preferences.
