---
title: "Keep leak-check strict: build credential-shaped fixtures at runtime, and never put a real host behind an example.* TLD"
module: "scripts/leak-check.sh (check 2, private-term blocklist) / tests that need credential-shaped URLs"
date: "2026-12-30"
problem_type: convention
component: tooling
severity: medium
applies_when:
  - "A test or fixture needs a URL carrying userinfo (a user and password before the @ and host) and leak-check flags it"
  - "A fixture needs a hostname and the tempting choice is a real internal host with its TLD swapped to example.*"
  - "Someone proposes a fixture exclusion, allowlist entry, or weaker regex in the publish gate"
symptoms:
  - "leak-check: CREDENTIAL-SHAPED URLS: tests/test_codex_dispatch_run.py:… on a deliberate test fixture"
  - "The private-term blocklist fires on a hostname inside an example.net fixture URL"
tags:
  - "leak-check"
  - "publish-gate"
  - "test-fixtures"
  - "credential-urls"
  - "sanitization"
---

# Keep leak-check strict: build credential-shaped fixtures at runtime, and never put a real host behind an example.* TLD

## Context

`scripts/leak-check.sh` is the gate before any push of this public mirror. Its second structural check flags every tracked line whose URL carries userinfo (scheme, `://`, user, colon, password, `@`, host), deliberately with no fixture exclusion: a credential URL in a test is indistinguishable from one in a config. When the dispatch runner's credential-guard tests arrived in PR #26, the scan fired three times on `tests/test_codex_dispatch_run.py`, whose whole point is to feed the guard URLs that look like production credentials.

Separately, the private-term blocklist (`scripts/leak-terms.local.txt`, gitignored and therefore absent from the tree; the script reads it when present) caught a real internal hostname that had been placed inside an `example.net` fixture URL. The `example.*` TLDs satisfy the structural checks, but the blocklist matches substrings anywhere in a tracked file, so a real host with its TLD swapped is still a leak.

## Guidance

1. **Shape the fixture, not the gate.** Assemble the credential at runtime so the source holds no credential-shaped literal while the string under test is unchanged:

   ```python
   # Assembled at runtime so the source holds no credential-shaped URL for leak-check to flag.
   USERINFO = "u" + ":" + "p"
   ...
   fh.write("db: postgres://%s@db-prod.example.com:5432/x\n" % USERINFO)
   ```

   (`tests/test_codex_dispatch_run.py` does exactly this.) The guard under test still sees the full URL: `postgres://` followed by `u:p@db-prod.example.com:5432/x`. (This doc splits it the same way, for the same reason.)

2. **Invent fixture hosts outright.** `db-prod.example.com`, `db-proxy.example.net`: names with no real counterpart. Never take a real host and change only its TLD; the blocklist does not care about TLDs.

3. **Do not add a fixture exclusion, `ALLOW:` entry, or weaker regex to admit a test.** The blocklist's per-term `ALLOW:<path>` exists for a term that legitimately appears in a named file, not for silencing a credential-shaped literal. A gate that knows about fixtures is a gate that can be taught to ignore a leak.

## Why This Matters

The mirror is public. The structural checks are the only defence that needs no local knowledge, so every exclusion added to them is a permanent hole for the next contributor who copies the pattern. Runtime assembly costs one line and keeps the scan's contract exact: no tracked byte sequence looks like a credential.

## When to Apply

- Any new test that exercises credential detection, URL parsing, or `.env` scanning.
- Any fixture URL, hostname or path copied from a real environment into a tracked file.
- Any proposed change to `scripts/leak-check.sh` that narrows what it flags.

## Examples

Flagged: the same `fh.write(...)` with the userinfo written inline, i.e. `postgres://` immediately followed by `u:p@db-prod.example.com:5432/x` as one literal.

Clean, same runtime value:

```python
USERINFO = "u" + ":" + "p"
fh.write("db: postgres://%s@db-prod.example.com:5432/x\n" % USERINFO)
```

## Related

- `tests/test_leak_check.py` — the gate's own tests.
- `docs/solutions/2026-07-21-openrouter-catalog-naming-reconciliation.md` — a leak-check that inspects only one form of an ID falsely passes; the same strictness principle from the other side.
