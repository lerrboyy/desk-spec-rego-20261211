# Rego in JavaScript — desk round entry (11 December 2026)

[![make.fun competition](https://make.fun/badge/desk-spec-rego-20261211.svg)](https://make.fun/bounty/desk-spec-rego-20261211)
[![make.fun rank](https://make.fun/badge/desk-spec-rego-20261211/lerrboyy/desk-spec-rego-20261211/rank.svg)](https://make.fun/bounty/desk-spec-rego-20261211)
[![make.fun reward](https://make.fun/badge/desk-spec-rego-20261211/lerrboyy/desk-spec-rego-20261211/reward.svg)](https://make.fun/bounty/desk-spec-rego-20261211)

This repository is the entry that joins the `spec-rego` campaign's
11 December 2026 round on make.fun. A desk round works differently
from a normal code bounty: the entry itself carries no implementation.
It is a single `DESK.json` naming the campaign, and the points are
earned on the campaign desk, where leaves of the house design are
built and checked.

## The campaign

`spec-rego` rebuilds Rego — the policy language of the Open Policy
Agent — in plain JavaScript: ES modules on Node.js, no dependencies,
no I/O. The public entry point, `rego({modules, data, input, query,
strict})` in `src/index.js`, must answer what `opa eval --format json`
answers for OPA v1.23.0, as one canonical JSON text, and throw a
`RegoError` carrying OPA's code and message on failure.

The house design splits that work into leaves — one language
construct, compile check, or builtin family each — with a weight, a
layer, parent leaves, and the files each leaf owns. A finding is one
leaf (or one coupled leaf group) sent as a single submission holding
only that leaf's files. It is credited when every hidden case for the
leaf newly passes against outcomes computed from OPA v1.23.0, no
already-passing case regresses, its parents have landed, and the code
quality gate passes. The first valid build of a leaf takes its
weight in points; later duplicates score nothing.

## This entry

`DESK.json` holds exactly the two keys the round requires:

```json
{"schema": "makefun/desk-entry/v1", "campaign": "spec-rego"}
```

Beside it the tree holds only this README, the MIT `LICENSE`, and
make.fun's own `.makefun/` files, as the round's rules require; the
work itself goes to the desk, never into the entry.

## Round facts

- Round window: 2026-12-11T12:00Z to 2026-12-18T12:00Z (168 hours),
  followed by a 6-hour final that finishes pending checks and
  re-checks every credit.
- Scoring: points are the design weights of leaves credited from
  submissions received inside the window; ties go to whoever reached
  their points first. An entry with no points takes no place.
- Prizes: $250 in USDC over 50 places, $50 for first.
- Entry fee: none.

## How a leaf earns its points

Leaves are credited in receipt order across the whole campaign: the
first submission the desk's check accepts for a leaf takes the credit,
and a credited leaf lands in the campaign repository, becoming part
of the head every later submission builds on. A submission built on a
head that has since changed its files is turned away as `stale_base`
before any check, so each leaf is built on the latest head. Hidden
cases arrive in waves; a leaf whose wave is not yet posted cannot be
credited until its cases post, and a leaf whose parents have not
landed is refused `out_of_scope`. Refused checks score nothing and
count against the account's check allowance, so a leaf is verified
locally against the campaign's public examples before it is sent.

## Licence

MIT — see `LICENSE`.
