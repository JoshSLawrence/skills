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

A backend that reads state from Azure Storage signs in the same way, so
`init` needs the variable too.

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
other command. Pass `--tenant` or `--subscription` to get a token for the
right tenant; the Azure DevOps resource ID is
`499b84ac-1321-427f-aa17-267ca6975798` (read in source):

```sh
AZURE_CONFIG_DIR="$HOME/.azure-profiles/contoso" az account get-access-token \
  --resource 499b84ac-1321-427f-aa17-267ca6975798 --query accessToken -o tsv
```

Keep tokens out of the transcript: pipe them straight into the command that
needs them rather than printing them.

## Azure DevOps

The `azure-devops` extension uses the folder's login. Pass `--org` on each
command, from the account list, rather than relying on git remote detection
or a saved default:

```sh
AZURE_CONFIG_DIR="$HOME/.azure-profiles/contoso" az repos pr list \
  --org https://dev.azure.com/contoso --project Web -o table
```

**It falls back to a PAT without saying so** (read in source). If the
folder's login gives no token, the extension uses `AZURE_DEVOPS_EXT_PAT`
from the environment, or a PAT that `az devops login` stored in the OS
keyring. The keyring is shared by every folder, so that PAT can belong to a
different account. Never run `az devops login`, and don't set
`AZURE_DEVOPS_EXT_PAT`.

To see which credential a command used, add `--verbose`: a PAT shows up on
stderr as `Creating connection with personal access token.` (read in
source). Check the environment without printing the value:

```sh
test -n "${AZURE_DEVOPS_EXT_PAT:-}" && echo "AZURE_DEVOPS_EXT_PAT is set"
```

`az devops configure --defaults` writes to `azuredevops/` inside the folder
(read in source), so it doesn't leak between accounts, but explicit `--org`
and `--project` are still clearer.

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

For clusters with Entra ID sign-in, the kubeconfig calls `kubelogin`, which
in `azurecli` mode runs `az`; setting `AZURE_CONFIG_DIR` on `kubectl` keeps
that on the same account (not tested). Avoid `--admin` unless the task
needs cluster-admin; it embeds a client certificate in the file.

## ACR and Docker

`az acr login` runs `docker login`, which saves credentials in the shared
Docker config (`~/.docker/config.json` by default, docs). Either keep a
separate Docker config per account:

```sh
AZURE_CONFIG_DIR="$HOME/.azure-profiles/contoso" \
  DOCKER_CONFIG="$HOME/.azure-profiles/contoso/docker" \
  az acr login --name contosoacr
```

and set the same `DOCKER_CONFIG` on the `docker push` or `pull` (Docker
reads that variable, docs; not tested with `az acr login`), or use
`az acr login --name contosoacr --expose-token` to get a token without
touching Docker at all, for tools that take a token directly.

## Extensions

Every account folder points at the same extension folder (see
`setup.md`), so adding, updating or removing an extension changes it for
all accounts and agents at once. Don't, unless the user asks.

By default the CLI installs a missing extension on its own the first time
a command needs it, without asking (verified: `az devops login -h` in a new
folder installed `azure-devops`). In a folder that shares extensions, that
install lands in the shared folder. `setup.md` turns this off per folder,
so the command fails instead (verified). If you see "The command requires
the extension ... It will be installed first", tell the user.
