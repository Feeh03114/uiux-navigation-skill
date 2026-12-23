# Research and standards

Consulted public references, grouped by evidence type. Use their conclusions within scope; the skill's decision framework and examples are a synthesis, not a published validated classification or an evaluation of a specific product.

## Direct guidance and accessibility

- [Nielsen Norman Group — Modal & Nonmodal Dialogs: When (& When Not) to Use Them](https://www.nngroup.com/articles/modal-nonmodal-dialog/): reserve interruptions for important attention or focused tasks; non-modal and inline feedback can preserve the primary workflow.
- [Nielsen Norman Group — 10 Usability Heuristics](https://www.nngroup.com/articles/ten-usability-heuristics/): consider user control, consistency, error prevention, visibility, efficiency, recognition over recall. Heuristics are general, not prescriptive thresholds.
- [IBM Carbon — Modal](https://www.carbondesignsystem.com/building-blocks/core/components/modal/guidelines) and [USWDS — Modal](https://designsystem.digital.gov/components/modal/): favor bounded content and purposeful interruption; consider full pages for larger workflows and in-page actions for frequent tasks.
- [W3C WAI-ARIA APG — Modal Dialog](https://www.w3.org/WAI/ARIA/apg/patterns/dialog-modal/) and [Alert Dialog](https://www.w3.org/WAI/ARIA/apg/patterns/alertdialog/): identify accessible labels/message, initial and restored focus, keyboard containment and inert background; choose semantics based on purpose.
- [WCAG 2.2 — Reflow (1.4.10)](https://www.w3.org/WAI/WCAG22/Understanding/reflow.html) and [Focus Not Obscured Minimum (2.4.11)](https://www.w3.org/WAI/WCAG22/Understanding/focus-not-obscured-minimum.html): applicable reflow and focused-element visibility requirements; test manual keyboard/zoom and content overlays.

## Interaction-design literature (conceptual grounding)

Publisher pages and available summaries/contents establish the works' scope; do not claim the books prescribe this exact decision tree or that their complete text has been analyzed.

- Steve Krug, *Don't Make Me Think, Revisited* (3rd ed., New Riders, 2014). [Publisher overview and contents](https://www.pearson.com/en-gb/subject-catalog/p/Krug-Don-t-Make-Me-Think-Revisited-A-Common-Sense-Approach-to-Web-Usability-3rd-Edition/P200000000385) and [University of St Andrews chapter discussion](https://digitalcommunications.wp.st-andrews.ac.uk/2021/11/03/dont-make-me-think/). Apply intuitive navigation, landmarks, orientation and formative usability testing to durable destinations, return behavior and contextual dialogs.
- Alan Cooper, Robert Reimann, David Cronin and Christopher Noessel, *About Face: The Essentials of Interaction Design* (4th ed., Wiley, 2014). [Publisher overview](https://www.wiley.com/en-us/shop/general-introductory-computer-science/about-face-the-essentials-of-interaction-design-4th-edition-p-9781118766576). Use as broader interaction-design reading: product behavior should serve goals and actual context, rather than visual conventions alone.

## Empirical HCI and usability research

- Shamsi T. Iqbal and Eric Horvitz (2007), *Disruption and Recovery of Computing Tasks: Field Study, Analysis, and Directions*, CHI 2007. [Publication and paper](https://www.microsoft.com/en-us/research/publication/disruption-recovery-computing-tasks-field-study-analysis-directions/). Investigates task suspension and resumption during computer use. Apply cautiously: preserve state and aid resumption; it does not directly compare modal CRUD, routes, and drawers.
- Daniel C. McFarlane (2002), *Comparison of Four Primary Methods for Coordinating the Interruption of People in Human-Computer Interaction*. [HCI paper](https://interruptions.net/literature/McFarlane-HCI02_2.pdf). Studies interruption methods and task timing; motivate postponing nonessential interruptions to natural boundaries. It is not a universal result for modern web overlays.
- [Baymard — Website Usability Best Practices (guideline 284)](https://baymard.com/blog/website-usability) and [Avoid These 5 Types of E-Commerce Graphics](https://baymard.com/research-articles/avoid-these-ecommerce-graphics): reports users dismissing page-load overlays without attending to content in e-commerce testing. Relevant to unsolicited overlays, not proof against purposeful, user-invoked Dialog.

## Established design systems and product patterns

- [Microsoft Fluent 2 — Dialog](https://fluent2.microsoft.design/components/web/react/core/dialog/usage) and [Drawer](https://fluent2.microsoft.design/components/web/react/core/drawer/usage): distinguish passive/inline and modal overlay drawers; use surrounding content interaction to select the actual modality.
- [SAP Fiori — Simple Objects: Create, Edit](https://www.sap.com/design-system/fiori-design-web/v1-148/foundations/best-practices/global-patterns/object-handling/manage-simple-objects) and [Dialog](https://www.sap.com/design-system/fiori-design-web/v1-136/ui-elements/dialog-web-component): object pages, drafts, full-screen or flexible columns for create/edit flows; short focused interruptions and avoiding nested dialogs.
- [Odoo — Views](https://www.odoo.com/documentation/master/applications/studio/views.html): records such as products, sales orders and contacts have dedicated form views that can organize complex content. Product pattern, not measured comparison.
- [Microsoft Power Apps — Create side panes in model-driven apps](https://learn.microsoft.com/en-us/power-apps/developer/model-driven-apps/clientapi/create-app-side-panes): contextual forms and record views can be hosted in side panels in a business application.
- [Salesforce Lightning Design System 2 — Modals](https://www.lightningdesignsystem.com/2e1ef8501/v/55390/p/01c12a-modals): focused content, critical action, explicit dismissal; use other surfaces for minor feedback and persistent content.
- [Atlassian — Drawer](https://atlassian.design/components/drawer/usage/): this implementation is modal and guidance recommends avoiding invasiveness. Atlassian signals deprecation with its new navigation; do not copy its component choice into other systems.
- [Apple HIG — Modality](https://developer.apple.com/design/human-interface-guidelines/modality?changes=latest_minor&language=objc) and [Google Material 3 — Dialogs](https://m3.material.io/components/dialogs/): simple scoped interruption is usual, but a focused full-screen modal can support a distinct task or multi-step native flow. This is a platform-specific exception, not justification for every large desktop modal.

## Engineering references

- [MDN — History API](https://developer.mozilla.org/en-US/docs/Web/API/History_API): navigation history and Back/Forward state management for addressable views.
- [Next.js — Intercepting Routes](https://nextjs.org/docs/app/api-reference/file-conventions/intercepting-routes): canonical destination and contextual modal can coexist. Consult relevant framework versions before implementing.

## Videos and practitioner/community observations

Use as secondary context. The linked video pages/descriptions were consulted, not a complete video transcription. Forum discussions and visual portfolios are individual observations rather than controlled research.

- [NN/g — Popup Problems (Anna Kaley, video)](https://www.nngroup.com/videos/popup-problems/): unsolicited overlays can disorient or distract; consider timing and need.
- [NN/g — UI Modes and Modals (video)](https://www.youtube.com/watch?v=W6jLcFoi1mA): modes can enable focused efficient interaction but hidden state can induce errors.
- [UX Stack Exchange — Very long form in a modal?](https://ux.stackexchange.com/questions/75338/very-long-form-in-modal-box) and [Lightbox vs new page](https://ux.stackexchange.com/questions/23094/when-should-i-use-a-lightbox-versus-new-page): practitioner discussion on scope, relationship to parent context and mobile constraints.
- [Reddit r/UXDesign — Stepper within a modal?](https://www.reddit.com/r/UXDesign/comments/1fyijaa): useful disagreement about multi-step forms and compounded overlay complexity. Treat it as a design question, not a rule.
- [UX Stack Exchange — Instagram-inspired mobile bottom drawer discussion](https://ux.stackexchange.com/questions/151295/can-a-bottom-drawer-common-in-mobile-apps-be-used-on-mobile-webpages): a reported Instagram example stimulates questions about mobile web responsiveness and interaction. It is not direct verification of a current Instagram implementation.
- [Dribbble — Drawer Modal UI, Joe Ben Taylor](https://dribbble.com/shots/26112860-Drawer-Modal-UI): practitioner illustration of supplemental product details; no effectiveness claim. Do not reproduce proprietary visuals or infer accessibility from a screenshot.
- Direct searches for relevant Instagram designer posts did not yield verifiable matching posts; do not cite unseen posts or claim their recommendations were evaluated. Add only public, relevant posts with verifiable authorship/content and treat as inspiration.

## How to reconcile sources

1. Enforce accessibility semantics and platform constraints.
2. Prefer local observed user needs and fit-for-purpose comparative tests; use direct empirical evidence where available.
3. Apply established usability principles and vendor patterns with comparable tasks and devices.
4. Use practitioners' opinions, videos, portfolios and social posts only to generate hypotheses or illustrate alternatives. Verify sources and claims, do not use popularity as evidence.
5. Where no research directly compares your target flows, classify the decision as a reasoned hypothesis and define ways to test it. Do not invent universal size/time/field thresholds, sample sizes, performance gains or expert consensus.
