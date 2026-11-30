# User Profiles and Organization Webhooks

> **Last updated:** 2026-11-23  
> **Sources:** platform.claude.com/docs/en/manage-claude/user-profiles, platform.claude.com/docs/en/manage-claude/organization-webhooks, platform.claude.com/docs/en/release-notes/overview (Oct 20, Oct 21, Nov 16, Nov 17 and Nov 23, 2026)

**Summary:** User profiles tell Anthropic which of your end customers each API request is for, so a safety enforcement action can apply to one end customer instead of your whole organization. Launched on Oct 20, 2026 on the non-beta `/v1/user_profiles` endpoints (`client.user_profiles` in Python, `client.userProfiles` in TypeScript); earlier SDK releases had them in beta behind `user-profiles-*` headers. On their own, profiles don't change billing or pricing; with [Linked billing](./linked-billing.md) (beta, Nov 17, 2026) a profile is also how you identify the customer to bill. Since Oct 21, 2026 a profile also shows whether Anthropic has restricted or banned that end customer, and organization webhooks (beta) can notify you when that changes.

## Who gets a profile

| Who the traffic is for                                    | Profile                                            | `access_type`                                 |
| --------------------------------------------------------- | -------------------------------------------------- | --------------------------------------------- |
| A signed-up user of your product                          | One per user, created at sign-up                   | `application` (default)                       |
| A company you resell API access to (for example a gateway) | One per company, not per person in it              | `passthrough` (must be sent)                  |
| Your own organization                                     | None; a request with no profile ID is your own usage | Not applicable                              |

Profiles belong to an organization, not a workspace. Keep end-customer traffic in a separate organization from your own internal usage. You manage profiles on the Claude API, Claude Platform on AWS, or a Microsoft Foundry deployment hosted on Anthropic. Amazon Bedrock and Claude Models on Google Cloud (Google managed) have no `/v1/user_profiles` endpoints.

## Create a profile

`POST /v1/user_profiles` is not idempotent: each call creates a new profile, even with the same `reference_id`. Create it once, during onboarding, and store the `id`. Every field is optional; leave unknown values out rather than sending placeholders (values in `external_user_details` can be replaced but not cleared).

```python
import anthropic

client = anthropic.Anthropic()

profile = client.user_profiles.create(
    name="Acme Analytics, Inc.",
    access_type="passthrough",
    external_user_details={"reference_id": "cust-8f2a1c", "country": "US"},
)
print(profile.id)
```

```typescript
import Anthropic from "@anthropic-ai/sdk";

const client = new Anthropic();

const profile = await client.userProfiles.create({
  name: "Acme Analytics, Inc.",
  access_type: "passthrough",
  external_user_details: { reference_id: "cust-8f2a1c", country: "US" }
});
console.log(profile.id);
```

`external_user_details` accepts `entity_type`, `country`, `reference_id`, `onboarded_at`, `account_status`, `name_hash` and `email_hash`. There is no email field; send a hash you compute yourself, normalized the same way for every profile.

## Attribute each request

Send the profile ID in the `anthropic-user-profile-id` header. The SDKs take `user_profile_id`:

```python
message = client.messages.create(
    model="claude-opus-5-5",
    max_tokens=1024,
    messages=[{"role": "user", "content": "Hello, Claude"}],
    user_profile_id=profile_id,
)
```

```typescript
const message = await client.messages.create({
  model: "claude-opus-5-5",
  max_tokens: 1024,
  messages: [{ role: "user", content: "Hello, Claude" }],
  user_profile_id: profileId
});
```

- Works the same way on token counting, Message Batches (applies to every request in the batch) and OpenAI SDK compatibility requests.
- The Claude API, Claude Platform on AWS and Foundry (hosted on Anthropic) return `400 invalid_request_error` for a malformed ID or one from another organization. A batch is still created with a foreign but well-formed ID; each request then errors.
- **Claude in Amazon Bedrock:** put `user_profile_id` at the top level of the request body. **Claude Models on Google Cloud (Google managed):** send the header. Create the profiles on the Claude API or Claude Platform on AWS, and link each AWS account / Google Cloud project in the Verification Portal (`portal.anthropic.com`, **Linked accounts**). These platforms check only the ID's format. Not supported on the older Bedrock `InvokeModel` / `Converse` integration.
- For a `passthrough` profile, also send a per-person identifier in the request's `metadata.user_id` when one person makes the request.

## Enforcement status (Oct 21, 2026)

Every response that returns a profile includes `enforcement_status` and `enforcement_actions`. Send these requests **without** a `user-profiles-` value in `anthropic-beta`: `user-profiles-2026-09-04` and earlier values leave the fields out (and make the `enforcement_status[]` filter return `400`).

