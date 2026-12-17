# Tools that sign in through the Azure CLI

Each section says how to keep a tool on the chosen account and out of
state other accounts share. In every example, `contoso` stands for the
account's folder name from the account list.

Tested with Azure CLI 2.94.1 on macOS. "Verified" means run with a stand-in
`az` or an empty folder, never against real Azure resources; "read in
source" means read in the installed code but not run; "docs" means from the
tool's documentation only.

## Contents

- Terraform and OpenTofu
- Azure SDK code
- Tokens and `az rest`
- Azure DevOps
- AKS and kubectl
- ACR and Docker
- Extensions

## Terraform and OpenTofu

The `azurerm` provider signs in by running `az`, and the child process
inherits `AZURE_CONFIG_DIR`: a stand-in `az` saw the variable when OpenTofu
1.13.11 ran `plan` with `azurerm` 5.8.0 (verified). Terraform runs the same
provider. Set the variable on each `plan` or `apply`, together with the
subscription, so neither depends on the folder's default:

```sh
AZURE_CONFIG_DIR="$HOME/.azure-profiles/contoso" \
  ARM_SUBSCRIPTION_ID=00000000-0000-0000-0000-000000000000 terraform plan
```

With a subscription set, the provider requests its tokens for that
subscription (verified); the folder's default matters only without one.
`ARM_CLIENT_ID` with a secret or certificate, `ARM_USE_OIDC` or
`ARM_USE_MSI` select other sign-in methods, with no documented precedence
over the CLI (docs), so check none are set. An Azure Storage backend signs
in the same way, so `init` needs the variable too.

## Azure SDK code

`AzureCliCredential` runs `az` with the parent's environment, so
`AZURE_CONFIG_DIR` set on the command that starts the program reaches it
(verified with Python `azure-identity` 1.25.3 and a stand-in `az`). Other
languages' SDKs also shell out to `az` (not tested).

`DefaultAzureCredential` tries environment variables, workload identity and
managed identity before the CLI. If `AZURE_CLIENT_ID`, `AZURE_CLIENT_SECRET`
or similar are set, it signs in as that identity instead of the chosen
account (docs). Check for them before blaming the folder.

## Tokens and `az rest`

`az rest` and `az account get-access-token` use the folder's login like any
other command. `az rest` has no `--tenant`, and its `--subscription` only
fills a literal `{subscriptionId}` in the URL; the token follows the
subscription ID in an ARM URL, otherwise the folder's default account (read
in source). `get-access-token` takes `--tenant` or `--subscription`, not
both (verified). The Azure DevOps resource ID is
`499b84ac-1321-427f-aa17-267ca6975798` (read in source). Pipe the token
into its consumer; here `curl -H @-` reads the header from stdin, so the
token stays off the screen and out of the process list (pipe verified with
a fake token against localhost):

```sh
AZURE_CONFIG_DIR="$HOME/.azure-profiles/contoso" az account get-access-token \
  --resource 499b84ac-1321-427f-aa17-267ca6975798 --query accessToken -o tsv |
  sed 's/^/Authorization: Bearer /' |
  curl -sS -H @- "https://dev.azure.com/contoso/_apis/projects?api-version=7.1"
```

If `az` prints an error, `curl` still sends the request without a token;
ignore its output.

## Azure DevOps

The `azure-devops` extension (1.0.12, read in source) uses the folder's
login and ignores `--subscription`. Pass `--org` on each command, from the
account list, rather than relying on git remote detection or a saved
default:

```sh
AZURE_CONFIG_DIR="$HOME/.azure-profiles/contoso" az repos pr list \
  --org https://dev.azure.com/contoso --project Web -o table
```

**It falls back to a PAT without saying so** (read in source). If a PAT
exists in `AZURE_DEVOPS_EXT_PAT` or the OS keyring (from `az devops
login`), the extension uses it whenever the folder's login gives no token
*or* the organization rejects that token. So a wrong account can succeed
as the PAT's owner instead of failing. The keyring is shared by every
folder. Never run `az devops login`, and don't set `AZURE_DEVOPS_EXT_PAT`.

