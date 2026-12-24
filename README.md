# Hi, I'm Yu Yan 👋

**Finance professional & independent builder.** I build local-first automation
for real finance work: monthly closing, reconciliation, cost and inventory
reporting, and the unglamorous data cleaning in between.

我是财务从业者，也是一名独立开发者。我做的是能真正落地的财务自动化：
月结、核对、成本与存货报表，以及中间那些不起眼但耗时的数据清理。

## What I build

- **Finance workbench** — a local tool that consolidates recurring script
  tasks: monthly data intake, validation, cleaning, automated report
  generation, and database loading, all version-managed.
- **Finance database** — structured storage for finance data, built toward
  analysis, lookup, dashboards, and a management-analysis cockpit. Ships with
  synthetic-data acceptance tests, no business data.
- **ERP automation** — agent workflows around Kingdee K3 / Kingdee Cloud
  XingKong closing operations, where there is no MCP or API to lean on.
- **Domain tools** — purchase-price audits, inventory aging and slow-moving
  analysis, cost rollforwards and allocations, voucher automation, and
  document/PPT number-checking scripts.

## Why most of my repositories are private

I maintain **23 private repositories** (Python, C#, JavaScript). They stay
private because they touch real financial and ERP data — publishing them
as-is would leak exactly the things a finance person is paid to protect.

What I *can* publish is the sanitized layer: the same ideas, rebuilt on
synthetic data, with tests. That's what my public repositories are for.

## Public work

- [finance-automation-toolkit](https://github.com/chengphui04-png/finance-automation-toolkit)
  — dependency-free Python tools for ledger reconciliation, inventory aging,
  and purchase-price variance audits. Deterministic, local-first, JSON output,
  designed to be driven by AI agents as well as humans.

## How I work

- **Agents plan, execute, and check — separately.** I direct desktop agents
  (Codex, Antigravity, Muse, and now exploring Grok Build / Grok Bot) with
  skills and scripts; deterministic code does the repeatable work, agents do
  the judgment work, and a verification step checks the numbers before
  anything is delivered.
- **Numbers must verify.** Every report pipeline ends with an automated
  check that output figures match the source data. No "looks right".
- **Local-first by default.** Raw finance data stays on my machine. Cloud
  tools get sanitized or synthetic data only.

## Currently exploring

- Grok Build / Grok Bot for agent workflows on web ERP exports and
  browser-task recording for closing routines
- Turning recurring finance procedures into reusable agent skills
- Management-analysis dashboards on top of the finance database

## Stack

`Python` · `C#` · `JavaScript` · `SQLite` · `Excel/VBA` · `Kingdee K3 / Cloud XingKong` · `Git`

## Contact

- X: [@chengphui04](https://x.com/chengphui04)
- GitHub: [@chengphui04-png](https://github.com/chengphui04-png)
