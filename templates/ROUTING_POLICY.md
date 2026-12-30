# Model Routing Policy

The master task-shape → executor table for the model router. Consulted at plan time (by `route-plan`) and at ad-hoc dispatch time (by the coordinator). Model *inventory* facts (install, parallel-viability, versions) live in `LOCAL_MODELS.md`; this file owns *routing*.

**Status:** v1. Codex cells are `❓` until proving runs populate them. Rows and initial leans seeded from a demand baseline (retro-routing your own recent plans — see the seeding note in `docs/routing-policy-spec.md`), which is *demand* evidence (retro-routed plans), not *outcome* evidence — so it sets rows and leans, it does not flip cells.

---

## 1. Constraint layer (overrides the task-shape table — always wins)

These are hard gates checked BEFORE the task-shape table. A task that matches a Codex-friendly shape but trips a constraint does not go to Codex.

- **PII-bound work NEVER routes to Codex** (local or cloud). Always llocal or coordinator. No override, no auto-mode exception. PII status is a property of the *task* (decided at routing time), not the directory. Both local backends behind `llocal` (Ollama, Magnitude) are "local"; Magnitude additionally needs `--pii` and its trust gates (`LOCAL_MODELS.md`).
- **Prod-credential block (the one that gates Codex on a working dir).** Default is **allow** — `.env` presence alone does not block. Block only when the dispatch dir holds a *live prod credential*:
  - a connection string with a **non-localhost host** in any `.env`/config file (the prod-DB case — serious and trivially detectable), OR
  - a file on the **prod deny-list** below.
  - Dev API keys, `localhost`/`127.0.0.1` URLs, and SaaS dev keys **pass**.
  - **On a host-detection block for an authoring unit, scrub into an isolated worktree — do not skip the repo.** Codex units are authoring-only (the coordinator owns execution + the verification gate, per the never-delegate set below), so Codex never needs the credential. Dispatch Codex into a fresh `git worktree` of the repo — a fresh worktree checks out tracked files only, so a gitignored `.env` is not carried in — then **re-run the detection scan against the worktree path**. Clean → dispatch `codex exec -C <worktree>`; the coordinator then reviews the diff, integrates it into the working tree, and runs the load-bearing check + tests against the real env (only the coordinator can — the worktree has no credential). Still-dirty (a tracked / non-gitignored prod credential the worktree can't drop) → **hard-skip** to a non-Codex executor.
  - **Deny-listed dirs (below) hard-skip always — no worktree attempt.** "Known-dangerous" is stronger than "scan came back clean"; a worktree could omit a gitignored deny-listed file and read clean, so the deny-list bypasses the scrub path entirely.
  - Dev-grade dirs (localhost / dev keys) dispatch **directly, worktree-free**. The worktree scrub is only for the host-detection block case — it does not reintroduce worktree ceremony for normal dev checkouts.
  - Detection: grep `.env`/config files in the dispatch dir for `://` values; extract the host (strip `user:pass@`); any host not in {`localhost`, `127.0.0.1`, `::1`, `0.0.0.0`, `*.local`} → block (or, per the above, scrub-into-worktree then re-scan).
  - **Prod deny-list** (known live-credential files — never send to Codex regardless of scan; replace the example with your own):
    - `~/work/payments-app/.env` (holds a live production database URL — EXAMPLE; list yours here)
    - *(append as encountered)*
  - **Verified dev-grade (Codex-eligible as-is; examples — record your own as you verify them):**
    - `~/work/main-app/apps/api/.env` (two dev API keys, no DB URL)
    - `~/work/main-app/apps/admin/.env` (localhost URLs + short dev secrets)
- **`codex cloud exec` = explicit per-unit approval, never auto.** It uploads the full repo to OpenAI — a distinct trust boundary from local `codex exec`. Requires a blocking yes/no per unit. Never selected by a latency/fan-out threshold. Never in auto mode.
- **Lane A (`ce-work-beta delegate:codex`) activates by typed argument only.** `work_delegate: codex` is NEVER persisted in any repo's `.compound-engineering/config.local.yaml` (ce-work-beta's config chain never consults the kill switch, so a persisted value would delegate while the router is off). Seed `work_delegate_sandbox: full-auto` only (sandbox key, never the activation key). ce-work-beta's yolo recommendation is always declined on work repos.
- **Never delegate (stays on coordinator):** architecture / API design, spec-writing-as-the-work, tiny edits (<~20 lines / single obvious change), anything needing session-scoped tools (MCP, browser, password-manager/secrets), destructive ops, GitHub mutations, the verification/review gate itself.

