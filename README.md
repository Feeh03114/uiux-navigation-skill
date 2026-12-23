# UI/UX Navigation Skill

An evidence-informed agent skill for deciding **when to use a route, dialog, alert dialog, drawer, inline action, or URL-backed overlay**.

Use it when designing new flows, reviewing pull requests, or auditing inconsistent navigation in SaaS, ERP/POS, healthcare, real estate, and mobile applications.

## Decision guide

| Need | Default |
| --- | --- |
| Independent, complex, or shareable destination | Route/page |
| Short, contextual, self-contained task | Dialog |
| Critical decision with consequences | AlertDialog |
| Quick inspection with surrounding context | Non-modal side panel |
| Small, reversible action | Inline / menu / popover |
| Addressable preview with preserved context | URL-backed overlay |

These are guidelines, not rigid rules. The skill separates navigation state from visual presentation and considers risk, frequency, accessibility, history, mobile, draft retention and task complexity.

## Use

1. [Download the repository as a ZIP](https://github.com/Feeh03114/uiux-navigation-skill/archive/refs/heads/main.zip), or clone it.
2. Import or copy the `uiux-navigation/` folder into your agent's skill directory using its supported installation process.
3. Invoke the skill explicitly (where supported): `$uiux-navigation`.

Example prompts:

- "Use $uiux-navigation to audit the create/edit/detail flows in this repository. Prioritize the improvements and cite observed files."
- "Should this inventory operation be a route, a dialog, or a drawer? Design the navigation and mobile behavior."
- "Refactor this large modal into the most appropriate surface without changing the business logic."

## Structure

- [SKILL.md](uiux-navigation/SKILL.md) — Decision gates and acceptance criteria.
- [patterns.md](uiux-navigation/references/patterns.md) — ERP/POS, healthcare, real-estate and framework examples.
- [sources.md](uiux-navigation/references/sources.md) — Public UX research, design systems, W3C accessibility guidance and routing documentation.

## Português (Brasil)

Skill de UI/UX para decidir quando usar **rota/página, Dialog/modal, AlertDialog, Sheet/drawer, ação inline ou modal controlado por URL**. Use para novas funcionalidades, auditorias e refatorações. A skill não obriga que todo CRUD seja modal ou rota: analisa a tarefa, a necessidade de contexto, a complexidade, a acessibilidade e o comportamento mobile.

Os cenários de ERP, clínicas e imobiliárias são exemplos ilustrativos; não contêm código de projetos privados nem presumem a qualidade das interfaces existentes.

## Contributing

Contributions are welcome. Include a reproducible workflow, explain the UX trade-off, identify any supporting standards/research, and distinguish observed evidence from assumptions. Avoid arbitrary field-count thresholds and unsupported claims about usability.

## License

[MIT](LICENSE).
