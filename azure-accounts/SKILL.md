---
name: azure-accounts
description: Pick and use the right signed-in Azure account. Use before running any az command, or anything that signs in through the Azure CLI - Azure DevOps (repos, PRs, pipelines, boards), Terraform against Azure, Azure SDK code, AKS or ACR access, or getting an Azure token. Also use when az says "Please run 'az login'", or the wrong account, tenant or subscription is active.
---

# Azure accounts

Each Azure CLI login lives in its own folder under `~/.azure-profiles/`.
Setting `AZURE_CONFIG_DIR` selects that folder's login, token cache and
settings for one command, so parallel agents use different accounts
without logging in or out or disturbing each other.

Pick the account, set `AZURE_CONFIG_DIR` on every command, and never
change a login. On Windows or WSL, read `references/windows.md` first: the
`sh` examples don't run in PowerShell, and WSL can pick up the Windows
`az`. Read `references/tools.md` before Terraform, SDK code, tokens,
`az rest`, Azure DevOps, AKS, ACR or extensions, and point the user to
`references/setup.md` when an account is missing or needs signing in.

## Pick the account

1. Read `~/.azure-profiles/accounts.md` and match the task to a row by
   organization, repo, project or subscription. If two rows fit, or none
   clearly does, ask the user with your best guess.
2. If the file or needed account is missing, stop, say so and point the
   user to `references/setup.md`. Don't fall back to `~/.azure` or guess a
   folder name: a mistyped `AZURE_CONFIG_DIR` silently creates a new empty
   folder and reports "Please run 'az login'", looking like an expired
   login rather than a typo.
3. Use an `admin` account only when the task needs its privileges, and tell
   the user before the first command. Use the `normal` account for
   everything else, reads included.

## Run commands

Set `AZURE_CONFIG_DIR` on **every** command, in the same line:

```sh
AZURE_CONFIG_DIR="$HOME/.azure-profiles/contoso" az group list \
  --subscription contoso-dev -o table
```

- **Every command, not once.** Agent shells often reset between calls, so
  an earlier `export` may be gone. Omitting the variable falls back to
  `~/.azure`, which may be another account or none.
- **`$HOME`, not `~`.** Neither the shell nor `az` expands `~` inside
  quotes: `AZURE_CONFIG_DIR="~/.azure-profiles/contoso"` creates a folder
  literally named `~` in the current directory.
- **`--subscription` on each command, never `az account set`.** The default
  subscription lives in the folder, so `az account set` changes it for
  every agent on that account. Use the task's subscription, else the list's
  default; if that's `-`, find one with `az account list` and ask if
  unclear. Omit it for `none` accounts (no subscriptions) and for Azure
  DevOps commands, which ignore it.
- **Get tokens, never print them.** Pipe a token straight into the command
  that uses it; one printed into the transcript is a leaked credential.
- **Tools that call `az` inherit it.** Prefix Terraform, Azure SDK code,
  `az rest` and `kubelogin` the same way. See `references/tools.md`.

## Confirm before changing anything

Before the first command that creates, changes or deletes something, check
who you are:

```sh
AZURE_CONFIG_DIR="$HOME/.azure-profiles/contoso" az account show \
  --subscription contoso-dev \
  --query "{user:user.name, tenant:tenantId, subscription:name}" -o table
```

Both the user and tenant must match the list's sign-in name and tenant ID
(normal and admin accounts often share a tenant). If either differs, stop
and tell the user. Reads may skip the check, though a wrong account can
silently return another account's data or, in Azure DevOps, fall back to a
PAT (`references/tools.md`).

## Never change a login

Never run `az login`, `az logout`, `az account clear` or `az account set`
in any folder: they alter shared state, and signing in needs the user.

When you see `Please run 'az login'`, `AADSTS700082`, `Interactive
authentication is needed`, a refresh token error, or Azure DevOps'
`Before you can run Azure DevOps commands, you need to run the login
command`, stop and give the user the exact command for that account:

```sh
AZURE_CONFIG_DIR="$HOME/.azure-profiles/contoso" az login \
  --tenant 00000000-0000-0000-0000-000000000000
```

- Use the folder and tenant from the list, plus `--allow-no-subscriptions`
  if the default subscription is `none`. Outside the command, tell the user
  which sign-in name to choose in the browser; don't add `--username`, which
  asks for a password and fails with MFA.
- If the CLI suggests `az logout`, `az login` or extra flags (`--scope`,
  `--claims-challenge`), include them, with the folder's `AZURE_CONFIG_DIR`
  on each command, because bare commands hit `~/.azure`. Never suggest
  `az devops login`.
- From `az rest`, `Interactive authentication is needed` can also mean a
  401; rule out a wrong tenant or `--resource` first.

## Keep state inside the folder

These commands write outside `AZURE_CONFIG_DIR` and leak across accounts
(details and alternatives in `references/tools.md`):

- **AKS:** `az aks get-credentials` merges into `~/.kube/config` and
  switches the current context. Pass `--file` and set `KUBECONFIG` on
  `kubectl`.
- **Registries:** `az acr login` and other registry logins write to a
  shared credential store. Run one only if the user agrees; otherwise use
  `az acr build` or pipe a token into the push.
- **Azure DevOps:** don't run `az devops login`. It stores a PAT in the
  shared OS keyring that any account's Azure DevOps commands can silently
  fall back to; commands use the folder's login instead.
- **Extensions:** shared between all folders; don't add, update or remove
  them unless the user asks.

## Keep account details private

Never copy account, resource or organization names, tenant or subscription
IDs, or URLs (from `accounts.md` or `az` output) into code, commits, PRs,
issues, comments or other shared places. Use placeholders or values the
repo already uses.

## Limits and verification

These folders keep cooperating agents from mixing up accounts; they are not
a security boundary. Any process running as the user can read every folder,
and on macOS tokens sit in plain files by default. An agent can reach every
listed account; only the list and these rules keep it to the right one.

Verified with Azure CLI 2.94.1 on macOS (empty folders or a stand-in `az`):
a mistyped `AZURE_CONFIG_DIR` creates an empty folder and reports
`Please run 'az login'`, and a quoted `~` creates a literal `~` folder. The
`az rest` 401 caveat was read in source. Switching between two real
signed-in accounts, and Windows, have not been tested.
