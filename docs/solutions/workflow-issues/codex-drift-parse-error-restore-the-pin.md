---
title: "codex-drift reports parse_error when config.toml has lost its pin — restore the pin, don't touch the checker"
module: "bin/model_staleness.py (codex-drift, _parse_config_pin) / templates/CODEX_MODELS.md"
date: "2026-12-30"
problem_type: workflow_issue
component: tooling
severity: medium
applies_when:
  - "A Codex catalog refresh, or any run of the codex-drift subcommand, prints 'parse error — config.toml: could not parse live model/effort pin'"
  - "CODEX_MODELS.md names a pinned model that no longer appears in the Codex CLI's own model list"
  - "Choosing a model_reasoning_effort value to pin alongside a model"
symptoms:
  - "codex-drift: parse error — config.toml: could not parse live model/effort pin"
  - "~/.codex/config.toml holds only [projects.*] trust_level tables; no model = or model_reasoning_effort = line"
  - "The catalog's Current pin section names a model the vendor has retired for ChatGPT-account Codex"
root_cause: config_error
resolution_type: config_change
tags:
  - "codex-drift"
  - "codex-pin"
  - "config-toml"
  - "model-catalog"
  - "reasoning-effort"
  - "model-staleness"
---

# codex-drift reports parse_error when config.toml has lost its pin — restore the pin, don't touch the checker

## Context

The Codex catalog (`templates/CODEX_MODELS.md`) treats `~/.codex/config.toml` as the single source of truth for the live pin: the `model =` and `model_reasoning_effort =` lines that `codex-implementer` inherits when a manifest row names no tier. `bin/model_staleness.py codex-drift` compares that pin, the config's header comment, the `codex-dispatch` skill's doc-string, and the catalog's factual tier table, and reports any disagreement.

On a refresh after five months, `codex-drift` reported `parse error — config.toml: could not parse live model/effort pin`. The config file had been rewritten down to `[projects."…"] trust_level = "trusted"` tables, which is what the Codex CLI writes when it records a trusted directory; the pin lines were gone. Meanwhile the catalog still recorded a `gpt-5.6-sol` pin, a model the vendor had retired for ChatGPT-account Codex two weeks earlier (the backend answers `HTTP 400 … not supported when using Codex with a ChatGPT account`). The checker was reporting exactly the situation it exists to catch; nothing in it was wrong.

## Guidance

1. **Read the parse error as "the pin is missing", not as a checker bug.** `_parse_config_pin` in `bin/model_staleness.py` looks for `^model = "…"` and `^model_reasoning_effort = "…"` and returns `parse_error` when either is absent. Restore the two lines (plus the header comment the drift check reads, `# … model <id>, effort <level>`) at the top of `config.toml`, above the first `[projects.…]` table. Top-level TOML keys must precede any table.

2. **Pin the CLI's effective default so the pin changes no behaviour.** Run a trivial `codex exec` and read the banner: `model: <id>` is what the CLI uses unpinned. Then read that model's `default_reasoning_level` from `~/.codex/models_cache.json` (the CLI refreshes this file on every run; each entry also lists `supported_reasoning_levels`). Pin those two values. A pin chosen this way is a bookkeeping change the catalog machinery can read, not a quality decision; a quality-driven change still goes through the catalog's offer-then-confirm path.

3. **The banner's `reasoning effort: none` is not a value you can pin.** It means the CLI sent no effort and the backend applied the model's default. Writing `model_reasoning_effort = "none"` fails every request with `Unsupported value: 'none' is not supported with the '<model>' model. Supported values are: 'low', 'medium', 'high', 'xhigh', and 'max'.` Use the `default_reasoning_level` from the models cache instead.

4. **Refresh the catalog from the account's own model list, not from memory.** `~/.codex/models_cache.json` is the roster this account can actually run; a model absent from it is retired or not entitled, whatever the vendor docs say. Pricing comes from `bin/openrouter_facts.py --json` (`pricing_prompt` / `pricing_completion` are per token; multiply by 1e6 for per-MTok).

5. **Verify in this order:** `python3 bin/model_staleness.py codex-drift` prints `Codex pin / comment / doc-string agree; no drift`; the repo test suite passes (`python3 -m unittest discover -s tests`); a `codex exec` banner shows the pinned `model:` and `reasoning effort:`.

## Why This Matters

A pin that silently disappears leaves every dispatch on whatever the CLI happens to default to, while the catalog and skill wording keep asserting a model that may no longer exist. The drift check is the only thing that notices, and its message is easy to misread as its own defect. Editing the checker to tolerate a missing pin would remove the signal; pinning an arbitrary effort would change dispatch behaviour under the guise of bookkeeping.

## When to Apply

- Any `codex-drift` parse error.
- Any catalog refresh where the recorded pin is older than the Codex CLI's current model generation.
- Any time a `model_reasoning_effort` value is chosen for `config.toml`.

## Examples

Before (header of `~/.codex/config.toml`):

```toml
[projects."/path/to/some/repo"]
trust_level = "trusted"
```

After:

```toml
# Codex pin: model gpt-6.3-astra, effort low (the CLI default for this model as of 2026-12-30).
model = "gpt-6.3-astra"
model_reasoning_effort = "low"

[projects."/path/to/some/repo"]
trust_level = "trusted"
```

`codex-drift` before: `parse error — config.toml: could not parse live model/effort pin`. After: `Codex pin / comment / doc-string agree; no drift`.

## Related

- `templates/CODEX_MODELS.md` → Drift check section (states the same rule in one line).
- `templates/MODEL_REFRESH.md` → Codex pin-drift detection (F3).
- `docs/solutions/2026-07-22-local-drift-narrow-fixtures-hid-parser-bugs.md` — the sibling checker in the same file, and why its fixtures must include the missing-form case.