---

## 2. Task-shape → executor table

Match a unit's shape to a row; apply the constraint layer first. Each row lists one or more **candidate executors**; each candidate carries a state glyph (`✅`/`❌`/`❓`) = confidence it handles that shape well, from real router outcomes, and **exactly one `★`** marks the *preferred* candidate — what `route-plan` dispatches for a real (non-trial) assignment. Cell grammar, the `★` rule, and how a `❓` challenger earns a trial against a `★` incumbent are in §3.

| Task shape | Candidate executors (`★` = preferred) | Notes |
|---|---|---|
| impl-from-frozen-spec | codex-implementer ★❓ | Highest baseline demand. Needs frozen approach + per-unit tests. Credential-clean or dev-grade `.env` only. |
| bugfix-with-known-repro | codex-implementer ★❓ | Repro + expected behavior in the unit. |
| mechanical-refactor | codex-implementer ★❓ | Extract/rewire with tests; no design latitude. |
| CI/dep/test-bulk | codex-implementer ★❓ · codex-implementer:gpt-5.6-luna ❓ | Test authoring / dep bumps / tooling scripts from clear spec. A Codex candidate may carry a tier suffix; `route_pick` treats it as its own candidate and the manifest row carries it to `codex-dispatch-run`, which passes `-m`. Luna is the low-stakes challenger (fastest, cheapest tier per `CODEX_MODELS.md`); it earns ★ only through §3 outcomes. |
| batch-extraction (text/JSON) | qwen3.8-flash-next:gguf:q2 ★❓ (local-bench 2026-11-25: 18/20 agree, 20/20 complete, 5.0s/task vs qwen3.5 16/20, 18/20, 65.1s; ★ by maintainer sign-off 2026-11-25) · qwen3.5 ❓ · gpt-oss:20b ❓ · gpt-oss:120b ❓hq | Candidates are llocal models (pick the concrete tag per `LOCAL_MODELS.md`). Bulk structured extraction. Verify every item (llocal drops on timeout). `hq` = the higher-quality lane. |
| PII-batch classification | qwen3.8-flash-next:gguf:q2 ★❓ (local-bench 2026-11-25: 18/20 agree, 7.0s/task vs qwen3.5 16/20, 32.5s; ★ by maintainer sign-off 2026-11-25, effective on magnitude-egress-check pass 2026-11-26, Magnitude 0.3.2) · qwen3.5 ❓ · gpt-oss:20b ❓ | llocal models. Constraint layer forces local. Keep a deterministic ground-truth path. |
| vision / OCR batch | qwen3-vl ★❓ · llava ❓ | llocal vision model. Image → text. `qwen3-vl` (current-gen VLM) preferred over the dated `llava` (kept as fallback); pick the concrete tag per `LOCAL_MODELS.md`. `❓` until a real routed vision unit produces an outcome. |
| huge-context sweep | haiku-scout ★❓ | Read-only; `★` haiku-scout for cheap/fast. haiku-scout = the Agent tool with `model: haiku`, which resolves to the current cheap-tier Claude (Haiku 5.5, 1M ctx) as of 2026-12-30. **Escalate to codex-scout** when one big working context or an independent model helps (a coordinator judgment, not a candidate cell — scout lanes aren't a bake-off matrix). **Zero demand on execution plans** (baseline) — value is in research/planning, ad-hoc. |
| adversarial / second-opinion review | codex-scout ★❓ | Read-only, independent model. Note: reviewing Codex-*written* output is a never-delegate gate. |
| large-context code read / "where is X" | haiku-scout ★❓ | Cheapest read tier (Haiku 5.5, 1M ctx) — a mid-size repo fits one scout's context, so prefer one scout with the whole tree over several partial ones. |

**Coordinator-relative rate gap.** Offload pays more the wider the coordinator↔worker cost gap. Read the active session model at plan time: a frontier-tier session model → gap to the cheap tier (Haiku 5.5) is ~80–100x, offload is near-free; a mid-tier session model → gap ~20–40x. Codex under a ChatGPT plan is flat-rate (near-zero marginal until the usage window) but carries a minutes-scale latency tax — worth it for work that takes minutes anyway, a loss for small synchronous edits.

### Fallback ladder: a planned unit with no manifest row

At execution, a unit belonging to a plan may have no routing assignment, because the plan was never routed or because it was deepened after routing and the new U-ID never got a row. Work that unit inline, note the gap, and offer a `route-plan` run rather than picking an executor off this table on the spot. A plan's units are meant to be routed as a set, and a one-off pick made mid-execution is the kind of drift §5 exists to catch.

This governs **planned** units only. Ad-hoc (non-plan) dispatch straight from this table is a sanctioned path, as the intro states, and its outcome line has its own home (§6).

---

## 3. Cell format & flip thresholds

Each cell: `state (n=X: breakdown, last YYYY-MM-DD)` — e.g. `✅ (n=4: 3 clean, 1 fallback, last 2026-07-20)`.

**Multi-candidate cell grammar (§2 candidate lists).** A row's executor column lists candidates separated by ` · `. Each candidate is `<executor> [★]<state>[hq] [(n=X: breakdown, last YYYY-MM-DD)]`:
- `<executor>` — a policy executor name or a concrete llocal model tag (`qwen3.5`, `gpt-oss:20b`, `llava`), matching `LOCAL_MODELS.md`.
- `★` — attaches to the state of **exactly one** candidate per row = the **preferred** executor `route-plan` dispatches for a real (non-trial) assignment. Chosen by the auto-pick rule (R3) below, not hand-picked.
- `<state>` — `✅`/`❌`/`❓` as above, per candidate (each candidate earns its own state independently).
- `hq` — optional qualifier: this candidate is a *higher-quality* lane (seeded for quality over speed). Advisory only — it does **not** change selection logic; it records why the candidate was seeded.
- Sparse by construction: only migrated incumbents + deliberately-seeded challengers appear. No blanket shape×model backfill.

- **States:** `✅` verified-good · `❌` ruled-out · `❓` unknown (benchmark once, then record — never re-derive).
- **`❓ → ✅`** requires **2+ clean outcomes** (routed, survived the coordinator re-check, ≤1 fix round).
- **`✅ → ❌`** requires a **pattern** — 2–3 consecutive failures or a structural cause. Never flip on a single bad run (one failure is often a bad spec, not a bad executor).
- Increments and date stamps apply silently; **state changes (`✅`↔`❌`, new rows) need the maintainer's sign-off.**
- **Two authorization paths — R0 gates only the automated one.** A flip lands either via the **router-flywheel's proposal** (stays **R0-gated**: dry-run until the routing step has fired unprompted on 3 consecutive real plans — the "don't auto-learn until it's proven used" gate) **or** via the **maintainer's direct sign-off** on the 2+ clean outcomes above, which is **not** R0-gated. Cell *correctness* (is this executor good at this shape?) is independent of *adoption* (is the router used unprompted?); R0 governs the learning automation, not the maintainer's own evidence review. A bake-off that banks 2 clean wins can flip **now** on sign-off, even at R0 0/3 — the flywheel just can't propose it yet.

### Bake-off window — how a `❓` cell earns its verdict (the exploration budget)

A `❓` is **not** a reason to fall back to the coordinator — it's a standing invitation to gather 2–3 real outcomes and resolve the cell fast. The coordinator re-check bounds the downside (a wrong outsource is caught and redone, never shipped), so exploration is cheap: the default for a **verifiable, constraint-clean, cleanly-shape-matched** unit is to route it to the row's candidate executor as a **bake-off trial**, not to keep it in-house. `❓` means *run the bake-off*, not *play it safe*.

- **The re-check is the taster.** A trial **wins** = PASS, survived the coordinator re-check, ≤1 fix round; **loses** = re-check red / FALLBACK / >1 fix round. A **literal A/B** (candidate *and* coordinator on the same unit, compare) is the higher-fidelity option, reserved for expensive shapes where one head-to-head beats 3 serial trials.
- **Window = 2–3 trials per shape, early-stop.** 2 wins → `❓→✅`, close the window (don't keep testing a proven cell). 2 losses → `❓→❌` lean (after a look at bad-spec-vs-bad-fit — §3's "pattern, not one run"). 1–1 → the 3rd breaks the tie. The flip still needs the maintainer's sign-off.
- **Cost-aware — 2–3 is a ceiling, not a quota.** Cheap shapes (bulk extraction, small frozen-spec, where-is-X reads) spend the full window on real matching units freely. Expensive shapes (huge-context sweeps, large impls, latency-heavy Codex on a critical path) use the **smallest genuine representative unit**, or **one A/B**, or **defer** the bake-off to the next low-stakes matching unit — never force an expensive trial onto a critical path.
- **Tag it.** A bake-off dispatch is logged as an **exploration** trial (manifest / ad-hoc outcome ledger), so a loss reads as *data*, not a failure to explain away.
- **The window never opens for** (constraint layer + discipline floor still win): never-delegate shapes, PII / prod-credential-blocked units, and **bare units with no verify command** — no re-check = no taster = no safe bake-off. Route-out-at-`❓` applies only to verifiable, constraint-clean, shape-matched units.

### Candidate selection & bake-off scheduling (multi-candidate rows)

These four rules make selection on a candidate-list row **deterministic** — they are the spec that `bin/route_pick.py` enforces (given `shape`, `verifiable`, `low_stakes`, `constraint_clean`, it returns `(executor, is_bake_off_trial)`), so route-plan and ad-hoc dispatch pick the same executor every time. The constraint layer (§1) runs upstream and is passed in as `constraint_clean` — it is **not** re-derived here.

- **R3 — auto-pick `★` (which candidate is preferred).** The `★` is computed, not hand-set: it is the **highest verified cell** on the row (a `✅` candidate) if any `✅` exists; **else the incumbent-by-lean** — the currently-named/migrated model that held the row before challengers were seeded. **Tiebreak among multiple `✅`s = cost/size** — the cheaper / smaller candidate wins, using **local + factual data only** (model size from `LOCAL_MODELS.md`, local cost facts). Never consult an OpenRouter ranking, a benchmark score, or any community-signal / freshness-research field to break the tie — those are discovery inputs (§4), never selection inputs.
- **R4 — verify-gate.** A unit with **no load-bearing verify command** (`verifiable=False`) is **never** routed to a write-worker or a bake-off trial — no re-check = no taster = no safe outsource (extends the §3 bake-off-window "bare unit" floor). It goes to the coordinator, or to a read-only executor when the shape is read-only. `is_bake_off_trial` is always `False` in this case. *Consequence, by design:* a read-only `❓` cell (scout shapes) never earns a command-gated trial and so won't flip through `route_pick`. That's intended here — a read-only worker's output is verified as **claims, not a diff** (§6: `re-check n/a n/a`), so its bake-off resolves through the coordinator's claim-check, a path outside this command-centric helper. Formal read-only candidate-sets / a claims-verified trial path are **out of scope** (scout lanes are single-model; see Scope Boundaries) — deferred, not overlooked.
- **R5 — challenger-competes.** A `❓` challenger on a row is **eligible for a trial even when the row already has a `★✅` incumbent**. A proven incumbent does **not** freeze out challengers — a better/cheaper model can still earn its own cell. (Selection between them is R6.)
- **R6 — challenger-scheduling (low-stakes only).** On a shape-matched, `verifiable`, `constraint_clean` unit where a `❓` challenger exists: **if the unit is low-stakes** (small, cheap re-check, not on the critical path) → route it to the challenger; **otherwise** (high-stakes) → route to the `★` preferred and let the challenger wait for the next low-stakes unit. Bounded downside: the coordinator re-check still catches any challenger error, and important work never rides an unproven model. Accepted cost: a shape with few low-stakes units gathers challenger trials slowly (see Risks).
- **The trial tag (`is_bake_off_trial`).** Set whenever the chosen candidate's cell is still `❓` — routing to an unproven cell is itself an exploration whose outcome resolves it (per the bake-off window: `❓` means *run the bake-off*). So a `❓` challenger (low-stakes path) **and** a `❓ ★` incumbent (when it's still unproven) are both trials; a `✅ ★` is not, and the coordinator (verify-gate / constraint-blocked / no-match fallback) never is.

