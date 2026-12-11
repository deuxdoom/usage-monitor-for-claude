# Codex API Reference

How the monitor reads Codex. Two independent sources answer two different questions, and keeping
them apart is deliberate - see [Why the two are never mixed](#why-the-two-are-never-mixed).

| Source | Answers | Module |
|---|---|---|
| App-server protocol | Which account, which plan, how much of each server quota is used | `codex_api.py` |
| Local session rollouts | How many tokens each model consumed on this machine | `codex_sessions.py` |

The Claude side of the same split is documented in [claude-api-reference.md](claude-api-reference.md).

## Requirements

Install Codex and sign in with ChatGPT first. An API-key-only account does not supply subscription
quota windows, so the bars stay unavailable for it. The monitor never reads Codex credentials -
authentication belongs to Codex itself.

## Server quotas: the app-server protocol

The monitor launches the installed native Codex CLI (or the IDE extension's binary) as a
short-lived app-server and talks to it over standard input/output. Analytics and the OpenTelemetry
exporter are switched off for that child process:

```
codex app-server -c analytics.enabled=false -c otel.exporter="none"
```

Four requests are made on one connection, then the process is terminated:

| # | Method | Purpose |
|---|---|---|
| 1 | `initialize` | Handshake, followed by an `initialized` notification |
| 2 | `account/read` | Identity and plan (`refreshToken: false`) |
| 3 | `account/rateLimits/read` | The quota windows and purchased credits (`excludeResetCreditDetails: true`) |
| 4 | `account/read` | Read again and compare - a mismatch means the account changed mid-read, and the whole result is discarded rather than pairing one account's identity with another's numbers |

### Fields read from `account/read`

Only three fields are used. The protocol carries no display name, so the account row falls back to
the blurred email - the same thing the Claude row does for an account without a name.

| Field | Used for |
|---|---|
| `type` | Must be `chatgpt`; anything else is reported as "ChatGPT sign-in required" |
| `email` | The account row, blurred until clicked |
| `planType` | The plan row shows the ChatGPT product name and tier. `prolite`, `pro`, and `promax` appear as ChatGPT Pro 100, Pro 200, and Pro 500, respectively. |

### Fields read from `account/rateLimits/read`

Windows come from `rateLimitsByLimitId.codex`, falling back to `rateLimits` on builds that do not
send the newer shape. Each entry contributes one usage bar:

| Field | Used for | Rejected when |
|---|---|---|
| `usedPercent` | Bar fill and percentage | Not a finite number, or negative |
| `windowDurationMins` | Window length, which decides the label and the time marker | Not an integer in 1..525600 |
| `resetsAt` | Reset countdown | Present but not a finite epoch inside a sane range |

The detail view sorts windows by duration. The bar view shows the shortest window and the next
distinct duration. A weekly-only window is centered across the two quota rows. A window without
`resetsAt` appears with a blank countdown.
In the popup, a window whose `usedPercent` is zero also keeps its empty gauge but shows no
countdown, elapsed-time text, dividers or time marker, even if `resetsAt` is present. Once the
reported usage is positive, those indicators use the server timestamp again. This display rule
does not alter the cached server timestamps used by the poll scheduler.

The same bucket carries `credits`, the credits bought for Codex usage beyond the plan's limits:

```json
"credits": { "hasCredits": true, "unlimited": false, "balance": "1250" }
```

`balance` is a decimal string counted in Codex credits, not in money - the response names no rate
between the two, so the popup shows it as credits ("1,250 credits available") in the extra-usage
section of the Codex view, and never as dollars. `unlimited: true` reads "Unlimited credits". An
account with `hasCredits: false` (the usual `"balance": "0"` of a plan that never bought any) shows
no section at all. The read is part of the `account/rateLimits/read` call the windows already
make, so it adds no request.

OpenAI's [pricing guide](https://learn.chatgpt.com/docs/pricing) confirms that additional credits
extend usage beyond included limits and that purchase prices and discounts depend on the plan
or agreement. The [student offer](https://developers.openai.com/community/students) gives one
concrete example, 2,500 credits equivalent to $100; that is not an account-specific exchange rate
in this protocol response. The monitor therefore displays the reported credits, not an inferred
dollar deposit or purchase history.

### Cadence and backoff

A successful read is followed by a cooldown equal to the refresh interval chosen in the tray menu
(see [configuration.md](configuration.md#polling-intervals)). Each consecutive failure doubles that
wait, capped by `max_backoff`. A failed read clears the previous account values rather than leaving
a stale account on screen.

The monitor sends `excludeResetCreditDetails: true` with `account/rateLimits/read`. This skips the
separate earned-reset credit detail lookup used when a window is exhausted; the monitor does not
display those details. Quota windows and purchased-credit balances still come from the same read.
The option is defined in the schema generated by the installed Codex CLI (verified with
`0.155.0-alpha.16.3`); OpenAI documents [generating the version-specific protocol schema](https://learn.chatgpt.com/docs/app-server#message-schema).

The extra lookup has previously stalled exhausted-window reads, and retrying alone still permits
two such failures in a row. Each request retains its 10-second timeout, and a read that fails with
`codex_account_error` runs once more in a fresh app-server before it counts as a failure, including
when an older app-server ignores the option. A missing or API-key login is reported at once,
since a second read would fail the same way.

The interval is passed in by the caller and this module keeps none of its own, so a change in the
tray menu reaches the Codex side on the next read rather than after the old wait runs out.

When the saved popup view is the bar, the app polls Codex from startup even if the tray tracks
Claude. This uses the existing active/idle cadence and reset alignment; the tray provider still
decides which provider's icon and threshold alerts are shown.

Opening a popup seeds its first frame from the app's completed account, local-token and
installation caches without waiting for an in-flight read. The bar refreshes server quotas only,
so a local rollout scan or version probe cannot delay its readings. The detail popup prepares
the Codex tab while Claude is visible and refreshes cached content in the background. Local
rollout offsets survive closing the popup, so reopening does not rescan every file from scratch.
All these caches remain in memory only; before the first account read finishes, the bar shows
missing readings rather than inventing zero usage.

The detail popup starts on the provider selected by `tray_provider`. Selecting Codex in the tray
menu therefore opens the Codex tab directly, including when returning from the bar to detail view.
The bar continues to show both providers regardless of that selection.

## Local tokens: session rollouts

Token counters are read from `sessions/**/*.jsonl` and `archived_sessions/**/*.jsonl` under
`CODEX_HOME` (default `~/.codex`). Only model names, timestamps and token counts are kept, and
only in memory.

Set `CODEX_HOME` before launching the monitor to point both the account reader and the local
totals at a different Codex home. This is independent of Claude's `--config-dir`, which selects
the Claude account and has no effect on Codex.

Two summary windows are produced, five hours and seven days. A server bar offers its expandable
detail only when a local window of the same length exists, so the two sides stay in step without
either repeating the other's numbers.

A rollout names its model in `turn_context`. A session imported into the desktop history has no
`turn_context` at all - there the model is in `session_meta.base_instructions.provenance.model`,
which is why an imported session is not reported as `Unknown`. Nothing else is read out of
`base_instructions`: it holds the full prompt text.

### Why the two are never mixed

Local token totals are **not** the numerator of the server quota:

- They can span **multiple Codex accounts** on the same machine, while the quota is one account's
- Cached input counts toward them, and reasoning is part of output
- An imported rollout stamps every record with the import time, so its tokens land in whichever
  window is current - the original timing is not in the file and is never invented

The detail panel of the longer window says this in its source note, once rather than under every open panel. The monitor never shows a Codex message count
or an estimated quota denominator, because neither can be derived honestly from these records.

## What Codex does not drive

The tray icon, its tooltip and the threshold alerts follow whichever agent the tray menu's
"Tray icon tracks" is set to; event commands always carry Claude quota state. The popup shows both
agents either way.

`icon_fields` and `tooltip_fields` name Claude API fields and are ignored while the tray follows
Codex, which always draws its shortest window on top and its longest below.

## Side effects

The monitor saves only its tray provider, refresh interval and popup view choices in
the settings file, using a temporary file in the same directory for replacement. Account and usage
data remain in memory. The delegated Codex process may write its own logs, databases or refreshed
credentials under its configured home, as Codex normally does. See
[PRIVACY.md](../PRIVACY.md) for the full account.
