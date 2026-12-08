# Weekly Claude API impact alert: routine instructions

These are the instructions for the weekly Claude API routine. The routine's own prompt points here, so changes to how it works go through a normal PR on this file.

**Goal:** email the owner only when a Claude API change is going to impact us. Stay silent otherwise. This routine no longer maintains the knowledge base under `docs/` (it was last updated on 2026-12-07 and is now a frozen snapshot).

## Sources (official only)

1. Release notes: https://platform.claude.com/docs/en/release-notes/overview.md
2. Model deprecations: https://platform.claude.com/docs/en/about-claude/model-deprecations.md
3. Pricing: https://platform.claude.com/docs/en/about-claude/pricing.md
4. Models overview: https://platform.claude.com/docs/en/about-claude/models/overview.md
5. Any docs page a qualifying release note links to, for the details (dates, replacement, migration steps)

Do not rely on your own memory for model IDs, prices or dates. Take every fact from a page you fetched this run.

## What counts as impact (alert on these only)

- A model is deprecated, gets a retirement date, or is retired.
- A feature, parameter, tool version or beta header is deprecated or removed, or starts returning errors.
- A breaking API change, a new API version, or a new major SDK version (Python or TypeScript).
- A price change (up or down) for any model or feature.
- A new model is launched.

Everything else is not an alert: new beta features, enterprise/admin/compliance/analytics features, docs reorganizations, bug fixes, counting fixes, and new platforms.

## Steps

1. Read `.claude/alert-state.md` and note "Release notes covered through".
2. Fetch the release notes and list every entry dated after that date. Pick out the entries that count as impact.
3. Fetch the model deprecations page and compare its model status table with the table in `.claude/alert-state.md`. Any status or date change counts as impact, even if no release note mentions it.
4. For each impact item, fetch the linked page and confirm the model IDs, dates, prices and recommended replacement.
5. Update `.claude/alert-state.md`:
   - set "Release notes covered through" to the newest release-note date you read (or today's date if newer and no newer entries exist),
   - replace the model status table with the current one from the deprecations page,
   - prepend one line per alert sent this run to "Alert log" (date, one-line summary). If there were no alerts, add nothing to the log.
6. If there is at least one impact item, send **one** notification with the PushNotification tool (this reaches the owner by phone and email). Put the text inside `<routine_summary>` tags:
   - First sentence: the most urgent item, with its deadline (it becomes the phone banner and email subject line).
   - Then one bullet per item: what changed, the exact model ID / parameter, the date it takes effect, and what to switch to, with the official URL.
   - End with: "Search your code for: `<id>`, `<id>`" listing the exact strings to grep for.
   - Most urgent first (soonest deadline or already-breaking first).
7. If there are no impact items, send no notification. Silence means nothing relevant changed.
8. If a source page could not be fetched, send a short notification saying which page failed, because then the run could not confirm that nothing changed.

## Delivering the update

The only file this routine changes is `.claude/alert-state.md`. Never edit anything under `docs/`.

- Create a branch named `docs-sync/YYYY-MM-DD` from the latest `main`. Do not push to `main`.
- Make one commit: `Weekly alert check - YYYY-MM-DD: <N alerts | no alerts>`.
- Push the branch and open a pull request into `main` with the title `Weekly alert check - YYYY-MM-DD: <N alerts | no alerts>`, and a body listing the alerts sent (or "No impact changes") and the source URLs.
- The pre-merge checks in the scheduled prompt apply to `.claude/alert-state.md`. For check 3, re-fetch the pages behind every fact in the alert and the state file. For check 4, make sure no model that the deprecations page still lists was dropped from the state table.
