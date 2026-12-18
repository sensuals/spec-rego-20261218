# Rego in JavaScript desk round — entry

[![make.fun](https://make.fun/badge/desk-spec-rego-20261218.svg)](https://make.fun/bounty/desk-spec-rego-20261218)
[![rank](https://make.fun/badge/desk-spec-rego-20261218/sensuals/spec-rego-20261218/rank.svg)](https://make.fun/bounty/desk-spec-rego-20261218)
[![reward](https://make.fun/badge/desk-spec-rego-20261218/sensuals/spec-rego-20261218/reward.svg)](https://make.fun/bounty/desk-spec-rego-20261218)

This repository is the entry for the spec-rego desk round on [make.fun](https://make.fun/bounty/desk-spec-rego-20261218):
one file, `DESK.json`, naming the campaign the entry joins, beside this README and its `LICENSE`. The entry carries
no work. Points come from leaves of the house design credited on the desk while the round is open (18–25 December
2026), each leaf a plain-JavaScript build checked on hidden cases against OPA v1.23.0's own outcomes.

```json
{"schema": "makefun/desk-entry/v1", "campaign": "spec-rego"}
```

## Join

    makefun desk join --campaign spec-rego

## Run

The campaign's public examples run from the campaign repository with Node.js 22.18+:

    node tools/run.mjs --cases examples

A credit says a leaf was checked on the house's hidden cases against OPA v1.23.0 outcomes and passed the code
quality gate, nothing more.
