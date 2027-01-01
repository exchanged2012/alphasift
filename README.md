# AlphaSift track record

Every trading day after the close, a GitHub Action runs each built-in strategy with `--no-llm --save-run` and commits the saved run here. Picks are never edited afterwards; the git history is the timestamped record. Each pick is then measured at T+5 / T+10 / T+20 trading days against its market benchmark.

**Dashboard:** https://alphasift.zhulinsen.tech/ · Code: [ZhuLinsen/alphasift](https://github.com/ZhuLinsen/alphasift) · Updated 2027-01-01T23:05:36+00:00 · 122 saved runs

> For research only, not investment advice. From 2026-11-21, entry uses `next_open` (explicitly tracking one-price limit-up untradable blocks); legacy pre-switch runs used signal-day `close`. Returns deduct round-trip costs, ignore dividends, and small samples are noisy.

## Scorecard (T+5 / T+20)

| Market | Strategy | Runs | T+5 n | T+5 excess | T+5 beat | T+20 n | T+20 excess | T+20 beat |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| cn | 均衡多因子 [AI] | 4 | 0 | – | – | 0 | – | – |
| cn | 均衡多因子 | 5 | 0 | – | – | 0 | – | – |
| cn | 蓝筹收益质量 [AI] | 5 | 0 | – | – | 0 | – | – |
| cn | 蓝筹收益质量 | 5 | 0 | – | – | 0 | – | – |
| cn | 资金热度 [AI] | 4 | 0 | – | – | 0 | – | – |
| cn | 资金热度 | 5 | 0 | – | – | 0 | – | – |
| cn | 双低选股 [AI] | 3 | 0 | – | – | 0 | – | – |
| cn | 双低选股 | 5 | 0 | – | – | 0 | – | – |
| cn | 低波质量 [AI] | 1 | 0 | – | – | 0 | – | – |
| cn | 低波质量 | 5 | 0 | – | – | 0 | – | – |
| cn | 趋势质量 [AI] | 4 | 0 | – | – | 0 | – | – |
| cn | 趋势质量 | 5 | 0 | – | – | 0 | – | – |
| cn | 超跌反转 [AI] | 5 | 0 | – | – | 0 | – | – |
| cn | 超跌反转 | 5 | 0 | – | – | 0 | – | – |
| cn | 稳健价值 [AI] | 5 | 0 | – | – | 0 | – | – |
| cn | 稳健价值 | 5 | 0 | – | – | 0 | – | – |
| cn | 缩量回踩 [AI] | 5 | 0 | – | – | 0 | – | – |
| cn | 缩量回踩 | 5 | 0 | – | – | 0 | – | – |
| cn | 放量突破 [AI] | 4 | 0 | – | – | 0 | – | – |
| cn | 放量突破 | 5 | 0 | – | – | 0 | – | – |
| hk | 全球低估值 | 4 | 0 | – | – | 0 | – | – |
| in | 全球低估值 | 5 | 0 | – | – | 0 | – | – |
| jp | 全球低估值 | 4 | 0 | – | – | 0 | – | – |
| kr | 全球低估值 | 3 | 0 | – | – | 0 | – | – |
| tw | 全球低估值 | 4 | 0 | – | – | 0 | – | – |
| us | 全球低估值 | 6 | 5 | +2.16% | 60% | 0 | – | – |
| us | US Momentum Quality | 6 | 5 | -0.44% | 40% | 0 | – | – |

## Same-day risk control (CN, T+5)

Rules plus pre-model red flags use the original candidate pool. Only settled three-way next-open dates enter the means. Deltas appear after ten dates and do not establish statistical significance.

| Strategy | Paired / recorded | Rules | Rules + flags | AI | Flags − rules (pp) | AI − flags (pp) |
|---|---:|---:|---:|---:|---:|---:|
| balanced_alpha | 0 / 4 | – | – | – | – | – |
| blue_chip_income | 0 / 5 | – | – | – | – | – |
| capital_heat | 0 / 4 | – | – | – | – | – |
| dual_low | 0 / 3 | – | – | – | – | – |
| low_volatility_quality | 0 / 1 | – | – | – | – | – |
| momentum_quality | 0 / 4 | – | – | – | – | – |
| oversold_reversal | 0 / 5 | – | – | – | – | – |
| quality_value | 0 / 5 | – | – | – | – | – |
| shrink_pullback | 0 / 5 | – | – | – | – | – |
| volume_breakout | 0 / 4 | – | – | – | – | – |

## Latest session

- **asia** finished 2027-01-01T11:14:03+00:00: 1/1 strategies ok (14 skipped)
- **us** finished 2027-01-01T23:05:26+00:00: 0/0 strategies ok (2 skipped)

Raw runs: [`data/runs/`](data/runs) · derived site data: [`site/`](site)
