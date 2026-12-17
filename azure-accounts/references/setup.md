# Setting up accounts

Steps for the user (signing in opens a browser; agents only point here and
give the exact commands). Replace `contoso` and the tenant ID with the real
values. On Windows or in WSL, read `windows.md` first: commands and some
defaults differ.

## Contents

- Add an account
- Sign out of the default login
- Add a missing extension
- Re-sign in an expired account
- Remove an account
- Why the folder layout
- Verification

## Add an account

1. **Create the folder, private to you.** Create it before the CLI does:
   CLI-created folders get default permissions (`755` with a `022` umask),
   readable by other users on the machine.

   ```sh
   mkdir -p "$HOME/.azure-profiles/contoso"
   chmod 700 "$HOME/.azure-profiles" "$HOME/.azure-profiles/contoso"
   ```

2. **Share installed extensions and disable auto-install.** Pointing at
   `~/.azure/cliextensions` reuses existing extensions instead of silently
   installing drifting per-folder copies. Turning off dynamic install makes
   a missing extension an error instead of mutating that shared folder.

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

   Add `--allow-no-subscriptions` for an account with no Azure
   subscriptions (such as Azure DevOps or Entra ID only); without it,
   sign-in fails with "No subscriptions found" and saves nothing. Pick the
   account's usual subscription if asked; agents pass `--subscription`
   anyway.

4. **Add a row to `~/.azure-profiles/accounts.md`.** Copy
   `assets/accounts.md` the first time and fill in the row following its
   column notes (make `Use for` specific enough to pick by repo, project or
   subscription; no secrets).

5. **Check it.** The user and tenant must match the row.

   ```sh
   AZURE_CONFIG_DIR="$HOME/.azure-profiles/contoso" az account show \
     --query "{user:user.name, tenant:tenantId, subscription:name}" -o table
   ```

## Sign out of the default login

Once each account works in its own folder and nothing relies on `~/.azure`,
clear the default login. Unlike `az logout` (which removes only the current
user), `az account clear` removes every cached user, service principal and
subscription:

```sh
az account clear
az account show
```

`az account show` should now report "Please run 'az login'", so a command
that omits `AZURE_CONFIG_DIR` fails instead of using an old login.

PATs saved by `az devops login` survive this and remain visible to every
folder. `az devops logout` removes the keyring PAT for every organization
listed in the folder it runs in, so run it in the folder where you ran
`az devops login` (usually the default):

```sh
az devops logout
```

"No credentials were found." means this folder has no PAT recorded, not
that none exists elsewhere. If one listed PAT is already gone,
`az devops logout` stops at "The credential was not found" and leaves the
rest; clear each with `az devops logout --org <url>`.

Leave `~/.azure/cliextensions` alone: every account shares it.

## Add a missing extension

Run the install with any account folder that shares extensions; it lands
in the shared folder:

```sh
AZURE_CONFIG_DIR="$HOME/.azure-profiles/contoso" az extension add \
  --name azure-devops
```

## Re-sign in an expired account

Run step 3's sign-in command with that account's folder and tenant, then
step 5's check. Nothing else in the folder needs to change. If the CLI's
error suggested `az logout` and extra flags (such as `--scope`), run both
with the folder's `AZURE_CONFIG_DIR`.

## Remove an account

Sign out inside the folder, delete it, and remove its row from
`accounts.md`:

```sh
AZURE_CONFIG_DIR="$HOME/.azure-profiles/contoso" az logout
rm -rf "$HOME/.azure-profiles/contoso"
```

## Why the folder layout

- **One folder per account.** `AZURE_CONFIG_DIR` isolates the CLI's login,
  token cache, default subscription, settings and Azure DevOps defaults, so
  folders see neither each other nor `~/.azure`.
- **Let the CLI manage the files.** Don't copy, move or edit token files
  between folders; sign in to each folder instead.
- **On macOS and Linux, keep token cache encryption off.** The CLI leaves
  `core.encrypt_token_cache` off by default there. Turning it on makes
  macOS use one fixed Keychain item name for every folder (read in source,
  not tested), so separate folders would likely overwrite each other's
  tokens.
- **Keep `accounts.md` local.** It names tenants and organizations, so it
  lives next to the folders and never in a repo.

## Verification

Verified with Azure CLI 2.94.1 on macOS (empty folders or a local wheel):
default `755` folder permissions (`022` umask), sharing
`~/.azure/cliextensions`, private extension auto-install without it,
`extension.use_dynamic_install=no`, `az extension add` landing in the
shared folder, and settings isolation between two empty folders (not yet
two real signed-in accounts). Read in installed source, not run
(`azure-cli` 2.94.1, `azure-devops` 1.0.12): the "No subscriptions found"
failure, what `az logout` and `az account clear` remove, the
`az devops logout` behaviour, and the token cache encryption default.
