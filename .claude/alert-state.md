# Claude API alert state

Maintained by the weekly routine in `.claude/docs-sync-routine.md`. Do not edit by hand unless you are fixing the state.

**Release notes covered through:** 2026-12-22

## Model status (from the model deprecations page)

| API model name | Current state | Deprecated | Tentative retirement date |
| :---- | :---- | :---- | :---- |
| claude-fable-5-2 | Active | N/A | Not sooner than November 9, 2027 |
| claude-mythos-5-2 | Active | N/A | Not sooner than November 9, 2027 |
| claude-fable-5-1 | Active | N/A | Not sooner than September 1, 2027 |
| claude-mythos-5-1 | Active | N/A | Not sooner than September 1, 2027 |
| claude-fable-5 | Active | N/A | Not sooner than June 9, 2027 |
| claude-mythos-5 | Active | N/A | Not sooner than June 9, 2027 |
| claude-mythos-preview | Deprecated | June 9, 2026 | To be announced |
| claude-opus-5-6 | Active | N/A | Not sooner than December 21, 2027 |
| claude-opus-5-5 | Active | N/A | Not sooner than September 22, 2027 |
| claude-opus-5 | Active | N/A | Not sooner than July 24, 2027 |
| claude-opus-4-8 | Active | N/A | Not sooner than May 28, 2027 |
| claude-opus-4-7 | Active | N/A | Not sooner than April 16, 2027 |
| claude-opus-4-6 | Active | N/A | Not sooner than February 5, 2027 |
| claude-opus-4-5-20251101 | Deprecated | November 23, 2026 | January 22, 2027 |
| claude-opus-4-1-20250805 | Retired | June 5, 2026 | August 5, 2026 |
| claude-opus-4-20250514 | Retired | April 14, 2026 | June 15, 2026 |
| claude-sonnet-5-6 | Active | N/A | Not sooner than December 21, 2027 |
| claude-sonnet-5-5 | Active | N/A | Not sooner than September 28, 2027 |
| claude-sonnet-5 | Active | N/A | Not sooner than June 30, 2027 |
| claude-sonnet-4-6 | Active | N/A | Not sooner than February 17, 2027 |
| claude-sonnet-4-5-20250929 | Retired | September 30, 2026 | November 30, 2026 |
| claude-sonnet-4-20250514 | Retired | April 14, 2026 | June 15, 2026 |
| claude-3-7-sonnet-20250219 | Retired | October 28, 2025 | February 19, 2026 |
| claude-haiku-5-5 | Active | N/A | Not sooner than October 7, 2027 |
| claude-haiku-4-5-20251001 | Active | N/A | Not sooner than October 15, 2026 |
| claude-3-5-haiku-20241022 | Retired | December 19, 2025 | February 19, 2026 |
| claude-3-haiku-20240307 | Retired | February 19, 2026 | April 20, 2026 |

## Alert log

- 2026-12-28: Claude Opus 5.6 launched (`claude-opus-5-6`, Dec 21, 2026; $4/$20 per MTok, same as Opus 5.5). Not a drop-in swap: 30-day data retention required unless eligible for ZDR, and edits to earlier turns can return 400.
- 2026-12-28: Claude Sonnet 5.6 launched (`claude-sonnet-5-6`, Dec 21, 2026; $2/$10 per MTok, same as Sonnet 5.5). Not a drop-in swap: thinking can't be turned off, default effort drops from `high` to `medium`, and edits to earlier turns can return 400.
- 2026-12-21: Managed Agents cloud sandboxes with `limited` networking: Claude API calls (other org's key, creating/updating agents/sessions/vaults, memory stores) now fail with 400/403/404, rolling out in stages from Dec 14, 2026; move the calls out of the sandbox.
- 2026-12-21: Claude API/Console/claude.ai TLS certificates moving to P-384 keys (announced Dec 18, 2026); clients on TLS 1.2 without P-384 fail the handshake; enable TLS 1.3 or P-384 and remove cert pins. TLS 1.3 will be required in the future.
- 2026-12-07: Claude Sonnet 4.5 retired (Nov 30, 2026; switch to `claude-sonnet-5-5`); fast mode removed on Claude Opus 4.8 (Nov 30, 2026; switch to `claude-opus-5-5` or drop `speed`). Sent by the last knowledge-base sync run.
