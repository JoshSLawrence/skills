# Tools that sign in through the Azure CLI

Each section explains how to keep a tool on the chosen account and out of
shared state. In examples, `contoso` is the account's folder name from
`accounts.md`.

## Contents

- Terraform and OpenTofu
- Azure SDK code
- Tokens and `az rest`
- Azure DevOps
- AKS and kubectl
- ACR and Docker
- Extensions
- Verification

## Terraform and OpenTofu

The `azurerm` provider signs in by running `az`, which inherits
`AZURE_CONFIG_DIR`. Set it alongside `ARM_SUBSCRIPTION_ID` on each `plan`
and `apply` so the provider requests tokens for that subscription rather
than relying on the folder's default:

```sh
AZURE_CONFIG_DIR="$HOME/.azure-profiles/contoso" \
  ARM_SUBSCRIPTION_ID=00000000-0000-0000-0000-000000000000 terraform plan
```

An Azure Storage backend signs in the same way, so `init` needs
`AZURE_CONFIG_DIR` too. Check that `ARM_CLIENT_ID` (with a secret or
certificate), `ARM_USE_OIDC` and `ARM_USE_MSI` are unset: they select
other sign-in methods with no documented precedence over the CLI.

## Azure SDK code

`AzureCliCredential` runs `az` with the parent environment, so setting
`AZURE_CONFIG_DIR` on the command that starts the program reaches it.

`DefaultAzureCredential` tries environment variables, workload identity and
managed identity before the CLI. If `AZURE_CLIENT_ID`, `AZURE_CLIENT_SECRET`
or similar are set, it uses that identity instead of the folder's login;
check for them before blaming the folder.

## Tokens and `az rest`

Both `az rest` and `az account get-access-token` use the folder's login:

- `az rest` has no `--tenant`, and `--subscription` only fills a literal
  `{subscriptionId}` in the URL. The token follows the subscription ID in
  an ARM URL, otherwise the folder's default account.
- `az account get-access-token` takes `--tenant` or `--subscription`, not
  both. The Azure DevOps resource ID is
  `499b84ac-1321-427f-aa17-267ca6975798`.

Pipe tokens straight into the consumer. Here `curl -H @-` reads the header
from stdin, keeping the token off the screen and out of the process list:

```sh
AZURE_CONFIG_DIR="$HOME/.azure-profiles/contoso" az account get-access-token \
  --resource 499b84ac-1321-427f-aa17-267ca6975798 --query accessToken -o tsv |
  sed 's/^/Authorization: Bearer /' |
  curl -sS -H @- "https://dev.azure.com/contoso/_apis/projects?api-version=7.1"
```

If `az` prints an error, `curl` still sends the request without a token;
ignore the `curl` output.

## Azure DevOps

The `azure-devops` extension uses the folder's login and ignores
`--subscription`. Pass `--org` from `accounts.md` on each command instead
of relying on git remote detection or saved defaults:

```sh
AZURE_CONFIG_DIR="$HOME/.azure-profiles/contoso" az repos pr list \
  --org https://dev.azure.com/contoso --project Web -o table
```

**Silent PAT fallback.** If a PAT exists in `AZURE_DEVOPS_EXT_PAT` or the
shared OS keyring (from `az devops login`), the extension uses it whenever
the folder's login gives no token *or* the organization rejects that token.
A wrong account can therefore succeed as the PAT's owner instead of
failing. Never run `az devops login` or set `AZURE_DEVOPS_EXT_PAT`.

To see which credential ran, add `--verbose`: a PAT logs
`Creating connection with personal access token.` to stderr. Check the
environment variable without printing its value:

```sh
test -n "${AZURE_DEVOPS_EXT_PAT:-}" && echo "AZURE_DEVOPS_EXT_PAT is set"
```

`az devops configure --defaults` writes to `azuredevops/` inside the
folder, so it doesn't leak, though explicit `--org` and `--project` are
clearer. `git` over HTTPS uses its own credential helper, not the CLI
login.

## AKS and kubectl

`az aks get-credentials` merges into `~/.kube/config` and switches the
current context, affecting every other `kubectl` on the machine. Write a
separate file inside the account folder and point `kubectl` at it:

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

For Entra ID clusters, have `kubelogin` on `PATH` so `get-credentials`
converts the file to `azurecli` sign-in automatically. Otherwise run
`kubelogin convert-kubeconfig --login azurecli --kubeconfig <file>`
(omitting `--kubeconfig` edits `~/.kube/config`). In `azurecli` mode,
`kubelogin` runs `az` with the caller's `AZURE_CONFIG_DIR`. Avoid `--admin`
unless cluster-admin is needed, as it embeds a client certificate.

## ACR and Docker

`az acr login` runs `docker login`, which saves credentials in the
platform's shared credential store (such as `osxkeychain` on macOS). A
separate `DOCKER_CONFIG` doesn't avoid this: without a `credsStore`
setting, Docker still defaults to the platform helper.

Every registry login (`docker login`, `crane auth login`,
`helm registry login`, `oras login`, `podman login`) writes to shared
state, so run one only if the user agrees. Otherwise build in the registry
with `az acr build`, or pass credentials per push (for example,
`oras push --password-stdin`).

Always pipe `--expose-token`: it prints a live ACR refresh token even with
`--query accessToken` (`accessToken` and `refreshToken` hold the same
value), and falls back to the registry's admin password if Entra sign-in
fails. The username is `00000000-0000-0000-0000-000000000000`:

```sh
AZURE_CONFIG_DIR="$HOME/.azure-profiles/contoso" az acr login \
  --name contosoacr --subscription contoso-dev --expose-token \
  --query accessToken -o tsv |
  oras push contosoacr.azurecr.io/app/config:v1 config.json \
    --username 00000000-0000-0000-0000-000000000000 --password-stdin
```

## Extensions

All folders share one extension directory (`setup.md`), so don't add,
update or remove extensions unless the user asks.

By default, `az` auto-installs missing extensions on first use, modifying
that shared folder. `setup.md` turns this off per folder so a missing
extension fails with
`'<command>' is misspelled or not recognized by the system`. If you see
that error, or "The command requires the extension ... It will be
installed first", tell the user.

## Verification

Tested on macOS with Azure CLI 2.94.1, empty folders or a stand-in `az`
(never against real Azure resources):

- **Terraform/OpenTofu:** `AZURE_CONFIG_DIR` inheritance and subscription
  targeting verified with OpenTofu 1.13.11 and `azurerm` 5.8.0; Terraform
  runs the same provider.
- **Azure SDK:** `AZURE_CONFIG_DIR` inheritance verified with Python
  `azure-identity` 1.25.3. Other languages' SDKs also shell out to `az`
  (not tested).
- **Tokens:** `get-access-token` mutual exclusion of `--tenant` and
  `--subscription` verified; `curl -H @-` pipe verified with a fake token
  against localhost.
- **AKS:** `kubelogin` 0.2.22 `azurecli` mode verified to pass
  `AZURE_CONFIG_DIR` to `az`.
- **Extensions:** default auto-install (`az devops login -h` in a new
  folder) and the `use_dynamic_install=no` error verified.

Read in source, not run: `az rest` token selection and its 401 message,
the Azure DevOps resource ID, the `azure-devops` 1.0.12 PAT fallback,
`--verbose` message and `azuredevops/` defaults, the AKS context switch and
`kubelogin` auto-conversion, and the ACR token, username and admin-password
fallback. From help text: the `get-credentials` default file, `az acr
build`, and `oras push --password-stdin` (oras 1.5.0). From docs: Docker's
credential store, the `azurerm` sign-in variables and
`DefaultAzureCredential`'s order.
