# Virtual CFO

**Your one-person company's CFO — real computation, not AI guesses.**

An agent skill for Claude Code, Cursor, OpenClaw, Codex, and anything that reads `SKILL.md`. Runway, unit economics and fundraising dilution, computed by three zero-dependency Python scripts against 2026 published SaaS baselines.

<p>
  <img alt="license" src="https://img.shields.io/badge/license-MIT-green">
  <img alt="calculators" src="https://img.shields.io/badge/calculators-3-blue">
  <img alt="deps" src="https://img.shields.io/badge/dependencies-none-lightgrey">
  <img alt="baselines" src="https://img.shields.io/badge/baselines-sourced-brightgreen">
</p>

```bash
npx skills add zengyu199009/virtual-cfo
```

Python 3 stdlib only. Nothing to `pip install`, no API key, no account.

---

## Real output, not a mockup

Run this exact command yourself:

```bash
python scripts/runway_calculator.py --cash 20000 --mrr 1200 --fixed-costs 4500 --growth-pct 4
```

Actual output:

```
================================================================
RUNWAY ANALYSIS — base / bull / bear
================================================================

[BASE] 跑道 7 个月 | 期末余额 -1,643 | 月收入终值 1,579
  ⚠️ 红色警报: 跑道 < 12 个月 — 需要立即行动 (fundraise or cut burn)

[BULL] 跑道 7 个月 | 期末余额 -823 | 月收入终值 1,804
[BEAR] 跑道 7 个月 | 期末余额 -2,400 | 月收入终值 1,378

================================================================
DECISION TRIGGERS 决策触发点（基准情景）
================================================================
  第 4 个月: 余额 7,300 — 触发点：融资启动
  第 5 个月: 余额 4,260 — 触发点：融资启动
  第 6 个月: 余额 1,278 — 触发点：融资启动
  第 7 个月: 余额 -1,643 — 触发点：融资启动
```

That is the point of this skill. It does not say "your runway looks manageable, but consider reviewing burn." It says 7 months, cash negative in month 7, and tells you which month the fundraising trigger fires.

## The three calculators

| Script | What it computes | Try it |
|---|---|---|
| `runway_calculator.py` | Base / bull / bear runway, month-by-month balance, decision triggers, optional hiring plan | `--cash --mrr --fixed-costs --growth-pct [--hires m1:6000,m3:8000]` |
| `unit_economics_analyzer.py` | Per-cohort LTV, per-channel CAC, blended CAC, LTV:CAC ratio, payback period | `--cohorts m1:100,m2:140 --revenue-per-customer 29 --gross-margin 0.75 --cac-channels google:50,meta:80 --monthly-churn 0.05` |
| `fundraising_model.py` | Post-money valuation, investor stake, option pool dilution, cap table, multi-round | `--valuation-pre 4000000 --raise-amount 500000 --option-pool 0.10` |

Actual output from the unit-economics run above — channel-level, not a single blended number:

```
LTV (每客户): 435.00
分渠道 CAC:
  google: CAC 50 | LTV:CAC 8.70x
  meta:   CAC 80 | LTV:CAC 5.44x
混合 CAC (平均): 65
LTV:CAC = 6.69x
🟢 判定: LTV:CAC ≥ 3 — 健康，可加大获客投入
CAC 回本周期: 3.0 个月 ✅ 目标内 < 18 个月
```

## Benchmarks that come from somewhere

The `references/saas-financial-baselines.md` file gives you the comparison line, with the source named next to each number:

| Metric | 2026 median | Healthy line | Source |
|---|---|---|---|
| Burn multiple | $0.12 per $1 net new ARR | < 1.5x | Grid 2025-26 (130+ connected companies) |
| Rule of 40 | 15.1 (only 34.5% of companies clear 40) | > 40 | Grid 2025-26 |
| Runway | 13.1 months | > 12 ✅ / < 9 🔴 | Grid 2025-26 |
| NDR | 102% (private B2B) | > 110% ✅ / < 100% 🔴 | SaaSrise 2026 · Grid · Blossom Street Q1-26 |
| GRR | 84% | track the trend | Benchmarkit 2026 |

If a number has no source, it does not go in the table. That rule is why the skill can say "worse than 90% of companies" and mean it.

## Free vs paid

This repo is the whole method and the whole calculator set. The paid pack is the delivery format, not the logic.

| | **Free (this repo)** | **Paid pack ($9)** |
|---|---|---|
| SKILL.md method, bilingual | ✅ | ✅ |
| All three calculators | ✅ | ✅ |
| Baseline table with sources | ✅ | ✅ Fuller set, quarterly refreshed |
| Worked example report | ✅ | ✅ Plus the 90-day action plan template |
| Ready-to-send board pack | — | ✅ |
| Price | Free, MIT | $9 one-time |

**[Paid pack →](https://skills.alqedge.com/products/virtual-cfo-pro/)**

## What it handles

Runway and burn · unit economics · fundraising timing, dilution and cap table · pricing and gross margin · board financial packages · cash management. Every answer shows the calculation and tags each conclusion 🟢 verified / 🟡 medium / 🔴 assumed.

## Common questions

**Is this a replacement for an accountant?**
No. It is the modelling and the decision support an accountant assumes you already have. It will not file anything or sign off on tax treatment.

**What if I do not have clean numbers?**
The skill asks five questions first and works from what you give it, marking every derived figure 🔴 assumed. Loose inputs produce a loose answer, and it tells you which parts are loose.

**Do I need to know Python?**
No. You need to be able to run one command, or hand the command to your agent. The scripts read plain flags and print plain text.

**Why should I trust the benchmarks?**
Because each one names its source and sample size in `references/saas-financial-baselines.md`. If a baseline is single-sourced, it is marked ⚠️ rather than presented as settled fact.

**Does it work for a company with revenue?**
Yes, and it is more useful there — the calculators take your actual MRR, costs and churn, so the output is your company rather than a template.

## If it saves you one bad decision

A wrong runway estimate costs months. A correct one costs nothing to check.

**[⭐ Star this repo](https://github.com/zengyu199009/virtual-cfo)** · [Paid pack](https://skills.alqedge.com/products/virtual-cfo-pro/) · [More skills](https://skills.alqedge.com/)

## Credits

The role structure and output format are inspired by `c-level-advisor` from [alirezarezvani/claude-skills](https://github.com/alirezarezvani/claude-skills) (MIT, © 2025 Alireza Rezvani). Everything in this repo — the text, the 2026 benchmark table, both calculators — is independently rewritten for one-person companies. The upstream pack targets scaling teams, where CAC runs $1.8K–6.2K; that assumption is useless at a one-person scale, which is why this version exists.

MIT licensed. Built by one person, [@zengyu199009](https://github.com/zengyu199009).
