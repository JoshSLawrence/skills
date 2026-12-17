---
name: azure-accounts
description: Pick and use the right signed-in Azure account. Use before running any az command, or anything that signs in through the Azure CLI - Azure DevOps (repos, PRs, pipelines, boards), Terraform against Azure, Azure SDK code, AKS or ACR access, or getting an Azure token. Also use when az says "Please run 'az login'", or the wrong account, tenant or subscription is active.
---

# Azure accounts

The user keeps several Azure CLI logins signed in at once, one folder per
account under `~/.azure-profiles/`. The CLI reads its login, token cache and
settings from whatever folder `AZURE_CONFIG_DIR` names, so each command picks
its account by naming a folder. Nobody logs in or out to switch, and agents
working in parallel on different accounts don't disturb each other.

Your job: pick the account that fits the task, name its folder on every
command, and never change a login. Behavior marked verified was tested with
Azure CLI 2.94.1 on macOS, with empty folders or a stand-in `az`; switching
between two real signed-in accounts has not been tested here.

Read `references/tools.md` before using Terraform, SDK code, Azure DevOps,
AKS, ACR or extensions. Point the user to `references/setup.md` when an
account is missing or needs signing in.

## Pick the account

1. Read `~/.azure-profiles/accounts.md`. Each row is an account: its folder
   name, organization, tenant, kind (`normal` or `admin`), what it's for, and
   optionally a default subscription and Azure DevOps organization.
2. Match the task to a row by organization, repo, project or subscription.
   If two rows fit, or none clearly does, ask the user, with your best guess.
3. If the file is missing, or the account you need isn't in it, say so and
   point the user to `references/setup.md`. Don't guess a folder name: a
   mistyped `AZURE_CONFIG_DIR` creates a new empty folder without complaint
   and then reports "Please run 'az login'" (verified), which looks like an
   expired login rather than a typo.
4. Use an `admin` account only when the task needs its privileges, and tell
   the user you're about to before the first command. Use the normal account
   for everything else, reads included.

## Run commands

Set `AZURE_CONFIG_DIR` on **every** command, in the same line:

```sh
AZURE_CONFIG_DIR="$HOME/.azure-profiles/contoso" az group list \
  --subscription contoso-dev -o table
```

- **Every command, not once.** Agent tools often start a fresh shell per
  call, so an `export` from an earlier call may be gone. A command without
  the variable falls back to the default `~/.azure` login, which may be a
  different account or none.
- **`$HOME`, not `~`.** Inside quotes the shell doesn't expand `~`, and the
  CLI doesn't either: `AZURE_CONFIG_DIR="~/.azure-profiles/contoso"` created
  a folder literally named `~` in the current directory (verified).
- **`--subscription` on each command, never `az account set`.** The default
  subscription is stored in the folder, so `az account set` changes it for
  every other agent using the same account. Pass `--subscription` (name or
  ID) instead; use the list's default subscription when the task doesn't name
  one.
- **The same goes for tools that call az.** Terraform, Azure SDK code,
  `az rest` and `kubelogin` sign in by running the CLI, which inherits the
  variable from the command that started them. See `references/tools.md`.

## Confirm before changing anything

Before the first command that creates, changes or deletes something, check
who you are:

```sh
AZURE_CONFIG_DIR="$HOME/.azure-profiles/contoso" az account show \
  --subscription contoso-dev \
  --query "{user:user.name, tenant:tenantId, subscription:name}" -o table
```

The tenant must match the account list's tenant ID. If it doesn't, stop and
tell the user. Read-only commands can skip this check; a wrong account then
fails or returns the wrong data, which you'll notice.

## Never change a login

Never run `az login`, `az logout`, `az account clear` or `az account set`,
in any folder. They change state that other agents depend on, and a login
needs the user anyway.

When a login is missing or expired (`Please run 'az login'`, `AADSTS700082`,
`Interactive authentication is needed`, a refresh token error), stop and
give the user the one command to fix that account, with its folder and
tenant from the list:

```sh
AZURE_CONFIG_DIR="$HOME/.azure-profiles/contoso" az login \
  --tenant 00000000-0000-0000-0000-000000000000
```

The CLI's own message suggests a bare `az login`, which would sign in to
the default `~/.azure` folder instead. If the CLI suggests extra flags such
as `--scope`, add them to the command you give the user.

## Keep state inside the folder

A few commands write outside `AZURE_CONFIG_DIR`, so one agent's use leaks
into every other account or tool. Details and alternatives are in
`references/tools.md`:

- `az aks get-credentials` merges into `~/.kube/config` and switches its
  current context. Pass `--file` and point `kubectl` at that file.
- `az acr login` writes registry credentials to the shared Docker config.
  Use `--expose-token`, or a per-account `DOCKER_CONFIG`.
- `az devops login` stores a PAT in the OS keyring, where every account's
  Azure DevOps commands can pick it up. Don't run it; Azure DevOps commands
  use the folder's login.
- Extensions are shared between folders. Don't add, update or remove them
  unless the user asks.

## Keep the account list private

Never copy account names, tenant or subscription IDs, organization names or
URLs from the account list into code, commits, PRs, issues, comments or any
other shared place. Use placeholders there, or the values the repo already
uses.

## What this does and doesn't protect

The folders keep cooperating agents from mixing up accounts. They are not a
security boundary: any process running as the user can read every folder,
and on macOS the CLI stores tokens in plain files by default. An agent can
reach any account on the list; the list and these rules are what keep it to
the right one.

## Checklist

- [ ] Account chosen from `~/.azure-profiles/accounts.md`, or the user asked
- [ ] `AZURE_CONFIG_DIR="$HOME/.azure-profiles/<account>"` on every command,
      including Terraform, SDK and `kubectl` runs
- [ ] `--subscription` passed; no `az account set`
- [ ] `az account show` tenant matched the list before any change
- [ ] Admin account only when needed, and announced first
- [ ] No login, logout or account clear; expired logins handed to the user
      as one exact command
- [ ] No writes to `~/.kube/config`, the Docker config, the keyring or the
      shared extensions
- [ ] No details from the account list in shared places
