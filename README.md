# AlphaSift track record

Every trading day after the close, a GitHub Action runs each built-in strategy with `--no-llm --save-run` and commits the saved run here. Picks are never edited afterwards; the git history is the timestamped record. Each pick is then measured at T+5 / T+10 / T+20 trading days against its market benchmark.

**Dashboard:** https://alphasift.zhulinsen.tech/ · Code: [ZhuLinsen/alphasift](https://github.com/ZhuLinsen/alphasift) · Updated 2026-12-29T11:26:59+00:00 · 72 saved runs

> For research only, not investment advice. From 2026-11-21, entry uses `next_open` (explicitly tracking one-price limit-up untradable blocks); legacy pre-switch runs used signal-day `close`. Returns deduct round-trip costs, ignore dividends, and small samples are noisy.

## Scorecard (T+5 / T+20)

| Market | Strategy | Runs | T+5 n | T+5 excess | T+5 beat | T+20 n | T+20 excess | T+20 beat |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| cn | 均衡多因子 [AI] | 3 | 0 | – | – | 0 | – | – |
| cn | 均衡多因子 | 3 | 0 | – | – | 0 | – | – |
| cn | 蓝筹收益质量 [AI] | 3 | 0 | – | – | 0 | – | – |
| cn | 蓝筹收益质量 | 3 | 0 | – | – | 0 | – | – |
| cn | 资金热度 [AI] | 3 | 0 | – | – | 0 | – | – |
| cn | 资金热度 | 3 | 0 | – | – | 0 | – | – |
| cn | 双低选股 [AI] | 2 | 0 | – | – | 0 | – | – |
| cn | 双低选股 | 3 | 0 | – | – | 0 | – | – |
| cn | 低波质量 | 3 | 0 | – | – | 0 | – | – |
| cn | 趋势质量 [AI] | 2 | 0 | – | – | 0 | – | – |
| cn | 趋势质量 | 3 | 0 | – | – | 0 | – | – |
| cn | 超跌反转 [AI] | 3 | 0 | – | – | 0 | – | – |
| cn | 超跌反转 | 3 | 0 | – | – | 0 | – | – |
| cn | 稳健价值 [AI] | 3 | 0 | – | – | 0 | – | – |
| cn | 稳健价值 | 3 | 0 | – | – | 0 | – | – |
| cn | 缩量回踩 [AI] | 3 | 0 | – | – | 0 | – | – |
| cn | 缩量回踩 | 3 | 0 | – | – | 0 | – | – |
| cn | 放量突破 [AI] | 3 | 0 | – | – | 0 | – | – |
| cn | 放量突破 | 3 | 0 | – | – | 0 | – | – |
| hk | 全球低估值 | 2 | 0 | – | – | 0 | – | – |
| in | 全球低估值 | 2 | 0 | – | – | 0 | – | – |
| jp | 全球低估值 | 3 | 0 | – | – | 0 | – | – |
| kr | 全球低估值 | 2 | 0 | – | – | 0 | – | – |
| tw | 全球低估值 | 2 | 0 | – | – | 0 | – | – |
| us | 全球低估值 | 3 | 0 | – | – | 0 | – | – |
| us | US Momentum Quality | 3 | 0 | – | – | 0 | – | – |

## Same-day risk control (CN, T+5)

Rules plus pre-model red flags use the original candidate pool. Only settled three-way next-open dates enter the means. Deltas appear after ten dates and do not establish statistical significance.

| Strategy | Paired / recorded | Rules | Rules + flags | AI | Flags − rules (pp) | AI − flags (pp) |
|---|---:|---:|---:|---:|---:|---:|
| balanced_alpha | 0 / 3 | – | – | – | – | – |
| blue_chip_income | 0 / 3 | – | – | – | – | – |
| capital_heat | 0 / 3 | – | – | – | – | – |
| dual_low | 0 / 2 | – | – | – | – | – |
| momentum_quality | 0 / 2 | – | – | – | – | – |
| oversold_reversal | 0 / 3 | – | – | – | – | – |
| quality_value | 0 / 3 | – | – | – | – | – |
| shrink_pullback | 0 / 3 | – | – | – | – | – |
| volume_breakout | 0 / 3 | – | – | – | – | – |

## Latest session

- **asia** finished 2026-12-29T11:26:17+00:00: 15/15 strategies ok
- **us** finished 2026-12-28T23:16:08+00:00: 2/2 strategies ok

Raw runs: [`data/runs/`](data/runs) · derived site data: [`site/`](site)
