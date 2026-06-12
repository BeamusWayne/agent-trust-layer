<div align="center">

# Agent Trust Layer

**Run with proofs. Record everything. Gate on replay.**

Three tools, one thesis: in the era of multi-day autonomous runs, an agent's
*word* is not evidence. The trust layer is the infrastructure that replaces
"the agent said so" with **signed receipts, independent records, and offline
replays** — and this repo is where the three tools meet.

[English](#the-stack) · [中文](#中文说明)

</div>

---

## The stack

```
            ┌─────────────────────────────────────────────────────────┐
            │                      YOUR PROJECT                       │
            └─────────────────────────────────────────────────────────┘
                 │  runs                 │  records              │  replays
                 ▼                       ▼                       ▼
         ┌──────────────┐       ┌──────────────┐       ┌──────────────┐
         │    Alfred    │ hooks │  NightWatch  │       │  trace-vault │
         │  the agent   ├──────▶│ the black box│       │   the gate   │
         └──────┬───────┘       └──────┬───────┘       └──────┬───────┘
                │                      │                      │
        signed HMAC ledger      hash-chained ledger     determinism +
        verify-gate exits       morning debrief         faithfulness scores
        (its own receipt)       (independent witness)   (offline, no key)
                │                      │                      │
                └──────────┬───────────┴──────────┬───────────┘
                           ▼                      ▼
                ┌─────────────────────────────────────────┐
                │       Agent Trust Report v0 (JSON)      │
                │   one verdict format, three producers   │
                │   alfred ledger verify --trust-report   │
                │   nightwatch attest    --trust-report   │
                │   vault gate           --trust-report   │
                └─────────────────────────────────────────┘
```

| | Tool | Role | The question it answers |
|---|---|---|---|
| 🤖 | [**Alfred**](https://github.com/BeamusWayne/Alfred) — autonomous coding agent (TS/Bun, npm: `alfred-agent`) | **Run** | *Did the work actually pass a machine-enforced gate?* "Done" is a verify-command exit code; every unattended run leaves a signed, hash-chained receipt. |
| 🌙 | [**NightWatch**](https://github.com/BeamusWayne/NightWatch) — black-box flight recorder (TS/Node, npm: `nightwatch-agent`) | **Record** | *What did the agent actually do all night — and do its claims hold?* An independent ledger via harness hooks; the morning debrief re-verifies claims against ground truth. |
| 🧪 | [**trace-vault**](https://github.com/BeamusWayne/trace-vault) — record/replay reliability gate (Python) | **Gate** | *Does the agent still behave the same — and did it really change the world, not just say so?* Offline replay scoring determinism and faithfulness separately. |

Each tool stands alone. Together they compose, because they agree on two
contracts:

1. **Claude Code-compatible hooks** — Alfred (≥ 0.7) emits the same hook
   payload shape Claude Code does (`session_id`, `hook_event_name`,
   `tool_name`, `tool_input`, `tool_response`, lifecycle events), so
   NightWatch records **either harness with the same five hook entries** —
   and so does any other recorder or policy hook built for that ecosystem.
2. **Agent Trust Report v0** — one JSON verdict format
   (`{verdict, checks[]}`) emitted by all three gates, so CI needs exactly
   one consumer. Spec: [`spec/TRUST-REPORT.md`](./spec/TRUST-REPORT.md) ·
   [JSON Schema](./spec/trust-report.v0.schema.json).

## Dual witness in five commands

The flagship composition: one autonomous run, **two independent ledgers** —
the agent's own signed receipt and an external black box it cannot edit —
each verified by a different tool, both emitting the same report format.

```bash
# 0. install
bun install -g alfred-agent        # or: curl -fsSL https://raw.githubusercontent.com/BeamusWayne/Alfred/main/install.sh | bash
npm  install -g nightwatch-agent

# 1. wire the black box into Alfred's hooks (one command, idempotent)
nightwatch init --agent alfred --goal "Implement add()" --scope "add.ts" "add.test.ts"

# 2. hand over the night
ALFRED_LEDGER_SECRET=$(openssl rand -hex 32) alfred run --verify "bun test"

# 3. morning: ask each witness independently
alfred ledger verify  --trust-report alfred-report.json      # the agent's receipt
nightwatch attest --changed add.ts --trust-report nw-report.json  # the black box
```

Both witnesses of the same run, side by side (real output, committed in
[`examples/dual-witness/`](./examples/dual-witness/) with the raw ledgers):

```jsonc
// alfred-trust-report.json                      // nightwatch-trust-report.json
{                                                {
  "producer": {"name": "alfred", ...},             "producer": {"name": "nightwatch", ...},
  "subject": {"kind": "run",                       "subject": {"kind": "session",
              "id": "2026-06-12T17-04-51-668Z"},               "id": "alfred-run-2026-06-12T17-04-51-668Z"},
  "verdict": "pass",                               "verdict": "pass",
  "checks": [                                      "checks": [
    {"id": "ledger.chain",  "verdict": "pass"},      {"id": "ledger.chain",     "verdict": "pass"},
    {"id": "gate.verify",   "verdict": "pass"},      {"id": "change.declared",  "verdict": "pass"},
    {"id": "run.outcome",   "verdict": "pass"}       {"id": "change.in_scope",  "verdict": "pass"},
  ]                                                  {"id": "claims.consistent","verdict": "pass"},
}                                                    {"id": "claims.tests",     "verdict": "pass"}]}
```

Note the subject ids join: NightWatch's session id embeds Alfred's run id.
Two witnesses, one run, mechanically cross-referenced.

> **Why two witnesses?** Alfred's receipt proves the *gate* was honest
> (HMAC-signed by a secret the agent never sees). NightWatch's ledger proves
> the *story* was complete (every file the worktree shows changed must be
> claimed — its very first recorded Alfred run REFUSED attestation because a
> tool-vocabulary gap hid one claim; that interop bug is
> [fixed and counted](https://github.com/BeamusWayne/NightWatch/blob/main/CHANGELOG.md),
> dogfooding bug #6). An agent that wanted to lie would now have to forge two
> ledgers, signed differently, held by different processes.

And gate the *agent itself* offline in CI, no API key, via the third tool:

```bash
vault gate --baseline examples/baseline.json --trust-report vault-report.json
```

## The spec

- [`spec/TRUST-REPORT.md`](./spec/TRUST-REPORT.md) — semantics: verdict
  folding, check-id stability, absence ≠ success, producer/subject joins.
- [`spec/trust-report.v0.schema.json`](./spec/trust-report.v0.schema.json) —
  JSON Schema 2020-12; the committed examples validate against it.

## Why this exists (the era argument)

Frontier models now finish multi-day unattended runs. Capability is no longer
the bottleneck — **accountability is**. Every overnight session ends in the
same question: *the agent says it's done; why should I believe that?*

The industry's answer so far is logs and dashboards — observability. But
observability **trusts the process to report on itself**. The trust layer is
the stricter discipline underneath: receipts signed with secrets the agent
never holds, second witnesses it cannot edit, replays that check the world
instead of the transcript. Logs are claims. **Replays are proofs.**

## 中文说明

**Agent Trust Layer（智能体信任层）**：三个各自独立、彼此咬合的工具，回答同一个问题——
*Agent 说它做完了，你凭什么信？*

- **Alfred**（运行）：自主编码 agent，"done" 由机器门禁（verify 命令退出码）判定，
  每次脱手运行留下 HMAC 签名、可验证的哈希链收据。
- **NightWatch**（记录）：黑匣子飞行记录仪。通过 harness hooks 独立记账，
  晨报不转述 agent 的总结，而是逐条重验它的声明。
- **trace-vault**（门禁）：录制/重放回归门禁。离线重放为确定性与忠实度分别打分——
  可复现 ≠ 正确，这是两个必须分开看的问题。

两个契约让它们咬合：**Claude Code 兼容的 hooks 载荷**（Alfred ≥ 0.7 发出与
Claude Code 相同的 hook 事件流，NightWatch 同一套命令可录制两种 harness），以及
**Agent Trust Report v0**（三个工具输出同一种 JSON 裁决格式，CI 只需一个消费端）。

旗舰玩法是**双见证**：同一次过夜运行，agent 自己的签名收据 + 它无法篡改的外部黑匣子，
两本账本、两个进程、两种签名，互相印证。要说谎，得同时伪造两本。

Logs are claims. **Replays are proofs.**

## License

MIT © [Beamus Wayne](https://github.com/BeamusWayne)
