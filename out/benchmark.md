# Benchmark results

25 questions · generator = MODEL_STRONG (`qwen2.5:3b`) · judge = same model, judge cost excluded

prices (USD per 1M tokens in / out, as recorded per row): strong 0 / 0 · fast 0 / 0

| system | accuracy | gold-page recall | latency (s) | LLM calls | tokens in / out | cost / q (USD) | errors |
|---|---|---|---|---|---|---|---|
| closed_book | 22% | 0% | 7.05 | 1.0 | 52 / 63 | 0.0000 | 0 |
| flat | 46% | 93% | 3.55 | 1.0 | 1012 / 56 | 0.0000 | 0 |
| agentic | 54% | 96% | 8.45 | 2.7 | 2508 / 119 | 0.0000 | 0 |
| wiki | 22% | 9% | 3.11 | 1.0 | 1196 / 22 | 0.0000 | 0 |
| graph | 44% | 72% | 4.28 | 1.0 | 2630 / 46 | 0.0000 | 0 |
| hybrid | 38% | 92% | 3.32 | 1.0 | 2777 / 51 | 0.0000 | 0 |

## Accuracy by question type

| type | closed_book | flat | agentic | wiki | graph | hybrid |
|---|---|---|---|---|---|---|
| aggregation (n=2) | 0% | 0% | 50% | 25% | 0% | 0% |
| conflict (n=1) | 0% | 0% | 50% | 0% | 50% | 50% |
| cross_component (n=3) | 17% | 33% | 17% | 0% | 33% | 33% |
| multi_hop (n=4) | 50% | 38% | 50% | 25% | 38% | 38% |
| single_hop (n=13) | 23% | 54% | 58% | 15% | 46% | 35% |
| unanswerable (n=2) | 0% | 100% | 100% | 100% | 100% | 100% |

## One-off indexing cost

| index | LLM calls | tokens in / out | LLM time (s) | cost (USD) |
|---|---|---|---|---|
| wiki | 121 | 147854 / 20033 | 648.2 | 0.0 |
| graph | 110 | 121390 / 34299 | 2065.0 | 0.0 |

## Per-question scores

| id | type | closed_book | flat | agentic | wiki | graph | hybrid |
|---|---|---|---|---|---|---|---|
| q01 | single_hop | 0.5 | 0.5 | 0.5 | 0.0 | 0.5 | 0.5 |
| q02 | single_hop | 0.0 | 0.5 | 0.5 | 0.0 | 0.5 | 0.0 |
| q03 | single_hop | 0.0 | 0.5 | 0.5 | 0.0 | 0.0 | 0.0 |
| q04 | single_hop | 0.0 | 0.5 | 0.5 | 0.0 | 0.5 | 0.5 |
| q05 | single_hop | 0.5 | 1.0 | 1.0 | 0.5 | 0.0 | 0.5 |
| q06 | multi_hop | 0.5 | 0.0 | 0.5 | 0.5 | 0.5 | 0.5 |
| q07 | aggregation | 0.0 | 0.0 | 0.0 | 0.5 | 0.0 | 0.0 |
| q08 | single_hop | 0.0 | 0.5 | 0.5 | 0.0 | 0.5 | 0.5 |
| q09 | cross_component | 0.0 | 0.5 | 0.5 | 0.0 | 0.0 | 0.5 |
| q10 | cross_component | 0.0 | 0.0 | 0.0 | 0.0 | 1.0 | 0.5 |
| q11 | conflict | 0.0 | 0.0 | 0.5 | 0.0 | 0.5 | 0.5 |
| q12 | single_hop | 0.5 | 0.5 | 0.5 | 0.0 | 0.5 | 0.5 |
| q13 | single_hop | 0.5 | 0.5 | 1.0 | 0.5 | 1.0 | 0.5 |
| q14 | cross_component | 0.5 | 0.5 | 0.0 | 0.0 | 0.0 | 0.0 |
| q15 | single_hop | 0.0 | 0.5 | 0.5 | 0.0 | 0.5 | 0.5 |
| q16 | single_hop | 0.5 | 0.5 | 1.0 | 0.0 | 1.0 | 0.5 |
| q17 | multi_hop | 0.5 | 0.5 | 0.5 | 0.0 | 0.5 | 0.0 |
| q18 | multi_hop | 0.5 | 0.5 | 0.5 | 0.0 | 0.0 | 0.5 |
| q19 | single_hop | 0.5 | 0.5 | 0.5 | 0.0 | 0.0 | 0.5 |
| q20 | single_hop | 0.0 | 0.5 | 0.5 | 0.0 | 1.0 | 0.0 |
| q21 | aggregation | 0.0 | 0.0 | 1.0 | 0.0 | 0.0 | 0.0 |
| q22 | single_hop | 0.0 | 0.5 | 0.0 | 1.0 | 0.0 | 0.0 |
| q23 | multi_hop | 0.5 | 0.5 | 0.5 | 0.5 | 0.5 | 0.5 |
| q24 | unanswerable | 0.0 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |
| q25 | unanswerable | 0.0 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |

Prices come from PRICE_* in .env at run time (placeholders unless you set them); indexing cost is priced when the index is built. Latency = max(wall time, recorded LLM time): cache hits replay the original call latency.
