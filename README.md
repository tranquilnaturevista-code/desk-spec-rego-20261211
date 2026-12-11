# Rego in JavaScript desk round: Friday 11 December 2026

[![make.fun bounty](https://make.fun/badge/desk-spec-rego-20261211.svg)](https://make.fun/c/desk-spec-rego-20261211)
[![rank](https://make.fun/badge/desk-spec-rego-20261211/tranquilnaturevista-code/desk-spec-rego-20261211/rank.svg)](https://make.fun/c/desk-spec-rego-20261211)
[![reward](https://make.fun/badge/desk-spec-rego-20261211/tranquilnaturevista-code/desk-spec-rego-20261211/reward.svg)](https://make.fun/c/desk-spec-rego-20261211)

Entry for the make.fun bounty
[Rego in JavaScript desk round: Friday 11 December 2026](https://make.fun/c/desk-spec-rego-20261211).

This is the whole entry for a round of the spec-rego build on make.fun: one
file, `DESK.json`, naming the campaign the entry joins, beside this README and
its `LICENSE`. The entry carries no work. Points come from the leaves of the
design the campaign's desk credits while the round is open, each one a
submission the desk checked on the house's hidden cases against OPA v1.23.0's
own outcomes.

```json
{"schema": "makefun/desk-entry/v1", "campaign": "spec-rego"}
```

`DESK.json` holds exactly those two keys and nothing else. The tree may also
hold a root licence file (this `LICENSE`), a README, and make.fun's own files
under `.makefun/`; any other file refuses the entry, since the work goes to
the desk, never the entry.

## Join

    makefun desk join --campaign spec-rego

## What is built

The campaign builds Rego, the policy language of the Open Policy Agent, again
in plain JavaScript (ES modules, Node.js, no dependencies, no I/O), whose
public entry point is `rego({modules, data, input, query, strict})` in
`src/index.js`: it answers what `opa eval --format json` answers for OPA
v1.23.0. Work is split into leaves in the campaign repository's
`design/dag.json`; each leaf is one construct of the language, one compile
check, or one family of builtins, submitted to the desk and checked against
OPA v1.23.0's outcomes.

## Licence

MIT — see `LICENSE`.
