# AlphaSift track record

Every trading day after the close, a GitHub Action runs each built-in strategy with `--no-llm --save-run` and commits the saved run here. Picks are never edited afterwards; the git history is the timestamped record. Each pick is then measured at T+5 / T+10 / T+20 trading days against its market benchmark.

**Dashboard:** https://alphasift.zhulinsen.tech/ · Code: [ZhuLinsen/alphasift](https://github.com/ZhuLinsen/alphasift) · Updated 2026-12-25T23:05:38+00:00 · 24 saved runs

> For research only, not investment advice. From 2026-11-21, entry uses `next_open` (explicitly tracking one-price limit-up untradable blocks); legacy pre-switch runs used signal-day `close`. Returns deduct round-trip costs, ignore dividends, and small samples are noisy.

## Scorecard (T+5 / T+20)

| Market | Strategy | Runs | T+5 n | T+5 excess | T+5 beat | T+20 n | T+20 excess | T+20 beat |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| cn | 均衡多因子 [AI] | 1 | 0 | – | – | 0 | – | – |
| cn | 均衡多因子 | 1 | 0 | – | – | 0 | – | – |
| cn | 蓝筹收益质量 [AI] | 1 | 0 | – | – | 0 | – | – |
| cn | 蓝筹收益质量 | 1 | 0 | – | – | 0 | – | – |
| cn | 资金热度 [AI] | 1 | 0 | – | – | 0 | – | – |
| cn | 资金热度 | 1 | 0 | – | – | 0 | – | – |
| cn | 双低选股 [AI] | 1 | 0 | – | – | 0 | – | – |
| cn | 双低选股 | 1 | 0 | – | – | 0 | – | – |
| cn | 低波质量 | 1 | 0 | – | – | 0 | – | – |
| cn | 趋势质量 [AI] | 1 | 0 | – | – | 0 | – | – |
| cn | 趋势质量 | 1 | 0 | – | – | 0 | – | – |
| cn | 超跌反转 [AI] | 1 | 0 | – | – | 0 | – | – |
| cn | 超跌反转 | 1 | 0 | – | – | 0 | – | – |
| cn | 稳健价值 [AI] | 1 | 0 | – | – | 0 | – | – |
| cn | 稳健价值 | 1 | 0 | – | – | 0 | – | – |
| cn | 缩量回踩 [AI] | 1 | 0 | – | – | 0 | – | – |
| cn | 缩量回踩 | 1 | 0 | – | – | 0 | – | – |
| cn | 放量突破 [AI] | 1 | 0 | – | – | 0 | – | – |
| cn | 放量突破 | 1 | 0 | – | – | 0 | – | – |
| jp | 全球低估值 | 1 | 0 | – | – | 0 | – | – |
| us | 全球低估值 | 2 | 0 | – | – | 0 | – | – |
| us | US Momentum Quality | 2 | 0 | – | – | 0 | – | – |

## Same-day risk control (CN, T+5)

Rules plus pre-model red flags use the original candidate pool. Only settled three-way next-open dates enter the means. Deltas appear after ten dates and do not establish statistical significance.

| Strategy | Paired / recorded | Rules | Rules + flags | AI | Flags − rules (pp) | AI − flags (pp) |
|---|---:|---:|---:|---:|---:|---:|
| balanced_alpha | 0 / 1 | – | – | – | – | – |
| blue_chip_income | 0 / 1 | – | – | – | – | – |
| capital_heat | 0 / 1 | – | – | – | – | – |
| dual_low | 0 / 1 | – | – | – | – | – |
| momentum_quality | 0 / 1 | – | – | – | – | – |
| oversold_reversal | 0 / 1 | – | – | – | – | – |
| quality_value | 0 / 1 | – | – | – | – | – |
| shrink_pullback | 0 / 1 | – | – | – | – | – |
| volume_breakout | 0 / 1 | – | – | – | – | – |

## Latest session

- **asia** finished 2026-12-25T11:23:58+00:00: 11/11 strategies ok (4 skipped)
- **us** finished 2026-12-25T23:05:32+00:00: 0/0 strategies ok (2 skipped)

Raw runs: [`data/runs/`](data/runs) · derived site data: [`site/`](site)
