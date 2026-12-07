# Fast Mode

> **Last updated:** 2026-12-07  
> **Sources:** platform.claude.com/docs/en/build-with-claude/fast-mode, platform.claude.com/docs/en/about-claude/pricing (Fast mode pricing), platform.claude.com/docs/en/release-notes/overview (Oct 15, Oct 22, Oct 30, Nov 9 and Nov 30, 2026), platform.claude.com/docs/en/models/fable-5-2/whats-new-fable-5-2, platform.claude.com/docs/en/models/opus-5-5/migration-guide, platform.claude.com/docs/en/build-with-claude/claude-models-on-google-cloud/anthropic-managed, platform.claude.com/docs/en/build-with-claude/refusals-and-fallback (Fallback for fast mode requests, 2026-12-07)

**Summary:** Up to 2.5x higher output tokens per second from the same model at premium pricing. Opt in with `speed: "fast"` on a Messages API request.

## Status (Nov 30, 2026)

| Model                               | Status                    | Beta header                                   | Platforms                                                                                       |
| ----------------------------------- | ------------------------- | --------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| Claude Fable 5.2 (`claude-fable-5-2`) | Available (launched Nov 9, 2026) | Not needed | Claude API; Claude Models on Google Cloud (Anthropic managed); Claude Models on Google Cloud (Google managed); Claude in Microsoft Foundry, deployments hosted on Anthropic (model ID `claude-fable-5-2-fast`). Messages API only (not listed for Managed Agents) |
| Claude Mythos 5.2 (`claude-mythos-5-2`) | Available (verified organizations only) | Not needed | Same platforms as Fable 5.2 per the fast mode page (Foundry ID `claude-mythos-5-2-fast`); the Nov 9 release note and pricing page mention only the Claude API |
| Claude Opus 5.5 (`claude-opus-5-5`) | Out of research preview   | Not needed (`fast-mode-2026-02-01` still accepted) | Claude API (including Managed Agents); Claude in Microsoft Foundry, deployments hosted on Azure; Claude Models on Google Cloud (Anthropic managed) (since Oct 22, 2026) |
| Claude Opus 5 (`claude-opus-5`)     | Research preview          | `fast-mode-2026-02-01` required               | Claude API (including Managed Agents)                                                           |
| Claude Opus 4.8 (`claude-opus-4-8`) | **Removed Nov 30, 2026** (deprecated Oct 30, 2026) | n/a | None: `speed: "fast"` on `claude-opus-4-8` now returns an error |

