# Enterprise Frontier Safeguards (beta)

> **Last updated:** 2026-11-30  
> **Sources:** platform.claude.com/docs/en/manage-claude/enterprise-frontier-safeguards/overview, platform.claude.com/docs/en/manage-claude/enterprise-frontier-safeguards/setup-console, platform.claude.com/docs/en/manage-claude/enterprise-frontier-safeguards/customer-owned-storage, platform.claude.com/docs/en/manage-claude/api-and-data-retention, platform.claude.com/docs/en/manage-claude/organization-webhooks, platform.claude.com/docs/en/release-notes/overview (Nov 23, 2026)  
> **Status:** Beta since Nov 23, 2026, on Claude Platform, Claude Platform on AWS and Claude Models on Google Cloud (Anthropic managed). Settings and behavior can change during the beta.

**Summary:** Enterprise Frontier Safeguards (EFS) is zero data retention (ZDR) for eligible organizations that use Claude's most capable models, the Covered Models (Fable 5.2, Mythos 5.2, Fable 5.1, Mythos 5.1, Fable 5, Mythos 5). Those models require 30-day data retention, so Legacy ZDR isn't available for them unless Anthropic expressly authorizes it. With EFS, Anthropic doesn't retain your prompts and responses. Encrypted copies, called **Sealed Safety Data**, go to a bucket in your own cloud account (Amazon S3 or Google Cloud Storage). Your team can't read Sealed Safety Data, even in your own bucket.

## Data handling arrangements

The data retention page now lists three arrangements for the Claude API:

| Arrangement | Notes |
| ----------- | ----- |
| Legacy zero data retention (Legacy ZDR) | What "ZDR" means elsewhere in the docs while EFS rolls out. Covered Models are not available unless expressly authorized by Anthropic. |
| HIPAA readiness | An organization with HIPAA readiness turned on can't get EFS. |
| Enterprise Frontier Safeguards (EFS ZDR, beta) | Covered Models allowed in a workspace on EFS. Needs your own bucket. |

## What EFS includes

- **Customer-owned storage:** a bucket that receives your Sealed Safety Data (prompts, responses and model reasoning, encrypted in Anthropic's format). EFS requires your own bucket. A workspace on Anthropic-managed storage isn't on EFS, because Anthropic stores that workspace's encrypted copies.
- **Your team reviews Safety Cases:** Anthropic Human Review is always off, so people at your organization review the cases that automated safety monitoring flags.
- **Optional customer-managed key:** without one, a workspace uses an Anthropic-managed key. Attaching a customer-managed key is permanent.

Anthropic doesn't charge for EFS, and EFS doesn't change model behavior, API pricing or rate limits. Your cloud provider bills you for the storage (reads, writes, egress).

## Scope

- **Whole workspace (Claude Platform):** once EFS takes effect for a workspace, it applies to every request to every model in it, including models that don't require data retention. To use EFS for only some traffic, use separate workspaces; the API key or workspace ID you send decides which applies. The Default Workspace can't use EFS.
- **Messages API only:** EFS covers Messages API requests in an EFS workspace, regardless of model. It doesn't cover data that Claude Platform features store for their own use, even within a Messages request: code execution containers, Files API uploads, Batch API results and Claude Managed Agents sessions.
- **Batch API and Managed Agents:** in a workspace with Anthropic Human Review off (any EFS workspace), the Batch API refuses new batches and Anthropic's Claude Managed Agents service doesn't run sessions.

## Get access

1. If the Console's [Programs](https://platform.claude.com/settings/programs) page already shows **Enterprise Frontier Safeguards**, skip to step 2. Otherwise contact your Anthropic account team, or use the [request form](https://claude.com/form/enterprise-frontier-safeguards) if you don't have one.
2. Once Anthropic confirms eligibility, an Organization Admin accepts the terms on the Programs page (**Accept terms**; if it isn't there, accept in the Verification Portal).
3. Configure workspaces on the Console's **Data retention** page (**Organization** tab): register an optional customer-managed key under **Encryption keys**, then connect your S3 or GCS bucket.

On Amazon Bedrock you get access through AWS (see the official [EFS on Amazon Bedrock](https://platform.claude.com/docs/en/manage-claude/enterprise-frontier-safeguards/setup-amazon-bedrock) page; not summarized here).

Things to know before accepting (per the setup guide):

- EFS is currently for your organization's internal use only, and can't be combined with some Anthropic access programs (tell your account team which you use).
- Getting access turns on the [Compliance API](./compliance-api.md) for the organization (and for every organization under the same parent organization).
- **Access Transparency** turns on and can't be turned off: on Claude Platform the first time you connect a bucket, attach a customer-managed key or turn off Human Review; on Claude Platform on AWS and Claude Models on Google Cloud (Anthropic managed) when you get access.
- Stopping use of your bucket takes the workspace off EFS. Plan to use a bucket with one Anthropic organization only.
- Accepting the terms also gives you **Enterprise Data Controls**: use a customer-managed key or turn off Anthropic Human Review on Anthropic-managed storage.

## Monitoring the bucket

Organization webhooks (beta) send `external_storage.failed` and `external_storage.recovered` after Anthropic's daily bucket check. The related Admin API requests (`GET /v1/organizations/external_storage/{external_storage_id}`) need the `anthropic-beta: efs-2026-10-01` header. See [User Profiles and Organization Webhooks](./user-profiles.md#customer-owned-storage-events-nov-23-2026).

Not covered here (see the official pages): bucket setup per cloud provider and supported regions, the Safety Case review flow, customer-managed key details and the EFS FAQ. No SDK examples are given because setup happens in the Console.

## Related

- [Enterprise Frontier Safeguards (official)](https://platform.claude.com/docs/en/manage-claude/enterprise-frontier-safeguards/overview)
- [Setup guide (official)](https://platform.claude.com/docs/en/manage-claude/enterprise-frontier-safeguards/setup-console)
- [API and data retention (official)](https://platform.claude.com/docs/en/manage-claude/api-and-data-retention)
- [Models](./MODELS.md)
