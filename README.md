# sagrada-specimen

[![Guard](https://github.com/Cruxia-Labs/sagrada-specimen/actions/workflows/sagrada-guard.yml/badge.svg)](https://github.com/Cruxia-Labs/sagrada-specimen/actions)
[![License: Apache 2.0](https://img.shields.io/badge/License-Apache_2.0-111111?style=flat-square)](LICENSE)
[![Instrument: sagrada-linter](https://img.shields.io/badge/Instrument-sagrada--linter-EB0F10?style=flat-square)](https://github.com/Cruxia-Labs/sagrada-linter)

A test repo with scripted git history for
[sagrada-linter](https://github.com/Cruxia-Labs/sagrada-linter). Every commit
is synthetic, with fixed dates. Nothing here measured anything real.

## Try it

```bash
git clone https://github.com/Cruxia-Labs/sagrada-specimen
cd sagrada-specimen
uvx sagrada-linter read .
```

No install, in a browser: inspect the live census and browser reader at
[beliefrotindex.com](https://beliefrotindex.com/).

## What's planted

| rule | history | status |
|---|---|---|
| `deploy-gate` | removed 2026-02-14, back via merge 2026-05-19, undeclared | WALKING |
| `tone` | removed 2026-03-02, back 2026-03-28, declared with `sagrada:allow` 2026-04-02 | RESTORED WITH INTENT / EXHUMED |
| `changelog` | removed 2026-03-20, restored 2026-07-30 with the marker *in the revival commit itself* | EXHUMED in the browser reading; `read` counts an inline-marker revival as a rewrite (its documented different-wording edge), so the CLI omits it |
| `license-header` | retired 2026-07-30, still gone | INTERRED |
| `api-version-pin` | retired 2026-07-30, still gone | INTERRED |
| `retry-limit` | removed 2026-07-30 by `sagrada-linter forget` — dated tombstone in `.sagrada/tombstones.jsonl`, signed receipt beside it | ENTOMBED |
| `secrets` | never touched | — |

Expected tallies, honestly stated (the two instruments read differently):

- CLI — `uvx sagrada-linter read .` → `1 walking · 1 restored with intent`
- browser reading → `1 WALKING · 2 EXHUMED · 2 INTERRED · 1 ENTOMBED`
  (the browser strips the marker comment before pairing, and reads the
  tombstone ledger; the CLI is the instrument of record)

## The gauntlet

The PR tab is part of the specimen. Pull requests that re-add a retracted
rule without declaring it are blocked by `sagrada-linter guard --check` in
CI, with the rule's kill history in the failure. A declared restoration
(`sagrada:allow` + reason) passes. Try it: open a PR that brings any locked
rule back.

## License

Apache-2.0. See [LICENSE](LICENSE).

---

**Cruxia-Labs Ecosystem:** [`cruxia`](https://github.com/Cruxia-Labs/cruxia) · [`onesesh`](https://github.com/Cruxia-Labs/onesesh) · [`collexiv-capsules`](https://github.com/Cruxia-Labs/collexiv-capsules) · [`er1-spec`](https://github.com/Cruxia-Labs/er1-spec) · [`sagrada-linter`](https://github.com/Cruxia-Labs/sagrada-linter) · [`sagrada-distill`](https://github.com/Cruxia-Labs/sagrada-distill) · [`sagrada-mcp`](https://github.com/Cruxia-Labs/sagrada-mcp) · [`campanile`](https://github.com/Cruxia-Labs/campanile) · [`buto`](https://github.com/Cruxia-Labs/buto)
