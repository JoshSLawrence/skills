# Windows

**Not tested on Windows.** Everything here comes from source inspection,
docs or PowerShell 7.7.1 on macOS (details at the end). The rest of the
skill applies unchanged.

## PowerShell

The `sh` examples don't run in PowerShell. Set the variable at the start
of every command, including any you hand to the user, and continue lines
with a backtick instead of `\`:

```powershell
$env:AZURE_CONFIG_DIR = "$HOME\.azure-profiles\contoso"; az group list `
  --subscription contoso-dev -o table
```

Unlike the `sh` prefix, `$env:` persists for the session, so
`AZURE_CONFIG_DIR`, `KUBECONFIG` and `ARM_SUBSCRIPTION_ID` carry over into
later commands: set them on every command.

Instead of piping a token into `curl`, capture it without printing it and
abort if `az` fails or isn't found (other `sh` pipes, such as ACR into
`oras`, aren't tested in PowerShell):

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

- **Git Bash** should run the `sh` examples (untested); check with
  `az account show` that the folder resolved. It rewrites arguments
  starting with `/`: prefix commands with a `;`-separated exclusion list
  such as `MSYS2_ARG_CONV_EXCL='/subscriptions;/providers'`, and write
  `--scope /subscriptions/...` as two words (`--scope=/...` is still
  rewritten). For a `name=/...` argument, add its own prefix, such as
  `subnetId=`, but never `extension.dir=`, whose path must still be
  converted. Avoid `MSYS_NO_PATHCONV=1`: it also stops `AZURE_CONFIG_DIR`
  converting, so `az` opens the wrong folder.
- **WSL** has its own Linux home folder, so its folders, logins and account
  list are separate. Install the Linux `az` first; `command -v az` must not
  point under `/mnt/`. Otherwise the Windows `az` launcher runs (WSL
  appends the Windows `PATH`), and Windows programs receive only variables
  in `WSLENV` (the launcher adds only `AZ_LAUNCHER`), so every folder hits
  the Windows default login. With the Linux `az`, follow the `sh` steps in
  the rest of the skill and skip the Windows sections below.

## Setup

- **Paths and permissions.** The default folder is `%USERPROFILE%\.azure`,
  overridden by `AZURE_CONFIG_DIR`. Use `New-Item -ItemType Directory
  -Force` for `mkdir`/`chmod` and `Remove-Item -Recurse -Force` for
  `rm -rf`; profile folders are normally readable only by you, SYSTEM and
  administrators (check with `icacls`). Logins and `accounts.md` don't
  carry over from another machine.
- **Turn off the account picker (WAM) in each folder before signing in**
  (if already signed in, sign in again after setting it). WAM is on by
  default: it may pick the wrong account, and `az logout` or
  `az account clear` signs that account out of WAM by account ID, possibly
  affecting other folders (read in source, not tested):

  ```powershell
  $env:AZURE_CONFIG_DIR = "$HOME\.azure-profiles\contoso"; az config set `
    core.enable_broker_on_windows=false
  ```

  If a sign-in policy needs WAM, leave it on, run `setup.md` step 5's
  check, and after any sign-out test the other folders with
  `az account get-access-token -o none` (`az account show` only reads the
  local folder).
- **Clear `AZURE_CONFIG_DIR` before "Sign out of the default login"** with
  `Remove-Item Env:AZURE_CONFIG_DIR -ErrorAction SilentlyContinue` or a new
  window. Otherwise bare commands act on the last account folder, the check
  appears to pass, and the default login stays.

## Tokens and shared stores

- Each folder's `msal_token_cache.bin` is encrypted for your user (DPAPI)
  by default, so cache files don't collide. Leave it on; it's still not a
  boundary against your own processes.
- `az devops login` PATs go to the Windows Credential Locker and Docker
  uses `wincred`, both shared by every folder.

## Verification

Verified with PowerShell 7.7.1 on macOS (stand-in `az`, localhost):
`$env:` persistence, the token block's success and abort paths, and
clearing `Env:AZURE_CONFIG_DIR`. Read in source: the default folder, WAM's
default and sign-out, cache encryption and the launcher's `WSLENV`
(`azure-cli` 2.94.1), and Git Bash path conversion (`msys2-runtime`). From
docs: Azure CLI (WAM), MSYS2, WSL, Docker and `keyring`; folder
permissions from a Microsoft Q&A answer.
