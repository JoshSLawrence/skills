# Windows

**Not tested on Windows.** Claims are marked read in source (Azure CLI
2.94.1), docs, or "pwsh on macOS" (PowerShell 7.7.1 with a stand-in `az`
and localhost). The rest of the skill applies unchanged.

## PowerShell

The `sh` examples don't run in PowerShell. Set the variable at the start
of every command, including any you hand to the user, and continue lines
with a backtick instead of `\`:

```powershell
$env:AZURE_CONFIG_DIR = "$HOME\.azure-profiles\contoso"; az group list `
  --subscription contoso-dev -o table
```

Unlike the `sh` prefix, `$env:` lasts for the rest of the session, so a
later command that leaves it out still runs as the previous account (pwsh
on macOS), and so do `KUBECONFIG` and `ARM_SUBSCRIPTION_ID`: set them on
every command.

Capturing a token without printing it replaces the pipe. Stop if `az`
failed or wasn't found (pwsh on macOS: no request is sent); other `sh`
pipes, such as ACR into `oras`, aren't tested in PowerShell.

```powershell
$env:AZURE_CONFIG_DIR = "$HOME\.azure-profiles\contoso"
$token = $null
$token = az account get-access-token `
  --resource 499b84ac-1321-427f-aa17-267ca6975798 --query accessToken -o tsv
if ($LASTEXITCODE -or -not $token) { throw "az failed: no token" }
Invoke-RestMethod -Headers @{ Authorization = "Bearer $token" } `
  -Uri "https://dev.azure.com/contoso/_apis/projects?api-version=7.1"
```

## Git Bash and WSL

- **Git Bash** should run the `sh` examples (not tested); check with
  `az account show` that the folder resolved. It rewrites arguments that
  start with `/`: prefix the command with a `;`-separated list of
  prefixes, `MSYS2_ARG_CONV_EXCL='/subscriptions;/providers'`, and write
  `--scope /subscriptions/...` as two words (`--scope=/...` and `key=/...`
  are still rewritten). `MSYS_NO_PATHCONV=1` also stops `AZURE_CONFIG_DIR` being
  converted to a Windows path, so `az` opens the wrong folder (both read in
  the msys2-runtime source; MSYS2 docs).
- **WSL** has its own Linux home folder, so its folders, logins and account
  list are separate. Install the Linux `az` there first; `command -v az`
  must not point under `/mnt/`. Otherwise the Windows `az` launcher runs
  (WSL appends the Windows `PATH`); Windows programs get only variables in
  `WSLENV` (WSL docs), and the launcher adds only `AZ_LAUNCHER` (azure-cli
  2.94.1 source), so every folder is the Windows default login.

## Setup

- The default folder is `%USERPROFILE%\.azure`, overridden by
  `AZURE_CONFIG_DIR` (read in source). Use `New-Item -ItemType Directory
  -Force` for `mkdir`/`chmod` and `Remove-Item -Recurse -Force` for
  `rm -rf`; profile folders are normally readable only by you, SYSTEM and
  administrators (Microsoft Q&A; check `icacls`). Logins and the list
  don't carry over from another machine.
- **Turn off the account picker (WAM) in each folder before signing in**
  (if signed in, sign in again). WAM is the default (docs; source). It may
  pick the wrong account, and `az logout` or `az account clear` signs that
  account out of WAM by account ID, so possibly out of other folders too
  (read in source, not tested):

  ```powershell
  $env:AZURE_CONFIG_DIR = "$HOME\.azure-profiles\contoso"; az config set `
    core.enable_broker_on_windows=false
  ```

  If a sign-in policy needs WAM, leave it on, do step 5's check, and after
  any sign-out check the other folders with `az account get-access-token
  -o none` (`az account show` only reads the folder).
- **Clear the variable before "Sign out of the default login"**, with
  `Remove-Item Env:AZURE_CONFIG_DIR -ErrorAction SilentlyContinue` or a new
  window. Otherwise its bare commands act on the last account folder, the
  check seems to pass, and the default login stays (pwsh on macOS).

## Tokens and shared stores

- The token cache is encrypted for your user (DPAPI) in each folder's
  `msal_token_cache.bin` by default (read in source), so the cache files
  don't collide. Leave it on; it's no boundary against your own processes.
- `az devops login` PATs go to the Windows Credential Locker (keyring docs)
  and Docker uses `wincred` (docs), both shared by every folder.