**Shipping router changes (fast-track).** Policy edits, catalog mirrors, proving-outcome logs, and cell flips ship as PRs to the ruleset-protected `main` (audit trail) on a **fast track — no required review, no wait for a separate merge request**: the coordinator opens the PR and self-merges (squash) immediately. The `main` ruleset enforces the flow (require-PR + no force-push/deletion) without gating on review or thread-resolution; advisory bot review may comment but never blocks. The one carve-out: a **cell state-change** (`❓→✅` / `✅→❌`) still gets the maintainer's §3 decision sign-off — surfaced for a yes — after which its flip PR fast-tracks like the rest.

### Challenger seeding — reopening a cell when the candidate set changes

`✅` means "incumbent proven," never "competition over." When the candidate set changes, `bin/challenger_seeding.py` **proposes** `❓` seeds into matching §2 rows — it is **emit-only** (mirrors `bin/openrouter_discovery.py`): it prints pasteable proposal lines the maintainer approves, and **never writes the policy file**. An approved seed becomes a `❓` candidate in the row and flows through `route_pick`'s existing trial path (§3 R5–R6, bake-off window) — no new cell state, no new routing branch.

Four triggers each propose one `❓` seed:

- **New catalog model** whose task-fit tag matches an existing shape row.
- **Plausible-untested candidate** — a catalog model whose task-fit tags intersect a row but which is absent from that row's candidate list.
- **Materially-changed `❌`** — a candidate currently `❌` whose catalog entry shows a new version → a re-try seed.
- **Stale `✅`** — a `✅` cell whose most recent evidence (cell `last` date, or a ledger record date when available) is older than the staleness age (**90 days, provisional — KTD7**).

