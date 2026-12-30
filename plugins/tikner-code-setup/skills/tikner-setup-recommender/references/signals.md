# What to look for, and what it leads to

Read names first, then only the lines needed. Never open a secret: a `.tfstate`, `.tfvars`, `.env` or key file counts by
its name only.

## Infrastructure code

| Signal | Where | Leads to |
|---|---|---|
| Terraform | `*.tf`, `.terraform.lock.hcl` | the `terraform` plugin; `/init` for TIKNER.md; the `fmt` hook |
| Providers | `required_providers`, `provider "azurerm"`, `"aws"`, `"google"` | the region and tags in TIKNER.md; the cost category |
| Backend | `backend "azurerm"`, `"s3"`, `"gcs"` | a deny rule on `terraform apply` / `destroy` |
| Modules | `module "..." { source = ... }` | the `layout:` setting in TIKNER.md when the repository uses `modules/` |
| Environments | `envs/`, `environments/`, `*.tfvars` names (`dev`, `prod`) | `cost.environment`; a deny rule on the production directory |
| Bicep, CloudFormation, CDK, Pulumi | `*.bicep`, `template.yaml` with `AWSTemplateFormatVersion`, `cdk.json`, `Pulumi.yaml` | TIKNER.md lines on the tool the team uses |
| Kubernetes, Helm | `Chart.yaml`, `kustomization.yaml`, manifests with `apiVersion:` | a skill for the team's chart or overlay conventions |
| Ansible | `playbook*.yml`, `roles/`, `ansible.cfg` | a skill for the team's roles |

## Conventions

| Signal | Where | Leads to |
|---|---|---|
| Tags on every resource | `tags = { owner = ..., cost-center = ... }`, `default_tags` | a TIKNER.md line naming them |
| A naming pattern | resource names such as `rg-<app>-<env>` | a TIKNER.md line with the pattern |
| One region everywhere | `location = "westeurope"`, `region = "eu-west-1"` | `cost.region` in TIKNER.md (`/init` proposes it) |

## Pipelines and checks

| Signal | Where | Leads to |
|---|---|---|
| GitHub Actions | `.github/workflows/` | `tikner install-github-app` when `tikner.yml` is missing; the `github` plugin |
| GitLab CI | `.gitlab-ci.yml` | the GitLab bot's setup; the `gitlab` plugin |
| Azure Pipelines | `azure-pipelines.yml` | `ci:` in TIKNER.md when Tikner should write another pipeline |
| tflint, checkov, trivy | `.tflint.hcl`, `.checkov.yml`, `trivy.yaml` | a hook that runs it after a write |
| pre-commit | `.pre-commit-config.yaml` | the same checks as hooks, so the session sees them before a commit |
| Terraform tests | `*.tftest.hcl`, `test/` with Terratest | a command that runs them |

## Trackers and docs

| Signal | Where | Leads to |
|---|---|---|
| Jira | `*.atlassian.net/browse/`, keys such as `ABC-123` in branches or commits | the `jira` plugin |
| Confluence | `*.atlassian.net/wiki/` | the `confluence` plugin |
| Linear, Asana | `linear.app`, `app.asana.com` | their plugins |
| A procedure in the docs | `docs/`, `RUNBOOK.md`, a release checklist in the README | a skill or a command |

## Cost

Only when the Terraform has priced resources (virtual machines, databases, storage, gateways, clusters) and
`tikner --help` lists `estimate`.

| Signal | Leads to |
|---|---|
| No `cost:` in TIKNER.md | `cost.environment`, `cost.region`, `cost.budget`, `cost.currency` |
| Pull requests that change priced resources | `tikner cost-review` |
| No idea of the monthly cost yet | `tikner estimate <directory>` |