To see which credential a command used, add `--verbose`: a PAT shows up on
stderr as `Creating connection with personal access token.` (read in
source). Check the environment without printing the value:

```sh
test -n "${AZURE_DEVOPS_EXT_PAT:-}" && echo "AZURE_DEVOPS_EXT_PAT is set"
```

`az devops configure --defaults` writes to `azuredevops/` inside the folder
(read in source), so it doesn't leak between accounts, but explicit `--org`
and `--project` are still clearer. Its API metadata cache sits outside the
folder, in `~/.azure-devops/python-sdk/cache` (read in source; no
credentials).

`git` over HTTPS doesn't use the CLI login; it has its own credential
helper, outside the scope of this skill.

## AKS and kubectl

`az aks get-credentials` merges into `~/.kube/config` by default (help
text) and makes the new context current (read in source), which changes
what every other `kubectl` on the machine talks to. Write a separate file
inside the account's folder and point `kubectl` at it:

```sh
AZURE_CONFIG_DIR="$HOME/.azure-profiles/contoso" az aks get-credentials \
  --resource-group rg-app --name aks-app --subscription contoso-dev \
  --file "$HOME/.azure-profiles/contoso/kubeconfig-aks-app"
```

```sh
AZURE_CONFIG_DIR="$HOME/.azure-profiles/contoso" \
  KUBECONFIG="$HOME/.azure-profiles/contoso/kubeconfig-aks-app" \
  kubectl get pods
```

For clusters with Entra ID sign-in, install `kubelogin` first: with it on
`PATH`, `get-credentials` converts the file to `azurecli` sign-in itself
(read in source). If it wasn't, convert with `kubelogin convert-kubeconfig
--login azurecli --kubeconfig <file>`; without `--kubeconfig` it edits the
shared config. In `azurecli` mode it runs `az` with the caller's
`AZURE_CONFIG_DIR` (verified with kubelogin 0.2.22 and a stand-in `az`).
Avoid `--admin` unless the task needs cluster-admin; it embeds a client
certificate in the file.

## ACR and Docker

`az acr login` runs `docker login`, which stores the credentials in
Docker's credential store: on macOS the keychain, shared by every account
(docs). A separate `DOCKER_CONFIG` doesn't avoid that: with no
`credsStore` set, Docker uses the platform's helper (`osxkeychain` on
macOS) by default (docs).

Every registry login command (`docker login`, `crane auth login`,
`helm registry login`, `oras login`, `podman login`) saves credentials in
shared state, so run one only if the user agrees. Otherwise build in the
registry with `az acr build` (help text), or use a tool that takes the
password on the push itself, such as `oras push --password-stdin` (help
text, oras 1.5.0).

`--expose-token` prints a live ACR refresh token, with or without
`--query` (`accessToken` and `refreshToken` hold the same value, read in
source), so never run it without a pipe. If Entra sign-in fails, it can
return the registry's admin password instead (read in source). The
username is `00000000-0000-0000-0000-000000000000` (read in source):

```sh
AZURE_CONFIG_DIR="$HOME/.azure-profiles/contoso" az acr login \
  --name contosoacr --subscription contoso-dev --expose-token \
  --query accessToken -o tsv |
  oras push contosoacr.azurecr.io/app/config:v1 config.json \
    --username 00000000-0000-0000-0000-000000000000 --password-stdin
```

## Extensions

Every account folder points at the same extension folder (see
`setup.md`), so adding, updating or removing an extension changes it for
all accounts and agents at once. Don't, unless the user asks.

By default the CLI installs a missing extension on its own the first time
a command needs it, without asking (verified: `az devops login -h` in a new
folder installed `azure-devops`). In a folder that shares extensions, that
install lands in the shared folder. `setup.md` turns this off per folder,
so the command fails with
`'<command>' is misspelled or not recognized by the system` (verified). If
you see that, or "The command requires the extension ... It will be
installed first", tell the user.
