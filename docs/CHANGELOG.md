# Knowledge Base Changelog

## 2026-12-07 — Incremental Update

Sources:

- https://platform.claude.com/docs/en/release-notes/overview.md (new entries: Nov 30, Dec 1, Dec 3 and Dec 4, 2026; the Nov 30 entry was published after the 2026-11-30 run)
- https://platform.claude.com/docs/en/about-claude/models/overview.md (redirects to https://platform.claude.com/docs/en/models/overview.md)
- https://platform.claude.com/docs/en/about-claude/model-deprecations.md
- https://platform.claude.com/docs/en/about-claude/pricing.md
- https://platform.claude.com/docs/en/models/sonnet-5-5/migration-guide.md
- https://platform.claude.com/docs/en/build-with-claude/fast-mode.md
- https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback.md
- https://platform.claude.com/docs/en/managed-agents/agent-setup.md
- https://platform.claude.com/docs/en/managed-agents/migration.md
- https://platform.claude.com/docs/en/managed-agents/amazon-bedrock.md
- https://platform.claude.com/docs/en/build-with-claude/prompt-caching.md
- https://platform.claude.com/docs/en/build-with-claude/structured-outputs.md
- https://platform.claude.com/docs/en/build-with-claude/message-threads.md
- https://platform.claude.com/docs/en/agents-and-tools/tool-use/programmatic-tool-calling.md
- https://platform.claude.com/docs/en/manage-claude/analytics-api.md
- https://platform.claude.com/docs/en/manage-claude/compliance-api.md
- https://platform.claude.com/docs/en/manage-claude/compliance-content-data.md
- https://platform.claude.com/docs/en/manage-claude/compliance-sessions.md
- https://platform.claude.com/docs/en/manage-claude/inference-hooks.md
- https://platform.claude.com/docs/en/manage-claude/inference-hooks-file-checks.md
- https://platform.claude.com/docs/en/manage-claude/inference-hooks-configuration.md
- https://platform.claude.com/docs/en/manage-claude/inference-hooks-endpoint.md
- https://platform.claude.com/docs/en/cli-sdks-libraries/sdks/terraform.md
- https://platform.claude.com/docs/en/cli-sdks-libraries/sdks/terraform/authentication.md
- https://platform.claude.com/docs/en/cli-sdks-libraries/sdks/terraform/behavior.md
- https://platform.claude.com/docs/en/cli-sdks-libraries/overview.md
- https://github.com/anthropics/anthropic-sdk-python/releases and https://github.com/anthropics/anthropic-sdk-typescript/releases: **could not fetch** (HTTP 403 from this environment's network proxy; tenth run in a row). Left for the next scheduled run.

### Changes

- **Claude Sonnet 4.5 retired (Nov 30, 2026)** — `claude-sonnet-4-5-20250929` and `claude-sonnet-4-5` now return an error on the Claude API; replacement `claude-sonnet-5-5`. The deprecations page lists it as "Retired"; the models overview says "retired, except on Amazon Bedrock (bedrock-runtime)". Moved from the legacy table to the retired table in `MODELS.md`; removed from the model lists on the prompt caching (cache minimums), structured outputs, message threads and programmatic tool calling pages, matching the official pages; `QUICK-REFERENCE.md`, `migrations.md` and the `README.md` model block updated. (Resolves the open question from the 2026-11-30 run.)
- **Fast mode removed for Claude Opus 4.8 (Nov 30, 2026)** — `claude-opus-4-8` with `speed: "fast"` now returns an error; the model itself stays Active. Remove `speed` to stay on Opus 4.8, or move to `claude-opus-5-5` with `speed: "fast"`. Managed Agents: update each agent that sets `speed: "fast"` on Opus 4.8 (creates a new agent version). Check fast mode fallback entries that point at Opus 4.8. Updated `fast-mode.md` (status, notes, pricing table: the pricing page now lists only Opus 5 at $10 / $50), `MODELS.md` and `managed-agents.md`.
- **Claude Enterprise Analytics API: new projects experience (Nov 30, 2026, beta)** — `GET /v1/organizations/analytics/projects`; the classic project endpoint reports classic projects only. New section in `usage-cost-analytics-api.md`.
- **Compliance API: new projects experience (Nov 30, 2026, beta)** — `is_coordinated: true`, `chan_` IDs, remote sessions with `product_surface: "claude_projects"`, new `project_ids[]` filter on the remote session list. New section in `compliance-api.md` (also corrected the `product_surface` values for remote sessions).
- **Claude Managed Agents on Amazon Bedrock (Dec 1, 2026, beta)** — operated and billed by AWS, access through AWS IAM; `AnthropicBedrock` client; agents, sessions and memory stores only; different default permission policies. New section in `managed-agents.md`.
- **Terraform provider (Dec 3, 2026, beta)** — `anthropics/anthropic` on the Terraform Registry; organization and Managed Agents resources; Claude Platform on AWS, Claude Models on Google Cloud (Anthropic managed) and Managed Agents on Amazon Bedrock. New file `terraform-provider.md`, added to the index in `README.md`.
- **Inference hooks file checks (Dec 4, 2026, beta)** — Claude Enterprise organizations can have their AI security server allow or deny some files that members upload on claude.ai before they are stored; file frames, MIP sensitivity labels, settings and coverage. New section in `inference-hooks.md`.
- **SDK versions** — the SDK overview page now lists Python 2.17.0 and TypeScript 1.17.0 (was 2.14.0 / 1.14.0). Version line in `README.md` updated. Per-release details not verified (changelogs blocked).
- **Models overview diff** — apart from Sonnet 4.5's retirement, no mismatches: IDs, prices, context, max output, default effort, knowledge cutoffs and retirement dates match `MODELS.md`. While checking model lists, `structured-outputs.md` was also missing `claude-fable-5-2` / `claude-mythos-5-2` and `programmatic-tool-calling.md` was missing several models and a platform; both now match the official pages.

Not verified this run: SDK changelogs (fetch blocked); AWS's documentation for Managed Agents on Amazon Bedrock (request shapes, `execution_identity` values; not fetched); Terraform Registry per-resource arguments (not fetched).

### Files Modified

| File                           | Change                                                                          |
| ------------------------------ | ------------------------------------------------------------------------------- |
| `terraform-provider.md`        | New: Terraform provider (beta)                                                  |
| `MODELS.md`                    | Sonnet 4.5 retired; Opus 4.8 fast mode removed; cache minimum row               |
| `fast-mode.md`                 | Opus 4.8 fast mode removed (status, notes, pricing)                             |
| `managed-agents.md`            | Managed Agents on Amazon Bedrock; Opus 4.8 fast mode agent update               |
| `inference-hooks.md`           | File checks (beta)                                                              |
| `compliance-api.md`            | New projects experience; `project_ids[]` filter; `product_surface` values       |
| `usage-cost-analytics-api.md`  | `/v1/organizations/analytics/projects`                                          |
| `prompt-caching.md`            | Sonnet 4.5 removed from cache minimums                                          |
| `structured-outputs.md`        | Supported model list synced                                                     |
| `message-threads.md`           | Supported model range updated                                                   |
| `programmatic-tool-calling.md` | Supported model list and platforms synced                                       |
| `migrations.md`                | Sonnet 4.5 retired                                                              |
| `QUICK-REFERENCE.md`           | Sonnet 4.5 moved to retired                                                     |
| `README.md`                    | SDK versions, index rows and dates, Terraform row, model ID block               |
| `CHANGELOG.md`                 | This entry                                                                      |

## 2026-11-30 — Incremental Update

Sources:

- https://platform.claude.com/docs/en/release-notes/overview.md (new entries: Nov 20 and Nov 23, 2026)
- https://platform.claude.com/docs/en/about-claude/models/overview.md (redirects to https://platform.claude.com/docs/en/models/overview.md)
- https://platform.claude.com/docs/en/about-claude/model-deprecations.md
- https://platform.claude.com/docs/en/about-claude/pricing.md
- https://platform.claude.com/docs/en/models/opus-5-5/migration-guide.md
- https://platform.claude.com/docs/en/manage-claude/enterprise-frontier-safeguards/overview.md
- https://platform.claude.com/docs/en/manage-claude/enterprise-frontier-safeguards/setup-console.md
- https://platform.claude.com/docs/en/manage-claude/enterprise-frontier-safeguards/customer-owned-storage.md
- https://platform.claude.com/docs/en/manage-claude/api-and-data-retention.md
- https://platform.claude.com/docs/en/manage-claude/organization-webhooks.md
- https://platform.claude.com/docs/en/manage-claude/analytics-api.md
- https://platform.claude.com/docs/en/cli-sdks-libraries/overview.md
- https://github.com/anthropics/anthropic-sdk-python/releases and https://github.com/anthropics/anthropic-sdk-typescript/releases: **could not fetch** (HTTP 403 from this environment's network proxy, also via api.github.com; ninth run in a row). Left for the next scheduled run.

### Changes

- **Claude Opus 4.5 deprecated (Nov 23, 2026)** — `claude-opus-4-5-20251101` (and `claude-opus-4-5`) retires on the Claude API on **Jan 22, 2027**; replacement `claude-opus-5-5`. The deprecations page lists it as "Deprecated" (deprecated Nov 23, 2026). `MODELS.md` showed "not sooner than Nov 24, 2026" and "Active"; updated the legacy row, the note and the quick-reference lists. Specs and prices unchanged (200K context, 64K max output, $5 / $25).
- **Enterprise Frontier Safeguards (Nov 23, 2026, beta)** — ZDR for eligible organizations using Covered Models (Fable / Mythos), with Sealed Safety Data in a bucket in your own cloud account; on Claude Platform, Claude Platform on AWS and Claude Models on Google Cloud (Anthropic managed). New file `enterprise-frontier-safeguards.md`; Fable 5.2 data retention note in `MODELS.md` now mentions EFS ZDR; beta header `efs-2026-10-01` (Admin API `external_storage` requests, from the organization webhooks page) added to `README.md`.
- **Customer-owned storage webhook events (Nov 23, 2026, beta)** — `external_storage.failed` / `external_storage.recovered` for organization webhooks. New subsection in `user-profiles.md`.
- **Claude Enterprise Analytics API counting changes (Nov 20 and Nov 23, 2026)** — new Chat and Cowork unified session rule (gradual rollout) and fixes for web search, connector user and project activity undercounts (project fix live Nov 24). New table in `usage-cost-analytics-api.md`.
- **SDK versions** — the SDK overview page now lists Python 2.14.0 and TypeScript 1.14.0 (was 2.12.0 / 1.12.0). Version line in `README.md` updated. Per-release details not verified (changelogs blocked).
- **Models overview diff** — apart from Opus 4.5's status, no mismatches: IDs, prices, context, max output, default effort, knowledge cutoffs and retirement dates match `MODELS.md`. Claude Sonnet 4.5's retirement date is today (Nov 30, 2026); on this run the deprecations page still listed it as "Deprecated" and the models overview still lists it, so it stays in the legacy table. The next run should check whether it has moved to "Retired".

Not verified this run: SDK changelogs (fetch blocked); EFS on Amazon Bedrock, bucket setup details and the EFS FAQ (not fetched; linked from `enterprise-frontier-safeguards.md`).

### Files Modified

| File                                | Change                                                                         |
| ----------------------------------- | ------------------------------------------------------------------------------ |
| `enterprise-frontier-safeguards.md` | New: Enterprise Frontier Safeguards (beta)                                     |
| `MODELS.md`                         | Opus 4.5 deprecation (retires Jan 22, 2027); Sonnet 4.5 status note; EFS note  |
| `QUICK-REFERENCE.md`                | Opus 4.5 marked deprecated                                                     |
| `structured-outputs.md`             | Opus 4.5 marked deprecated in the supported-model list                         |
| `user-profiles.md`                  | `external_storage.*` webhook events                                            |
| `usage-cost-analytics-api.md`       | Claude Enterprise Analytics API counting changes                              |
| `README.md`                         | SDK versions, index rows and dates, model ID comment, EFS beta header row      |
| `CHANGELOG.md`                      | This entry                                                                     |

## 2026-11-23 — Incremental Update

Sources:

- https://platform.claude.com/docs/en/release-notes/overview.md (new entries: Nov 16 (two entries) and Nov 17, 2026)
- https://platform.claude.com/docs/en/about-claude/models/overview.md (redirects to https://platform.claude.com/docs/en/models/overview.md)
- https://platform.claude.com/docs/en/about-claude/model-deprecations.md
- https://platform.claude.com/docs/en/about-claude/pricing.md
- https://platform.claude.com/docs/en/manage-claude/oauth-apps/organization-billing-connections.md
- https://platform.claude.com/docs/en/manage-claude/user-profiles.md
- https://platform.claude.com/docs/en/manage-claude/organization-webhooks.md
- https://platform.claude.com/docs/en/build-with-claude/text-watermark.md
- https://support.claude.com/en/articles/16266773-how-claude-marks-ai-generated-content (linked from the Nov 16 release note)
- https://platform.claude.com/docs/en/cli-sdks-libraries/overview.md
- https://github.com/anthropics/anthropic-sdk-python/releases and https://github.com/anthropics/anthropic-sdk-typescript/releases: **could not fetch** (HTTP 403 from this environment's network proxy; eighth run in a row). Left for the next scheduled run.

### Changes