```json
{
  "type": "user_profile",
  "id": "uprof_011CZkZCu8hGbp5mYRQgUmz9",
  "enforcement_status": "restricted",
  "enforcement_actions": [
    {
      "type": "restriction",
      "id": "enac_011CZkZEq4TnWb7xLfRgPm2v",
      "reason": "fraud_or_abuse",
      "action": null,
      "opened_at": "2026-10-02T19:30:00Z",
      "expires_at": null
    }
  ]
}
```

- `enforcement_status`: `unrestricted`, `restricted` (an action is open, none is a ban) or `banned`. Treat unknown values as `restricted`.
- Each action: `type` (`restriction` or `ban`), `id` (`enac_` prefix), `reason` (`unsupported_region`, `fraud_or_abuse`, `high_harm`, `usage_policy_violation`, `account_compromise` or `unspecified`), `action` (what the end customer can do, or `null`), `opened_at`, `expires_at` (or `null`).
- While an action is open, Anthropic refuses some or all inference requests that carry the profile ID.
- Find affected profiles with `GET /v1/user_profiles?enforcement_status[]=restricted&enforcement_status[]=banned`. A change doesn't reliably move `updated_at`.
- Both fields are set by Anthropic; sending either on create or update returns `400`.
- On Claude Platform on AWS the fields don't report enforcement: always `unrestricted` and an empty list.

## Update and delete

`POST /v1/user_profiles/{id}` changes only the fields you send. `name` and `access_type` replace; each `external_user_details` field replaces (`null` is rejected); `metadata` merges key by key, and an empty string deletes a key.

```python
profile = client.user_profiles.update(
    profile_id,
    external_user_details={"account_status": "suspended"},
    metadata={"trial_cohort": ""},
)
```

## Organization webhooks (beta, Oct 20, 2026)

Admin API endpoints that register HTTPS endpoints for enforcement events, (since Nov 16, 2026) encryption key events and (since Nov 23, 2026) customer-owned storage events. Beta header `webhooks-2026-10-07` (the SDK and CLI send it). Access: organizations with HIPAA readiness enabled can't use them; organizations that can use customer-managed encryption keys (CMEK) have them; any other organization requests access through its Anthropic account team. Without access, requests return `404`. Credentials: an Admin API key, an OAuth bearer token with `org:admin`, or a personal / service account key not scoped to a workspace.

| Event                                      | Trigger                                                      |
| ------------------------------------------ | ------------------------------------------------------------ |
| `user_profile.enforcement_action_opened`   | Anthropic opens an enforcement action on a user profile      |
| `user_profile.enforcement_action_resolved` | An action ends (resolved, or its `expires_at` passes)        |

Events carry IDs only (`data.id` is the profile, `data.enforcement_action_id` the action); retrieve the profile to see what changed. Deleting a profile ends its actions without a resolved event. Actions opened before you registered an endpoint send no event, so also list profiles by `enforcement_status[]`.

### Encryption key events (Nov 16, 2026)