"Plausibly serve" v1 = the catalog's per-model task-fit tags (the "Best for" data) intersected with the shape row; the mapping is kept **narrow** — no proposal beats flooding. Dedup is by canonical key (the OpenRouter naming-reconciliation lesson): a model already holding any state in a row gets no duplicate proposal, and a new model with no matching shape gets none. Seeds are sign-off-gated exactly like a flip — the flywheel (§4, R0-gated) may also surface them, but the maintainer disposes.

### Field-record evidence classes & the R19 decision threshold

The field-record ledger (`~/.claude/router-field-records.jsonl`, configurable — machine-owned per KTD1, never these cells) is the flywheel's second read surface. What a record can *propose* depends on its `kind`:

- **`real` / `fallback`** — a genuinely routed unit's outcome. **Flip-eligible**: counts toward `❓→✅` / `✅→❌` above. A routed unit's §6 manifest outcome line and its `real` ledger record are the **same event** — the flywheel dedups on `unit_ref` and counts it once.
- **`replay`** — a bake-off replay (a challenger re-running a completed unit; §2 runner). **Eligibility only**: replay margins support a challenger-**seed** proposal, never a cell flip. Replay is directional evidence that a candidate *might* serve; flips still require real routed outcomes plus sign-off.
- **`reverse-replay`** — an incumbent replayed for a margin (KTD4, spend-gated). Same eligibility-only class as `replay`.

