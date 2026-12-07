# Terraform Provider (beta)

> **Last updated:** 2026-12-07  
> **Status:** Beta (launched Dec 3, 2026). Resource types and their arguments can change during the beta.  
> **Sources:** platform.claude.com/docs/en/release-notes/overview (Dec 3, 2026), platform.claude.com/docs/en/cli-sdks-libraries/sdks/terraform, platform.claude.com/docs/en/cli-sdks-libraries/sdks/terraform/authentication, platform.claude.com/docs/en/cli-sdks-libraries/sdks/terraform/behavior

**Summary:** The Anthropic Terraform provider manages Claude Platform resources as code: organization resources (workspaces, service accounts, Workload Identity Federation issuers and rules, encryption keys, OpenTelemetry destinations) and Claude Managed Agents resources (agents, environments, vaults, skills, memory stores, deployments). Source address on the Terraform Registry: **`anthropics/anthropic`** (the only official one; a provider runs with access to your Anthropic credentials).

## Requirements

- Terraform 1.11 or later
- The [`ant` CLI](https://platform.claude.com/docs/en/cli-sdks-libraries/cli/quickstart#installation)
- For Managed Agents resources, an organization with access to Claude Managed Agents

Commit your lock file (`.terraform.lock.hcl`) to choose when you adopt provider changes during the beta.

## Quick start

```hcl
terraform {
  required_providers {
    anthropic = {
      source = "anthropics/anthropic"
    }
  }
}

variable "organization_id" {
  type = string
}

# Pins this configuration to one organization. Every plan verifies
# that the credentials belong to it, and refuses to proceed otherwise.
provider "anthropic" {
  organization_id = var.organization_id
}

resource "anthropic_beta_environment" "sandbox" {
  name        = "quickstart"
  description = "Cloud sandbox for the quickstart agent."

  config = {
    cloud = {
      networking = {
        limited = {
          allow_package_managers = true
        }
      }
    }
  }
}

resource "anthropic_beta_agent" "assistant" {
  name        = "quickstart-assistant"
  description = "General-purpose assistant with the built-in toolset."

  model = {
    id = "claude-opus-5-5"
  }

  system = "You are a concise, careful assistant."

  # Limited networking also applies to web search / web fetch; with no
  # allowed_hosts they would return nothing, so they're turned off.
  tools = [
    {
      agent_toolset_20260401 = {
        configs = [
          { web_search = { enabled = false } },
          { web_fetch = { enabled = false } },
        ]
      }
    },
  ]
}

output "agent_id" {
  value = anthropic_beta_agent.assistant.id
}

output "environment_id" {
  value = anthropic_beta_environment.sandbox.id
}
```

```bash
ant auth login
export TF_VAR_organization_id="00000000-0000-0000-0000-000000000000"

terraform init
terraform plan
terraform apply
terraform plan   # should report "No changes"; otherwise report a bug
```

Find the organization ID on the Console's Organization settings page or in `ant auth status`.

## Authentication

- **Pipelines:** use [Workload Identity Federation](https://platform.claude.com/docs/en/manage-claude/workload-identity-federation) with a federation **profile** (`configs/<name>.json` in the configuration directory) and set `ANTHROPIC_PROFILE=<name>`. Use a profile rather than the federation environment variables, or `terraform apply` fails on GitHub Actions: plan and apply connect twice, and by default a GitHub Actions identity token is accepted only once.
- **Terminal:** `ant auth login`; each login makes its profile the active one.
- **Unset `ANTHROPIC_API_KEY` / `ANTHROPIC_AUTH_TOKEN`:** unless the provider block sets `profile`, a set variable wins over a profile, with no warning. Setting `profile` in the provider block makes it ignore every other credential.
- Don't write a key or token in the provider block: it ends up in plan files.
- **Organization resources** need the `org:admin` scope: at a terminal, `ant auth login --profile admin --scope org:admin` (switch back with `ant profile activate default`); for WIF, a rule granting `org:admin` that targets a service account whose `organization_role` is `admin` (`developer`, the default, isn't enough).

## Resources and what `terraform destroy` does

**Deletion protection** (`deletion_protection`) is on by default for resources that have it (for example `anthropic_workspace`, `anthropic_service_account`, `anthropic_federation_rule`, `anthropic_skill`), including imported ones. While it's on, destroy or replace stops with an error. Set it to `false` and apply before `terraform destroy`.

| Organization resource | `terraform destroy` |
| --------------------- | ------------------- |
| `anthropic_workspace` | Archives the workspace and its Developer API keys permanently |
| `anthropic_workspace_member` | Removes the user from the workspace |
| `anthropic_service_account` | Archives the service account permanently |
| `anthropic_workspace_service_account` | Removes the service account from the workspace (in the default workspace, only resets its role to `workspace_user`) |
| `anthropic_federation_issuer` | Archives the issuer permanently |
| `anthropic_federation_rule` | Archives the rule permanently |
| `anthropic_federation_rule_workspace` | Disables the rule in that workspace (a rule with `applies_to_all_workspaces = true` stays enabled) |
| `anthropic_external_key` | Deletes the key configuration, only while no workspace uses the key |
| `anthropic_beta_telemetry_destination` | Deletes the destination |

| Managed Agents resource | `terraform destroy` |
| ----------------------- | ------------------- |
| `anthropic_beta_agent` | Archives the agent permanently, and its deployments with it |
| `anthropic_beta_environment` | Deletes the environment |
| `anthropic_beta_vault` | Deletes the vault |
| `anthropic_beta_vault_credential` | Deletes the credential |
| `anthropic_skill` | Deletes the skill and all of its versions |
| `anthropic_beta_memory_store` | Deletes the store |
| `anthropic_beta_memory` | Deletes the document |
| `anthropic_beta_deployment` | Archives the deployment permanently, which ends its schedule |

Each `beta_` type calls a beta API, and the provider sends that API's beta header on every call. The provider has more resource types than the docs cover; the [Terraform Registry](https://registry.terraform.io/providers/anthropics/anthropic/latest/docs) lists them all. For the rest of the Admin API (Developer API keys, invites, usage reports), call it directly.

## Cloud platforms

| Platform | Provider block | Resources |
| -------- | -------------- | --------- |
| Claude Platform on AWS | `workspace_id` (instead of `organization_id`); the workspace must exist before `terraform plan` | `anthropic_workspace`, `anthropic_external_key`, `anthropic_beta_telemetry_destination`, `anthropic_beta_agent`, `anthropic_beta_environment`, `anthropic_beta_vault`, `anthropic_beta_vault_credential`, `anthropic_skill`, `anthropic_beta_memory_store`, `anthropic_beta_memory`; also `anthropic_beta_skill`, `anthropic_compliance_settings`, the `anthropic_models` data source |
| Claude Models on Google Cloud (Anthropic managed) | `workspace_id` (instead of `organization_id`); the workspace must exist before `terraform plan` | `anthropic_external_key`, `anthropic_beta_agent`, `anthropic_beta_environment`, `anthropic_beta_vault`, `anthropic_beta_vault_credential`, `anthropic_skill`, `anthropic_beta_memory_store`, `anthropic_beta_memory`, `anthropic_beta_deployment`; also `anthropic_beta_skill`, `anthropic_compliance_settings`, and the `anthropic_models`, `anthropic_rate_limits`, `anthropic_workspace_rate_limits`, `anthropic_workspaces` data sources |
| Claude Managed Agents on Amazon Bedrock | `platform = "bedrock"`, `aws_region`, `aws_account_id` (required); `workspace_id` (optional) names an Amazon Bedrock project | `anthropic_beta_bedrock_agent`, `anthropic_beta_bedrock_memory_store`, `anthropic_beta_bedrock_memory` |

On the cloud platforms, your cloud's IAM, not `workspace_id`, determines what your cloud credentials can reach.

```hcl
provider "anthropic" {
  platform       = "bedrock"
  aws_region     = "us-east-1"
  aws_account_id = "123456789012"
  workspace_id   = "proj_01AbCdEf23GhIj"
}
```

## Related

- [Terraform provider (official)](https://platform.claude.com/docs/en/cli-sdks-libraries/sdks/terraform)
- [Authenticate the Terraform provider](https://platform.claude.com/docs/en/cli-sdks-libraries/sdks/terraform/authentication)
- [How the Terraform provider behaves](https://platform.claude.com/docs/en/cli-sdks-libraries/sdks/terraform/behavior)
- [GitHub repository](https://github.com/anthropics/terraform-provider-anthropic)
- [Managed Agents](./managed-agents.md)