- **Linked billing (Nov 17, 2026, beta)** — customers link their own Claude Platform organization to your OAuth app, and you set `billing_policy: {type: "billing_policy", bill_to: "user_profile" | "self"}` on each `/v1/messages` or `/v1/chat/completions` request to choose who pays. Beta header `user-profiles-billing-2026-10-01`, plus the `anthropic-user-profile-id` header. Only for customers whose organization pays Anthropic directly; not on Message Batches; billable code execution features return 400 when billing the customer. Customers can set a spend cap for your app or unlink it in the Console. New file `linked-billing.md` (setup, linking flow, Python / TypeScript examples, expected errors, spend caps); beta header row in `README.md`; `user-profiles.md` no longer says profiles aren't billable.
- **Text watermark on Opus 4.6, Opus 4.5, Sonnet 4.5 and Haiku 4.5 (Nov 16, 2026)** — non-default `temperature`, `top_p` or `top_k` might drop the watermark on these models. The Help Center table also now lists Fable 5.2 / Mythos 5.2 (resolving last run's open question) and Opus 3 (model access on request; first-party only). Updated the Content Watermarking row and note in `MODELS.md` (Haiku 4.5 and Opus 4.6 were ❌ (C2PA only)).
- **Encryption key events for organization webhooks (Nov 16, 2026, beta)** — `external_key.failed` and `external_key.recovered` for customer-managed encryption keys. Also: organizations that can use CMEK have organization webhooks without requesting access. New subsection in `user-profiles.md`.
- **SDK versions** — the SDK overview page now lists Python 2.12.0 and TypeScript 1.12.0 (was 2.8.0 / 1.8.0). Version line in `README.md` updated. Per-release details not verified (changelogs blocked).
- **Models overview diff** — no mismatches: IDs, prices, context, max output, default effort, knowledge cutoffs, retirement dates and the legacy list match `MODELS.md`. Deprecations page unchanged (`claude-opus-4-5-20251101` Active, not sooner than Nov 24, 2026; `claude-sonnet-4-5-20250929` retires Nov 30, 2026).

Not verified this run: SDK changelogs (fetch blocked); PDF input on Fable 5.2 / Mythos 5.2; the Linked billing page's per-connection OAuth token flow is summarized only (see the official page).

### Files Modified

| File                | Change                                                                          |
| ------------------- | ------------------------------------------------------------------------------- |
| `linked-billing.md` | New: Linked billing (beta)                                                      |
| `user-profiles.md`  | Encryption key webhook events, webhook access rule, Linked billing link         |
| `MODELS.md`         | Watermark row and note (Opus 4.6 / 4.5, Sonnet 4.5, Haiku 4.5, Fable 5.2)       |
| `README.md`         | SDK versions, index rows and dates, Linked billing beta header row              |
| `CHANGELOG.md`      | This entry                                                                      |

## 2026-11-16 — Incremental Update

Sources:

- https://platform.claude.com/docs/en/release-notes/overview.md (new entries: Nov 9 and Nov 12, 2026; also the Nov 5 Security posture entry, which the 2026-11-09 run did not cover)
- https://platform.claude.com/docs/en/about-claude/models/overview.md (redirects to https://platform.claude.com/docs/en/models/overview.md)
- https://platform.claude.com/docs/en/about-claude/model-deprecations.md
- https://platform.claude.com/docs/en/about-claude/pricing.md
- https://platform.claude.com/docs/en/models/fable-5-2/overview.md
- https://platform.claude.com/docs/en/models/fable-5-2/whats-new-fable-5-2.md
- https://platform.claude.com/docs/en/models/fable-5-2/migration-guide.md
- https://platform.claude.com/docs/en/models/mythos-5-2/overview.md
- https://platform.claude.com/docs/en/models/fable-5-1/overview.md
- https://platform.claude.com/docs/en/build-with-claude/fast-mode.md
- https://platform.claude.com/docs/en/build-with-claude/prompt-caching.md
- https://platform.claude.com/docs/en/build-with-claude/preserved-thinking.md
- https://platform.claude.com/docs/en/build-with-claude/text-watermark.md
- https://platform.claude.com/docs/en/agents-and-tools/tool-use/advisor-tool.md
- https://platform.claude.com/docs/en/managed-agents/dreams.md
- https://platform.claude.com/docs/en/managed-agents/self-hosted.md
- https://platform.claude.com/docs/en/manage-claude/api-and-data-retention.md
- https://platform.claude.com/docs/en/manage-claude/compliance-security-posture/overview.md
- https://platform.claude.com/docs/en/cli-sdks-libraries/overview.md
- https://github.com/anthropics/anthropic-sdk-python/releases and https://github.com/anthropics/anthropic-sdk-typescript/releases: **could not fetch** (HTTP 403 from this environment's network proxy; seventh run in a row). Left for the next scheduled run.

### Changes

- **Claude Fable 5.2 and Claude Mythos 5.2 (Nov 9, 2026, new models)** — `claude-fable-5-2` / `claude-mythos-5-2` (Mythos for verified organizations only). 1M context, 128k max output, always-on adaptive thinking, default effort `high`, knowledge cutoff Jun 2026. **$8 / $40 per MTok** (Fable 5.1 / Mythos 5.1: $10 / $50); cache writes $10 (5m) / $16 (1h), cache reads $0.20 (0.025x); Batch $4 / $20. Retirement not sooner than Nov 9, 2027. Bedrock IDs `global.anthropic.claude-fable-5-2` / `us.anthropic.claude-fable-5-2` (and the Mythos equivalents) on `bedrock-runtime` only. Breaking vs. Fable 5.1: prefix check enforced on every account; only Fable 5.2 / Mythos 5.2 read their thinking blocks; `computer_20251124` returns 400 except on Bedrock; advisor tool needs a Fable 5.2 / Mythos 5.2 advisor for those executors. 30-day data retention required; account-bound thinking blocks; Dreams supports Fable 5.2. New section in `MODELS.md`; `QUICK-REFERENCE.md`, `README.md`, `migrations.md`, `prompt-caching.md` updated.
- **Claude Fable 5.1 now legacy** — the models overview's "Latest models" table shows Fable 5.2 in its place; the Fable 5.1 page says "Legacy" and the deprecations page still lists `claude-fable-5-1` as Active, not sooner than Sep 1, 2027. Moved to the legacy table in `MODELS.md` (not removed).
- **Fast mode for Fable 5.2 / Mythos 5.2 (Nov 9, 2026)** — `speed: "fast"`, no beta header, $16 / $80 per MTok. The release note says Claude API; the fast mode page also lists Claude Models on Google Cloud (Anthropic managed and Google managed) and Microsoft Foundry deployments hosted on Anthropic (`claude-fable-5-2-fast`, `claude-mythos-5-2-fast`). Fast mode isn't listed for Fable 5.2 in Managed Agents. Updated `fast-mode.md` (status table, pricing, Foundry `-fast` IDs) and the fast mode beta header row in `README.md`.
- **Self-hosted Claude Managed Agents (Nov 12, 2026)** — run the whole Managed Agents service (server `cma-server`, PostgreSQL 16+, workers, console, admin CLI) on your own infrastructure, with Anthropic or another inference provider. Access through your account team. New section in `managed-agents.md`.
- **Compliance API Security posture (Nov 5, 2026, beta; missed last run)** — Activity Feed records attestation changes on the claude.ai Security posture page; `GET /v1/compliance/organizations/{organization_id}/security_posture` returns current results. Claude Enterprise only. New section in `compliance-api.md`.
- **SDK versions** — the SDK overview page now lists Python 2.8.0 and TypeScript 1.8.0 (was 2.6.0 / 1.6.0). Version line in `README.md` updated. Per-release details not verified (changelogs blocked).
- **Models overview diff** — apart from Fable 5.2 / Mythos 5.2 and Fable 5.1 moving to legacy, IDs, prices, context, max output, default effort, knowledge cutoffs, retirement dates and the legacy list match `MODELS.md`. Deprecations page otherwise unchanged (`claude-opus-4-5-20251101` Active, not sooner than Nov 24, 2026; `claude-sonnet-4-5-20250929` retires Nov 30, 2026).

Not verified this run: SDK changelogs (fetch blocked); whether Fable 5.2 / Mythos 5.2 carry the text watermark (the text watermark page points to a Help Center list that wasn't re-checked) and PDF input on these models, so `MODELS.md` adds a note instead of a capabilities column; the "Prompting Claude Fable 5.2" page wasn't fetched.

### Files Modified

| File                 | Change                                                                                       |
| -------------------- | -------------------------------------------------------------------------------------------- |
| `MODELS.md`          | Fable 5.2 / Mythos 5.2 section, current/legacy tables, retirement, cutoffs, effort, caching  |
| `fast-mode.md`       | Fable 5.2 / Mythos 5.2 status, platforms, Foundry `-fast` IDs, pricing                       |
| `managed-agents.md`  | Self-hosted Claude Managed Agents                                                            |
| `compliance-api.md`  | Security posture (beta)                                                                      |
| `prompt-caching.md`  | Fable 5.2 / Mythos 5.2 cache pricing and minimum                                             |
| `migrations.md`      | Fable 5.1 → Fable 5.2                                                                        |
| `QUICK-REFERENCE.md` | Current model IDs                                                                            |
| `README.md`          | SDK versions, model ID list, index descriptions and dates, fast mode header row             |
| `CHANGELOG.md`       | This entry                                                                                   |

## 2026-11-09 — Incremental Update

Sources:

- https://platform.claude.com/docs/en/release-notes/overview.md (new entries: Nov 2, Nov 3 and Nov 5 (two entries), 2026)
- https://platform.claude.com/docs/en/about-claude/models/overview.md (redirects to https://platform.claude.com/docs/en/models/overview.md)
- https://platform.claude.com/docs/en/about-claude/model-deprecations.md
- https://platform.claude.com/docs/en/about-claude/pricing.md
- https://platform.claude.com/docs/en/build-with-claude/message-threads.md
- https://platform.claude.com/docs/en/build-with-claude/text-watermark.md
- https://support.claude.com/en/articles/16266773-how-claude-marks-ai-generated-content (linked from the Nov 3 release note)
- https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback.md
- https://platform.claude.com/docs/en/manage-claude/ip-allowlist.md
- https://platform.claude.com/docs/en/manage-claude/user-management.md
- https://platform.claude.com/docs/en/cli-sdks-libraries/overview.md
- https://github.com/anthropics/anthropic-sdk-python/releases and https://github.com/anthropics/anthropic-sdk-typescript/releases: **could not fetch** (HTTP 403 from this environment's network proxy; sixth run in a row). Left for the next scheduled run.

### Changes

- **Message threads (Nov 2, 2026, beta)** — `thread: {type: "create"}` / `{type: "continue", previous_message_id}` on `POST /v1/messages` with beta header `message-threads-2026-08-12`. The API keeps the conversation on the server, so later requests send only new messages. A thread expires 5 minutes after its last request and is deleted no more than 1 hour after its last use. Claude API, Claude Platform on AWS, Claude Models on Google Cloud (Anthropic managed), Microsoft Foundry. Not ZDR or HIPAA eligible. New `message-threads.md` (SDK thread helper, fixed/create-only fields, 4-breakpoint caching limit, errors, unsupported features); beta header row added to `README.md`.
- **Text watermark on Mythos 5, Opus 4.7 and Sonnet 4.6 (Nov 3, 2026)** — on Sonnet 4.6, a request with non-default `temperature`, `top_p` or `top_k` might not carry it. Updated the "Content Watermarking" row in `MODELS.md` from the Help Center model table the release note links to, plus a note.
- **IP allowlisting (Nov 5, 2026, beta)** — Claude Console and Claude Enterprise organizations; IPv4/IPv6 addresses or CIDR ranges, up to 1,000 per organization; blocked API requests get 403 `permission_error`. New `organization-security.md`.
- **Sign a member out everywhere (Nov 5, 2026, beta)** — `POST /v1/organizations/users/{user_id}/sign_out` for Claude Enterprise, beta header `admin-user-sign-out-2026-10-08`, `write:members` scope. In `organization-security.md`; beta header row added to `README.md`.
- **Correction: server-side fallback beta header** — `README.md` listed `server-side-fallback-2026-06-01`. The refusals and fallback page uses `server-side-fallback-2026-07-01`, which accepts both `"default"` and the explicit-list form; `2026-06-01` is still accepted but only for the explicit-list form. Row updated (the old value is kept as a note).
- **Correction: watermark coverage** — `MODELS.md` showed ❌ for Fable 5 / Mythos 5, Opus 5, Sonnet 5, Opus 4.8 and Opus 4.7 and `?` for Opus 5.5, Sonnet 5.5 and Haiku 5.5. The Help Center table shows text watermarks on all of them; Opus 4.6, Opus 4.5, Sonnet 4.5 and Haiku 4.5 have C2PA file credentials only.
- **Models API `capabilities.thinking.types.between_tools` (Oct 15, 2026)** — missing from the `MODELS.md` Models API fields table; added.
- **SDK versions** — the SDK overview page now lists Python 2.6.0 and TypeScript 1.6.0 (was 2.3.0 / 1.3.0). Version line in `README.md` updated. Per-release details not verified (changelogs blocked).
- **Models overview diff** — IDs, prices, context, max output, default effort, knowledge cutoffs, retirement dates, platform IDs and the legacy list all match `MODELS.md`. Deprecations page unchanged (`claude-haiku-4-5-20251001` still Active, "Not sooner than October 15, 2026"; `claude-sonnet-4-5-20250929` still retires Nov 30, 2026).

Not verified this run: SDK changelogs (fetch blocked). The Help Center watermark table is a support article, not a platform docs page; it says the Amazon Bedrock rollout for Mythos 5, Opus 4.7 and Sonnet 4.6 completes by Nov 10, 2026.

### Files Modified

| File                       | Change                                                                                  |
| -------------------------- | --------------------------------------------------------------------------------------- |
| `message-threads.md`       | New: message threads (beta)                                                             |
| `organization-security.md` | New: IP allowlisting (beta) and member sign-out everywhere (beta)                       |
| `MODELS.md`                | Watermark row and note (corrected); `thinking.types.between_tools` Models API field     |
| `README.md`                | SDK versions, index rows, new file rows, beta header rows, fallback header fix, dates   |
| `CHANGELOG.md`             | This entry                                                                              |

## 2026-11-02 — Incremental Update

Sources:

- https://platform.claude.com/docs/en/release-notes/overview.md (new entries: Oct 23, Oct 28, Oct 29 (two entries) and Oct 30, 2026)
- https://platform.claude.com/docs/en/about-claude/models/overview.md (redirects to https://platform.claude.com/docs/en/models/overview.md)
- https://platform.claude.com/docs/en/about-claude/model-deprecations.md
- https://platform.claude.com/docs/en/about-claude/pricing.md
- https://platform.claude.com/docs/en/build-with-claude/fast-mode.md
- https://platform.claude.com/docs/en/models/opus-5-5/migration-guide.md
- https://platform.claude.com/docs/en/api/overview.md
- https://platform.claude.com/docs/en/api/errors.md
- https://platform.claude.com/docs/en/build-with-claude/token-counting.md
- https://platform.claude.com/docs/en/build-with-claude/pdf-support.md
- https://platform.claude.com/docs/en/build-with-claude/files.md
- https://platform.claude.com/docs/en/manage-claude/usage-cost-analytics-api.md
- https://platform.claude.com/docs/en/manage-claude/usage-cost-api.md
- https://platform.claude.com/docs/en/manage-claude/analytics-api.md
- https://platform.claude.com/docs/en/manage-claude/admin-api.md
- https://platform.claude.com/docs/en/manage-claude/claude-tag-api.md
- https://platform.claude.com/docs/en/cli-sdks-libraries/overview.md
- https://github.com/anthropics/anthropic-sdk-python/releases and https://github.com/anthropics/anthropic-sdk-typescript/releases: **could not fetch** (HTTP 403 from this environment's network proxy, also via api.github.com; fifth run in a row). Left for the next scheduled run.

### Changes

- **Fast mode on Claude Opus 4.8 deprecated (Oct 30, 2026)** — removed on **Nov 30, 2026**; after that, `claude-opus-4-8` with `speed: "fast"` returns an error. `claude-opus-4-8` itself stays Active on the deprecations page. Migrate fast mode traffic to `claude-opus-5-5`. Updated `fast-mode.md` (status table, warning with migration notes) and `MODELS.md` (legacy notes).
- **Usage and Cost Analytics API (Oct 29, 2026, beta)** — `GET /v1/organizations/analytics/usage` and `/v1/organizations/analytics/cost`, beta header `analytics-usage-cost-2026-08-24`, for Claude Console and Claude Enterprise organizations; filter and group by model, workspace, API key, actor and more. New `usage-cost-analytics-api.md`; beta header row added to `README.md`.
- **Usage and Cost API and Enterprise usage/cost reports now legacy (Oct 29, 2026)** — `/v1/organizations/usage_report/messages`, `/v1/organizations/cost_report`, and the Claude Enterprise Analytics API `usage_report`, `cost_report`, `user_usage_report`, `user_cost_report` endpoints. All remain supported. Migration tables in `usage-cost-analytics-api.md`.
- **Maximum request size raised to 128 MB (Oct 28, 2026)** for the Messages API and the Token Counting API on the first-party Claude API (was 32 MB). Batches 256 MB, Files 500 MB, Sessions/Agents/Environments 32 MB; partner platforms lower. New "Request Size Limits" section and 413 `request_too_large` row in `rate-limits-errors.md`; notes in `messages-api.md`, `token-counting.md`, `pdf-support.md`.
- **Claude Tag API date (Oct 23, 2026)** — the release notes now list the Claude Tag API launch under Oct 23, not Oct 20 as recorded in the 2026-10-26 entry. Content is unchanged on the official page. `claude-tag-api.md` and the `README.md` index row now say Oct 23.
- **Corrections found while checking linked pages:** `files-api.md` said the maximum file size was 32 MB; the Files page says **500 MB per file** and 1 TB per organization. `pdf-support.md` said "Max PDF size 32 MB" and "100 pages"; the PDF page says 128 MB per request and 600 pages (100 when the context window is under 1M tokens).
- **Models overview diff** — IDs, prices, context, max output, default effort, knowledge cutoffs, retirement dates, platform IDs and the legacy list all match `MODELS.md`. Deprecations page unchanged (`claude-haiku-4-5-20251001` still Active, "Not sooner than October 15, 2026"; `claude-sonnet-4-5-20250929` still retires Nov 30, 2026).

Not verified this run: SDK changelogs (fetch blocked). The SDK overview page still lists Python 2.3.0 and TypeScript 1.3.0, so the version line in `README.md` is unchanged. The `fast-mode.md` line about platforms without fast mode (from the 2026-10-19 run) is still not restated on the official page.

### Files Modified

| File                          | Change                                                                                    |
| ----------------------------- | ----------------------------------------------------------------------------------------- |
| `usage-cost-analytics-api.md` | New: Usage and Cost Analytics API (beta), legacy APIs, migration tables                   |
| `fast-mode.md`                | Opus 4.8 fast mode deprecation (removed Nov 30, 2026)                                     |
| `MODELS.md`                   | Opus 4.8 fast mode deprecation note                                                       |
| `rate-limits-errors.md`       | Request size limits section; 413 `request_too_large`                                      |
| `messages-api.md`             | 128 MB request size note                                                                  |
| `token-counting.md`           | 128 MB request size note                                                                  |
| `pdf-support.md`              | Limits table corrected (128 MB request, 600 pages)                                        |
| `files-api.md`                | File size limit corrected (500 MB), 1 TB storage                                          |
| `claude-tag-api.md`           | Launch date Oct 20 → Oct 23                                                               |
| `README.md`                   | Index rows, new file row, beta header rows, last-updated dates                            |
| `CHANGELOG.md`                | This entry                                                                                |

## 2026-10-26 — Incremental Update

Sources:

- https://platform.claude.com/docs/en/release-notes/overview.md (new entries: Oct 20 (two entries), Oct 21 and Oct 22, 2026)
- https://platform.claude.com/docs/en/models/overview.md
- https://platform.claude.com/docs/en/about-claude/model-deprecations.md
- https://platform.claude.com/docs/en/about-claude/pricing.md
- https://platform.claude.com/docs/en/api/migration-2026-10-21.md
- https://platform.claude.com/docs/en/api/versioning.md
- https://platform.claude.com/docs/en/cli-sdks-libraries/overview.md
- https://platform.claude.com/docs/en/manage-claude/user-profiles.md
- https://platform.claude.com/docs/en/manage-claude/organization-webhooks.md
- https://platform.claude.com/docs/en/manage-claude/claude-tag-api.md
- https://platform.claude.com/docs/en/manage-claude/inference-hooks.md
- https://platform.claude.com/docs/en/build-with-claude/claude-models-on-google-cloud/anthropic-managed.md
- https://platform.claude.com/docs/en/build-with-claude/fast-mode.md
- https://platform.claude.com/docs/en/agents-and-tools/tool-use/web-fetch-tool.md
- https://platform.claude.com/docs/en/agents-and-tools/tool-use/server-tools.md
- https://platform.claude.com/docs/en/managed-agents/tools-web-restrictions.md
- https://platform.claude.com/docs/en/managed-agents/tools.md
- https://github.com/anthropics/anthropic-sdk-python/releases and https://github.com/anthropics/anthropic-sdk-typescript/releases: **could not fetch** (HTTP 403 from this environment's network proxy, fourth run in a row). Left for the next scheduled run.

### Changes

- **API version `2026-10-21` (Oct 21, 2026, breaking)** — first new `anthropic-version` since `2023-06-01` (which still works). Messages API: `temperature`, `top_p` and `top_k` return 400 on every model; a `document` block directly in an `assistant` message returns 400; a `text` block with non-empty `citations` in a `user` message returns 400. Admin API and Claude Enterprise Analytics API responses drop old field names (`roles`, `group_id`, `name`, `group_type`, `workspace_id` on API keys, `actor.email`, `summaries`). New `api-version-2026-10-21.md`; notes in `messages-api.md`, `citations.md`, `token-counting.md`, `authentication.md`, `README.md`.
- **New SDK and CLI major versions (Oct 21, 2026, breaking)** — Python 2.0.0, TypeScript 1.0.0, C# 13.0.0, Go 2.0.0, Java 3.0.0, PHP 1.0.0, Ruby 2.0.0, `ant` CLI 2.0.0 send `2026-10-21` by default. SDK changes: `MessageParam` split by role, `betas` removed from non-beta Models methods, API key sent as `Authorization: Bearer`, one credential per client, TypeScript tool runner `compactionControl` and Text Completions removed. License changes from MIT to Apache 2.0. Latest on the SDK overview page: Python 2.3.0, TypeScript 1.3.0. Updated `sdks.md`, `authentication.md`.
- **User profiles enforcement status (Oct 21, 2026)** — `enforcement_status` and `enforcement_actions` on every profile response, plus the `enforcement_status[]` list filter. Requests with `user-profiles-2026-09-04` or an earlier beta value leave the fields out. New `user-profiles.md`.
- **Claude Models on Google Cloud (Anthropic managed) (Oct 22, 2026)** — the Claude API run by Anthropic, reached through a Google Cloud project, with Google Cloud IAM for access and Google Cloud Marketplace for billing. No API keys; `AnthropicGoogleCloud` SDK client (beta). Fast mode for Opus 5.5 is available there. Added to `authentication.md`, `MODELS.md` (platform table, retirement-commitment platforms), `fast-mode.md`, `managed-agents.md`, `sdks.md`. The models overview now calls Vertex AI "Claude Models on Google Cloud (Google managed)"; `MODELS.md` and `authentication.md` use the new name.
- **User profiles launched (Oct 20, 2026)** — non-beta `/v1/user_profiles` endpoints and `anthropic-user-profile-id` header; SDK and CLI support. `messages-api.md` and `token-counting.md` said a `user-profiles` beta header was required; the official page's examples send none, so that's fixed. New `user-profiles.md`; `README.md` beta-header row annotated.
- **Organization webhooks (Oct 20, 2026, beta)** — `/v1/organizations/webhooks` Admin API endpoints, `webhooks-2026-10-07` header, events `user_profile.enforcement_action_opened` / `user_profile.enforcement_action_resolved`, access on request. In `user-profiles.md`; beta header row added to `README.md`.
- **Claude Tag API (Oct 20, 2026, beta)** — `/v1/organizations/claude_tag/` endpoints for Slack channel and workspace settings and Access bundles, `experimental-claude-tag-2026-10-21` header, Claude Enterprise Admin API key with `read:claude_tag` / `write:claude_tag`. New `claude-tag-api.md`; beta header row added to `README.md`.
- **Inference hooks out of beta (Oct 20, 2026)** for Claude Enterprise organizations. New `inference-hooks.md` (wasn't covered before).
- **Organization web fetch setting (Oct 20, 2026)** — admins can turn web fetch off, or set allowed or blocked web fetch domains, on the Console **Capabilities** page; with it off, Messages requests with the web fetch tool return 400. Added to `web-search.md`.
- **Managed Agents follow organization web settings (Oct 20, 2026)** — `web_fetch` follows the organization's web fetch domain restrictions (redirect targets too); sessions follow **Allow web search** (since Oct 6) and the web search domain restrictions (since Oct 14). Added to `managed-agents.md`.
- **Models overview diff** — IDs, prices, context, max output, default effort, knowledge cutoffs, retirement dates and the legacy list all match `MODELS.md`. Only the platform rows changed (Google Cloud renamed and split into Google managed / Anthropic managed). `claude-haiku-4-5-20251001` is still Active on the deprecations page ("Not sooner than October 15, 2026", no deprecation date), so it stays listed as legacy.

Not verified this run: SDK changelogs (fetch blocked), so the per-release contents and dates of Python 2.1–2.3 / TypeScript 1.1–1.3 aren't recorded. The release-note bullet for `capabilities.thinking.types.between_tools` (Oct 15) was already in `MODELS.md`. `fast-mode.md` still lists Claude Platform on AWS and other partner platforms as not supported, from the 2026-10-19 run. The official page this run lists only the supported platforms and doesn't name these exclusions, so that line is marked as not re-checked. The other SDKs' and the CLI's own breaking changes (C#, Go, Java, PHP, Ruby, one-value enums) are only summarized; see the official migration guide.

### Files Modified

| File                        | Change                                                                                   |
| --------------------------- | ---------------------------------------------------------------------------------------- |
| `api-version-2026-10-21.md` | New: API version `2026-10-21` breaking changes and SDK/CLI upgrade guide                 |
| `user-profiles.md`          | New: user profiles, enforcement status, organization webhooks (beta)                     |
| `claude-tag-api.md`         | New: Claude Tag API (beta)                                                               |
| `inference-hooks.md`        | New: Inference hooks (out of beta)                                                       |
| `authentication.md`         | `anthropic-version` values, Bearer header and one-credential rule, Google Cloud (Anthropic managed) |
| `messages-api.md`           | Sampling parameters and content-block changes in `2026-10-21`; user profile header fix  |
| `citations.md`              | `citations` on user text blocks rejected in `2026-10-21`                                 |
| `token-counting.md`         | User profile header fix; `2026-10-21` note                                               |
| `sdks.md`                   | New majors, license, breaking-change summary, version history rows                       |
| `web-search.md`             | Organization web fetch setting; web fetch domain matching                                |
| `managed-agents.md`         | Organization web search / web fetch settings; Google Cloud (Anthropic managed)           |
| `fast-mode.md`              | Opus 5.5 on Google Cloud (Anthropic managed); Opus 4.6 400 note                          |
| `MODELS.md`                 | Google Cloud platform rows; retirement-commitment platforms                              |
| `README.md`                 | Index rows, beta header rows, version note, SDK versions, last-updated dates             |
| `CHANGELOG.md`              | This entry                                                                               |

## 2026-10-19 — Incremental Update

Sources:

- https://platform.claude.com/docs/en/release-notes/overview.md (new entries: Oct 14 and Oct 15, 2026)
- https://platform.claude.com/docs/en/models/overview.md (https://platform.claude.com/docs/en/about-claude/models/overview.md redirects here)
- https://platform.claude.com/docs/en/about-claude/model-deprecations.md
- https://platform.claude.com/docs/en/about-claude/pricing.md
- https://platform.claude.com/docs/en/build-with-claude/fast-mode.md
- https://platform.claude.com/docs/en/build-with-claude/claude-in-microsoft-foundry.md
- https://platform.claude.com/docs/en/manage-claude/opentelemetry.md
- https://platform.claude.com/docs/en/manage-claude/opentelemetry/sdk.md
- https://platform.claude.com/docs/en/manage-claude/opentelemetry/api.md
- https://platform.claude.com/docs/en/managed-agents/scheduled-deployments.md
- https://platform.claude.com/docs/en/build-with-claude/claude-platform-on-aws.md
- https://platform.claude.com/docs/en/manage-claude/compliance-org-data.md
- https://platform.claude.com/docs/en/manage-claude/compliance-api.md
- https://github.com/anthropics/anthropic-sdk-python/releases and https://github.com/anthropics/anthropic-sdk-typescript/releases: **could not fetch** (HTTP 403 from this environment's network proxy, same as the last two runs). SDK version history is unchanged; left for the next scheduled run.

### Changes

- **Fast mode out of research preview for Claude Opus 5.5 (Oct 15, 2026)** — no `fast-mode-2026-02-01` header or access request needed for `claude-opus-5-5` (requests that still send the header keep working). Default fast mode rate limit in the Start, Build and Scale tiers. Opus 5 and Opus 4.8 stay in research preview and still need the header. New `fast-mode.md`; `MODELS.md` Opus 5.5 note updated (it said "research preview, Claude API only"). Price unchanged ($8 / $40 per MTok).
- **Fast mode for Opus 5.5 on Microsoft Foundry (Oct 15, 2026)** — deployments hosted on Azure only, not those hosted on Anthropic. Documented in `fast-mode.md`. Fast mode is still not available on Claude Platform on AWS.
- **Compliance API user preferences (Oct 15, 2026, beta)** — `GET /v1/compliance/organizations/{org_uuid}/user_preferences` returns claude.ai **Instructions for Claude** and Cowork **Global instructions**; needs `read:compliance_user_data`. Added to `compliance-api.md`.
- **OpenTelemetry export (Oct 14, 2026, beta)** — SDK tracing (Python, TypeScript, C#, Go, Java, PHP, Ruby) and API telemetry destinations set up in the Console or Admin API (`telemetry-destinations-2026-08-11`). New `opentelemetry.md`.
- **Scheduled deployments on Claude Platform on AWS (Oct 14, 2026)** — `managed-agents.md` had no scheduled-deployments section, so one was added (cron schedule, per-run budget, deployment runs, pause/manual run, failure behavior) with the AWS `execution_identity` IAM role requirement.
- **Models overview diff** — IDs, prices, context, max output, default effort, knowledge cutoffs, retirement dates and the legacy list all match `MODELS.md`. No model changes.

Not verified this run: SDK changelogs (fetch blocked). The deprecations page still lists `claude-haiku-4-5-20251001` as Active with "Not sooner than October 15, 2026" and no deprecation date, so `MODELS.md` is unchanged; recheck next run. Foundry page (`claude-in-microsoft-foundry.md`) doesn't mention fast mode itself; the Foundry detail comes from the release note, the fast mode page and the pricing page. The existing "Deployments (v0.109.0+)" section in `managed-agents.md` was left as is; it was not re-checked against the official page this run.

### Files Modified

| File                | Change                                                                 |
| ------------------- | ---------------------------------------------------------------------- |
| `fast-mode.md`      | New: fast mode status, usage, pricing, rate limit headers, fallback    |
| `opentelemetry.md`  | New: OpenTelemetry export (SDK and API tracing)                        |
| `MODELS.md`         | Opus 5.5 fast mode note                                                |
| `compliance-api.md` | User preferences endpoint                                              |
| `managed-agents.md` | Scheduled deployments section, including Claude Platform on AWS        |
| `README.md`         | Index rows for new files, beta header rows, last-updated dates         |
| `CHANGELOG.md`      | This entry                                                             |

## 2026-10-12 — Incremental Update

Sources:

- https://platform.claude.com/docs/en/release-notes/overview.md (newest entry Oct 9, 2026; no entries after the 2026-10-10 update)
- https://platform.claude.com/docs/en/models/overview.md (https://platform.claude.com/docs/en/about-claude/models/overview.md redirects here)
- https://platform.claude.com/docs/en/about-claude/model-deprecations.md
- https://platform.claude.com/docs/en/about-claude/pricing.md
- https://platform.claude.com/docs/en/models/opus-5-5/overview.md
- https://platform.claude.com/docs/en/models/sonnet-5-5/overview.md
- https://platform.claude.com/docs/en/models/haiku-5-5/overview.md
- https://github.com/anthropics/anthropic-sdk-python/releases and https://github.com/anthropics/anthropic-sdk-typescript/releases: **could not fetch** (HTTP 403 from this environment's network proxy). Left for the next scheduled run.

### Changes

- **No new release notes** since the 2026-10-10 update (latest entry is Oct 9, 2026, already covered).
- **Correction: retired model replacements (no release note)** — `MODELS.md` listed `claude-sonnet-4-6` as the replacement for `claude-sonnet-4-20250514` and `claude-3-7-sonnet-20250219`. The deprecations page names `claude-sonnet-5-5` for both. Fixed.
- **Models overview diff** — IDs, prices, context, max output, default effort, knowledge cutoffs, retirement dates, platform IDs and the legacy list all match `MODELS.md`. Pricing page cache-read prices match `MODELS.md` and `prompt-caching.md`.

Not verified this run: SDK changelogs (fetch blocked). Content Watermarking and Server-Side Fallbacks for Opus 5.5, Content Watermarking for Sonnet 5.5, and PDF input, mid-conversation tool changes and Content Watermarking for Haiku 5.5 stay `?`: the Opus 5.5, Sonnet 5.5 and Haiku 5.5 overview pages don't mention them. Haiku 4.5's retirement commitment (not sooner than Oct 15, 2026) is still listed as Active with no deprecation notice; worth rechecking next run.

### Files Modified

| File        | Change                                                        |
| ----------- | ------------------------------------------------------------- |
| `MODELS.md` | Retired models table: Sonnet 4 / Sonnet 3.7 replacements corrected |
| `README.md` | Last-updated dates                                            |
| `CHANGELOG.md` | This entry                                                 |

## 2026-10-10 — Incremental Update

Sources:

- https://platform.claude.com/docs/en/release-notes/overview.md (new entries: Oct 1, Oct 5, Oct 6, Oct 7, Oct 8, Oct 9, 2026; plus the SDK item in the Sep 30 entry)
- https://platform.claude.com/docs/en/models/overview.md
- https://platform.claude.com/docs/en/about-claude/model-deprecations.md
- https://platform.claude.com/docs/en/about-claude/pricing.md
- https://platform.claude.com/docs/en/build-with-claude/prompt-caching.md
- https://platform.claude.com/docs/en/build-with-claude/structured-outputs.md
- https://platform.claude.com/docs/en/api/models/list.md
- https://platform.claude.com/docs/en/models/haiku-5-5/overview.md
- https://platform.claude.com/docs/en/models/haiku-5-5/whats-new-haiku-5-5.md
- https://platform.claude.com/docs/en/models/haiku-5-5/migration-guide.md
- https://platform.claude.com/docs/en/models/sonnet-5-5/overview.md
- https://platform.claude.com/docs/en/agents-and-tools/tool-use/browser-use-sdk.md
- https://platform.claude.com/docs/en/about-claude/api-credits-for-subscribers.md
- https://platform.claude.com/docs/en/managed-agents/multiagent-orchestration.md
- https://platform.claude.com/docs/en/managed-agents/workflow-runs.md
- https://platform.claude.com/docs/en/managed-agents/environments.md
- https://platform.claude.com/docs/en/managed-agents/tools-web-restrictions.md
- https://platform.claude.com/docs/en/managed-agents/tools.md
- https://platform.claude.com/docs/en/managed-agents/dreams.md
- https://platform.claude.com/docs/en/manage-claude/compliance-content-data.md
- https://platform.claude.com/docs/en/manage-claude/compliance-api.md
- https://github.com/anthropics/anthropic-sdk-python/releases and https://github.com/anthropics/anthropic-sdk-typescript/releases: **could not fetch** (HTTP 403 from this environment's network proxy). SDK versions were taken only from the Sep 30 release note (Python v1.10.0 / TypeScript v0.130.0). PyPI and npm list newer versions (`anthropic` 1.13.0, `@anthropic-ai/sdk` 0.133.0), but without the changelogs their contents are not documented; left for the next scheduled run.

### Changes

- **Claude Haiku 5.5 launched (Oct 7, 2026)** — `claude-haiku-5-5` (Bedrock `anthropic.claude-haiku-5-5`; same ID on Google Cloud, Foundry and Claude Platform on AWS). 1M context, 128k max output, adaptive thinking, default effort `medium`, knowledge cutoff Jun 2026, retirement not sooner than Oct 7, 2027. Prompt-length pricing: $0.10 / $0.50 per MTok up to 100,000 prompt tokens, $0.50 / $2.50 above (cache reads $0.01 / $0.05). Breaking for Haiku 4.5 code: `budget_tokens`, sampling parameters, prefill and `computer_20250124` return 400; thinking blocks bound to conversation and account; no structured outputs on Bedrock. Added to `MODELS.md` (current table, new section, capabilities column, cutoffs, effort, caching, Batch 300k, platform IDs), `migrations.md` (Haiku 4.5 → 5.5), README / QUICK-REFERENCE quick references, `computer-use.md`, `structured-outputs.md`.
- **Claude Haiku 4.5 moved to legacy (Oct 7, 2026)** — No longer in the overview's current lineup; listed under "Legacy models (still available)". Still Active on the deprecations page, retirement not sooner than Oct 15, 2026; no deprecation notice. Moved to the legacy tables, not removed.
- **Price cut: Sonnet 5.5 cache reads (Oct 7, 2026)** — $0.20 → $0.10 per MTok (0.05x base input). Other prices unchanged. Updated `MODELS.md`, `prompt-caching.md`, README.
- **Models API fields (Oct 1, Oct 5, Oct 6, 2026)** — `line` (Oct 1), `capabilities.thinking.types.disabled` (Oct 5), `capabilities.server_tools` (Oct 6). Documented in `MODELS.md` → "Listing Available Models".
- **Dreams supports Opus 5.5, Fable 5.1, Sonnet 5.5 (Oct 1, 2026)** — `managed-agents.md`.
- **Admin API out of beta in the SDKs (Sep 30, 2026, missed by the previous run)** — Python 1.10.0 / TypeScript 0.130.0 (and C#, Go, Java, PHP, Ruby, `ant` CLI) expose it under `client.organization`; `client.beta.organization` kept. `sdks.md`, README SDK versions.
- **SDK browser and computer toolset classes, beta (Oct 7, 2026)** — `BetaAbstractBrowserToolset20260801` / `BetaAbstractComputerToolset20260801`. New section with Python and TypeScript examples in `computer-use.md`; pointer in `sdks.md`.
- **API credits for Max and Team plans (Oct 7, 2026)** — `authentication.md`.
- **Managed Agents networking and `web_fetch` (Oct 7, 2026)** — `limited` networking's `allowed_hosts` now applies to `web_search` / `web_fetch` (`url_not_allowed`; 400 on session create/update when `allowed_domains` is outside `allowed_hosts`). `web_fetch` only fetches URLs already in the session (`url_not_in_prior_context`). `managed-agents.md`.
- **Compliance API (Oct 8, 2026)** — chat endpoints return unified Claude experience chats (beta); Claude Docs downloadable as Word files (beta). `compliance-api.md`.
- **Managed Agents dynamic workflows, beta (Oct 9, 2026)** — `multiagent_20261001` with `workflows: {type: "enabled"}`, `workflow_run.*` events, limits. New section with Python/TypeScript examples in `managed-agents.md`.
- **Correction: prompt caching minimums (no release note)** — `MODELS.md` and `prompt-caching.md` had wrong minimum cacheable lengths (e.g. Haiku 4.5 listed as 1,024; Opus 4.7 as 4,096; a generic "Sonnet 1,024 / Opus-Haiku 4,096" table). Replaced with the per-model list from the prompt caching page.
- **Correction: QUICK-REFERENCE model table (no release note)** — Was missing Opus 5.5 / Sonnet 5.5 and called the retired `claude-opus-4-1` "deprecated". Rewritten from the models overview.
- **Correction: structured outputs model list (no release note)** — Added `claude-opus-5-5`, `claude-sonnet-5-5`, `claude-haiku-5-5` from the structured outputs page, plus its Bedrock note.
- **Models overview diff** — Everything else (IDs, prices, context, max output, default effort, cutoffs, retirement dates, legacy list) matched `MODELS.md`.

Not verified this run: SDK changelogs (fetch blocked), so the SDK versions that first shipped the toolset classes and the new Models API fields are unknown. Content Watermarking and Server-Side Fallbacks for Opus 5.5, Content Watermarking for Sonnet 5.5, and PDF input, mid-conversation tool changes and Content Watermarking for Haiku 5.5 remain `?` in the capabilities table.

### Files Modified

| File                    | Change                                                                                                  |
| ----------------------- | ------------------------------------------------------------------------------------------------------- |
| `MODELS.md`             | Haiku 5.5 added, Haiku 4.5 to legacy; Sonnet 5.5 cache-read price; caching minimums fixed; Models API fields |
| `migrations.md`         | New Haiku 4.5 → Haiku 5.5 section                                                                       |
| `prompt-caching.md`     | Per-model minimums; Opus 5.5 / Sonnet 5.5 / Haiku 5.5 cache pricing                                     |
| `structured-outputs.md` | Supported model list and Bedrock note from the official page                                            |
| `computer-use.md`       | SDK toolset classes (beta); Haiku 5.5 availability                                                      |
| `sdks.md`               | Admin API out of beta (v1.10.0 / v0.130.0); toolset classes pointer; version history rows               |
| `managed-agents.md`     | Dynamic workflows; `allowed_hosts` for web tools; `web_fetch` prior-context rule; Dreams models         |
| `compliance-api.md`     | Unified-experience chats and Claude Docs downloads (beta)                                               |
| `authentication.md`     | API credits for Max and Team plans                                                                      |
| `QUICK-REFERENCE.md`    | Model table rewritten from the models overview                                                          |
| `README.md`             | Dates, SDK versions, quick reference, index descriptions                                                |
| `CHANGELOG.md`          | This entry                                                                                              |

---

## 2026-10-05 — Incremental Update

Sources:

- https://platform.claude.com/docs/en/release-notes/overview.md (one new entry: Sep 30, 2026)
- https://platform.claude.com/docs/en/about-claude/models/overview.md (redirects to https://platform.claude.com/docs/en/models/overview.md)
- https://platform.claude.com/docs/en/about-claude/model-deprecations.md
- https://platform.claude.com/docs/en/about-claude/pricing.md
- https://platform.claude.com/docs/en/models/sonnet-4-5/overview.md
- https://platform.claude.com/docs/en/models/opus-4-5/overview.md
- https://platform.claude.com/docs/en/models/sonnet-5-5/migration-guide.md
- https://github.com/anthropics/anthropic-sdk-python/releases and https://github.com/anthropics/anthropic-sdk-typescript/releases: **could not fetch** (HTTP 403 from this environment's network proxy, also via api.github.com). SDK versions not re-checked; left for the next scheduled run.

### Changes

- **Claude Sonnet 4.5 deprecated (Sep 30, 2026)** — `claude-sonnet-4-5-20250929` is now "Deprecated" on the deprecations page, retiring on the Claude API on **Nov 30, 2026**; recommended replacement `claude-sonnet-5-5`. Updated the legacy table and notes in `MODELS.md` (it previously showed "not sooner than Sep 29, 2026"), added a Sonnet 4.5 → Sonnet 5.5 section to `migrations.md` summarizing the official migration guide, and added a "Deprecated" group to the `README.md` quick reference. Sonnet 4.5 is no longer in the models overview's "Legacy models (still available)" list.
- **Correction: README quick reference (no release note)** — Claude Opus 4.5 (`claude-opus-4-5-20251101`) is in the models overview's legacy list and Active on the deprecations page (retirement not sooner than Nov 24, 2026) but was missing from the quick-reference block; added. `MODELS.md` already listed it.
- **Models overview** — Diffed the current-model table (IDs, aliases, platform IDs, pricing, context, max output, default effort, knowledge cutoffs, retirement dates) against `MODELS.md`. No other mismatches.

Not verified this run: SDK changelogs (fetch blocked); Content Watermarking and Server-Side Fallbacks for Opus 5.5 and Content Watermarking for Sonnet 5.5 are still `?` in the capabilities table. Other files that list `claude-sonnet-4-5-20250929` as a supported model (`programmatic-tool-calling.md`, `structured-outputs.md`) were left as is, since the model still works until Nov 30, 2026.

### Files Modified

| File            | Change                                                                       |
| --------------- | ---------------------------------------------------------------------------- |
| `MODELS.md`     | Sonnet 4.5 deprecated, retires Nov 30, 2026; deprecation note; sources line   |
| `migrations.md` | New Sonnet 4.5 → Sonnet 5.5 section; note on the Sonnet 4.5 → 4.6 section     |
| `README.md`     | Dates; quick reference: Opus 4.5 added, Sonnet 4.5 under "Deprecated"         |
| `CHANGELOG.md`  | This entry                                                                   |

---

## 2026-09-29 (second run) — No changes detected

Sources:

- https://platform.claude.com/docs/en/release-notes/overview.md (latest entry still Sep 28, 2026)
- https://platform.claude.com/docs/en/about-claude/models/overview.md (now redirects to https://platform.claude.com/docs/en/models/overview.md)
- https://platform.claude.com/docs/en/about-claude/model-deprecations.md
- https://platform.claude.com/docs/en/about-claude/pricing.md
- https://platform.claude.com/docs/en/models/sonnet-5-5/overview.md
- https://platform.claude.com/docs/en/models/opus-5-5/overview.md
- https://github.com/anthropics/anthropic-sdk-python/releases and https://github.com/anthropics/anthropic-sdk-typescript/releases: **could not fetch** (HTTP 403 from this environment's network proxy). SDK versions not re-checked; left for the next scheduled run.

### Changes

- **No new release notes** since the Sep 28, 2026 entry.
- **Models overview** — Diffed against `MODELS.md` (IDs, platform IDs, pricing, context, max output, default effort, knowledge cutoffs, retirement dates, legacy list). No mismatches.
- **Deprecations** — Unchanged. Claude Sonnet 4.5 (`claude-sonnet-4-5-20250929`) is still Active with retirement "not sooner than September 29, 2026"; no deprecation notice yet.
- **Still unconfirmed** — Content Watermarking and Server-Side Fallbacks for Opus 5.5 and Content Watermarking for Sonnet 5.5 are not mentioned on the Opus 5.5 / Sonnet 5.5 model pages; left as `?` in the capabilities table.

### Files Modified

| File           | Change     |
| -------------- | ---------- |
| `CHANGELOG.md` | This entry |

---

## 2026-09-29 — Incremental Update

Sources:

- https://platform.claude.com/docs/en/release-notes/overview.md (no entries after Sep 28, 2026)
- https://platform.claude.com/docs/en/about-claude/models/overview.md
- https://platform.claude.com/docs/en/about-claude/model-deprecations.md
- https://platform.claude.com/docs/en/models/sonnet-5-5/overview.md
- https://platform.claude.com/docs/en/models/sonnet-5-5/whats-new-sonnet-5-5.md
- https://platform.claude.com/docs/en/models/sonnet-5-5/migration-guide.md
- https://github.com/anthropics/anthropic-sdk-python/releases and https://github.com/anthropics/anthropic-sdk-typescript/releases: **could not fetch** (HTTP 403 from this environment's network proxy). SDK versions in `sdks.md` / `README.md` were not re-checked; left for the next scheduled run.

### Changes

- **No new release notes** since the Sep 28, 2026 entry (Sonnet 5.5 launch), which the previous run already covered.
- **Sonnet 5.5 details (Sep 28, 2026, carried over from the previous run)** — Added a Sonnet 5.5 column to the capabilities table and documented the what's-new / migration details: `between_tools` limits (only `low`/`medium`/`high` effort, no other fields, no mid-conversation effort changes, falls back to Sonnet 5 as `disabled`), manual `budget_tokens` rejected, non-default `temperature` / `top_p` / `top_k` return 400, thinking-block reading rules, `computer_20251124` still accepted on Bedrock, accepted advisors, refusal categories and server-side fallback to Sonnet 5, 512-token minimum cacheable prompt, cache-write prices, same tokenizer as Sonnet 5. Added Python/TypeScript `between_tools` examples.
- **Correction: models (no release note)** — Diffed `MODELS.md` against the models overview. The Bedrock row in "Platform Availability" still listed `anthropic.claude-sonnet-5`; now `anthropic.claude-sonnet-5-5`. Added Sonnet 5.5 to the knowledge cutoffs, effort defaults, prompt caching minimums, Batch API 300k-output list and tokenizer note. Everything else (IDs, prices, context, max output, default effort, retirement dates, legacy list) matched.
- **Deprecations** — Page unchanged. Claude Sonnet 4.5 (`claude-sonnet-4-5-20250929`) is still listed as Active with retirement "not sooner than September 29, 2026" (today); no deprecation notice has been published for it yet.

Not verified this run: Content Watermarking and Server-Side Fallbacks for Opus 5.5, and Content Watermarking for Sonnet 5.5 (still `?` in the capabilities table); SDK changelogs (fetch blocked).

### Files Modified

| File        | Change                                                                                                                      |
| ----------- | --------------------------------------------------------------------------------------------------------------------------- |
| `MODELS.md` | Sonnet 5.5 capabilities column and migration details; Bedrock ID fix; cutoffs, effort defaults, caching minimums, batch list |
| `README.md` | Dates; Sonnet 5.5 quick-reference line                                                                                      |

---

## 2026-09-28 — Incremental Update

Sources:

- https://platform.claude.com/docs/en/release-notes/overview.md (Sep 22–28, 2026)
- https://platform.claude.com/docs/en/about-claude/models/overview.md
- https://platform.claude.com/docs/en/about-claude/model-deprecations.md
- https://platform.claude.com/docs/en/about-claude/pricing.md
- https://platform.claude.com/docs/en/models/opus-5-5/whats-new-opus-5-5.md
- https://platform.claude.com/docs/en/build-with-claude/cache-diagnostics.md
- https://platform.claude.com/docs/en/build-with-claude/mid-conversation-system-messages.md
- https://platform.claude.com/docs/en/manage-claude/compliance-sessions.md
- https://platform.claude.com/docs/en/manage-claude/compliance-activity-feed.md
- https://github.com/anthropics/anthropic-sdk-python/releases (v1.9.0)
- https://github.com/anthropics/anthropic-sdk-typescript/releases (sdk-v0.129.0)

This entry merges two runs: a scheduled run that pushed straight to `main` on Sep 28 (outdated routine prompt) and the rebase of the 2026-09-27 PR onto it.

### Changes

- **Sep 22–24 items re-documented by the `main` run** — Cache diagnostics GA (Sep 23), inline tool definitions (Sep 22, beta), Claude for Microsoft 365 local sessions GA (Sep 24) and the Activity Feed name/title removal (Sep 24). Same items as the 2026-09-27 entry below; its versions were kept and the `main` versions were corrected as follows.
- **Correction: inline tool models** — The `main` run said inline tool definitions work on Sonnet 5. The mid-conversation system messages page says the feature is not available on Sonnet 5. Supported: Fable 5.1, Mythos 5.1, Fable 5, Mythos 5, Opus 5.5, Opus 5, Opus 4.8, Sonnet 5.5.
- **Correction: Microsoft 365 `product_surface`** — The `main` run used `claude_for_microsoft_365` and `GET /v1/compliance/local-sessions?product_surface=...`. Official values are `office_agents/excel`, `office_agents/powerpoint`, `office_agents/word`, `office_agents/outlook` (or `office_agents`), listed via `GET /v1/compliance/apps/sessions/local`, which has no `product_surface` filter.
- **Correction: Activity Feed name lookups** — The `main` run said to resolve names through the Admin API and that the change hit all activity types. Officially it covers file, project document and artifact activities, and names are looked up by ID with a Compliance Access Key carrying `read:compliance_user_data`.
- **Correction: cache diagnostics section** — The `main` run's section listed a `system_prompt_changed` reason (official: `system_changed`), showed `cache_miss_reason` as a string (it's an object with `type`), and said to send `previous_message_id: null` on every turn (only on the first). Replaced with the 2026-09-27 section; kept its "include `diagnostics` on every turn you want to chain" advice (Sep 9 release note).
- **Claude Sonnet 5.5 launch (Sep 28, 2026)** — `claude-sonnet-5-5`, $2 / $10 per MTok, 1M context, 128k max output, adaptive thinking, default effort `high`, reliable knowledge cutoff Jun 2026, retirement not sooner than Sep 28, 2027. Replaces Sonnet 5 in the models overview; Sonnet 5 moves to legacy. Five breaking changes vs. Sonnet 5: `thinking: {type: "between_tools"}` replaces `"disabled"` (at `high` effort or below), forced `tool_choice` returns 400, thinking blocks tied to model and conversation (and to the producing account), `computer_20251124` rejected on the Claude API and Google Cloud, advisor tool rejects Opus 4.8 / Opus 4.7 / Sonnet 5 as advisors. Added during the rebase.
- **SDKs (Sep 28, 2026)** — Python v1.9.0 / TypeScript v0.129.0: `claude-sonnet-5-5`, `between_tools` thinking type, `diagnostics` on the non-beta `Message` / `MessageCreateParams`. Added during the rebase.
- **Verified: Opus 5.5 fast mode pricing** — $8 / $40 per MTok matches the pricing page (the 2026-09-27 entry couldn't check it).

Not covered: the Sonnet 5.5 capabilities-table column and the what's-new / migration pages beyond the release note; left for the next scheduled run.

### Files Modified

| File                | Change                                                                                                            |
| ------------------- | ----------------------------------------------------------------------------------------------------------------- |
| `MODELS.md`         | Sonnet 5.5 added (current table, API changes section, retirement); Sonnet 5 moved to legacy                       |
| `prompt-caching.md` | Kept the 2026-09-27 Cache Diagnostics section; added "include `diagnostics` on every turn" and SDK GA-type notes  |
| `tool-use.md`       | Kept the 2026-09-27 inline tools section; added supported models (not Sonnet 5) and Sonnet 5.5 thinking-block rule |
| `compliance-api.md` | Kept the 2026-09-27 rewrite; dropped the `main` run's wrong Microsoft 365 and Activity Feed sections               |
| `sdks.md`           | Python v1.9.0, TypeScript v0.129.0                                                                                |
| `README.md`         | Dates, SDK versions, quick-reference model list (Sonnet 5.5)                                                      |

---

## 2026-09-27 — Incremental Update

Sources:

- https://platform.claude.com/docs/en/release-notes/overview.md (no entries after Sep 24, 2026; Sep 22–24 items not covered by the previous run were picked up)
- https://platform.claude.com/docs/en/about-claude/models/overview.md
- https://platform.claude.com/docs/en/about-claude/model-deprecations.md
- https://platform.claude.com/docs/en/build-with-claude/cache-diagnostics.md
- https://platform.claude.com/docs/en/build-with-claude/mid-conversation-system-messages.md
- https://platform.claude.com/docs/en/manage-claude/compliance-sessions.md
- https://platform.claude.com/docs/en/manage-claude/compliance-activity-feed.md
- https://github.com/anthropics/anthropic-sdk-python/releases (v1.6.0, v1.7.0, v1.8.0)
- https://github.com/anthropics/anthropic-sdk-typescript/releases (sdk-v0.126.0, sdk-v0.127.0, sdk-v0.128.0)

### Changes

- **Cache diagnostics GA (Sep 23, 2026)** — Carried over from the previous run. `cache-diagnosis-2026-04-07` header no longer required; opt in with the `diagnostics` object. `POST /v1/messages` responses now always include `diagnostics` (`null` if not requested). Documented request/response shapes, `cache_miss_reason` types, limitations. Claude API only.
- **Inline tool definitions (Sep 22, 2026, beta)** — Carried over from the previous run. `inline-tools-2026-09-15` lets a `tool_addition` block in a mid-conversation system message carry a full `tool_definition`. With `mcp-client-2026-09-15`, the definition can be an `mcp_toolset`, and responses start with `mcp_tool_listing` blocks. Documented rules, `tool_name_conflict` and `available_tools_limit_exceeded` errors, and limits.
- **Compliance API: Claude for Microsoft 365 local sessions out of beta (Sep 24, 2026)** — `office_agents/*` product surfaces are now stable. Missed by the previous run.
- **Compliance API Activity Feed drops file names and titles (Sep 24, 2026)** — `filename` / `title` on file, project document and artifact activities are now always empty or omitted, including on older activities. Look names up by ID with `read:compliance_user_data`. Missed by the previous run.
- **Refusal billing (Sep 24, 2026)** — Added to `messages-api.md` (previous run logged it but didn't document it in a reference file).
- **Correction: `compliance-api.md` was largely wrong** — Endpoint paths, `product_surface` values, auth header, pagination and response shapes didn't match the official docs. Rewrote the file from compliance-sessions and compliance-activity-feed.
- **Correction: models (no release note)** — Diffed against the models overview and deprecations page. `claude-3-haiku-20240307` was listed as "still works" but retired Apr 20, 2026. Removed the "Previous / Also Supported" table that listed retired Opus 4 / Sonnet 4 / Opus 4.1 as working. Added deprecation dates and official replacements for retired models (Opus 4.1 → `claude-opus-4-8`, not `claude-opus-5-5` as the file said). Added retirement dates for current and legacy models, including **Sonnet 4.5 (not sooner than Sep 29, 2026)**, **Haiku 4.5 (not sooner than Oct 15, 2026)** and Opus 4.5 (not sooner than Nov 24, 2026). Noted Claude Mythos Preview's deprecation.
- **Correction: README quick reference** — Still listed Opus 5 as current and didn't mention Opus 5.5. Fixed.
- **SDKs** — Python v1.6.0–v1.8.0 and TypeScript v0.126.0–v0.128.0 added to version history (Opus 5.5, inline tools, MCP tool-list pinning, compaction params, `url_sources` on web fetch, rate-limit `group`, retry fixes).

Not verified this run: fast mode pricing for Opus 5.5 ($8 / $40 in `MODELS.md`, from the previous run) wasn't re-checked because the pricing page wasn't fetched.

### Files Modified

| File                | Change                                                                                                                        |
| ------------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| `MODELS.md`         | Retirement dates, corrected retired-models table, removed stale "Previous / Also Supported" table, Mythos Preview deprecation |
| `prompt-caching.md` | New Cache Diagnostics section (GA) with Python/TypeScript examples                                                            |
| `tool-use.md`       | New "Define Tools Inside a Message" section (`inline-tools-2026-09-15`, `mcp-client-2026-09-15`)                              |
| `compliance-api.md` | Rewritten from official docs; Microsoft 365 GA; Activity Feed filename/title change                                           |
| `messages-api.md`   | Refusal billing section                                                                                                       |
| `sdks.md`           | Version history for Python v1.6.0–v1.8.0, TypeScript v0.126.0–v0.128.0                                                        |
| `README.md`         | SDK versions, index dates, quick-reference model list, beta headers table                                                     |

Note: a local markdown formatter re-padded table columns in the touched files, so diffs include whitespace-only table changes.

---

## 2026-09-24 — Manual Update

Sources: platform.claude.com/docs/en/release-notes/overview (Sep 22–24, 2026), platform.claude.com/docs/en/about-claude/models/overview.

### Changes

- **Claude Opus 5.5 launch (Sep 22, 2026)** — `claude-opus-5-5`, $4 / $20 per MTok (down from Opus 5's $5 / $25), 1M context, 128k max output, reliable knowledge cutoff Jun 2026. Now the models overview's recommended starting point for most workloads. Breaking changes vs. Opus 5: thinking can't be disabled, default effort `medium`, forced `tool_choice` returns 400, computer use requires `computer_toolset_20260801`. Opus 5 moves to legacy.
- **Fast mode for Opus 5.5 (Sep 22, 2026)** — Research preview on the Claude API, $8 / $40 per MTok.
- **Inline tools in mid-conversation system messages (Sep 22, 2026, beta)** — `inline-tools-2026-09-15` beta header allows `tool_addition` blocks inside mid-conversation system messages. _Left for the next run at the time; now documented in `tool-use.md` (see the 2026-09-27 entry)._
- **Cache diagnostics out of beta (Sep 23, 2026)** — `cache-diagnosis-2026-04-07` header no longer required; include the `diagnostics` object to opt in. _Left for the next run at the time; now documented in `prompt-caching.md` (see the 2026-09-27 entry)._
- **Refusal billing expansion (Sep 24, 2026)** — Refusals before any output are now billed when `stop_details.category` is `bio`, `frontier_llm` or `reasoning_extraction`.

### Files Modified

| File           | Change                                                                                                                                                          |
| -------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `MODELS.md`    | Added Opus 5.5 (current table, API changes section, capabilities column, knowledge cutoff, effort default); moved Opus 5 to legacy; corrected Bedrock ID format |
| `README.md`    | Updated MODELS.md date and last-incremental-update date                                                                                                         |
| `../README.md` | New top-level README explaining what the repo is and how it's kept up to date                                                                                   |

---

## 2026-09-21 — Incremental Update

Sources: platform.claude.com/docs/en/release-notes/overview (Sep 14–18, 2026), platform.claude.com/docs/en/build-with-claude/compaction, platform.claude.com/docs/en/manage-claude/compliance-sessions.

### Changes

- **Compliance API — Claude in Chrome sessions (Sep 18, 2026, Beta)** — New `product_surface` value `claude_in_chrome` for local session transcripts in the Compliance API. Retrieve Chrome sessions via `GET /v1/compliance/local-sessions?product_surface=claude_in_chrome`. Uses the same Compliance Access Key and `read:compliance_user_data` scope — no new credentials or client update required. Available to Claude Enterprise organizations only. Local sessions endpoint still does not support `user_id` filtering.
- **On-Demand Compaction — `compact-2026-09-04` beta (Sep 14, 2026)** — New `compact-2026-09-04` beta header enables requesting compaction on demand via `"compact": true` in the request body. The API runs the summary in the background and returns a signed `compaction` block to swap into messages on later requests. Recent turns can be preserved word-for-word; thinking blocks in preserved turns remain valid. Distinct from the earlier automatic compaction (`compact-2026-01-12`).

### Files Modified

| File                | Change                                                                                                                                                                                                                                                                     |
| ------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `compaction.md`     | **New file** — Complete reference for conversation compaction: automatic (`compact-2026-01-12`) and on-demand (`compact-2026-09-04`), parameters, `compaction` block format, streaming, billing, prompt cache integration, token counting, Fable 5.1 thinking block gotcha |
| `compliance-api.md` | **New file** — Compliance API session transcripts reference: remote vs. local sessions, all `product_surface` values including `claude_in_chrome` (beta Sep 18), API endpoints, transcript structure, example Python client                                                |
| `README.md`         | Added `compaction.md` and `compliance-api.md` to Features index; added `compact-2026-01-12` and `compact-2026-09-04` to beta headers table; updated last-incremental-update date to 2026-09-21                                                                             |

---

## 2026-09-14 — Incremental Update

Sources: platform.claude.com/docs/en/release-notes/overview (Sep 3–10, 2026), platform.claude.com/docs/en/managed-agents/permission-policies, platform.claude.com/docs/en/build-with-claude/structured-outputs, Python SDK CHANGELOG v1.5.0 (2026-09-10), TypeScript SDK CHANGELOG v0.125.0 (2026-09-10).

### Changes

- **`auto` permission policy for Managed Agents (Sep 10, 2026)** — New third permission policy type (`{"type": "auto"}`) for both `agent_toolset_20260401` and MCP toolsets. The server evaluates each tool call in context and either runs it (safe), denies it (high-risk, client cannot override), or pauses for confirmation (indeterminate). Set on `default_config.permission_policy` or per-tool `configs[n].permission_policy`. Requires Python v1.5.0+ / TypeScript v0.125.0+.
- **`evaluation` object on tool events (Sep 10, 2026)** — `agent.tool_use` and `agent.mcp_tool_use` events now carry an `evaluation` field alongside `evaluated_permission`. Shows which policy ran and includes `reason_code` (`"high_risk"` or `"indeterminate"`) when outcome is `deny` or `ask` under `auto`.
- **`ant beta:sessions connect` CLI command (Sep 10, 2026)** — Attach terminal to a running Managed Agents session to follow events live and approve/deny tool calls interactively. `--web` flag serves the Claude Console session viewer locally.
- **Public GitHub repository mounting without authorization_token (Sep 10, 2026)** — Sessions can now mount public GitHub repos without an explicit `authorization_token` (previously required).
- **`content_too_large` error for `web_fetch` tool (Sep 10, 2026)** — New error code returned when a fetched page exceeds the size limit. Managed Agents can cap content size proactively with `max_content_tokens`.
- **`user-profiles-2026-09-04` beta header (Sep 10, 2026)** — New beta value enabling `external_user_details` field in user profile operations. Added to README beta headers table.
- **`Message.to_param()` and `BetaMessage.to_param()` (Python v1.5.0, Sep 10)** — Convert a response message back to a `MessageParam` for multi-turn loops.
- **Tools accepted directly in `messages.create`, `parse`, `stream`, `count_tokens` (Python v1.5.0)** — `BetaTool` / pydantic tool objects can now be passed directly in the `tools` list, not just raw dicts.
- **`CredentialsError` and `IdentityTokenFileError` (Python v1.5.0)** — New error classes for credential file and identity token file issues.
- **`ant apply` CLI command (Sep 3, 2026)** — Infrastructure-as-code for Claude resources. Create/update agents, environments, skills, memory stores, and deployments from repo YAML/Markdown files. Generates a plan and writes `claude-lock.json` lockfile.
- **Per-message effort on Google Cloud (Sep 3, 2026)** — Per-message effort changes (beta `mid-conversation-output-config-2026-07-01`) now available on Google Cloud for Fable 5.1, Mythos 5.1, and Opus 5.
- **New doc: `structured-outputs.md`** — Full reference for `output_config.format` (JSON schema outputs), Pydantic/Zod helpers, supported schema features, gotchas, and migration from beta.

### Files Modified

| File                    | Change                                                                                                                                           |
| ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| `structured-outputs.md` | **New file** — GA structured outputs (`output_config.format`) reference with code examples in Python, TypeScript, and cURL                       |
| `managed-agents.md`     | Expanded permission policy section with `auto` type, `evaluation` event object, `ant beta:sessions connect` CLI, and public GitHub repo mounting |
| `sdks.md`               | Added Python v1.5.0 / TypeScript v0.125.0 entries; added `Message.to_param()`, new error classes, tools-in-create convenience                    |
| `web-search.md`         | Added `content_too_large` error gotcha                                                                                                           |
| `README.md`             | Added `structured-outputs.md` to index; updated SDK versions and last-updated dates; added `user-profiles-2026-09-04` beta header                |

---

## 2026-09-07 — Incremental Update

Sources: platform.claude.com/docs/en/release-notes/overview (Sep 1–4, 2026), platform.claude.com/docs/en/about-claude/models/overview, Python SDK CHANGELOG v1.3.0–v1.4.0 (2026-09-01–04), TypeScript SDK CHANGELOG v0.123.0–v0.124.0 (2026-09-01–04).

### Changes

- **Claude Fable 5.1 and Claude Mythos 5.1 launch (2026-09-01)** — New top-tier models replacing Fable 5 as the primary recommendation. Model IDs: `claude-fable-5-1` (GA) and `claude-mythos-5-1` (invitation-only, Project Glasswing). Specs: 1M context, 128k max output, $10/$50 MTok (same as Fable 5), always-on adaptive thinking, reliable knowledge cutoff Jun 2026. Available on Claude API, Amazon Bedrock, Google Cloud Vertex, Claude Platform on AWS, Microsoft Foundry. Retirement not before Sep 1, 2027. **Breaking constraints vs. earlier models:**
  - `tool_choice: {type: "any"}` and `tool_choice: {type: "tool"}` not supported (return 400) — use structured outputs instead
  - Thinking blocks replayed to an older model are silently dropped; for new accounts (Aug 31+) replaying thinking blocks after `system`/`tools`/earlier message changes returns 400
  - Beta header `thinking-binding-controls-2026-08-01` reports dropped blocks and exposes `thinking.block_binding.prefix_mismatch_behavior` control
  - Require 30-day data retention (not available under zero data retention without Anthropic authorization)
  - Text output carries Anthropic's text watermark; media from code execution carries C2PA Content Credentials when retrieved via Files API
- **Prompt cache read pricing for Fable 5.1 / Mythos 5.1** — Cache reads cost 2.5% of base input price ($0.25/MTok, vs. standard 10% on other models — 4× cheaper). Updated `prompt-caching.md`.
- **Per-Message Effort Changes (Beta, 2026-09-01)** — On Fable 5.1, Mythos 5.1, and Opus 5: add a mid-conversation `role: "system"` message with `output_config.effort` to change effort mid-conversation without invalidating the prompt cache. Beta header: `mid-conversation-output-config-2026-07-01`. Updated `extended-thinking.md`.
- **Turn-Scoped System Messages (Beta, 2026-09-01)** — Beta header `mid-conversation-system-clear-at-2026-08-21`: set `clear_at: "next_user_message"` on a mid-conversation system message; it applies to the current turn only, stays in history at zero token cost, and does not invalidate prompt cache or thinking blocks. Updated `extended-thinking.md`.
- **Thinking Display Updates — new beta header (2026-09-01)** — New beta header `thinking-display-updates-2026-08-18` for the `display: "updates"` thinking mode (also available via the older method documented in the Aug 31 update). Returns empty `thinking` field (like `"omitted"`) plus short progress updates between tool calls as text. Max one `thinking` block before a tool call. Updated `README.md` beta headers table.
- **`ant apply` CLI command (CLI v1.30.0, 2026-09-03)** — New `ant apply` command creates and updates agents, environments, skills, memory stores, and deployments from files in a repository. Define resources in files → run `ant apply` → approve the plan → commit the `claude-lock.json` lockfile; subsequent runs update the same resources rather than creating new ones. No SDK-level changes.
- **Admin API documentation update (2026-09-01)** — Admin API, Claude Enterprise Analytics API, and Compliance API guides now require `anthropic-version` header on every request (aligns with rest of Claude API). No behavior change — the header was already accepted.
- **Python v1.3.0 / TypeScript v0.123.0 (2026-09-01)** — Beta user profiles: add `external_user_onboarded_at` field, replace `relationship` with `access_type`; organization compliance settings updates; user-profile `order_by`, memory-store, and toolset schema enhancements; fix AWS `base_url` resolution under `skip_auth` and `with_options`; prevent credential file access in non-Node bundles (TypeScript). Updated `sdks.md`.
- **Python v1.4.0 / TypeScript v0.124.0 (2026-09-04)** — Add Claude Tag category and user breakdowns to usage reports; add named types for organization compliance settings state; add workspace ID support on additional endpoints; fix error messaging when httpx object passed instead of httpx2 (Python); fix custom-code merge in messages resources; create agent-toolset files and directories as owner-only (TypeScript). Updated `sdks.md`.

### Files Modified

| File                   | Change                                                                                                                                                                                                                                                                                                                       |
| ---------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `MODELS.md`            | Added `claude-fable-5-1` as new primary model; added Fable 5.1/Mythos 5.1 API restrictions section; added `claude-fable-5` to legacy table; updated capabilities table (added Fable 5.1 column, `tool_choice any/tool` row, content watermarking row); updated knowledge cutoffs; updated date                               |
| `QUICK-REFERENCE.md`   | Updated model IDs table to lead with `claude-fable-5-1`; updated notes; updated date                                                                                                                                                                                                                                         |
| `prompt-caching.md`    | Added Fable 5.1/Mythos 5.1 cache read pricing note (2.5% = $0.25/MTok); updated date                                                                                                                                                                                                                                         |
| `extended-thinking.md` | Added "Thinking Block Binding" section; added "Per-Message Effort Changes" beta section; added "Turn-Scoped System Messages" beta section; added Fable 5.1 gotchas; updated date                                                                                                                                             |
| `sdks.md`              | Added Python v1.3.0 and v1.4.0; added TypeScript v0.123.0 and v0.124.0 to version history table; updated date                                                                                                                                                                                                                |
| `README.md`            | Updated last-incremental-update date (2026-09-07); updated SDK versions (Python v1.4.0, TypeScript v0.124.0); updated model quick reference; added new beta headers (thinking-binding-controls, mid-conversation-output-config, mid-conversation-system-clear-at, thinking-display-updates); updated file last-updated dates |

---

## 2026-08-31 — Incremental Update

Sources: platform.claude.com/docs/en/release-notes/overview (Aug 26–27, 2026), Python SDK CHANGELOG v1.1.0–v1.2.0 (2026-08-26–27), TypeScript SDK CHANGELOG v0.121.0–v0.122.0 (2026-08-26–27).

### Changes

- **Personal keys and service account keys (2026-08-27)** — Three key types now exist in the Claude Console: legacy workspace API keys, **personal keys** (tied to your account, same permissions, stop working if you leave the org), and **service account keys** (tied to a service account). Both new types can be scoped to a specific workspace or to admin endpoints across any workspace. Admins can more easily audit per-account usage. API key expiration (set when creating a key) is also now available. Updated `authentication.md`.
- **`client.beta.files` and `client.beta.skills` use GA shapes (Python v1.2.0 / TypeScript v0.122.0, 2026-08-27)** — The beta namespaces no longer send the `files-api-2025-04-14` and `skills-2025-10-02` beta headers and return the same shapes as `client.files` and `client.skills`. Breaking change: **`BetaSkill`** (the container Skill reference in Messages) is renamed **`BetaContainerSkill`**; update any imports. `client.beta.skills.delete()` now deletes all versions. Requests that still send the old beta headers keep receiving the old shapes. See official migration guides. Updated `files-api.md`, `skills-api.md`.
- **`"updates"` thinking display mode (Python v1.1.0 / TypeScript v0.121.0, 2026-08-26)** — New beta thinking display mode `display: "updates"` streams incremental reasoning-state updates as the model thinks. Useful for streaming applications that want live reasoning progress. Must be combined with an explicit `budget_tokens`. Updated `extended-thinking.md`.
- **Organization API endpoints in SDKs (Python v1.1.0 / TypeScript v0.121.0, 2026-08-26)** — `client.beta.organization.*` covers organization info, members, invites, workspaces and workspace members, API keys, rate limits, service accounts, workload identity federation issuers and rules, and customer-managed encryption keys. Reads an Admin API key from `ANTHROPIC_API_KEY` or an `org:admin` OAuth token from `ANTHROPIC_AUTH_TOKEN`. Usage/cost reports and Enterprise user-management/analytics endpoints remain curl-only.
- **Standard Schema support for structured outputs and tools (TypeScript v0.121.0, 2026-08-26)** — The TypeScript SDK now accepts Standard Schema-compatible types (in addition to Zod schemas) for structured outputs and tool input schemas. Updated `sdks.md`.
- **`SessionToolRunner` continues on `pause_turn` events (Python v1.1.0 / TypeScript v0.121.0, 2026-08-26)** — Previously the tool runner could stall when the agent returned `stop_reason: "pause_turn"`; it now continues operation correctly. Updated `sdks.md`.
- **Compliance API session endpoints out of beta (2026-08-26)** — Session transcript endpoints for Cowork and Claude Code are now GA. Local session endpoints (added 2026-08-11) now also return transcripts for Claude Science sessions (`product_surface: "claude_science"`) and Claude for Microsoft 365 sessions (`product_surface` values beginning with `"office_agents"`), in beta for Claude Enterprise organizations, using the existing `Compliance-Access-Key` with `read:compliance_user_data` scope.
- **Python v1.2.0 additional fixes (2026-08-27)** — Bedrock binary uploads now sign raw bytes; session event accumulator forward-compatible with new event types; tools can read file sections beyond size limit via `view_range`; exact file bytes preserved (no newline translation); webhook `unwrap()` requires `headers` parameter.
- **TypeScript v0.122.0 additional fixes (2026-08-27)** — Improved error classification for cross-realm `DOMException` abort/timeout; SSE parse errors respect configured logger; event accumulator forward-compatible with new event types; file read `view_range` for large files; bare Blob filenames default correctly on skills endpoints; webhook `unwrap()` requires `headers`. TypeScript 5.0 documented as minimum supported version.

### Files Modified

| File                   | Change                                                                                                                                                       |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `authentication.md`    | Added "API Key Types" section (personal keys, service account keys, table); updated key-creation steps to mention key type and expiration; updated date      |
| `extended-thinking.md` | Added `"updates"` display mode row to Thinking Modes table; updated date                                                                                     |
| `files-api.md`         | Added note that `client.beta.files.*` now uses GA shapes in v1.2.0+; updated gotchas; updated date                                                           |
| `skills-api.md`        | Added note about `BetaSkill` → `BetaContainerSkill` rename and `client.beta.skills.delete()` all-versions behavior in v1.2.0+; updated gotchas; updated date |
| `sdks.md`              | Added Python v1.1.0 and v1.2.0; added TypeScript v0.121.0 and v0.122.0 to version history table; updated date                                                |
| `README.md`            | Updated last-incremental-update date (2026-08-31); updated SDK versions (Python v1.2.0, TypeScript v0.122.0); updated file last-updated dates                |

---

## 2026-08-24 — Incremental Update

Sources: platform.claude.com/docs/en/release-notes/overview (Aug 18–20, 2026), Python SDK CHANGELOG v0.123.0–v1.0.0 (2026-08-18–20), TypeScript SDK CHANGELOG v0.118.0–v0.120.0 (2026-08-18–19).

### Changes

- **Python SDK v1.0.0 (2026-08-20) — MAJOR BREAKING CHANGES** — The HTTP layer moves from `httpx` to `httpx2` (a maintained, API-compatible fork). Build custom `http_client`, `Timeout`, and transport objects from `httpx2`; call `httpx2.alias_httpx()` if you rely on tracing or mocking libraries that patch `httpx`. Additional breaking changes: Python 3.10+ required (was 3.9+); legacy Text Completions API removed; `temperature`, `top_p`, `top_k` on Messages methods removed; tool runner's client-side `compaction_control` removed; async `.with_raw_response` results now need `await response.parse()`; `AnthropicBedrock` raises error when no AWS region configured (previously defaulted to `us-east-1`). Non-breaking: fix output_format warning on parse/stream/tool_runner; restore streaming event imports; use adaptive thinking in examples. See [MIGRATION.md](https://github.com/anthropics/anthropic-sdk-python/blob/main/MIGRATION.md).
- **Files API out of beta — GA (2026-08-19)** — `/v1/files` endpoints and Messages API requests referencing uploaded files no longer require the `files-api-2025-04-14` beta header. GA response format adds file expiration (`expires_in_seconds` on upload, `expires_at` on file object) and improved pagination (`page`/`next_page` cursors, `ids[]` filter on list). Requests that still send the beta header continue to work with the previous response format (no expiration fields).
- **Skills API out of beta — GA (2026-08-19)** — `/v1/skills` endpoints and Messages API requests loading skills via the `container` parameter no longer require the `skills-2025-10-02` beta header. Requests that still send the header continue to work unchanged.
- **Computer use toolset GA (2026-08-19)** — `computer_toolset_20260801` is out of beta. No beta header required. New capabilities: batch actions (multiple actions per turn), zoom enabled by default, per-member configuration via `configs`. Previous beta versions (`computer_20241022`, `computer_20251124`) remain available under their original beta headers. See [Migrate from `computer_20251124`](https://platform.claude.com/docs/en/agents-and-tools/tool-use/computer-use-tool#migrate-from-computer-20251124).
- **Browser use toolset launched — GA (2026-08-19)** — New `browser_toolset_20260801` client toolset. Operates within a browser viewport rather than the full desktop. Reads the page's accessibility tree and element structure directly; adds element references, form input, tab management, download reporting, and opt-in file upload on top of screenshot-and-click control. No beta header required.
- **Both new toolsets available on** Claude Fable 5, Claude Mythos 5, Claude Opus 5, Claude Sonnet 5, Claude Opus 4.8.
- **Admin API user-management endpoints out of beta (2026-08-19)** — Group and custom-role endpoints no longer require the `ce-user-management-2026-07-13` header. Requests that still send it are accepted unchanged.
- **Managed Agents web search/fetch domain restrictions (2026-08-19 / Python v0.125.0, TypeScript v0.120.0)** — `web_search` and `web_fetch` tools in `agent_toolset_20260401` now accept `allowed_domains` or `blocked_domains` in their `configs` entries. `web_fetch` also accepts `max_content_tokens`; `web_search` accepts `user_location`. Typed per-tool types added in SDKs.
- **Self-hosted sandbox memory stores (2026-08-19 / Python v0.125.0, TypeScript v0.120.0)** — Sessions running in a self-hosted sandbox can now attach memory stores. SDK workers download the store to its `mount_path` in the sandbox at session start and sync changes back after each turn.
- **Console: Workbench → Playground (2026-08-18)** — Workbench is now **Playground** at `platform.claude.com/playground`. Supports every Messages API parameter, includes feature-demo templates, shows the full SDK request and API response. The legacy Workbench (which was sunsetted on Aug 17) and its experimental prompt tools APIs (`/v1/experimental/generate_prompt` etc.) are fully retired.
- **Python v0.123.0 / TypeScript v0.118.0 (2026-08-18)** — Additions to files and memory stores APIs; updates to skill, files, and user profiles; workspace ID helpers in response headers; bug fixes: remove unsupported `mid_conv_system` content block, compute platform headers without subprocess, export `ServiceUnavailableError`/`DeadlineExceededError`, retry tool-result sends for at least lease TTL, run synchronous session tools in worker thread (Python); TypeScript: bump zod to 4.4.3, warn about blocking tool bodies stalling worker heartbeat.

### Files Modified

| File                | Change                                                                                                                                                                                                                                                                                     |
| ------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `computer-use.md`   | **Major rewrite**: added Computer Use Toolset (GA) section for `computer_toolset_20260801`; added Browser Use Toolset (GA) section for `browser_toolset_20260801`; added comparison table; updated status and models; updated date                                                         |
| `files-api.md`      | Updated status to GA; added GA migration note (expiration, new pagination); updated code examples to use `client.files.*`; added file expiration section; updated gotchas; updated date                                                                                                    |
| `skills-api.md`     | Updated status to GA; updated code examples to use `client.skills.*`; updated gotchas; updated date                                                                                                                                                                                        |
| `managed-agents.md` | Added "Web Search / Web Fetch Domain Restrictions" section; added "Self-Hosted Sandbox Memory Stores" section; updated gotchas with v0.123.0–v0.125.0 notes; updated SDK changelog version range; updated date                                                                             |
| `sdks.md`           | Added Python v1.0.0 breaking changes table; added Python v0.123.0–v1.0.0 to version history; added TypeScript v0.118.0–v0.120.0 to version history; updated Python requires to 3.10+; updated date                                                                                         |
| `README.md`         | Updated last-incremental-update date (2026-08-24); updated SDK versions (Python v1.0.0, TypeScript v0.120.0); updated file status and last-updated dates; updated beta headers table to reflect Files API and Skills API GA; added computer_toolset_20260801/browser_toolset_20260801 note |

---

## 2026-08-17 — Incremental Update

Sources: Python SDK v0.122.0 changelog (2026-08-13), TypeScript SDK v0.117.0/v0.117.1 changelog (2026-08-13), platform.claude.com/docs/en/release-notes/overview, platform.claude.com/docs/en/about-claude/models/overview, platform.claude.com/docs/en/managed-agents/agent-setup.

### Changes

- **Python SDK v0.122.0 (2026-08-13)** — Multiple features and bug fixes:
  - `output_behavior` parameter for dream creation: `"create_new"` (default, creates a new memory store) or `"update_input"` (overwrites the input store in place)
  - Fixed SigV4 signing in async Bedrock clients (was running on the event loop)
  - Exposed `beta.messages.parse`, `stream`, and `tool_runner` in Bedrock client
  - Exposed beta methods in Vertex client
  - Added missing models to client
  - Maintained token exchange binding across `copy()` operations
  - PathLike file contents now handled in file tuples
  - Empty `ANTHROPIC_API_KEY` and `ANTHROPIC_AUTH_TOKEN` now treated as unset
  - Fixed malformed tool input JSON error context in streaming
  - Applied all `message_delta` fields during message accumulation
  - Emitted `input_json` events for server tool use blocks
  - Preserved omitted content block fields in accumulated messages
  - Ran request transformation once in `messages.stream()` (not twice)
  - Silenced pydantic warnings on `message_stop` events
  - Rejected symlink loops and special skill-archive members in tool paths
  - Inference geo (`inference_geo`) pinning support in Managed Agents model config
- **TypeScript SDK v0.117.0 (2026-08-13)** — Matching features and fixes:
  - `output_behavior` parameter for dream creation (same as Python)
  - Fixed build process to include dotfiles during distribution flattening
  - Added missing model references to client
  - Enhanced message timeout handling for non-streaming requests
  - Corrected `message_delta` field accumulation in streaming
  - Tool-runner now forwards response container IDs between requests
  - Aligned path resolution and skill-archive handling with Python SDK
  - Switched from Yarn to pnpm
  - Updated documentation for optional user profile names in resold profiles
- **TypeScript SDK v0.117.1 (2026-08-13)** — CI improvements, no API changes
- **`anthropic-workspace-id` response header (Aug 11, 2026)** — All Claude API responses now include an `anthropic-workspace-id` response header carrying the `wrkspc_`-prefixed workspace ID. Useful for tracking which workspace a request's API key resolved to, matching against Usage/Cost API reports, and debugging multi-workspace setups. The header is absent on Admin API requests and failed auth (401) responses. Added note to `authentication.md`.
- **Compliance API: local session transcripts (Aug 11, 2026, Enterprise beta)** — `GET /v1/compliance/apps/sessions/local` lists local Cowork and Claude Code sessions; `GET /v1/compliance/apps/sessions/local/{id}` retrieves metadata; `GET /v1/compliance/apps/sessions/local/{id}/messages` returns transcripts. Uses existing Compliance Access Key with `read:compliance_user_data` scope.
- **Claude Sonnet 5 pricing confirmed at $2/$10 MTok (Aug 10, 2026)** — The previously scheduled increase to $3/$15 on Sept 1, 2026 will not occur. Price is now standard. Updated `MODELS.md`.
- **Official model specs now available** — Confirmed from Anthropic docs (previously TBD): Fable 5/Opus 5/Sonnet 5 all have 1M token context windows and 128k max output; Haiku 4.5 has 200k context and 64k max output. Pricing confirmed. Extended thinking marked as deprecated on Opus 4.6 and Sonnet 4.6. Updated `MODELS.md` comprehensively.
- **Inference geo pinning in Managed Agents** — `inference_geo: "us" | "global"` can be set in the `model` object when creating an agent. Validates against workspace `allowed_inference_geos` on every turn. Can be overridden per-session. Added section to `managed-agents.md`.
- **No new Claude model IDs** in this SDK release cycle.

### Files Modified

| File                | Change                                                                                                                                                                                                                 |
| ------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `MODELS.md`         | Major update: filled in all TBD fields with confirmed specs; added official pricing; capability table rewritten with correct thinking/effort info; added platform availability table; updated date and source versions |
| `managed-agents.md` | Added "Pinned Inference Geo" section; added Dreams `output_behavior` subsection; updated gotchas; updated date and SDK changelog line                                                                                  |
| `sdks.md`           | Added Python v0.122.0 and TypeScript v0.117.0/v0.117.1 to version history table; updated date                                                                                                                          |
| `README.md`         | Updated last-incremental-update date (2026-08-17); updated SDK versions (Python v0.122.0, TypeScript v0.117.1); updated file last-updated dates; added `anthropic-workspace-id` to response headers section            |

---

## 2026-08-10 — Incremental Update

Sources: Python SDK v0.121.0 changelog (2026-08-07), TypeScript SDK v0.116.0 changelog (2026-08-07), GitHub SDK type definitions. Docs site (platform.claude.com/docs) returned HTTP 404.

### Changes

- **Skills API — new beta resource (Python v0.121.0 / TypeScript v0.116.0, 2026-08-07)** — New `client.beta.skills.*` resource for uploading, listing, retrieving, and deleting reusable skill packages. A skill is a directory of files that must include a `SKILL.md` descriptor at the root; uploaded via multipart form. Response object fields: `id` (`skill_01…`), `type: "skill"`, `source` (`"custom" | "anthropic"`), `display_title`, `latest_version`, `created_at`, `updated_at`. Skills are referenced in Managed Agents sessions via `skills: [{ type: "anthropic"|"custom", skill_id, version }]`. Anthropic also maintains curated skills (e.g. `"xlsx"`) accessible via `type: "anthropic"`. Created `skills-api.md`; updated `managed-agents.md`.
- **Session Budgets (Python v0.121.0 / TypeScript v0.116.0, 2026-08-07)** — Sessions now accept a `budget_limit` parameter with `type: "limit"` and `max_list_cost` (`BetaMonetaryAmount` with `amount` + `currency`). When the session's accumulated list cost reaches the limit, no further model requests are issued. Added "Session Budgets" section to `managed-agents.md`.
- **Advisor Tool — `advisor_20260301` (Python v0.121.0 / TypeScript v0.116.0, 2026-08-07)** — New built-in tool type `"advisor_20260301"` (name must be `"advisor"`) lets the session's primary thread consult a second Claude model mid-turn. The advisor model is specified via the `model` field; optional `max_tokens` and `max_uses` cap its usage. Can also be configured via the session roster (`advisor: { type: "advisor", model: "..." }`). Max 1 advisor per session; reserved name `anthropic.advisor`. Result appears as `BetaAdvisorResultBlock` / `BetaAdvisorRedactedResultBlock` in the primary thread. Added "Advisor Tool" section to `managed-agents.md`.
- **GitHub Repository Skills Auto-Loading (Python v0.121.0 / TypeScript v0.116.0, 2026-08-07)** — Sessions can reference a GitHub repository resource (`BetaManagedAgentsGitHubRepositoryResourceConfig`) to auto-load skills stored in the repo. Added to `managed-agents.md` and `skills-api.md`.
- **Official beta header: `mid-conversation-tool-changes-2026-07-01`** — The tool_addition/tool_removal blocks (documented 2026-07-27) now have an official beta header. SDK adds it automatically when the feature is used; for raw HTTP add `anthropic-beta: mid-conversation-tool-changes-2026-07-01`. Updated `tool-use.md` and `README.md` beta headers table.
- **Retired models removed from SDK type definitions (Python v0.121.0 / TypeScript v0.116.0, 2026-08-07)** — `claude-opus-4-1` and `claude-opus-4-1-20250805` formally removed. Migrate to `claude-opus-4-6` or newer.
- **TypeScript: bash errors matchable by class (TypeScript v0.116.0, 2026-08-07)** — Bash timeout and abort errors in the agent toolset now expose their class for pattern-matched error handling. Added to `sdks.md`.
- **No new models** — No new Claude model IDs in this SDK release cycle.

### Files Modified

| File                | Change                                                                                                                                                                                                                                                                                                    |
| ------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `skills-api.md`     | **New file** — full reference for Skills API (create, retrieve, list, delete; skill object; session integration; GitHub auto-loading)                                                                                                                                                                     |
| `managed-agents.md` | Added "Session Budgets" section; added "Advisor Tool" section; added "Skills in Sessions" section; added "GitHub Repository Resource" section; updated gotchas; updated date and SDK changelog line                                                                                                       |
| `tool-use.md`       | Added official `mid-conversation-tool-changes-2026-07-01` beta header note to Mid-Conversation Tool Changes section; updated date                                                                                                                                                                         |
| `sdks.md`           | Added Python v0.121.0 and TypeScript v0.116.0 to version history table                                                                                                                                                                                                                                    |
| `README.md`         | Updated last-incremental-update date (2026-08-10); updated SDK versions (Python v0.121.0, TypeScript v0.116.0); added `skills-api.md` to Features index; updated `managed-agents.md`, `tool-use.md`, `sdks.md` last-updated dates; added `mid-conversation-tool-changes-2026-07-01` to beta headers table |

---

## 2026-08-03 — Incremental Update

Sources: Python SDK v0.120.1–v0.120.2 changelog (2026-07-28), PyPI release history. TypeScript SDK remains at v0.115.0 (no new release). Docs site (platform.claude.com/docs) returned HTTP 404.

### Changes

- **Python SDK v0.120.2 (2026-07-28) — MCP SDK v2 dual-compatibility:** The `anthropic[mcp]` extra now supports MCP SDK v1 and v2 simultaneously, superseding the pin from v0.120.1. Developers using the Python SDK's MCP integration can upgrade to MCP SDK v2 without being blocked. Updated `mcp.md` gotchas; updated `sdks.md` version history.
- **Python SDK v0.120.1 (2026-07-28) — MCP extra version pin:** Intermediate release that pinned `mcp<2` to prevent accidental breakage from MCP SDK v2. Superseded by v0.120.2. Added to `sdks.md` version history for completeness.
- **No new models or API changes** — TypeScript SDK unchanged at v0.115.0; no model additions or deprecations this cycle.

### Files Modified

| File        | Change                                                                                                                    |
| ----------- | ------------------------------------------------------------------------------------------------------------------------- |
| `sdks.md`   | Added Python v0.120.1 and v0.120.2 to version history table; updated date                                                 |
| `mcp.md`    | Added MCP SDK v2 compatibility note to Gotchas section; updated date                                                      |
| `README.md` | Updated last-incremental-update date (2026-08-03); updated Python SDK version (v0.120.2); updated file last-updated dates |

---

## 2026-07-27 — Incremental Update

Sources: Python SDK v0.118.0–v0.120.0 changelog (2026-07-22–24), TypeScript SDK v0.112.4–v0.115.0 changelog (2026-07-20–24), GitHub code search on both SDK repos. Docs site (platform.claude.com/docs) not verified this cycle.

### Changes

- **New model: `claude-opus-5` (Python v0.120.0 / TypeScript v0.115.0, 2026-07-24)** — New Opus-class model added. Context window and pricing TBD — check Anthropic's official docs. Added to `MODELS.md`, `QUICK-REFERENCE.md`, `README.md`.
- **New stop reason: `model_context_window_exceeded` (Python v0.119.0 / TypeScript v0.114.0, 2026-07-23)** — Added to `StopReason` and `BetaStopReason` type aliases. Returned when the conversation exceeds the model's context window. Handle by trimming old messages before retrying. Added to `messages-api.md` stop reasons table.
- **Tool addition/removal blocks and `tool_change` events (Python v0.120.0 / TypeScript v0.115.0, 2026-07-24)** — Two new content block types: `tool_addition` (expose a declared tool mid-conversation) and `tool_removal` (withdraw a tool mid-conversation). Reference a tool via `BetaToolChangeToolReferenceParam` (type `"tool"`), `BetaToolChangeMCPToolReferenceParam` (MCP tool), or `BetaToolChangeMCPToolsetReferenceParam` (MCP toolset). A `tool_change` streaming event mirrors these transitions. Added full section to `tool-use.md`.
- **Managed Agents model effort (Python v0.118.0 / TypeScript v0.113.0, 2026-07-22)** — `BetaManagedAgentsModelConfig` now has an `effort` field (five levels: low/medium/high/xhigh/max) that sets `output_config.effort` on every turn. Also exposes a `speed` field (`"standard"` | `"fast"`). Added section to `managed-agents.md`.
- **Initial session events (Python v0.118.0 / TypeScript v0.113.0, 2026-07-22)** — `sessions.create()` now accepts `initial_events: []` — up to 50 `user.message` or `user.define_outcome` events processed at session creation, eliminating the first `events.send()` round-trip. Added section to `managed-agents.md`.
- **Threads delta streaming (Python v0.118.0 / TypeScript v0.113.0, 2026-07-22)** — New `client.beta.sessions.threads.*` sub-resource (retrieve, list, archive threads; list/stream per-thread events). Endpoint: `GET /v1/sessions/{id}/threads/{thread_id}/stream`. `event_deltas=True` enables incremental delta streaming per thread. Full type inventory documented. Added section to `managed-agents.md`.
- **Expanded `fallback_credit_token` types (Python v0.120.0 / TypeScript v0.115.0, 2026-07-24)** — `fallback_credit_token` now accepts either a bare `str` (existing behavior, mode `"strict"`) or a `BetaFallbackCreditTokenParam` object with `token` + `mode` (`"strict"` | `"best_effort"`). `"best_effort"` serves the retry even if the token redemption fails. Requires `anthropic-beta: fallback-credit-2026-07-01` header for object form. Server-side fallbacks also now accept the string `"default"` for built-in fallback config. Updated `sdks.md`.
- **Binary file fix in agent toolset (Python v0.119.0, 2026-07-23)** — Agent toolset read/edit operations now correctly handle binary files. Added to `managed-agents.md` gotchas.
- **New refusal category (TypeScript v0.112.5, 2026-07-21)** — Additional internal refusal category added; no consumer-visible type changes.
- **AWS `withOptions()` fix (TypeScript v0.112.4, 2026-07-20)** — AWS options and auth mode are now correctly preserved across `withOptions()` calls.

### Files Modified

| File                 | Change                                                                                                                                                                                          |
| -------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `MODELS.md`          | Added `claude-opus-5` to current models table and capabilities table; updated source version and date                                                                                           |
| `QUICK-REFERENCE.md` | Added `claude-opus-5` to model IDs table; updated date                                                                                                                                          |
| `tool-use.md`        | Added "Mid-Conversation Tool Changes" section (tool_addition/tool_removal blocks, tool_change events, reference type table); updated date                                                       |
| `managed-agents.md`  | Added "Model Effort" section; added "Initial Session Events" section; added "Threads Delta Streaming" section; updated gotchas; updated date and SDK changelog line                             |
| `messages-api.md`    | Added `pause_turn`, `refusal`, and `model_context_window_exceeded` to stop reasons table; updated date                                                                                          |
| `sdks.md`            | Added Python v0.118.0–v0.120.0 and TypeScript v0.112.4–v0.115.0 to version history table; updated date                                                                                          |
| `README.md`          | Updated last-incremental-update date (2026-07-27); updated SDK versions (Python v0.120.0, TypeScript v0.115.0); added `claude-opus-5` to model quick reference; updated file last-updated dates |

---

## 2026-07-20 — Incremental Update

Sources: Python SDK v0.117.0 changelog (2026-07-16), TypeScript SDK v0.112.0–v0.112.3 changelog (2026-07-16–17), GitHub code search on both SDK repos. Docs site (platform.claude.com/docs) returned HTTP 404.

### Changes

- **New API: MCP Tunnels (Python v0.117.0 / TypeScript v0.112.0, 2026-07-16)** — New beta resource group for provisioning secure tunnels that expose local MCP servers to Claude's infrastructure. Beta header: `mcp-tunnels-2026-06-22`. Anthropic allocates a globally unique `domain` (hostname) per tunnel; the operator runs a connector using the `tunnel_token`. TLS is enforced via registered CA certificates. Tunnel endpoints: `POST/GET/archive /v1/tunnels`, `reveal_token`, `rotate_token`. Certificate sub-resource: `POST/GET/archive /v1/tunnels/{id}/certificates`. Types: `BetaTunnel` (id `tnl_…`, domain, display_name, created_at, archived_at), `BetaTunnelToken` (id, tunnel_token), `BetaTunnelCertificate` (id `tcrt_…`, fingerprint, tunnel_id, expires_at). Max 2 non-archived certs per tunnel. A tunnel rejects all MCP traffic until at least one cert is registered. Added comprehensive MCP Tunnels section to `mcp.md`.
- **Dreams API now in Python (Python v0.117.0, 2026-07-16)** — `client.beta.dreams.*` is now available in the Python SDK (was TypeScript-only since v0.111.0). All 5 endpoints supported: `create`, `retrieve`, `list`, `archive`, `cancel`. Python's `list()` additionally accepts `created_at_gt` and `created_at_lt` datetime filters not yet in TypeScript. Requires `agent-memory-2026-07-22` beta header. Updated `managed-agents.md` Dreams section.
- **SecretStr credential security (Python v0.117.0)** — Sensitive credential fields (e.g., `tunnel_token`) are now wrapped in `SecretStr` to prevent accidental exposure in Python tracebacks / frame locals. Noted in `mcp.md` tunnel gotchas.
- **TypeScript v0.112.1–v0.112.3 (2026-07-17)** — Documentation updates only; no API or behavior changes.

### Files Modified

| File                | Change                                                                                                                                                                                                                                    |
| ------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `mcp.md`            | Added full MCP Tunnels section: concepts, tunnel endpoints, certificate endpoints, Python + TypeScript examples, type tables, gotchas; updated date and status line                                                                       |
| `managed-agents.md` | Updated Dreams section header to reflect Python parity (v0.117.0); added Python `list()` example with `created_at_gt` filter; updated gotchas; updated SDK changelog line; updated date                                                   |
| `sdks.md`           | Added Python v0.117.0 and TypeScript v0.112.0–v0.112.3 to version history table; updated date                                                                                                                                             |
| `README.md`         | Updated last-incremental-update date (2026-07-20); updated SDK versions (Python v0.117.0, TypeScript v0.112.3); updated mcp.md and managed-agents.md and sdks.md last-updated dates; added `mcp-tunnels-2026-06-22` to beta headers table |

---

## 2026-07-13 — Incremental Update

Sources: TypeScript SDK v0.111.0 changelog (2026-07-10), GitHub code search on anthropics/anthropic-sdk-typescript. Python SDK remains at v0.116.0 (no new release). Docs site (platform.claude.com/docs) returned HTTP 404.

### Changes

- **New API: Dreams (TypeScript v0.111.0, 2026-07-10)** — New beta endpoint for asynchronous memory-consolidation jobs. A Dream reads a memory store plus a set of session transcripts and writes consolidated memories into a new output memory store. Endpoints: `POST /v1/dreams`, `GET /v1/dreams/{dream_id}`, `GET /v1/dreams`, `POST /v1/dreams/{dream_id}/archive`, `POST /v1/dreams/{dream_id}/cancel`. Status lifecycle: `pending → running → completed | failed | canceled`. Requires `agent-memory-2026-07-22` beta header. Python SDK support not yet available. Added "Dreams API" section to `managed-agents.md`.
- **Session tool call permissions — `evaluated_permission` (TypeScript v0.111.0, 2026-07-10)** — `agent.tool_use` and `agent.mcp_tool_use` session events now carry an `evaluated_permission` field (`'allow' | 'ask' | 'deny'`). `'ask'` holds tool execution until a `user.tool_confirmation` event arrives with `result: 'allow' | 'deny'`. `'deny'` yields the call to consumers but does not execute it. The `SessionToolRunner` helper handles this flow automatically, including idle bounding: it stops after `maxIdleMs` (default 60 s) once `stop_reason: end_turn` is reached, with the countdown paused while confirmations are outstanding. Added "Session Tool Call Permissions" section to `managed-agents.md`.
- **No new Python SDK version** — Python SDK remains at v0.116.0 (released 2026-07-02). Dreams and `evaluated_permission` are TypeScript-only for now.

### Files Modified

| File                | Change                                                                                                                                                                                                                                             |
| ------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `managed-agents.md` | Added "Dreams API" section (endpoints, types, code example, gotchas); added "Session Tool Call Permissions" section (`evaluated_permission` flow, `user.tool_confirmation`, `SessionToolRunner` idle bounding); updated gotchas list; updated date |
| `sdks.md`           | Added TypeScript v0.111.0 to version history table; updated date                                                                                                                                                                                   |
| `README.md`         | Updated last-incremental-update date (2026-07-13); updated TypeScript SDK version (v0.111.0); updated file last-updated dates for modified files                                                                                                   |

---

## 2026-07-06 — Incremental Update

Sources: Python SDK v0.113.0–v0.116.0 changelog, TypeScript SDK v0.107.0–v0.110.0 changelog. Docs site (platform.claude.com/docs) returned HTTP 404 — data from official GitHub SDK repos.

### Changes

- **New model: `claude-sonnet-5` (Python v0.114.0 / TypeScript v0.108.0, 2026-06-30)** — New Sonnet generation added to SDK. Context window and pricing TBD — check Anthropic's official docs. Added to `MODELS.md`, `QUICK-REFERENCE.md`, `README.md`.
- **Managed Agents: event delta streaming (Python v0.115.0 / TypeScript v0.109.0, 2026-06-30)** — Session events now emit delta variants (e.g., `agent.message.delta`) for real-time incremental content delivery. Added new "Event Delta Streaming" section to `managed-agents.md`.
- **Managed Agents: agent overrides (v0.115.0 / v0.109.0, 2026-06-30)** — Sessions can override agent parameters (model, system prompt, max tokens) per-session without modifying the agent definition. Added "Agent Overrides" section to `managed-agents.md`.
- **Managed Agents: reverse pagination (v0.115.0 / v0.109.0, 2026-06-30)** — List endpoints now accept `order: "desc"` for newest-first pagination. Added "Reverse Pagination" section to `managed-agents.md`.
- **Managed Agents: vault credential injection scoping (v0.115.0 / v0.109.0, 2026-06-30)** — Vault credentials can now be scoped to specific MCP servers via `credential_scope`. Added "Vault Credential Injection Scoping" section to `managed-agents.md`.
- **Managed Agents: webhook events for agents and deployments (v0.115.0 / v0.109.0, 2026-06-30)** — Webhook callbacks can now be configured on both agent definitions and deployments. Added "Agent and Deployment Webhook Events" section to `managed-agents.md`.
- **New beta header: `agent-memory-2026-07-22` (Python v0.116.0 / TypeScript v0.110.0, 2026-07-02)** — Memory Stores API operations now require this beta header (SDK adds it automatically). Updated `managed-agents.md` Memory Stores section and `README.md` beta headers table.
- **Tool type strings updated to `20260318` (Python v0.113.0 / TypeScript v0.107.0, 2026-06-29)** — `web_search_20260318` and `web_fetch_20260318` are now the current versions. Updated `web-search.md` with correct latest type strings.
- **`user_profile_id` in `count_tokens` (v0.113.0 / v0.107.0, 2026-06-29)** — `count_tokens` endpoint now accepts `user_profile_id`; SDK sends it as `anthropic-user-profile-id` header. Added note to `token-counting.md`.
- **Async `count_tokens` bug fix (Python v0.113.0)** — Missing merge block for `output_format`/`output_config` in async Python `count_tokens` fixed. Added gotcha to `token-counting.md`.
- **TypeScript `BatchCreateParams.Request.params` restored (TypeScript v0.107.0)** — Type that was accidentally dropped during a codegen merge is restored. Noted in `sdks.md` version history.
- **SDK type cleanup (Python v0.115.1 / TypeScript v0.109.1, 2026-07-01)** — Nonfunctional types removed from both SDKs.
- **SDK versions updated** — Python v0.112.0 → v0.116.0, TypeScript v0.106.0 → v0.110.0.

### Files Modified

| File                 | Change                                                                                                                                                                                                        |
| -------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `MODELS.md`          | Added `claude-sonnet-5` to current models table and capability table; updated date and source version                                                                                                         |
| `QUICK-REFERENCE.md` | Added `claude-sonnet-5` to model IDs table; updated date                                                                                                                                                      |
| `managed-agents.md`  | Added sections: Event Delta Streaming, Agent Overrides, Reverse Pagination, Vault Credential Injection Scoping, Agent and Deployment Webhook Events, Memory Stores beta header; updated gotchas; updated date |
| `sdks.md`            | Added Python v0.113.0–v0.116.0 and TypeScript v0.107.0–v0.110.0 to version history; updated date                                                                                                              |
| `token-counting.md`  | Added `user_profile_id` in token counting section; added async bug fix note; updated date                                                                                                                     |
| `web-search.md`      | Updated tool type strings to `web_search_20260318` / `web_fetch_20260318`; updated date                                                                                                                       |
| `README.md`          | Updated last-incremental-update date; updated SDK versions; added `claude-sonnet-5` to model quick reference; expanded beta headers table; updated file last-updated dates                                    |

---

## 2026-06-29 — Incremental Update

Sources: Python SDK v0.112.0 changelog, TypeScript SDK v0.106.0 changelog. Docs site (platform.claude.com/docs) returned HTTP 403/404 — data from official GitHub SDK repos.

### Changes

- **`system.message` streaming events (Python v0.112.0 / TypeScript v0.106.0)** — The SSE stream now surfaces `system.message` events emitted by Anthropic's platform infrastructure (notices, alerts). Updated `streaming.md` event types table.
- **User Profile ID support (Python v0.112.0 / TypeScript v0.106.0)** — New `user_profile_id` parameter on `messages.create()` and `messages.stream()`. Sent as the `anthropic-user-profile-id` HTTP header. Use when acting on behalf of a party other than your organization. Requires the `user-profiles` beta header. Added to `messages-api.md` request parameters table.
- **New refusal category (API-level, both SDKs)** — Additional internal refusal category added to the API. Complements the previously documented `frontier_llm` category (added v0.109.1 / v0.104.1).
- **Memory tool parent-directory fix (Python v0.112.0)** — Memory tool in Managed Agents now correctly creates parent directories with proper permissions when writing memory files. Noted in `managed-agents.md` gotchas.
- **TypeScript x-stainless-helper fix (TypeScript v0.106.0)** — Single-source for `x-stainless-helper` header, corrected append semantics, and fallback middleware tagging unified. Internal SDK hygiene.
- **SDK versions updated** — Python v0.111.0 → v0.112.0, TypeScript v0.105.0 → v0.106.0.
- **No new models** — Model list unchanged from 2026-06-22 update.

### Files Modified

| File                | Change                                                                                      |
| ------------------- | ------------------------------------------------------------------------------------------- |
| `streaming.md`      | Added `system.message` event to SSE event types table; updated date                         |
| `messages-api.md`   | Added `user_profile_id` parameter to request params table; updated date                     |
| `sdks.md`           | Added Python v0.112.0 and TypeScript v0.106.0 to version history; updated date              |
| `managed-agents.md` | Added memory tool parent-dir fix to gotchas; updated date                                   |
| `README.md`         | Updated last-incremental-update date; updated SDK versions; updated file last-updated dates |

---

## 2026-06-22 — Incremental Update

Sources: Python SDK v0.110.0–v0.111.0 changelog, TypeScript SDK v0.105.0 changelog, platform.claude.com/docs (programmatic-tool-calling, tool-reference pages now accessible).

### Changes

- **New feature: Programmatic Tool Calling (GA)** — `code_execution_20260120`+ lets Claude write Python code that calls your tools inside the sandbox without per-tool model round-trips. Reduces billed input tokens 20–40% for multi-tool workflows. Requires `allowed_callers: ["code_execution_20260120"]` on tools. Available on Claude API, Claude Platform on AWS, Microsoft Foundry (not Bedrock/Vertex). Created new `programmatic-tool-calling.md`.
- **New code execution tool version: `code_execution_20260521`** — Latest version; discloses per-cell time limit in tool description. `code_execution_20260120` is still active (adds programmatic tool calling). Added to `tool-use.md` version table.
- **New tool definition properties documented** — `allowed_callers`, `eager_input_streaming`, `defer_loading`, `strict`, `input_examples` are all now GA. Updated `tool-use.md` with full property table and `defer_loading` + caching interaction.
- **Updated tool type strings** — `web_search_20260318` and `web_fetch_20260318` are the newest versions (add response-inclusion control). Added to `tool-use.md` version table.
- **Retired models removed from SDKs** — Python v0.109.2 and TypeScript v0.104.2 (2026-06-15) removed retired model identifiers from SDK type definitions. Note added to `MODELS.md`.
- **Refusal-fallback middleware tagging** — Python v0.111.0 (2026-06-18): refusal-fallback middleware requests are now tagged with `fallback-refusal-middleware`. Added to `sdks.md` version table.
- **Bedrock stream event type fix** — Python v0.110.0 (2026-06-18): Bedrock stream events now preserve correct types. Added to `sdks.md` version table.
- **TypeScript lazy tool JSON streaming** — TypeScript v0.105.0 (2026-06-18): partial tool JSON input is now lazily parsed during streaming (performance improvement). Added to `sdks.md` version table.
- **SDK versions updated** — Python v0.109.1→v0.111.0, TypeScript v0.104.1→v0.105.0.

### Files Modified

| File                           | Change                                                                                   |
| ------------------------------ | ---------------------------------------------------------------------------------------- |
| `programmatic-tool-calling.md` | **New file** — full reference for programmatic tool calling                              |
| `tool-use.md`                  | Updated built-in tool type strings; added Tool Definition Properties section             |
| `sdks.md`                      | Updated version history table (Python 0.111.0, TypeScript 0.105.0)                       |
| `MODELS.md`                    | Added retired-models cleanup note; updated source date                                   |
| `README.md`                    | Added programmatic-tool-calling.md to index; updated SDK versions and last-updated dates |

---

## 2026-06-15 — Incremental Update

Sources: Python SDK v0.107.1→v0.109.1 changelog, TypeScript SDK v0.102.0→v0.104.1 changelog, SDK `model_param.py` type definitions.

> **Note:** Anthropic documentation site (platform.claude.com/docs, docs.anthropic.com) continues to return HTTP 403 from this environment. Data sourced from official GitHub SDK repos.

### Changes

- **New model: `claude-fable-5`** — Completely new top-tier model family introduced in Python SDK v0.108.0 and TypeScript SDK v0.103.0 (2026-06-09). Supports **server-side fallbacks on refusal**. Context window and pricing TBD — check Anthropic's official docs. Added to `MODELS.md`, `QUICK-REFERENCE.md`, `README.md`.
- **New model: `claude-mythos-5`** — Production version of the mythos family (same SDK release as above). Supersedes `claude-mythos-preview`. Also supports server-side fallbacks on refusal. Added to all model references.
- **Server-side fallbacks on refusal** — New capability for `claude-fable-5` and `claude-mythos-5`: Anthropic's infrastructure can automatically switch models when a content policy triggers, without any client-side logic needed.
- **Client-side fallbacks middleware** — New pattern for providers that don't have server-side fallback support (Python SDK v0.108.0, TypeScript SDK v0.103.0). Documented in `sdks.md`.
- **Managed Agents deployments** — Python SDK v0.109.0 / TypeScript SDK v0.104.0 added support for deployment-based agent sessions with environment variable credentials. Added new "Deployments" section to `managed-agents.md`.
- **`frontier_llm` refusal category** — New stop/refusal reason added to the API (Python v0.109.1, TypeScript v0.104.1). Relevant when handling `stop_reason == "refusal"` responses.
- **SDK versions updated** — Python v0.107.1→v0.109.1, TypeScript v0.102.0→v0.104.1. Version history table in `sdks.md` updated.

### Files Modified

| File                 | Change                                                                               |
| -------------------- | ------------------------------------------------------------------------------------ |
| `MODELS.md`          | Added claude-fable-5, claude-mythos-5; updated capability table; updated source/date |
| `QUICK-REFERENCE.md` | Added claude-fable-5, claude-mythos-5 to model IDs table                             |
| `managed-agents.md`  | Added Deployments section (v0.109.0+); updated gotchas                               |
| `sdks.md`            | Added fallbacks middleware section; updated version history table                    |
| `README.md`          | Updated last-updated dates; SDK versions; model ID quick reference                   |

---

## 2026-06-08 — Incremental Update

Sources: Python SDK v0.105.2→v0.107.1 changelog, TypeScript SDK v0.100.1→v0.102.0 changelog, SDK `model_param.py` / `messages.ts` type definitions, both SDK READMEs.

> **Note:** Anthropic documentation site (platform.claude.com/docs, docs.anthropic.com) continues to return HTTP 403 from this environment. Data sourced from official GitHub SDK repos as before.

### Changes

- **New model: `claude-opus-4-6`** — Now used as the primary Opus example model in both Python and TypeScript SDK READMEs. Added to `MODELS.md` and `QUICK-REFERENCE.md`.
- **New model: `claude-opus-4-7`** — Identified in SDK type definitions. Added to `MODELS.md` and `QUICK-REFERENCE.md`.
- **New model: `claude-mythos-preview`** — Completely new model family. Identified in SDK type definitions (June 2026); full capability details not yet published. Added to `MODELS.md` and `QUICK-REFERENCE.md` with experimental notice.
- **Deprecated: `claude-opus-4-1` / `claude-opus-4-1-20250805`** — Marked deprecated in Python SDK v0.106.0 (2026-06-05). Updated `MODELS.md` and `QUICK-REFERENCE.md`.
- **Added older models to history** — `claude-opus-4-5`, `claude-opus-4-0`, `claude-sonnet-4-0`, `claude-3-haiku-20240307` added to `MODELS.md` previous models table.
- **New built-in tool versions** — `tool-use.md` and `web-search.md` updated with latest type strings: `web_search_20260209`, `web_fetch_20260309`, `web_fetch_20260209`, `code_execution_20260120`, `memory_20250818`, `text_editor_20250728`, `search_bm25_20251119`, `search_regex_20251119`.
- **Web Fetch tool** — New built-in tool for URL retrieval added to `web-search.md`.
- **TypeScript SDK middleware** — `sdks.md` updated with middleware API example (v0.101.0+).
- **SDK versions updated** — `sdks.md` version history table updated to Python v0.107.1, TypeScript v0.102.0.
- **Python SDK Foundry improvements** — `copy()` and `with_options()` fixed; x-api-key header bug fixed for Foundry API-key auth (v0.107.1).
- **TypeScript streaming fix** — `stop_details` now carried through beta `message_delta` accumulation (v0.101.0).

### Files Modified

| File                 | Change                                                                                               |
| -------------------- | ---------------------------------------------------------------------------------------------------- |
| `MODELS.md`          | Added claude-opus-4-6/4-7, claude-mythos-preview; deprecated claude-opus-4-1; expanded history table |
| `QUICK-REFERENCE.md` | Updated model IDs table                                                                              |
| `tool-use.md`        | Updated built-in tools section with latest type versions                                             |
| `web-search.md`      | Updated tool type strings; added web fetch tool section                                              |
| `sdks.md`            | Added middleware example; updated version history table                                              |
| `README.md`          | Updated last-updated dates; updated SDK versions                                                     |

---

## 2026-05-30 — Initial Full Crawl

Initial comprehensive crawl of Claude API documentation from public sources:

- GitHub: anthropics/anthropic-sdk-python (v0.105.2)
- GitHub: anthropics/anthropic-sdk-typescript (aws-sdk v0.3.1)
- GitHub: anthropics/anthropic-cookbook
- SDK examples, changelogs, and API reference files

> **Note:** Direct access to platform.claude.com/docs and docs.anthropic.com returned HTTP 403 from
> the crawl environment. Documentation was compiled from:
>
> 1. Official SDK README files and API reference files (api.md, helpers.md)
> 2. Official SDK example code
> 3. Anthropic Cookbook notebooks
> 4. SDK CHANGELOG files (for recent feature additions)
> 5. Claude's built-in knowledge (knowledge cutoff August 2025, plus SDK changelog data through May 2026)

### Files Created

| File                    | Description                                      |
| ----------------------- | ------------------------------------------------ |
| `README.md`             | Index of all documentation files                 |
| `MODELS.md`             | Current model IDs, capabilities, context windows |
| `QUICK-REFERENCE.md`    | Common code patterns for quick lookup            |
| `CHANGELOG.md`          | This file                                        |
| `authentication.md`     | API keys, headers, third-party platform auth     |
| `messages-api.md`       | Core Messages API reference                      |
| `streaming.md`          | SSE streaming, event types, delta types          |
| `tool-use.md`           | Function calling, agentic loop, built-in tools   |
| `prompt-caching.md`     | Cache control, TTL, pricing, best practices      |
| `extended-thinking.md`  | Thinking blocks, budget tokens, streaming        |
| `vision.md`             | Image inputs (base64, URL), supported formats    |
| `pdf-support.md`        | PDF document inputs                              |
| `batch-api.md`          | Async batch processing                           |
| `token-counting.md`     | Count tokens before sending                      |
| `rate-limits-errors.md` | HTTP errors, retry logic, limits                 |
| `sdks.md`               | Python and TypeScript SDK reference              |
| `agent-patterns.md`     | Prompt chaining, parallelization, routing, etc.  |
| `files-api.md`          | File upload/reference (beta)                     |
| `web-search.md`         | Built-in web search tool                         |
| `mcp.md`                | Model Context Protocol integration (beta)        |
| `managed-agents.md`     | Persistent agents, sessions, environments (beta) |
| `prompt-engineering.md` | Prompting techniques, JSON output, patterns      |
| `computer-use.md`       | GUI automation (beta)                            |
| `embeddings.md`         | Voyage AI embeddings for RAG                     |
| `citations.md`          | Inline document citations (beta)                 |
| `migrations.md`         | Model and API migration guides                   |

### SDK Features Confirmed (from CHANGELOG)

Most recent SDK releases (Python v0.100.0 – v0.105.2, May 2026):

- `claude-opus-4-8` model support (v0.105.0, 2026-05-28)
- Mid-conversation system blocks (v0.105.0)
- Usage token details (v0.105.0)
- `thinking-token-count` beta for streaming (v0.104.0)
- Self-hosted sandboxes in Managed Agents (v0.103.0)
- BetaManagedAgentsSearchResultBlock types (v0.102.0)
- Cache diagnostics beta support (v0.102.0)
- AWS client for Claude Platform (v0.101.0)
- Managed Agents multiagents, outcomes, webhooks, vault validation (v0.100.0)
