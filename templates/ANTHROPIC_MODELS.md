---
last_refreshed: 2026-12-30
last_reconciled: 2026-12-30
staleness_days: 30
---

# Anthropic Models — Inventory & Task-Fit

The Anthropic-executor catalog for the model router: which Claude models exist, what each is best for, and what each costs, so a routing decision can compare Claude tiers on capability **and** cost. Follows the shared catalog convention (frontmatter `last_refreshed` / `staleness_days`; content-provenance markers) documented in `LOCAL_MODELS.md`.

**Why this catalog exists (kept in v1 deliberately).** For a route-sheet adopter whose orchestrator is **not** Claude, there is no system prompt naming the current model — this file is their only routing-usable Anthropic source. For the Claude-orchestrator case, the session prompt names the live model but carries no task-fit or price table; this catalog backstops the ambient roster with the comparison data the prompt doesn't hold.

**Factual vs curated (KTD7).** The roster (model IDs, context windows, API constraints) is factual, sourced from the `claude-api` skill's model catalog (skill cache dated 2026-11-03, read 2026-12-30). Per-MTok **pricing** is factual and was cross-checked on 2026-12-30 against OpenRouter's public `/api/v1/models` via `openrouter_facts.py`: all 15 rows agree. `GET /v1/models` was not run (no `ANTHROPIC_API_KEY` in the environment, `ant` CLI not installed). The **"best for" / "avoid"** task-fit is hand-curated from each model's published capabilities. No `/last30days` "which Claude model for what" pass has been folded in; the unverified-community layer is empty.

## Current models (factual roster + pricing; curated task-fit)

| Model | Model ID | Best for | Avoid | Cost/speed *(per 1M tok)* |
|---|---|---|---|---|
| **Fable 5.2** | `claude-fable-5-2` | Anthropic's most capable widely released model: the hardest reasoning, long-horizon autonomous runs. Successor to Fable 5.1 at a lower price. | Routine/bulk work (cost); ZDR orgs (needs 30-day retention); any harness that edits history (its history-editing check is enforced for every account). Start at effort `high`; gains above are uneven. | $8 in / $40 out. 1M ctx, 128K out. Thinking always on; turns can run minutes. |
| **Fable 5.1** | `claude-fable-5-1` | Still served. Same surface as 5.2 minus 5.2's four breaking changes. | New pins — 5.2 is cheaper and more capable. | $10 in / $50 out. 1M ctx, 128K out. |
| **Fable 5** | `claude-fable-5` | Legacy pin only. | New work. | $10 in / $50 out. 1M ctx. |
| **Opus 5.5** | `claude-opus-5-5` | **The `claude-api` skill's default model** and the frontier coordinator tier: long-horizon agentic, knowledge work, memory. Fast mode available ($8/$40). | Trivial/batch work better routed to Haiku 5.5 or a local model. Thinking cannot be disabled; forced `tool_choice` returns 400; effort default is `medium`, set it explicitly. | $4 in / $20 out. 1M ctx, 128K out. Half Fable 5.2's price. |
| **Opus 5** | `claude-opus-5` | Previous Opus; pin only for code already tuned to it. | New pins (5.5 is cheaper). | $5 in / $25 out. 1M ctx. |
| **Sonnet 5.5** | `claude-sonnet-5-5` | Speed and capability for everyday coding, agent, and enterprise work; the mid tier. Thinking-off route via `between_tools`. | The hardest reasoning (Opus 5.5 / Fable 5.2). Forced `tool_choice` returns 400; effort levels recalibrated vs Sonnet 5, re-sweep. | $2 in / $10 out (cache reads $0.10). 1M ctx, 128K out. |
| **Sonnet 5** | `claude-sonnet-5` | Previous Sonnet; intro pricing has ended. | New pins. | $2 in / $10 out. 1M ctx. |
| **Haiku 5.5** | `claude-haiku-5-5` | **The cheap read tier**: scouts, classification, bulk extraction, LLM judges. 1M context and adaptive thinking at a tenth of Haiku 4.5's price. | Deep reasoning or correctness-critical work. Prompts over 100K tokens bill $0.50/$2.50. No server-side refusal fallback. Effort default `medium`. | $0.10 in / $0.50 out. 1M ctx. Fastest tier. |
| **Haiku 4.5** | `claude-haiku-4-5` | Legacy cheap tier; still takes `budget_tokens`. | New pins — Haiku 5.5 is 10× cheaper with 5× the context. | $1 in / $5 out. 200K ctx, 64K out. |

- **Cost gaps (routing-relevant, per `ROUTING_POLICY.md` §2):** Fable 5.2 ($8/$40) → Opus 5.5 ($4/$20) → Sonnet 5.5 ($2/$10) → Haiku 5.5 ($0.10/$0.50) is an 80× drop top to bottom; the frontier-session-to-scout gap is now ~40–100×, not the ~5–10× the July catalog recorded. **Applied 2026-12-30 on the maintainer's say-so:** `ROUTING_POLICY.md` §2's scout rows now name Haiku 5.5 and the rate-gap paragraph carries these prices. The `haiku-scout` executor name and its `★❓` status are unchanged, so the §6 outcome log stays comparable.
- **Still active, not primary:** Opus 4.8 / 4.7 / 4.6 (`claude-opus-4-8` / `-7` / `-6`, $5/$25, 1M ctx; fast mode on 4.8 was removed 2026-11-30) and Sonnet 4.6 (`claude-sonnet-4-6`, $3/$15). **Mythos 5.2 / 5.1 / 5** (`claude-mythos-5-2` etc.) = the Fable equivalents without Fable's extra safety measures, verified organizations only, same price as the matching Fable.
- **Seen on OpenRouter only** *(unverified — single secondary source, 2026-12-30)*: `anthropic/claude-opus-5.6` ($4/$20) and `anthropic/claude-sonnet-5.6` ($2/$10). Neither appears in the `claude-api` skill catalog or the current Claude Code model list. Verify with `GET /v1/models` before pinning either; do not route to them from this note.

## Refresh

See `MODEL_REFRESH.md`. **Factual source:** the `claude-api` skill catalog (invoke the skill; its Current Models table carries a cache date), or `GET /v1/models` when a key or `ant auth login` is configured (roster + context windows); `openrouter_facts.py --json` for a pricing cross-check (`anthropic/*` rows, `pricing_prompt` / `pricing_completion` are per-token, multiply by 1e6). **Community-signal pass:** offer-then-confirm `/last30days` ("which Claude model for coding / agentic / cost-sensitive work"), folded into task-fit notes only and marked `(unverified — community signal)`. Update `last_refreshed` on a factual reconcile; `last_reconciled` when task-fit is re-curated.
