---
name: tikner-setup-recommender
description: Use when the user asks how to set up Tikner for a repository, what to add to it, or for recommendations ("set Tikner up for this repo", "what plugins should I install", "which hooks would help here", "what should TIKNER.md say", "recommend MCP servers for this project"). It looks at the repository (infrastructure code, clouds, pipelines, trackers, checks, the Tikner setup it already has) and recommends the few plugins, MCP servers, skills, hooks, TIKNER.md lines and settings that fit it. It only reads; it never changes a file.
version: 1.0.1
---

# Recommend a Tikner setup for this repository

Look at the repository, then recommend what would make Tikner more useful in it: plugins, MCP servers, skills, hooks,
TIKNER.md lines, permission settings, and (when the repository has priced infrastructure) the cost settings.

**Read only.** This skill reads files and runs commands that only read. It never writes, installs or changes anything.
The user applies a recommendation, or asks for it to be applied in a separate request.

## What to recommend, and how much

- **One or two per category**, the most useful ones. Leave a category out when nothing in the repository calls for it.
- **When the user asks for one category** ("which hooks?"), recommend three to five of that category only.
- **Only what exists.** A plugin from the marketplace this skill came from (see `references/catalog.md`), a feature of
  Tikner that `tikner --help` lists, or a file the user writes. Never a plugin, server or command you are not sure of.
- **Nothing the repository has already.** Check the existing setup first (step 1) and recommend only what is missing.
- **Every recommendation says why**, from something found in the repository: a file, a provider, a link.
- **End by saying** that the user can ask for more in any category.

## Step 1: what is already set up

Look at the repository's files first, without a command: `TIKNER.md`, `.tikner/` (its `skills/`, `commands/`,
`agents/`, `plugins/` and `settings.json`) and `.mcp.json`.

Then run these commands, **each on its own**, exactly as written: no `;`, `&&`, pipe or redirection (`2>/dev/null`,
`2>&1`). A command written another way is asked for each time, and refused where nobody can answer.

```bash
tikner plugin list
```

```bash
tikner mcp list
```

```bash
tikner --help
```

When a command is not allowed in this run, go on without it and say which one you could not run.

Note what is there: TIKNER.md and its `cost:` settings, the repository's skills, commands and agents, the plugins it
declares in `.tikner/settings.json`, the MCP servers, and the commands this version of Tikner has.

## Step 2: what the repository is made of

Look for the signals in `references/signals.md`, in the repository's files, without a command. Read file names
first, then only the lines you need. A large repository is sampled: its root, its infrastructure directories, its
pipelines and its README. The main ones:

- infrastructure files: `*.tf`, `*.bicep`, `*.hcl`, `Pulumi.yaml`, `cdk.json`, `Chart.yaml`, `kustomization.yaml`;
- in the Terraform: `required_providers`, `provider`, `backend` and `module` blocks;
- pipelines and checks: `.github/workflows/`, `.gitlab-ci.yml`, `azure-pipelines.yml`, `.pre-commit-config.yaml`,
  `.tflint.hcl`, `.checkov.yml`;
- links to trackers and wikis (`atlassian.net`, `linear.app`, `app.asana.com`) in the README, `CONTRIBUTING` and
  `.github/`.

Never open a secret to look at it: a `.tfstate`, a `.tfvars`, a `.env` or a key file is a signal by its name only.

## Step 3: the recommendations

Go through the categories. For each, use the decision rules below; the full mapping is in `references/signals.md`.

### Plugins and MCP servers

- Terraform in the repository: the `terraform` plugin (providers' and modules' documentation, versions).
- A tracker or a wiki the repository links to (Jira, Confluence, Linear, Asana): its plugin, so that `@tikner` and the
  conversation can read and update the tickets and pages.
- The repository's forge (GitHub or GitLab) when the team wants issues and merge requests read in a conversation.
- Recommend a server's plugin before a hand-written `.mcp.json` entry.

### Setting up `@tikner` on the forge

- GitHub, no `.github/workflows/tikner.yml`: `tikner install-github-app` (the App, the secret, the workflow's pull
  request).
- GitLab: the bot's setup in the documentation of the Tikner action.

### Skills, commands and agents

- A procedure the team repeats (a release, a module's layout, a deployment checklist found in the README or in
  `docs/`): a skill in `.tikner/skills/<name>/SKILL.md`, or a command in `.tikner/commands/` for a step the user starts.
- A review the team always does (security, naming, tags): an agent in `.tikner/agents/`.

### Hooks

Hooks run from the user's own settings (`~/.tikner/settings.json`) or from a plugin, never from the repository's
settings. Recommend them as lines for the user's settings:

- Terraform without a format check in CI: `terraform fmt -recursive` after a write (`PostToolUse`, matcher `Write`).
- tflint, checkov or trivy configured in the repository: run it after a write, so the model sees its findings.
- Commands that must never run from a session: a `PreToolUse` hook on `Bash`, or a deny rule (next category).

### TIKNER.md

- No TIKNER.md: `/init` writes a first one from the repository's Terraform.
- A TIKNER.md that lacks what the Terraform shows (its directory, pipeline, region, providers, tags): `/init` proposes
  the missing lines.
- Conventions found in the repository but not written in TIKNER.md (tags every resource has, a naming pattern, "no
  public IP"): the line to add.

### Permission settings

- `terraform apply` or `destroy` scripts, production directories: deny rules, such as
  `{ "permissions": { "deny": ["Bash(terraform apply:*)", "Bash(terraform destroy:*)", "Edit(infra/prod/**)"] } }`.
- Read-only commands the team runs often (`terraform plan`, `git log`): allow rules, so they are not asked each time.

### Cost (only when it applies)

Recommend this category only when the repository has Terraform with priced resources (virtual machines, databases,
storage, gateways...) and `tikner --help` lists `estimate`. Leave it out otherwise.

- No `cost:` in TIKNER.md: the settings that apply (`environment`, `region`, `budget`, `currency`), with a value found in
  the repository or a placeholder for the team to fill.
- Pull requests that change the infrastructure: `tikner cost-review` (what a change costs a month, against a branch).
- A first look at the monthly cost: `tikner estimate <directory>`.

## Step 4: the report

Write it in the user's language, in this shape:

```markdown
## Tikner setup for <repository>

**What the repository is**: <IaC tools, clouds, pipeline, tracker>
**Already set up**: <what step 1 found, or "nothing yet">

### Plugins and MCP servers
- **<name>**: <why, from what was found>. Install: `tikner plugin install <name>@tikner-plugins-official`

### TIKNER.md
- <the line or setting>: <why>

### Hooks
- **<what it does>**: <why>. In `~/.tikner/settings.json`:
  `<the JSON lines>`

(the other categories that apply)

Ask for more in any category, or ask me to apply one of these.
```

Keep it short: the categories that apply, one or two items each, each with its reason and the exact command or lines.
