# Windows

**Not tested on Windows.** Each claim is marked as read in the Azure CLI
2.94.1 source, taken from docs, or run with PowerShell 7.7.1 on macOS
against a stand-in `az` and localhost ("pwsh on macOS"). Everything else in
the skill applies; only the shell syntax and a few defaults differ.

## PowerShell

The `sh` examples don't run in PowerShell. Set the variable at the start
of every command, and continue lines with a backtick instead of `\`:

```powershell
$env:AZURE_CONFIG_DIR = "$HOME\.azure-profiles\contoso"; az group list `
  --subscription contoso-dev -o table
```

Unlike the `sh` prefix, `$env:` lasts for the rest of the session, so a
later command in the same session that leaves it out still runs as the
previous account (pwsh on macOS). Set it on every command anyway.

To use a token without printing it, capture it, stop if `az` failed, and
pass it as a header. A failed `az` stops before any request is sent (pwsh
on macOS):

```powershell
$env:AZURE_CONFIG_DIR = "$HOME\.azure-profiles\contoso"
$token = az account get-access-token `
  --resource 499b84ac-1321-427f-aa17-267ca6975798 --query accessToken -o tsv
if ($LASTEXITCODE) { throw "az failed: no token" }
Invoke-RestMethod -Headers @{ Authorization = "Bearer $token" } `
  -Uri "https://dev.azure.com/contoso/_apis/projects?api-version=7.1"
```

The other `sh` pipes, such as ACR into `oras`, aren't tested in
PowerShell; ask the user before relying on one.

## Git Bash and WSL

- **Git Bash** should run the `sh` examples (not tested). Check with
  `az account show` that the folder resolved where you expect.
- **WSL** has its own Linux home folder, so its folders, logins and account
  list are separate from Windows'. Set it up there as on Linux (not
  tested).

## Setup

- The default folder is `%USERPROFILE%\.azure`, and `AZURE_CONFIG_DIR`
  overrides it the same way (read in source).
- Create folders with `New-Item -ItemType Directory -Force
  "$HOME\.azure-profiles\contoso"` instead of `mkdir` and `chmod`. A
  profile folder is normally readable only by you, SYSTEM and
  administrators (Microsoft Q&A, not official docs); check with `icacls`.
- Sign in on this machine, and create the account list here: logins and
  the list don't carry over from another machine.
- `az login` uses the Windows account picker (WAM) by default (docs;
  `core.enable_broker_on_windows` defaults to true in source). It may offer
  or reuse the wrong account, especially two in one tenant, so always do
  setup step 5's check. To use the browser for a folder instead:

  ```powershell
  $env:AZURE_CONFIG_DIR = "$HOME\.azure-profiles\contoso"; az config set `
    core.enable_broker_on_windows=false
  ```

## Tokens and shared stores

- The token cache is encrypted by default on Windows, with the Windows
  data protection API for your user, in `msal_token_cache.bin` inside each
  folder (read in source), so folders don't collide. Leave it on. With
  WAM, Windows also keeps the sign-ins itself (docs). Neither is a
  boundary against other processes running as you.
- The PAT from `az devops login` goes to the Windows Credential Locker,
  keyring's Windows backend (keyring docs), and Docker uses `wincred` by
  default (docs). Both are shared by every folder, so the rules in
  `tools.md` apply unchanged.