For organizations using [customer-managed encryption keys](https://platform.claude.com/docs/en/manage-claude/cmek) (the Admin API calls such a key an external key):

| Event                    | Trigger                                                                                              |
| ------------------------ | ---------------------------------------------------------------------------------------------------- |
| `external_key.failed`    | Your KMS keeps refusing Anthropic's use of a key (e.g. the key was disabled or access was removed)   |
| `external_key.recovered` | After `external_key.failed`, the key works again                                                     |

- `data.id` names the key (`ekey_` prefix); the event doesn't name a workspace. Only a real refusal triggers these; there's no test event.
- Typical timing with about one Messages API request a minute per workspace: `failed` within 30 minutes of the key being disabled, `recovered` about 30 minutes after it works again. Less traffic means longer.
- After returning `2xx`, validate the key with `POST /v1/organizations/external_keys/{external_key_id}/validate`. On `success`, still check each workspace that uses the key (list workspaces with `include_default=true`, match `external_key_id`, send a Messages request): requests can succeed for up to 1 hour after a key stops working.
- Events can be missed (no traffic on the key, KMS outage, multi-org failures, or the Default Workspace's own key failing), so also alert on the `cmek_key_*` Messages API errors and periodically catch up on missed events.
- Admins can also manage endpoints for these events in the Console (**Webhooks** page, **Organization** tab).
- If your Default Workspace uses CMEK, endpoint `name`, `description` and signing secret are encrypted with that key; while the key is unusable, deliveries and most endpoint requests fail (usually `500`) and undeliverable events are dropped.

### Customer-owned storage events (Nov 23, 2026)

For buckets you use as [customer-owned storage](https://platform.claude.com/docs/en/manage-claude/enterprise-frontier-safeguards/customer-owned-storage) with [Enterprise Frontier Safeguards](./enterprise-frontier-safeguards.md) (the Admin API calls such a bucket External Storage):

| Event                        | Trigger                                                                        |
| ---------------------------- | ------------------------------------------------------------------------------ |
| `external_storage.failed`    | A bucket fails Anthropic's daily check                                         |
| `external_storage.recovered` | After `external_storage.failed`, the bucket passes a check again               |

- `data.id` names the bucket (`estrg_` prefix); the event doesn't say why it failed or which workspaces use it. Only the daily check triggers these; there's no test event. Anthropic usually also emails members whose role lets them manage encryption keys (such as `admin`).
- The check covers buckets used for Sealed Safety Data and buckets in `draining` status. Don't rely on these events for a bucket that receives only Transcripts and Safety Cases.
- Timing: `failed` usually about 15 minutes after the failing check (not re-sent while the bucket keeps failing); `recovered` usually within minutes of the next passing check. Because the check is daily, an event can arrive a day or more after the change.
- After returning `2xx`, get the bucket with `GET /v1/organizations/external_storage/{external_storage_id}` (Admin API key or `org:admin` token, beta header `efs-2026-10-01`). If `status.healthy` is `false`, tell your Anthropic account team at once (Sealed Safety Data that doesn't reach the bucket might be lost), fix the bucket, and check again about a day after `status.last_checked_at`. If it is `true` after a failure, tell the account team it works again.
- Find affected workspaces by listing workspaces with `include_default=true` and matching `external_storage_id` under `inference_data_privacy`.
- Events can be missed (failures between two checks, checks with no result, failures before you subscribed), so also watch for objects arriving in the bucket and catch up on missed events regularly.

| Task                    | Request                                                                    |
| ----------------------- | -------------------------------------------------------------------------- |
| List endpoints          | `GET /v1/organizations/webhooks`                                           |
| Create an endpoint      | `POST /v1/organizations/webhooks`                                          |
| Get one endpoint        | `GET /v1/organizations/webhooks/{webhook_endpoint_id}`                     |
| Update an endpoint      | `POST /v1/organizations/webhooks/{webhook_endpoint_id}`                    |
| Delete an endpoint      | `DELETE /v1/organizations/webhooks/{webhook_endpoint_id}`                  |
| Replace signing secret  | `POST /v1/organizations/webhooks/{webhook_endpoint_id}/regenerate_signing_secret` |

```python
endpoint = client.beta.organization.webhooks.create(
    url="https://example.com/anthropic-webhooks",
    name="Enforcement actions",
    enabled_events=[
        "user_profile.enforcement_action_opened",
        "user_profile.enforcement_action_resolved",
    ],
)
print(endpoint.id)
```

```typescript
const endpoint = await client.beta.organization.webhooks.create({
  url: "https://example.com/anthropic-webhooks",
  name: "Enforcement actions",
  enabled_events: [
    "user_profile.enforcement_action_opened",
    "user_profile.enforcement_action_resolved"
  ]
});
console.log(endpoint.id);
```

- Endpoint URL: HTTPS on port 443, public domain name (no IP address); two enabled endpoints can't share a URL. Up to 32 endpoints per organization (disabled ones count).
- `signing_secret` (`whsec_` prefix) is returned only on create and on secret regeneration. Regenerating invalidates the old secret at once.
- Deliveries follow [Standard Webhooks](https://www.standardwebhooks.com/) (`webhook-id`, `webhook-timestamp`, `webhook-signature`). Verify the signature, return `2xx` within 5 seconds, and deduplicate on the event `id`. Failed deliveries are retried a few times over a few minutes, then dropped.
- Anthropic disables an endpoint that returns a `3xx`, resolves to a non-public IP, or keeps failing; send `"state": "enabled"` to turn it back on. In an update, `enabled_events` replaces the whole list (an empty list keeps the old one).
- Lists return 20 endpoints by default (`limit` up to 100); page with `after_id` = `last_id` while `has_more` is `true`.

## Related

- [Messages API](./messages-api.md)
- [Token Counting](./token-counting.md)
- [User profiles (official)](https://platform.claude.com/docs/en/manage-claude/user-profiles)
- [Organization webhooks (official)](https://platform.claude.com/docs/en/manage-claude/organization-webhooks)
- [Linked billing](./linked-billing.md)
