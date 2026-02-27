# Life Ledger

A personal life management ledger.

> Bootstrapped from the life-ledger skeleton.

---

## Team

This project is built by four AI agents working in parallel:

- **Freya** — Product Owner (owns vision, backlog, prioritization)
- **Luna** — UX Designer (owns design, wireframes, interactions)
- **FiremanDecko** — Principal Engineer (owns architecture, implementation)
- **Loki** — QA Tester (owns testing, quality, deployment)

See `.claude/agents/` for agent profiles.

---

## Getting Started

This project uses a standardized structure and team workflow. See `patient-zero.md` for bootstrap instructions.

---

## Project Layout

```
life-ledger/
├── .claude/                    # Team agents, skills, configuration
│   ├── agents/                 # Freya, Luna, FiremanDecko, Loki
│   ├── skills/                 # Reusable team skills
│   └── settings.json           # Plugin configuration
├── prompts/                    # Project bootstrap prompts
├── design/                     # Product design briefs, wireframes, interactions
├── architecture/               # System design, ADRs, API contracts
├── development/                # Application source code
├── quality/                    # Test plans, test cases, quality reports
├── docs/                       # General documentation
├── patient-zero.md             # Project bootstrap guide
├── product-brief.md            # Product vision and scope
└── LICENSE.md                  # Project license
```

---

## Workflow

```
Freya + Luna (Design)
    ↓
FiremanDecko (Implementation)
    ↓
Loki (QA & Deployment)
    ↓
Ship
```

---

## Freya — Product Owner

- [Product Brief](product-brief.md)

---

## License

See `LICENSE.md` for details.
