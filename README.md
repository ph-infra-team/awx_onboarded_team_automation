# Team Automation AWX/AAP Configuration

Enterprise configuration-as-code workspace for provisioning and maintaining team-owned AWX or Red Hat Ansible Automation Platform resources.

This repository manages controller objects from version-controlled YAML instead of manual UI changes. The current implementation creates and updates credentials, SCM projects, inventories, inventory sources, and job templates for a team environment.

## Scope

The playbook `setup_awx.yml` configures AWX/AAP resources for the organization defined in `team_vars.yml`.

Managed resources:

- Source control credentials
- SCM projects
- Inventories
- SCM inventory sources
- Job templates
- Failure notification through SMTP rescue handling

Available but currently commented in the playbook:

- Schedules
- Workflow job templates

## Repository Layout

```text
team_automation/
|-- README.md
|-- setup_awx.yml
|-- team_vars.yml
|-- hosts
|-- collections/
|   `-- requirements.yml
`-- vaults/
    `-- dev.yml
```

| Path | Purpose |
| --- | --- |
| `setup_awx.yml` | Main orchestration playbook for AWX/AAP resource creation. |
| `team_vars.yml` | Team-owned declarative configuration for controller resources. |
| `hosts` | Local inventory with `dev`, `test`, and `prod` groups. |
| `vaults/<env>.yml` | Environment-specific secrets encrypted with Ansible Vault. |
| `collections/requirements.yml` | Required Ansible collections for AWX/AAP automation. |

## Architecture

The automation runs locally and connects to the AWX/AAP controller through collection modules and role logic.

Execution flow:

1. Load team configuration from `team_vars.yml`.
2. Load encrypted environment secrets from `vaults/{{ env }}.yml`.
3. Install required collections from `collections/requirements.yml`.
4. Apply controller resource roles in dependency order:
   - Notification templates
   - Credentials
   - Projects
   - Inventories
   - Inventory sources
   - Job templates
5. If a managed task fails, send an SMTP failure notification.

## Prerequisites

Install the following on the execution host or automation runner:

- Python 3
- Ansible Core
- Network access to the AWX/AAP controller
- Network access to the configured GitLab SCM repositories
- Access to the Ansible Vault password for the target environment
- Permissions in AWX/AAP to create or update resources in the target organization

Validate Ansible is available:

```bash
ansible --version
ansible-galaxy --version
```

Install collections manually when needed:

```bash
ansible-galaxy collection install -r collections/requirements.yml --force
```

The playbook also installs required collections during execution.

## Configuration Model

### Environment and Organization

`team_vars.yml` defines the target environment and organization:

```yaml
env: dev
org: test_team
```

The `env` value controls which vault file is loaded:

```text
vaults/dev.yml
vaults/test.yml
vaults/prod.yml
```

The `org` value is reused in controller resource names and organization ownership.

### Credentials

Credentials are defined under:

```yaml
controller_credentials_all:
```

Sensitive values must come from Ansible Vault variables, not plaintext YAML.

Current credential inputs expect vault variables such as:

- `gitlab_username_sre_team`
- `gitlab_password_sre_team_user`

### Projects

SCM projects are defined under:

```yaml
controller_projects_all:
```

Each project should define:

- `name`
- `organization`
- `scm_type`
- `scm_url`
- `scm_branch`
- `credential`
- `update_project`

### Inventories

Inventories are defined under:

```yaml
controller_inventories_all:
```

Each inventory should map to a clear application or platform ownership boundary.

### Inventory Sources

SCM inventory sources are defined under:

```yaml
controller_inventory_sources_all:
```

Each inventory source links an inventory to an SCM project and inventory file path, usually `inventory.yml`.

### Job Templates

Job templates are defined under:

```yaml
controller_job_templates_all:
```

Each job template should define:

- `name`
- `description`
- `project`
- `job_type`
- `playbook`
- `inventory`
- `execution_environment`
- launch prompt settings
- `extra_vars`

Current managed templates:

- Grafana
- ELK
- Prometheus
- Node Exporter

## Secret Management

Environment secrets live in `vaults/<env>.yml` and must remain encrypted with Ansible Vault.

Create a new vault file:

```bash
ansible-vault create vaults/test.yml
```

Edit an existing vault file:

```bash
ansible-vault edit vaults/dev.yml
```

View a vault file:

```bash
ansible-vault view vaults/dev.yml
```

Expected secret categories:

- AWX/AAP controller authentication
- GitLab source control credentials
- SMTP username and password
- SMTP sender and recipient addresses

Do not commit plaintext secrets, personal access tokens, or controller passwords. Collection requirements and SCM URLs should use approved enterprise secret injection patterns where possible.

## Running the Playbook

Run from the repository root:

```bash
cd /home/harip/workspace/ansible/local_midh/team_automation
```

Run against the default environment from `team_vars.yml`:

```bash
ansible-playbook -i hosts setup_awx.yml --ask-vault-pass
```

Override the environment at runtime:

```bash
ansible-playbook -i hosts setup_awx.yml -e env=dev --ask-vault-pass
```

Use a vault password file in controlled automation environments:

```bash
ansible-playbook -i hosts setup_awx.yml -e env=dev --vault-password-file .vault_pass
```

Run in check mode where supported by the underlying modules and roles:

```bash
ansible-playbook -i hosts setup_awx.yml -e env=dev --ask-vault-pass --check
```

Increase verbosity for troubleshooting:

```bash
ansible-playbook -i hosts setup_awx.yml -e env=dev --ask-vault-pass -vvv
```

## Targeted Execution

The imported roles are expected to expose their own task tags. If available, use tags to limit changes to a resource type:

```bash
ansible-playbook -i hosts setup_awx.yml -e env=dev --ask-vault-pass --tags credentials
ansible-playbook -i hosts setup_awx.yml -e env=dev --ask-vault-pass --tags projects
ansible-playbook -i hosts setup_awx.yml -e env=dev --ask-vault-pass --tags inventories
ansible-playbook -i hosts setup_awx.yml -e env=dev --ask-vault-pass --tags inventory_sources
ansible-playbook -i hosts setup_awx.yml -e env=dev --ask-vault-pass --tags job_templates
```

Always validate tag names against the custom collection role implementation before using them in production pipelines.

## Enterprise Operating Standards

### Change Control

- Submit all resource changes through pull requests.
- Keep changes scoped to one team, environment, or application boundary.
- Require peer review for changes to credentials, inventories, execution environments, and production job templates.
- Use branch protection and CI validation before merging.

### Idempotency

This project should be safe to run repeatedly. Resource declarations in `team_vars.yml` are the source of truth, and repeated runs should converge AWX/AAP state to the desired configuration.

Before production execution:

- Review the diff.
- Run syntax validation.
- Run check mode where role support allows it.
- Execute first in `dev` or `test`.

### Naming Standards

Resource names should include the organization prefix through `{{ org }}`:

```yaml
name: "{{ org }} Grafana Project"
```

Use consistent names across related objects:

- `<org> <application> Project`
- `<org> <application> Inventory`
- `<org> <application> Inventory Source`
- `<org> <application>`

### Security

- Store secrets only in Ansible Vault or approved enterprise secret managers.
- Rotate SCM and controller credentials regularly.
- Use service accounts instead of personal user credentials.
- Restrict AWX/AAP permissions by organization and team ownership.
- Avoid embedding access tokens in `collections/requirements.yml`; prefer CI-injected credentials, deploy tokens, or approved credential helpers.
- Review notification recipients before enabling production failure alerts.

### Auditability

Every AWX/AAP resource change should be traceable to:

- A Git commit
- A pull request or approved change record
- A pipeline or manual execution log
- The operator or service account that executed the playbook

## Validation

Run YAML syntax checks:

```bash
ansible-playbook -i hosts setup_awx.yml --syntax-check --ask-vault-pass
```

List tasks:

```bash
ansible-playbook -i hosts setup_awx.yml --list-tasks --ask-vault-pass
```

List tags:

```bash
ansible-playbook -i hosts setup_awx.yml --list-tags --ask-vault-pass
```

Validate collection installation:

```bash
ansible-galaxy collection list
```

## Promotion Workflow

Recommended enterprise promotion flow:

1. Update `team_vars.yml` for the required AWX/AAP resource change.
2. Add or update encrypted secrets in `vaults/<env>.yml` when required.
3. Run syntax validation.
4. Run in `dev`.
5. Verify resources in AWX/AAP.
6. Promote the same reviewed change to `test`.
7. Promote to `prod` after approval.
8. Attach playbook output or pipeline logs to the change record.

## Troubleshooting

### Vault File Not Found

Error pattern:

```text
Could not find or access 'vaults/<env>.yml'
```

Resolution:

- Confirm `env` is set correctly.
- Create the matching vault file.
- Run from the repository root.

### Vault Decryption Failed

Resolution:

- Confirm the correct vault password was provided.
- Verify the vault file was encrypted with the expected vault identity.
- Do not replace the encrypted file with plaintext.

### Collection Install Failed

Resolution:

- Confirm network access to the configured Git repository.
- Confirm GitLab credentials or tokens are valid.
- Validate `collections/requirements.yml`.
- Avoid committing expired or personal tokens.

### Controller Authentication Failed

Resolution:

- Confirm controller URL and credentials exist in the loaded vault.
- Confirm the service account has permissions for the target organization.
- Validate that the custom collection expects the same variable names.

### SCM Project Sync Failed

Resolution:

- Confirm the `scm_url` is reachable from AWX/AAP.
- Confirm the configured source control credential has repository access.
- Confirm the branch and playbook path exist.

### Inventory Source Sync Failed

Resolution:

- Confirm `source_path` exists in the SCM project.
- Confirm the inventory file is valid YAML or INI.
- Confirm the inventory source is linked to the correct project and inventory.

## Onboarding a New Team or Application

1. Set `org` to the target AWX/AAP organization.
2. Add source control credentials under `controller_credentials_all`.
3. Add one project per application or automation repository.
4. Add inventories for each operational boundary.
5. Add inventory sources linked to SCM inventory files.
6. Add job templates for supported playbooks.
7. Add required secrets to the environment vault.
8. Validate in `dev`.
9. Promote through the approved environment path.

## Maintenance Notes

- Keep `team_vars.yml` declarative and readable.
- Do not duplicate secrets across files.
- Remove retired projects, inventories, and job templates through reviewed changes.
- Keep custom collection versions pinned or promoted intentionally.
- Document any production-only differences in the relevant vault or change record.
