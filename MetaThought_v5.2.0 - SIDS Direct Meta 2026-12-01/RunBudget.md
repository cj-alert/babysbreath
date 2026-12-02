# MetaThought 5.2.0 — Run budget

- **Operating ceiling: $5.00 USD total.** Clyde reported setting a $5 cutoff at Meta. Plan to stay below that amount, including exploration, search, team reports and the Queen’s final answer. This supersedes the earlier $6 run budget.
- **Run status: Finished.** The run and its final answer are saved; no model calls are pending.
- **Enforcement:** If the $5 setting is Meta Billing → Spend Limits, [Meta documents it as a monthly notification](https://dev.meta.ai/help/billing/spend-limit-alert), and it does not stop requests. No account setting was inspected. MetaThought 5.2.0 does not enforce a dollar cap or log actual per-call Meta charges.

## What the previous runs suggest

| Run | Model calls | Searches | Actual on OpenRouter | Estimated direct Meta, same cache hits | Estimated direct Meta, zero cache hits |
|---|---:|---:|---:|---:|---:|
| 1 | 691 | 649 | $3.17 | $4.00 | $7.92 |
| 2 | 683 | 459 | $2.54 | $3.06 | $5.27 |
| 3 | 716 | 731 | $3.29 | $4.19 | $8.51 |

The estimates apply [Meta’s published Ember rates](https://dev.meta.ai/docs/pricing-rate-limits#muse-ember) to each saved usage receipt, using its reported input count as a proxy for the 200,000-token pricing tier and using the saved search count at $0.0025 each. Reasoning tokens are already included in output totals. Search iterations, cache hit rates, retries and total token usage can differ on a fresh direct run, so these are scenarios, not quotes or upper bounds.

Keep the five-hypothesis and 500-item settings. Before a future launch, establish how to monitor or enforce spend on the direct route, leaving room for in-flight calls and final reporting. An alert is insufficient if $5 is a hard ceiling.

[Prepared configuration](<C:/Users/clyde/OneDrive/!Projects/!iQ/!Code_iQ/!GIT_MetaThought/.Experiments/MetaThought_v5.2.0 - SIDS Direct Meta 2026-12-01/config.json>)

## Completed result

The run finished at the 500-item stop with five hypotheses. Sixteen of those 500 saved work records were interim reports and assessments. Final reporting added five reports and five assessments, for 510 rows, and produced completed Queen answer 1, with no new web searches. The direct Meta log matched 712 starts, responses, and completions; every returned model was muse-ember-1.0. It captured 424 inferred search queries and 390 citation annotations. At the published list rates the estimate was $3.572585840, with 76.85% of input tokens cached. The API responses did not include billed dollars.

[Evidence log](<C:/Users/clyde/OneDrive/!Projects/!iQ/!Code_iQ/!GIT_MetaThought/.Experiments/MetaThought_v5.2.0 - SIDS Direct Meta 2026-12-01/LLM_Call_Log.Run-1.v5.2.0.md>) · [Dashboard](<C:/Users/clyde/OneDrive/!Projects/!iQ/!Code_iQ/!GIT_MetaThought/.Experiments/MetaThought_v5.2.0 - SIDS Direct Meta 2026-12-01/MetaThought_v5.2.0 - SIDS Direct Meta 2026-12-01.html>) · [Queen’s answer](<C:/Users/clyde/OneDrive/!Projects/!iQ/!Code_iQ/!GIT_MetaThought/.Experiments/MetaThought_v5.2.0 - SIDS Direct Meta 2026-12-01/request-answer-1.json>)
