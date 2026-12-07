# Inference Hooks

> **Last updated:** 2026-12-07  
> **Sources:** platform.claude.com/docs/en/manage-claude/inference-hooks, platform.claude.com/docs/en/release-notes/overview (Oct 20 and Dec 4, 2026), platform.claude.com/docs/en/manage-claude/inference-hooks-file-checks, platform.claude.com/docs/en/manage-claude/inference-hooks-configuration, platform.claude.com/docs/en/manage-claude/inference-hooks-endpoint (2026-12-07)

**Summary:** Inference hooks send each governed prompt in a Claude Enterprise organization to an AI security server that the organization (or its security vendor) runs, and wait for an allow or deny verdict before inference runs. Out of beta for Claude Enterprise organizations since Oct 20, 2026. Claude Platform (API) organizations are out of scope.

## How it works

1. A user submits a prompt on a governed surface (claude.ai, Cowork, Claude Code, Claude for Microsoft 365, Claude Tag, Claude in Chrome, and others, on web, desktop, mobile, CLI or Slack).
2. Anthropic sends an HTTPS `POST` with the conversation transcript to your endpoint, signed per [Standard Webhooks](https://www.standardwebhooks.com/) once your organization generates a signing secret.
3. Your server returns a verdict within the configured timeout (5 seconds by default): `{"action": "allow"}`, or a deny with a user-facing `deny_reason`.
4. On deny, the request never reaches the model; the user sees your reason plus a standing admin message, and the denial is logged in the Activity Feed.

Two hook events: `prompt` (once per governed inference request) and `tool_call` (when Claude's response contains tool calls, before any runs; only with **Validate tool calls** on, one verdict per response).

- Your server sees transcript text, tool calls and results, and text extracted from attachments. Prompt frames never carry raw file or image bytes, system prompts, tool definitions or Anthropic-internal context. (With [file checks](#file-checks-beta-dec-4-2026) on and **Send file content** on, file frames can carry the whole uploaded file.)
- If your server is unreachable, errors or times out, the failure handling setting decides: block, or allow without inspection. Sustained failures trip a circuit breaker that resets automatically.
- Rollout controls: shadow mode, a rollout percentage, and role exclusions.
- Verdicts are allow or deny only; rewriting or redacting is not supported. Image-only content isn't inspected.
- Not available on Amazon Bedrock or Google Cloud. Configuring requires the `organization:manage` permission (Owner and Primary owner).

## File checks (beta, Dec 4, 2026)

A file check sends a **file frame** for a file that a member uploads on claude.ai to your AI security server, before the file is stored or reaches Claude. In beta for Claude Enterprise organizations; some organizations, such as those on a HIPAA-ready Enterprise plan, can't use it.

1. A member attaches a file on claude.ai.
2. A file over your organization's size limit is refused, and no frame is sent.
3. Anthropic reads the file's sensitivity labels (Microsoft Purview / MIP labels).
4. Anthropic sends a file frame to your server. It holds the whole file only if **Send file content** is on. The upload waits.
5. Your server returns a verdict within the **File verdict timeout (ms)**.
6. `allow`: the file proceeds. `deny`: the upload is refused, and Anthropic doesn't store it or pass it to Claude.

File checks use the same endpoint, signing secret and **Failure handling** setting as prompt checks; shadow mode, the rollout percentage and **Limit by role** apply to them too. A member sees your `deny_reason` followed by your custom blocked prompt message. The frame is sent when the member attaches the file, not when they send the message.

| Setting | Values |
| ------- | ------ |
| **Check files** | Off by default |
| **Send file content** | Off by default; only while **Check files** is on |
| **File verdict timeout (ms)** | 1 to 10,000; default 10,000 |
| **Largest file size (MB)** | Whole numbers 1 to 30; default 30 (can't go above 30) |

**Update your server first.** A server that hasn't been updated for file frames normally answers `allow` to a frame type it doesn't recognize, so it allows every file whatever your **Failure handling** setting. **Test connection** sends only a test prompt, never a file frame.

### The file frame

Same endpoint, headers and signature as the other frames. Differences from the prompt frame: `type` is `"file"`; it has a `file` object and no `messages` or `model`; `session_id` is the conversation ID the app sent, or `null` (don't base a rule on it).

| `file` field | Type | Notes |
| ------------ | ---- | ----- |
| `file_name` | string | A long name can be cut, usually keeping the extension |
| `media_type` | string | Best effort; `application/octet-stream` when no type is known |
| `size_bytes` | integer or null | `null` when the size isn't known when the frame is sent |
| `sensitivity_labels` | object | Always present; `type` is `found`, `unreadable`, `not_applicable` or `not_checked` |
| `content` | object | Always present: the file itself, or why it isn't sent (for example `{"type": "not_sent", "reason": "not_enabled"}`) |

`found` adds `labels` (0 to 16 labels, each `{"type": "mip", "label_id", "entra_tenant_id"}`; an empty list means no label was found). `unreadable` and `not_checked` add a `reason` (`unreadable`: `encrypted`, `legacy_binary`, `damaged`, `too_large` or `null`). To decide on MIP labels alone, leave **Send file content** off and compare each `label_id` with the GUIDs your rule blocks (list sublabels too). A label is only text in the file, so a label rule catches mistakes, not a member who sets out to get around it.

### What file checks don't cover

Not a hard boundary. Not checked (or not always): Claude Code, Cowork, cloud sessions, the new version of projects, the Files API, Claude Tag and Claude in Chrome; content that a member doesn't upload on claude.ai (connector fetches, synced sources such as Google Drive, Slack / Teams / email files, meeting content); plain text or code files that the app reads itself and sends as text (only a prompt check sees that text, so keep **Check prompts and tool calls** on). In shadow mode or outside the rollout percentage, a file over the size limit isn't refused and gets no frame.

Covered: files attached in a chat (including the unified Claude experience) or a classic project, files attached from a connector and stored as files, project documents a member saves (or that Claude Code / Cowork on the member's computer writes), and files Claude saves to a project from its code environment. Desktop and mobile apps are included. See [File checks (official)](https://platform.claude.com/docs/en/manage-claude/inference-hooks-file-checks).

## Inference hooks vs. the Compliance API

|              | Inference hooks                         | Compliance API                          |
| ------------ | --------------------------------------- | --------------------------------------- |
| When it acts | Inline, before inference                | After the fact                          |
| What it does | Allows or denies each governed request  | Retrieves activity and content for audit |
| Direction    | Anthropic calls your server             | You call Anthropic's API                |

## Related

- [Compliance API](./compliance-api.md)
- [Inference hooks (official)](https://platform.claude.com/docs/en/manage-claude/inference-hooks)
- [Develop an Inference hooks integration (official)](https://platform.claude.com/docs/en/manage-claude/inference-hooks-endpoint)
- [Set up Inference hooks (official)](https://platform.claude.com/docs/en/manage-claude/inference-hooks-configuration)
- [File checks (official)](https://platform.claude.com/docs/en/manage-claude/inference-hooks-file-checks)
