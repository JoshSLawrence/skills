# Azure accounts

Copy to `~/.azure-profiles/accounts.md`; keep it out of every repo. Each
account is a folder `~/.azure-profiles/<account>/` that the Azure CLI uses
as `AZURE_CONFIG_DIR`. Agents read this file to pick the account for a
task.

> [!CAUTION]
> No secrets here: no passwords, PATs, client secrets or tokens. IDs and
> names only.

- **Account** - the folder name under `~/.azure-profiles/`.
- **Kind** - `normal`, or `admin` for a privileged account that agents use
  only when the task needs it.
- **Use for** - the work this account is for, specific enough to choose by:
  repos, projects, subscriptions, customers.
- **Default subscription** and **Azure DevOps org** - optional; leave `-`
  if not used.

<!-- markdownlint-disable MD013 -->
| Account         | Organization | Tenant ID                            | Kind   | Use for                                            | Default subscription | Azure DevOps org                 |
| --------------- | ------------ | ------------------------------------ | ------ | -------------------------------------------------- | -------------------- | -------------------------------- |
| `contoso`       | Contoso      | 00000000-0000-0000-0000-000000000000 | normal | Contoso app repos, pipelines and dev subscriptions | contoso-dev          | `https://dev.azure.com/contoso`  |
| `contoso-admin` | Contoso      | 00000000-0000-0000-0000-000000000000 | admin  | Contoso role assignments and production changes    | contoso-prod         | -                                |
| `fabrikam`      | Fabrikam     | 11111111-1111-1111-1111-111111111111 | normal | Fabrikam infrastructure repos (Terraform)          | fabrikam-platform    | `https://dev.azure.com/fabrikam` |
<!-- markdownlint-enable MD013 -->
