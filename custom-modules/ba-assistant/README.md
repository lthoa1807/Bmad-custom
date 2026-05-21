# BA Assistant Module

BMAD custom module for business analysts. It provides a named BA Assistant agent and three structured workflows with traceable step documentation:

- BA Discovery
- BA Fit Gap
- BA Requirements

## Install Locally

From this BMAD checkout, the module appears in the installer picker as `BA Assistant (custom module)`. It can also be installed non-interactively:

```bash
npm run install:bmad -- --modules ba-assistant --tools claude-code --yes
```

The standard custom-source route also works:

```bash
npm run install:bmad -- --custom-source ./custom-modules/ba-assistant --tools claude-code --yes
```

## Suggested Flow

1. Run `bmad-ba-discovery` to build shared business context.
2. Run `bmad-ba-fit-gap` to separate standard fit from configuration, extension, process change, and customization.
3. Run `bmad-ba-requirements` to produce implementation-ready requirements.

Use `bmad-agent-ba-assistant` for consulting questions, review, and tradeoff analysis across the business analysis lifecycle.

## Traceable BA Work Records

Each workflow creates step records under `{ba_artifacts}` and updates `{ba_artifacts}/ba-worklog-index.md`. Step records capture inputs reviewed, questions asked, evidence, findings, decisions, assumptions, risks, open questions, output fragments, and next actions.

The workflows use lightweight trace IDs so later artifacts can be linked back to source analysis:

- `DISC-###` for discovery findings
- `GAP-###` for fit-gap items
- `REQ-###` for requirements
- `DEC-###` for decisions
- `RISK-###` for risks
- `Q-###` for open questions
