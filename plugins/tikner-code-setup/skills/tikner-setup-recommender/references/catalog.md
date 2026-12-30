# The plugins to recommend

Recommend a plugin from this list only. Check it is not installed already (`tikner plugin list`).

## tikner-plugins-official

Add the marketplace once: `tikner plugin marketplace add thinking-agents-lab/tikner-plugins-official`.
Install: `tikner plugin install <name>@tikner-plugins-official`.

| Plugin | Recommend it when the repository has | What it brings |
|---|---|---|
| `terraform` | `.tf` files | The Terraform MCP server: providers' and modules' documentation, their versions |
| `github` | a GitHub remote, `.github/` | GitHub's MCP server: issues, pull requests, code search |
| `gitlab` | a GitLab remote, `.gitlab-ci.yml` | GitLab's MCP server: issues, merge requests, pipelines |
| `linear` | links to `linear.app` | Linear's issues and projects |
| `asana` | links to `app.asana.com` | Asana's tasks and projects (its `/asana-setup` command first) |
| `playwright` | a web front end with browser tests (`playwright.config.*`) | A browser driven from the session |
| `serena` | a large code base in a language with a language server | Symbol search and code navigation |
| `firebase` | `firebase.json`, `.firebaserc` | Firebase's MCP server |

## tikner-tag-plugins

Add the marketplace once: `tikner plugin marketplace add thinking-agents-lab/tikner-tag-plugins`.
Install: `tikner plugin install <name>@tikner-tag-plugins`.

| Plugin | Recommend it when the repository has | What it brings |
|---|---|---|
| `jira` | links to `*.atlassian.net/browse/`, Jira keys in branch names or commits (`ABC-123`) | Read, create, update and move Jira issues, comment on them |
| `confluence` | links to `*.atlassian.net/wiki/` | Read, write and comment on Confluence pages |

Both need the Atlassian site, an email and an API token in the environment: say so with the recommendation.

## Tikner's own commands

Recommend these only when `tikner --help` lists them.

| Command | Recommend it when |
|---|---|
| `tikner install-github-app` | a GitHub repository without `.github/workflows/tikner.yml` |
| `/init` (in a conversation) | no `TIKNER.md`, or one that lacks what the Terraform shows |
| `tikner estimate <dir>` | Terraform with priced resources, for a first monthly cost |
| `tikner cost-review` | pull requests that change priced resources |