**R19 decision thresholds — provisional (KTD7), revisited at the first flywheel evaluation.** No proposal fires for a cell below the record floor:

- **Minimum 5 records** per shape/candidate pair before any proposal.
- **Margin band ±10%** counts as "similar" (neither candidate meaningfully ahead).
- **Sampling: 100%** of eligible units (volume is scarce — sample everything).
- **Staleness age: 90 days** (also drives §3 stale-`✅` seeding above).

The floor is a real gate, not advice: below 5 records the flywheel proposes nothing for that pair. The threshold review fires at **5 records per pair or 6 weeks after the first ledger write, whichever comes first**, so the loop cannot stall silently under the floor. The R0 gate and sign-off flow are unchanged — R19 governs *how much evidence*, R0 governs *whether the automated proposer runs at all*.

---

## 4. Evidence rules

- **External research suggests; only local outcomes verify.** A freshness-research finding (a scoped web/community search, staleness-triggered on >90-day cells, offer-then-confirm) may annotate a cell or add a `❓` row. It NEVER flips a cell to `✅` — only real router outcomes do.
- The demand baseline (retro-routing your recent plans) sets which rows exist and the initial lean per row; it does not populate cells (retro-routing ≠ outcome).

---

## 5. Drift log (append-only)

When execution deviates from a routing assignment (circuit-breaker fallback, worker unavailable, coordinator judgment override), append a line here with rationale. The compounding/learning step reads this section + manifest outcome lines to propose cell updates. A pattern across entries (e.g., repeated latency-cited overrides) is a rule change, not N cell tweaks.

