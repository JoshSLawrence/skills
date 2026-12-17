# Azure accounts

> [!NOTE]
> Delete this note after copying. This is the example that ships with the
> skill, and skill updates overwrite it. Copy it to
> `~/.azure-profiles/accounts.md` and edit only that copy.

Keep this list out of every repo. Each account is a folder
`~/.azure-profiles/<account>/` that the Azure CLI uses as
`AZURE_CONFIG_DIR`. Agents read `~/.azure-profiles/accounts.md` to pick the
account for a task. Replace the example rows with your own.

> [!CAUTION]
> No secrets here: no passwords, PATs, client secrets or tokens. IDs and
> names only.

- **Account** - the folder name under `~/.azure-profiles/`.
- **Sign-in name** - the `user.name` that `az account show` reports.
- **Kind** - `normal`, or `admin` for a privileged account that agents use
  only when the task needs it.
- **Use for** - the work this account is for, specific enough to choose by:
  repos, projects, subscriptions, customers.
- **Default subscription** - optional; `none` for an account without
  subscriptions (signed in with `--allow-no-subscriptions`).
- **Azure DevOps org** - optional; the full URL, such as
  `https://dev.azure.com/contoso`.

Leave optional cells as `-`.

<!-- markdownlint-disable MD013 -->
| Account         | Sign-in name             | Organization | Tenant ID                            | Kind   | Use for                                         | Default subscription | Azure DevOps org                  |
| --------------- | ------------------------ | ------------ | ------------------------------------ | ------ | ----------------------------------------------- | -------------------- | --------------------------------- |
| `contoso`       | `alex@contoso.com`       | Contoso      | 00000000-0000-0000-0000-000000000000 | normal | Contoso app repos and dev subscriptions         | contoso-dev          | -                                 |
| `contoso-admin` | `admin-alex@contoso.com` | Contoso      | 00000000-0000-0000-0000-000000000000 | admin  | Contoso role assignments and production changes | contoso-prod         | -                                 |
| `northwind`     | `alex@northwind.com`     | Northwind    | 22222222-2222-2222-2222-222222222222 | normal | Northwind Azure DevOps repos, PRs and pipelines | none                 | `https://dev.azure.com/northwind` |
| `fabrikam`      | `alex@fabrikam.com`      | Fabrikam     | 11111111-1111-1111-1111-111111111111 | normal | Fabrikam infrastructure repos (Terraform)       | fabrikam-platform    | `https://dev.azure.com/fabrikam`  |
<!-- markdownlint-enable MD013 -->