- **Fable 5.2, Mythos 5.2 and Opus 5.5:** no access request needed. They have a default fast mode rate limit in the Start, Build and Scale usage tiers. On Claude Models on Google Cloud (Google managed), Google Cloud manages rate limits and quotas and sets its own prices. Organizations in the Evaluation tier get it once they move to Start, Build or Scale.
> ⚠️ **Fast mode on Claude Opus 4.8 was removed on Nov 30, 2026** (deprecated Oct 30, 2026). Requests to `claude-opus-4-8` with `speed: "fast"` now return an error. Claude Opus 4.8 itself remains available: to stay on it, remove `speed` from your requests. To keep using fast mode, migrate to Claude Opus 5.5 (`claude-opus-5-5`) and keep `speed: "fast"` (no beta header). See [Migrating to Claude Opus 5.5 from Claude Opus 4.8](https://platform.claude.com/docs/en/models/opus-5-5/migration-guide#migrating-from-claude-opus-4-8): thinking runs on requests that omit `thinking`, the cache minimum drops to 512 tokens, and Priority Tier isn't supported on Opus 5.5.
>
> - **Managed Agents:** update each agent that sets `speed: "fast"` on Claude Opus 4.8. To stay on that model, send a `model` object that leaves out `speed` and repeats the settings you want to keep; the update creates a new agent version (see [Update semantics](https://platform.claude.com/docs/en/managed-agents/agent-setup#update-semantics) and [When a model is retired](https://platform.claude.com/docs/en/managed-agents/migration#when-a-model-is-retired)).
> - **Fallback:** if your fast mode requests can fall back to Claude Opus 4.8, check that fallback entry. [Fallback for fast mode requests](https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback#falling-back-from-fast-mode) says what to set for `speed` (with the SDK middleware, `speed: null` on each fallback entry; `"fast"` on an entry whose model has no fast mode makes the API reject the whole request up front).

- **Opus 5:** request access through your account manager or the [waitlist](https://claude.com/fast-mode), and keep sending the beta header.
- **Microsoft Foundry:** fast mode has its own model IDs ending in `-fast` (`claude-fable-5-2-fast`, `claude-mythos-5-2-fast`, `claude-opus-5-5-fast`). Send requests to a deployment of the fast model and leave out `speed`; setting `speed` on a standard deployment returns an error. Fable 5.2 / Mythos 5.2: deployments hosted on Anthropic; Opus 5.5: deployments hosted on Azure.
- **Not available:** Claude Platform on AWS, Amazon Bedrock, the Batch API, and Priority Tier commitments. (The official page lists the supported platforms and the Batch API / Priority Tier exclusions; the platform exclusions here are from the Oct 19 run and weren't restated on the page this run.)

## How it works

Same model weights and behavior, faster inference configuration. The gain is in output tokens per second (OTPS), not time to first token (TTFT), so it shows most when streaming.

## Basic usage

```python
import anthropic

client = anthropic.Anthropic()

response = client.messages.create(
    model="claude-opus-5-5",
    max_tokens=4096,
    speed="fast",
    messages=[
        {"role": "user", "content": "Refactor this module to use dependency injection"}
    ],
)

print(response.usage.speed)  # "fast" or "standard"
```

```typescript
import Anthropic from "@anthropic-ai/sdk";

const client = new Anthropic();

const response = await client.messages.create({
  model: "claude-opus-5-5",
  max_tokens: 4096,
  speed: "fast",
  messages: [
    { role: "user", content: "Refactor this module to use dependency injection" }
  ]
});

console.log(response.usage.speed); // "fast" or "standard"
```

For Opus 5, add `anthropic-beta: fast-mode-2026-02-01`.

## Pricing

Applies across the full context window, including requests over 200k input tokens.

| Model                           | Input          | Output         |
| ------------------------------- | -------------- | -------------- |
| Claude Fable 5.2                | $16 / MTok     | $80 / MTok     |
| Claude Mythos 5.2               | $16 / MTok     | $80 / MTok     |
| Claude Opus 5.5                 | $8 / MTok      | $40 / MTok     |
| Claude Opus 5                   | $10 / MTok     | $50 / MTok     |

Claude Opus 4.8 is no longer on the pricing page's fast mode table (its fast mode was removed Nov 30, 2026; it was $10 / $50).

Prompt caching multipliers and data residency multipliers apply on top of fast mode pricing.

## Rate limits

Fast mode has its own rate limit, separate from standard Opus limits. Over the limit, the API returns `429` with a `retry-after` header. Response headers:

| Header                                   | Description                                       |
| ---------------------------------------- | ------------------------------------------------- |
| `anthropic-fast-input-tokens-limit`      | Maximum fast mode input tokens per minute         |
| `anthropic-fast-input-tokens-remaining`  | Remaining fast mode input tokens                  |
| `anthropic-fast-input-tokens-reset`      | Time when the fast mode input token limit resets  |
| `anthropic-fast-output-tokens-limit`     | Maximum fast mode output tokens per minute        |
| `anthropic-fast-output-tokens-remaining` | Remaining fast mode output tokens                 |
| `anthropic-fast-output-tokens-reset`     | Time when the fast mode output token limit resets |

## Checking which speed was used

`usage.speed` is `"fast"` or `"standard"`. `speed: "fast"` on an unsupported model returns an error, and so does running out of fast mode rate limit or capacity (`429` or `529`). Exception: Claude Opus 4.6 with `speed: "fast"` and the beta header succeeds but runs at standard speed, and `usage.speed` says `"standard"`. On Claude Models on Google Cloud (Anthropic managed), that Opus 4.6 request returns `400` even with the header.

## Retries and falling back to standard speed

The SDKs retry fast mode `429`s up to 2 times by default, waiting for `retry-after`. To fall back to standard speed instead, set `max_retries=0` on the fast request, catch the rate limit error and resend without `speed`. Switching speed is a prompt cache miss: fast and standard requests don't share cached prefixes.

```python
import anthropic

client = anthropic.Anthropic()


def create_message_with_fast_fallback(max_retries=0, max_attempts=3, **params):
    try:
        return client.with_options(max_retries=max_retries).messages.create(**params)
    except anthropic.RateLimitError:
        if params.get("speed") == "fast":
            del params["speed"]
            return create_message_with_fast_fallback(max_retries=max_retries, **params)
        raise
    except (
        anthropic.APIStatusError,
        anthropic.APIConnectionError,
    ) as error:
        if isinstance(error, anthropic.APIStatusError) and error.status_code < 500:
            raise
        if max_attempts > 1:
            return create_message_with_fast_fallback(
                max_retries=max_retries, max_attempts=max_attempts - 1, **params
            )
        raise


message = create_message_with_fast_fallback(
    model="claude-opus-5-5",
    max_tokens=1024,
    messages=[{"role": "user", "content": "Hello"}],
    speed="fast",
    max_retries=0,
)
```

```typescript
import Anthropic from "@anthropic-ai/sdk";

const client = new Anthropic();

async function createMessageWithFastFallback(
  params: Anthropic.MessageCreateParamsNonStreaming,
  requestOptions?: Anthropic.RequestOptions,
  maxAttempts: number = 3
): Promise<Anthropic.Message> {
  try {
    return await client.messages.create(params, requestOptions);
  } catch (e) {
    if (e instanceof Anthropic.RateLimitError && params.speed === "fast") {
      const { speed, ...rest } = params;
      return createMessageWithFastFallback(rest);
    }
    if (
      e instanceof Anthropic.InternalServerError ||
      e instanceof Anthropic.APIConnectionError
    ) {
      if (maxAttempts > 1) {
        return createMessageWithFastFallback(params, undefined, maxAttempts - 1);
      }
    }
    throw e;
  }
}

const message = await createMessageWithFastFallback(
  {
    model: "claude-opus-5-5",
    max_tokens: 1024,
    messages: [{ role: "user", content: "Hello" }],
    speed: "fast"
  },
  { maxRetries: 0 }
);
```

## Related

- [Models](./MODELS.md)
- [Prompt Caching](./prompt-caching.md)
- [Rate Limits & Errors](./rate-limits-errors.md)
- [Fast mode (official)](https://platform.claude.com/docs/en/build-with-claude/fast-mode)
