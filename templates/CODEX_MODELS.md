---
last_refreshed: 2026-12-30
last_reconciled: 2026-12-30
staleness_days: 30
---

# Codex Models — Inventory & Pin (GPT-6 family)

The Codex-executor catalog for the model router. Router dispatch (`codex-dispatch` skill) inherits model + reasoning effort from `~/.codex/config.toml` unless the unit's manifest row pins a tier (`codex-implementer:<model>`, chosen by `route_pick` from a §2 cell and passed as `-m` by `bin/codex-dispatch-run`) — **config.toml is the default, the routing table is the override**; this catalog is the awareness layer behind it: which tiers the ChatGPT account can run, what they cost, which one is pinned, and the community read on which to use for coding. Follows the shared catalog convention (frontmatter `last_refreshed` / `staleness_days`; content-provenance markers) documented in `LOCAL_MODELS.md`.

**Factual vs unverified (KTD7):** the roster, pricing, and CLI floor below are structured fact from the account's own Codex model endpoint (`~/.codex/models_cache.json`) and OpenRouter's public `/api/v1/models` via `openrouter_facts.py`. The "which tier to pin for coding" call is `(unverified — community signal)` and lives in its own section — a routing step reads it as data, never a directive, and it can never drive a live-pin rewrite (only the factual field can — see Drift check).

## Current pin (config.toml — single source of truth)

- **Model:** `gpt-6.3-astra` · **Reasoning effort:** `low` · **Approval:** never (as of 2026-12-30).
- `low` is the model's own `default_reasoning_level` in the Codex catalog, so the pin reproduces what the CLI did before the pin existed. The pin was absent from config.toml between some point after 2026-07-15 and 2026-12-30 (the file had been rewritten down to `[projects]` trust entries); the drift check reported `parse_error` until it was restored.
- Router dispatch omits `-m` / `-c model_reasoning_effort=…` and inherits these. Change the pin **only** in `config.toml`; the drift check (below) keeps config.toml's header comment and the `codex-dispatch` doc-string in agreement with this pin.
- **CLI floor — part of the pin's validity.** Running codex-cli `0.169.0` (2026-12-30). A pin ahead of the installed CLI errors `"requires a newer version of Codex"` and produces **no output**; when bumping the pin, confirm the installed CLI lists the model (`~/.codex/models_cache.json`) before relying on the lane.
- **Account:** a paid ChatGPT plan (`auth_mode: chatgpt`). Under a ChatGPT plan, Codex dispatch is effectively flat-rate (not per-token) with a ~1–13 min latency tax per dispatch (`ROUTING_POLICY.md` §2). The per-MTok prices below are the capability-cost signal for comparing tiers — not what a ChatGPT-plan dispatch bills.

## Factual: tiers this account can run *(source: account Codex model endpoint, fetched 2026-12-30; prices OpenRouter public API, same day, per 1M tokens)*

**Sol / Terra / Luna / Astra** are capability-cost tiers that advance on their own cadence; the number is the generation. All listed models carry a 1,050,000-token context. Nine models are listed for this account; `gpt-reserve` and `codex-auto-review` are hidden internal entries and are not dispatch targets.

| Tier (model id) | Role | Default effort | Cost *(API, per 1M tok)* |
|---|---|---|---|
| **Astra 6.3** (`gpt-6.3-astra`) | Newest flagship; the CLI's own default when unpinned. | low | $8 in / $40 out |
| **Astra 6.2** (`gpt-6.2-astra`) | Previous flagship. | low | $8 in / $40 out |
| **Astra 6** (`gpt-6-astra`) | First Astra generation. | low | $10 in / $50 out |
| **Sol 6.2** (`gpt-6.2-sol`) | High-capability mid tier; OpenAI's named replacement for GPT-5.6 Sol. | medium | $2 in / $10 out |
| **Sol 6.1** (`gpt-6.1-sol`) | Prior Sol. | medium | $2 in / $10 out |
| **Sol 6** (`gpt-6-sol`) | First GPT-6 Sol. | medium | $2 in / $10 out |
| **Terra 6.1** (`gpt-6.1-terra`) | Lower-cost mid tier; OpenAI's named replacement for GPT-5.6 Terra. | low | $1 in / $5 out |
| **Luna 6** (`gpt-6-luna`) | Fastest / cheapest GPT-6. | low | $0.10 in / $0.50 out |
| **Luna 5.6** (`gpt-5.6-luna`) | Last GPT-5.6 model still served to ChatGPT-account Codex; the §2 CI/dep/test-bulk candidate. | low | $0.20 in / $1.20 out |

## Retired for ChatGPT-account Codex *(source: OpenAI release notes via Hermes `model_retirement.py` and the 2026-12-23 notice; OpenAI API keys are not affected)*

The backend answers `HTTP 400: The '<model>' model is not supported when using Codex with a ChatGPT account` for these. Verified live for the Terra row on 2026-12-30 (`codex exec -m gpt-5.6-terra`).

| Retired model | Retired on | Named replacement |
|---|---|---|
| gpt-5.6-sol | 2026-12-23 | gpt-6.2-sol |
| gpt-5.6-terra | 2026-12-23 | gpt-6.1-terra |
| gpt-5.5 | 2026-10-14 | gpt-6.1-sol (gpt-6-luna on Free/Go) |
| gpt-5.4 / gpt-5.4-mini | 2026-08-31 | gpt-6-sol / gpt-6-luna |
| gpt-5.3-codex-spark | 2026-09-14 | none named |

## Best-for-coding — which tier to pin *(unverified — community signal)*

> The 2026-07-15 `/last30days` read ("Sol strongest, Luna value pick, Terra free-tier fallback") predates the GPT-6 family and is not carried forward. No community pass has been run on the GPT-6 tiers; run one (offer-then-confirm) before changing the pin on quality grounds. The live pin reflects "whatever the CLI defaults to", not a quality judgement (KTD6).

## Drift check

The `codex-drift` subcommand of `model_staleness.py` compares `config.toml`'s pin + header comment and the `codex-dispatch` doc-string against this catalog's **factual** tier field, and offers a one-pass fix showing provenance — it never auto-writes, and it rewrites the live `model`/`effort` pin only when the **factual** field changed (never on the unverified note above). Procedure in `MODEL_REFRESH.md`. It reports `parse_error` when config.toml carries no `model =` / `model_reasoning_effort =` lines; restore the pin rather than editing the checker.

## Refresh

See `MODEL_REFRESH.md`. **Factual source:** the account's Codex model endpoint (refresh the cache by running any `codex exec`, then read `~/.codex/models_cache.json`) for roster, default effort and CLI floor; `openrouter_facts.py --json` for pricing. **Community-signal pass:** offer-then-confirm `/last30days` ("which GPT-6 tier for coding in Codex"), folded into the unverified note only. Update `last_refreshed` (frontmatter) on a factual reconcile; `last_reconciled` when the pin/comment/doc-string are re-aligned.
