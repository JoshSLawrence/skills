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
between two real signed-in accounts, and Windows, have not been tested.
On Windows, including WSL, read `references/windows.md` first: the `sh`
examples don't run in PowerShell, and WSL can pick up the Windows `az`.

Read `references/tools.md` before using Terraform, SDK code, tokens,
`az rest`, Azure DevOps, AKS, ACR or extensions. Point the user to
`references/setup.md` when an account is missing or needs signing in.

## Pick the account

1. Read `~/.azure-profiles/accounts.md`. Each row is an account: its folder
   name, sign-in name, organization, tenant, kind (`normal` or `admin`), what
   it's for, and optionally a default subscription and Azure DevOps
   organization.
2. Match the task to a row by organization, repo, project or subscription.
   If two rows fit, or none clearly does, ask the user, with your best guess.
3. If the file is missing, or the account you need isn't in it, stop, say
   so and point the user to `references/setup.md`; don't fall back to the
   default `~/.azure` login. Don't guess a folder name: a mistyped
   `AZURE_CONFIG_DIR` creates a new empty folder without complaint and then
   reports "Please run 'az login'" (verified), which looks like an expired
   login rather than a typo.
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
  subscription lives in the folder, so `az account set` changes it for
  every agent on that account. Use the task's subscription, else the list's
  default; if that's `-`, find one with `az account list` and ask if
  unclear. Omit it for `none` accounts (no subscriptions) and for Azure
  DevOps commands, which ignore it.
- **Get tokens, never print them.** Pipe a token straight into the command
  that uses it; one printed into the transcript is a leaked credential.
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

Both the user and the tenant must match the list's sign-in name and tenant
ID: a normal and an admin account often share a tenant. If either differs,
stop and tell the user. Reads may skip the check, but a wrong account
doesn't always fail: it can return another account's data, and Azure DevOps
can quietly fall back to a PAT (`references/tools.md`).

## Never change a login

Never run `az login`, `az logout`, `az account clear` or `az account set`,
in any folder. They change state that other agents depend on, and a login
needs the user anyway.

When a login is missing or expired (`Please run 'az login'`, `AADSTS700082`,
`Interactive authentication is needed`, a refresh token error, or Azure
DevOps' `Before you can run Azure DevOps commands, you need to run the
login command`), stop and give the user the command to fix that account,
with its folder and tenant from the list, plus `--allow-no-subscriptions`
if its default subscription is `none`, and the sign-in name to choose:

```sh
AZURE_CONFIG_DIR="$HOME/.azure-profiles/contoso" az login \
  --tenant 00000000-0000-0000-0000-000000000000
```

The CLI's messages suggest a bare `az logout` and `az login`, which would
act on the default `~/.azure` folder: pass both on with the folder and any
extra flags (`--scope`, `--claims-challenge`). Never suggest `az devops
login` (below). From `az rest`, "Interactive authentication is needed" can
also follow a 401, so first rule out a wrong tenant or `--resource` (read
in source).

## Keep state inside the folder

A few commands write outside `AZURE_CONFIG_DIR`, so one agent's use leaks
into every other account or tool. Details and alternatives are in
`references/tools.md`:

- `az aks get-credentials` merges into `~/.kube/config` and switches its
  current context. Pass `--file` and point `kubectl` at that file.
- `az acr login` and every other registry login command save credentials
  in shared state (the macOS keychain by default). Run one only if the user
  agrees; otherwise use `az acr build` or pipe a token into the push.
- `az devops login` stores a PAT in the OS keyring, where every account's
  Azure DevOps commands can pick it up. Don't run it; Azure DevOps commands
  use the folder's login.
- Extensions are shared between folders. Don't add, update or remove them
  unless the user asks.

## Keep the account list private

Never copy account, resource or organization names, tenant or subscription
IDs or URLs, from the account list or discovered through az, into code, commits,
PRs, issues, comments or any other shared place. Use placeholders there, or
the values the repo already uses.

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
- [ ] `--subscription` passed (except Azure DevOps commands and accounts
      with none); no `az account set`
- [ ] `az account show` user and tenant matched the list before any change
- [ ] No token printed; each piped into the command that uses it
- [ ] Admin account only when needed, and announced first
- [ ] No login, logout or account clear; expired logins handed to the user
      as an exact command with the folder
- [ ] No writes to `~/.kube/config`, registry credential stores (unless the
      user agreed), the keyring or the shared extensions
- [ ] No account details from the list or az in shared places
