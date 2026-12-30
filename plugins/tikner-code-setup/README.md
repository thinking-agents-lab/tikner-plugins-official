# Tikner Code Setup

Looks at a repository and recommends what would make Tikner more useful in it: plugins, MCP servers, skills, hooks,
`TIKNER.md` lines, permission settings, and cost settings when the repository has priced infrastructure.

It only reads. Nothing is installed or changed: you apply a recommendation yourself, or ask Tikner to.

## Install

```bash
tikner plugin marketplace add thinking-agents-lab/tikner-plugins-official
tikner plugin install tikner-code-setup@tikner-plugins-official
```

## Use

Ask in a conversation, for example:

- "Set Tikner up for this repository"
- "Which plugins should I install here?"
- "What should TIKNER.md say?"
- "Which hooks would help in this repository?"

It recommends one or two items per category, each with the reason found in the repository and the exact command or
lines. Ask about one category to get more options in it.

## What it looks at

- Infrastructure code: Terraform (providers, backends, modules, environments), Bicep, CloudFormation, CDK, Pulumi,
  Kubernetes, Helm, Ansible.
- Pipelines and checks: GitHub Actions, GitLab CI, Azure Pipelines, tflint, checkov, trivy, pre-commit, Terraform tests.
- Trackers and docs: Jira, Confluence, Linear and Asana links, procedures in the docs.
- What Tikner already has here: `TIKNER.md`, `.tikner/` (skills, commands, agents, settings), the MCP servers and plugins.

Secrets are never opened: a `.tfstate`, `.tfvars`, `.env` or key file counts by its name only.