*(none yet)*

---

## 6. Outcome-line grammar (the flywheel's data contract)

Every routed unit emits **one** outcome line when it completes. Writers (codex-dispatch, and the coordinator for llocal/Claude-worker units) emit this exact shape; the `router-flywheel` reader parses exactly it. This section is the single source of truth — dispatch skills reference it rather than restating a divergent format.

**Home of the line:** a planned unit's line goes in its plan's routing-manifest `## Execution log`. Ad-hoc work with no manifest appends to `~/.claude/router-adhoc-outcomes.md` (append-only).

**Grammar** (single line, `·`-delimited — greppable, no parser needed):

```
U<N> · <executor> · <PASS|FAIL|FALLBACK> · re-check <cmd|n/a> <green|red|n/a> · <N> fix rounds · <ref|na> · <YYYY-MM-DD> [· base:<sha>]
```

- **`U<N>`** — the plan U-ID. For ad-hoc work with no plan, use a short slug (e.g. `adhoc:catalog-extract`).
- **`<executor>`** — a policy executor name: `codex-implementer[:<model>]` (the tier actually used, read from the run banner, e.g. `codex-implementer:gpt-5.6-luna`; bare `codex-implementer` on lines written before 2026-11-01), `codex-scout`, `llocal:<model>`, `haiku-scout`, `coordinator`.
- **status** — `PASS` (routed, survived the coordinator re-check) · `FAIL` (re-check red / empty diff / out-of-scope touch / hang) · `FALLBACK` (routed but the coordinator took over — always paired with a §5 drift line).
- **`re-check <cmd> <green|red>`** — the load-bearing command the coordinator re-ran, and its result. **Read-only workers** (scouts, vision reads) have no diff to re-run → `re-check n/a n/a`; their conclusions are still verified as claims, they just emit no command.
- **`<N> fix rounds`** — coordinator fix rounds after the worker's output before it passed (`0` = clean first try). A "clean" outcome for flip-counting (§3) = `PASS` with ≤1 fix round.
- **`<ref>`** — Codex session-id, llocal batch id, or `na`.
- **date** — `YYYY-MM-DD` the line was written (the reader treats a line as "new" if dated after the target cell's last-verified date).
- **`base:<sha>`** *(optional, trailing)* — the pre-unit base commit, the repo state the executor started from. Written by every §6 writer when a replay bundle was captured (see **Replay-bundle capture** below); it is what lets the bake-off runner replay the unit faithfully. **Located by its `base:` label, never by position** — a reader that indexes the first seven fields is unaffected, and lines predating this token (no `base:`) stay valid. Absent → the unit is unreplayable (pre-capture history); the historical sweep skips it.

**Required-field rules by executor class:**
- **Write-workers** (`codex-implementer`, llocal batch, coordinator writes): `re-check` must carry a real command + result; `<N> fix rounds` required.
- **Read-workers** (`codex-scout`, `haiku-scout`, vision reads): `re-check n/a n/a`, `0 fix rounds`.

**Examples:**
```
U2 · codex-implementer · PASS · re-check `pnpm test parser` green · 0 fix rounds · 01JABC…session · 2026-07-20
U5 · llocal:qwen3.5 · PASS · re-check spot-checked 12/12 items green · 1 fix rounds · batch-7f3 · 2026-07-21
U3 · haiku-scout · PASS · re-check n/a n/a · 0 fix rounds · na · 2026-07-21
U4 · codex-implementer · FALLBACK · re-check `pnpm build` red · 0 fix rounds · 01JXYZ…session · 2026-07-22
U6 · codex-implementer · PASS · re-check `pnpm test seeding` green · 0 fix rounds · 01JABC…session · 2026-07-23 · base:ba3f924
```

### Replay-bundle capture (feeds the bake-off runner)

When a **replay-eligible** unit completes, the same wrap-up step that writes its outcome line captures a **replay bundle** — the frozen inputs a challenger needs to re-run the unit later — by invoking:

```
bakeoff capture --unit-ref U<N> --namespace <plan-basename> --base-commit <pre-unit sha> \
  --spec-file <frozen spec> --verify-cmd <load-bearing check> [--first-shot-file <incumbent first output/diff>]
```

`<plan-basename>` is the plan filename without `.md` (e.g. `2026-07-23-002-feat-...-plan`); the SessionEnd sweep derives the same key from the manifest name (`<name>-routing.md` → `<name>`), so capture and sweep agree on the bundle path. Capture is what earns the trailing `base:<sha>` token; a unit with no bundle simply omits it.

**Scope (single-shot only, today).** Capture fires for units the shipped runner can actually replay — single-shot llocal-native shapes (batch-extraction, PII-batch, vision/OCR). Implementation-unit capture (saving the incumbent's first-shot **diff** for an agentic replay) is deferred to the U9 harness track; codex-dispatch impl units skip capture until then (the sweep would skip them anyway). A wrap-up that cannot capture logs a skip rather than failing the unit.

A bundle is a directory keyed by unit ref **under a per-plan namespace** (default root `~/.claude/router-replay-bundles/`, configurable) — `U1` is reused by nearly every plan, so `write_bundle` takes a `namespace` (a plan/repo-unique key) to keep captures from colliding; both components are validated as safe single path segments. It holds:

- `meta.json` — the pre-unit `base_commit`, the unit's `verify_commands`, and a `margin_limited` flag;
- `spec.md` — the frozen spec the unit was built from;
- `first_shot.patch` — the incumbent's **first** diff, pre-fix-rounds, kept separate from its shipped result. Missing → the bundle is `margin_limited` (the runner degrades to verify-only grading), **not rejected**.

`bin/field_records.py:write_bundle()` writes this layout. Before writing, it runs `scan_bundle_content()` — the **structural** patterns of `scripts/leak-check.sh` (absolute home paths, credential-shaped URLs, UUID-shaped ids) — over every bundle file; a hit **refuses** the write and logs the reason. (leak-check.sh's gitignored term-blocklist scan stays the push-time gate over tracked files; bundle content is transient and only the structural patterns apply.)

The outcome line and the bundle are written at the same moment, so `base:<sha>` in the line and the bundle dir stay consistent. `parse_outcome_line()` in the same module recovers the base commit label-first for readers that want it.

---

## 7. Gate-iteration protocol (what the coordinator may do with review-gate feedback)

When a plan defines a review gate (a checkpoint where the user reviews a unit's output before later units proceed) and that gate produces feedback, this section governs what happens next. It closes a gap that let feedback be treated as its own authorization: the coordinator dispatching remediation in the same turn it proposed it, with no line between fixing a unit and adding new scope.

**7.1 Classify each feedback item — the test keys on the unit's own spec.**
- **Correction** — the feedback changes only *how a unit meets its existing goal / files / verify*. It stays inside that unit's scope.
- **Addition** — the feedback adds a *new deliverable, goal, or surface not in any unit's spec*.
- The coordinator applies this test and **states its classification** as part of the confirm beat (7.3); the user can override. The test is mechanical on purpose — "it came up at the gate" does not make it a correction, and net-new work is never smuggled in as "iteration."

**7.2 Corrections inherit; additions get a row.**
- A **correction** inherits its unit's existing executor assignment and rides as additional **fix rounds** on that unit's outcome line (§6). The unit's assignment covers its own iteration — this is the part that is already coherent.
- An **addition** never rides an existing unit's dispatch. On explicit acceptance it lands as either (a) a **new manifest row** via a route-plan mini-pass (next highest sequential U-ID, one new Assignments row, merge-never-clobber — see the route-plan skill), or (b) a **logged follow-on** for later. The coordinator proposes which; the user picks. A logged follow-on goes in the manifest's `## Follow-ons` section — **not** the §5 drift log (§5 feeds the flywheel's cell-update proposals; a deferred addition is backlog, not a routing deviation, and would pollute that signal).

**7.3 Propose-confirm-dispatch — always.**
- Gate feedback is never self-authorizing. The coordinator **proposes** (classification + the remediation + its executor), waits for an explicit **go**, then **dispatches**. This holds even for in-scope corrections: the correction rides the unit's routing, but the *dispatch* still needs the confirm beat. Propose-and-dispatch in a single turn is the prohibited pattern.

Outcome lines for gate iterations follow §6 unchanged: a correction adds fix rounds to the existing unit's line; an accepted addition that becomes a new row gets its own line.
