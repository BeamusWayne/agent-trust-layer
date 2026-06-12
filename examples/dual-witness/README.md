# Dual witness — real artifacts

One autonomous Alfred run (2026-06-12, run id `2026-06-12T17-04-51-668Z`),
recorded by NightWatch through Alfred's hooks, verified by both tools
independently. Nothing here is mocked up for the README — the only scripted
part of the run was the model itself (Alfred's keyless demo provider, the
same record/replay mechanism `alfred eval` uses), so the engine, tools,
verify gate, both ledgers, and both verifications are real.

| File | What it is |
|---|---|
| `feature_list.json` / `add.test.ts` | the task: one pending feature, one RED test |
| `alfred-hooks.json` | what `nightwatch init --agent alfred` wrote (witness wiring) |
| `alfred-ledger.jsonl` + `.head` | **witness 1** — Alfred's HMAC-signed run receipt (chain + head anchor) |
| `nightwatch-ledger.jsonl` | **witness 2** — NightWatch's independent hash-chained session record (6 records) |
| `alfred-trust-report.json` | `alfred ledger verify --trust-report` → Trust Report v0, subject `run` |
| `nightwatch-trust-report.json` | `nightwatch attest --changed add.ts --trust-report` → Trust Report v0, subject `session` |
| `debrief.md` | NightWatch's morning debrief of the run |

Cross-reference the witnesses: Alfred's report subject is the run id;
NightWatch's subject is `alfred-run-<that same id>`.

## Reproduce

```bash
mkdir demo && cd demo && git init
# …copy feature_list.json and add.test.ts from this directory…
npm install -g nightwatch-agent && bun install -g alfred-agent
nightwatch init --agent alfred --goal "Implement add() so add.test.ts passes" --scope "add.ts" "add.test.ts"
export ALFRED_LEDGER_SECRET=$(openssl rand -hex 32)
alfred run --verify "bun test add.test.ts" --max-features 1   # with your API key — or ALFRED_MOCK_SCRIPTS for the keyless path
alfred ledger verify --trust-report alfred-trust-report.json
nightwatch attest --changed add.ts --trust-report nightwatch-trust-report.json
nightwatch debrief --md debrief.md
```

Verify these *committed* ledgers yourself (tamper drill included):

```bash
# witness 1 — needs the demo secret this example was signed with
ALFRED_LEDGER_SECRET=trust-layer-e2e-demo-secret alfred ledger verify alfred-ledger.jsonl   # exit 0
# flip one byte anywhere in the file → exit 2

# witness 2 — chain is self-verifying
nightwatch attest --ledger nightwatch-ledger.jsonl                                          # chain ok
```

(The HMAC secret is committed here on purpose — this example's value is
*reproducibility*. In production the secret stays out of the repo and out of
the agent's environment; that asymmetry is what makes the receipt evidence.)
