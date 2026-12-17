# Setting up accounts

Steps for the user. Signing in opens a browser and needs the user; an agent
only points here and gives the exact commands. Replace `contoso` and the
tenant ID with the real account's folder name and tenant.

Verified with Azure CLI 2.94.1 on macOS unless marked otherwise. On
Windows or in WSL, read `windows.md` first: commands and some defaults
differ.

## Contents

- Add an account
- Sign out of the default login
- Add a missing extension
- Re-sign in an expired account
- Remove an account
- Why the folder layout

## Add an account

1. **Create the folder, private to you.** Create it yourself before the CLI
   does: folders the CLI creates get the default permissions (`755` with a
   `022` umask, verified), readable by other users on the machine.

   ```sh
   mkdir -p "$HOME/.azure-profiles/contoso"
   chmod 700 "$HOME/.azure-profiles" "$HOME/.azure-profiles/contoso"
   ```

2. **Share the installed extensions.** A new folder starts with no
   extensions; pointing it at the default extension folder makes the ones
   already installed there visible (verified). Without it, the first
   `az devops` or other extension command quietly installs a private copy
   into this folder (verified), which then drifts from the others. Turning
   off automatic installs makes a missing extension an error instead of a
   silent change to the folder every account shares (verified).

   ```sh
   AZURE_CONFIG_DIR="$HOME/.azure-profiles/contoso" az config set \
     extension.dir="$HOME/.azure/cliextensions" \
     extension.use_dynamic_install=no
   ```

3. **Sign in, to the right tenant.**

   ```sh
   AZURE_CONFIG_DIR="$HOME/.azure-profiles/contoso" az login \
     --tenant 00000000-0000-0000-0000-000000000000
   ```

   Add `--allow-no-subscriptions` for an account that has no Azure
   subscriptions, such as one used only for Azure DevOps or Entra ID;
   without it the login fails with "No subscriptions found" and saves
   nothing (read in source). Pick the account's usual subscription if the
   CLI asks; agents pass `--subscription` anyway.

4. **Add a row to `~/.azure-profiles/accounts.md`.** Copy
   `assets/accounts.md` from this skill the first time. Fill in the folder
   name, sign-in name, organization, tenant ID, kind (`admin` for a
   privileged account), what the account is for (specific enough that an
   agent can choose by repo, project or subscription), the default
   subscription (or `none`) and the Azure DevOps organization URL, if any.
   No secrets.

5. **Check it.** The user and tenant must match the row.

   ```sh
   AZURE_CONFIG_DIR="$HOME/.azure-profiles/contoso" az account show \
     --query "{user:user.name, tenant:tenantId, subscription:name}" -o table
   ```

## Sign out of the default login

Once each account works from its own folder and nothing still relies on the
default `~/.azure` login, clear it. `az logout` removes only the current
user, so other accounts signed in there stay usable; `az account clear`
removes every subscription and every cached user and service principal
login (read in source):

```sh
az account clear
az account show
```

The second command must now say "Please run 'az login'"; from then on, a
command that forgets `AZURE_CONFIG_DIR` fails instead of running as
whichever account was signed in there.

A PAT saved by an earlier `az devops login` survives this, and Azure
DevOps commands in every folder can fall back to it. `az devops logout`
removes the keyring PAT of every organization listed in the folder it runs
in, so run it in the folder where you ran `az devops login`, usually the
default (read in source):

```sh
az devops logout
```

"No credentials were found." means this folder has no PAT recorded, not
that none exists elsewhere. If one listed PAT is already gone, it stops at
"The credential was not found" and leaves the rest; clear each with
`az devops logout --org <url>` (read in source).

Leave the `~/.azure/cliextensions` folder alone: every account shares it.

## Add a missing extension

Run the install with any account folder that shares extensions; it lands
in the shared folder (verified with a local wheel):

```sh
AZURE_CONFIG_DIR="$HOME/.azure-profiles/contoso" az extension add \
  --name azure-devops
```

## Re-sign in an expired account

Run the same sign-in command as step 3, with that account's folder and
tenant, then step 5's check. Nothing else in the folder needs to change.
If the CLI's error suggested `az logout` and extra flags (such as
`--scope`), run both with the folder's `AZURE_CONFIG_DIR`.

## Remove an account

Sign out inside the folder, delete it, and remove its row from
`accounts.md`:

```sh
AZURE_CONFIG_DIR="$HOME/.azure-profiles/contoso" az logout
rm -rf "$HOME/.azure-profiles/contoso"
```

## Why the folder layout

- **One folder per account.** `AZURE_CONFIG_DIR` moves the CLI's whole
  state: login, token cache, default subscription, settings and Azure
  DevOps defaults (`azuredevops/` inside the folder, read in source). Two
  folders see neither each other's settings nor the default login
  (verified with empty folders).
- **The CLI manages the files.** Don't copy, move or edit token files
  between folders; sign in to each folder instead.
- **On macOS and Linux, keep token cache encryption off.** There the CLI
  stores tokens unencrypted unless `core.encrypt_token_cache` is set (read
  in source). With it on, macOS uses one fixed Keychain item name for every
  folder (read in source, not tested), so separate folders would likely
  overwrite each other's tokens.
- **The account list stays local.** It names tenants and organizations, so
  it lives next to the folders and never in a repo.
