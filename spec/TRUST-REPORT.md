# Agent Trust Report v0

The cross-tool verdict format of the Agent Trust Layer. One schema, three
producers — so CI, dashboards, and PR bots consume one shape regardless of
*which* kind of evidence backed the verdict:

| Producer | Command | Subject (`subject.kind`) | What the checks verify |
|---|---|---|---|
| [Alfred](https://github.com/BeamusWayne/Alfred) | `alfred ledger verify --trust-report r.json` | `run` | the agent's **own signed receipt**: HMAC hash chain + head anchor, verify-gate exits, run outcome |
| [NightWatch](https://github.com/BeamusWayne/NightWatch) | `nightwatch attest --trust-report r.json` | `session` | an **independent black-box record**: chain integrity, signatures, every changed file claimed, scope, test claims |
| [trace-vault](https://github.com/BeamusWayne/trace-vault) | `vault gate --trust-report r.json` | `suite` | **offline replay**: determinism, faithfulness (world-state, not transcript), trajectory — per scenario |

Machine schema: [`trust-report.v0.schema.json`](./trust-report.v0.schema.json)
(JSON Schema 2020-12). The two reports in
[`examples/dual-witness/`](../examples/dual-witness/) validate against it and
were produced by a real run.

## The envelope

```json
{
  "trust_report_version": "0",
  "producer": { "name": "nightwatch", "version": "0.5.0" },
  "subject": { "kind": "session", "id": "alfred-run-2026-06-12T17-04-51-668Z" },
  "verdict": "pass",
  "checks": [
    { "id": "ledger.chain",     "verdict": "pass", "detail": "hash chain intact (6 records)" },
    { "id": "change.declared",  "verdict": "pass", "detail": "1 changed file(s), every one backed by a ledger claim" }
  ],
  "generated_at": "2026-06-12T17:04:52.000Z"
}
```

## Semantics

- **`verdict`** is always the worst check verdict: any `fail` → `fail`, else
  any `warn` → `warn`, else `pass`. A consumer that only reads one field reads
  this one. Exit-code mapping for CI: `pass` → 0, `warn` → 0 (non-strict) or
  1 (strict), `fail` → 1.
- **`checks[].id`** is a stable dotted path, namespaced by dimension
  (`ledger.*`, `change.*`, `claims.*`, `gate.*`, `run.*`,
  `determinism.*` / `faithfulness.*` / `trajectory.*`). Ids are API: tools
  may add checks in a minor release but never rename or repurpose one.
- **Checks are only emitted when evaluated.** A missing check means "this
  dimension was not measured" (e.g. no signature key configured), never
  "this dimension passed". Consumers must not treat absence as success.
- **`detail`** is evidence for a human reviewer — one sentence stating what
  was checked and what was found. It is not parseable API surface.
- **`producer` + `subject`** make reports joinable: NightWatch's
  `subject.id` for an Alfred run embeds Alfred's run id
  (`alfred-run-<runId>`), so the two independent witnesses of one run can be
  cross-referenced mechanically.

## Versioning

`trust_report_version` is a string, currently `"0"`. Additive changes
(new check ids, new optional envelope fields) do not bump it; renames,
removals, or semantic changes do. Consumers should ignore unknown check ids.
