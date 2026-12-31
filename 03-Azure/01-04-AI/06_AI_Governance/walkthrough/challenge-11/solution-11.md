# Solution 11 — Model Router

**[← Back to Challenge 11](../../challenges/challenge-11.md)** · [Home](../../README.md) · [← Solution 10](../challenge-10/solution-10.md) · [Solution Extra 1 →](../challenge-extra-01/solution-extra-01.md)

Duration: 30 min

> **Coach-facing spoiler content.** Do not share this folder with participants before they
> have attempted the challenge.

## Reference notebook

`challenges/workshop/11. foundry-model-router.ipynb` is the authoritative solution.

## Expected end state

- [ ] A `model-router` deployment (version `2025-11-18`, GlobalStandard, 10K TPM) exists.
- [ ] Example 1 prints a model name for `auto` and for the deployment (for example `gpt-5.6-luna`).
- [ ] The prompt ladder shows **at least two different models**. In testing: the greeting went to a small model (`gpt-5-mini`), most prompts to `gpt-5.6-luna`, and a SQL prompt to `DeepSeek-V4.1-Flash`.
- [ ] `cost` mode picked a cheaper/faster model than `quality` mode on the same prompts (in testing `grok-4-1-fast-reasoning` for `cost`).
- [ ] A model list of `["gpt-4.1", "gpt-4.1-mini"]` is served by `gpt-4.1`; a single-model list pins the request; `["nonexistent-model"]` returns **400 `invalid_routing_models`**.
- [ ] The trace shows `routing_trace[].attempts[].model`.
- [ ] The router-backed agent `hr-router-agent` answers and calls `get_leave_balance`.

## 🧭 Coaching notes

- **Results vary.** The chosen model depends on the prompt and the pool, so do not grade on an exact model name; grade on *different prompts, different models*.
- **The router is not always cheaper.** Reasoning models can spend many output tokens. In testing the router used more tokens than `gpt-4.1` on a design prompt. Cost depends on the price of the chosen models plus the routing fee. Ask: *what is the right baseline?*
- **Prices are filled in by participants** on purpose, as they change. The cost column stays empty until every selected model has a price: partial sums are misleading.
- **The quality judge is lenient** (both scored near 5). Discuss judging bias and when you need a stronger evaluation.
- **Session affinity.** With the controls header, adaptive session affinity is on by default: a conversation tends to stay on one model. The notebook disables it per request to show raw per-prompt routing.
- **Governance.** `routing_config.models` limits the pool per request; the same can be set on the deployment. Content filters belong to the deployment.
- **Claude models** need their own deployment and are not part of this lab.
- **Preview.** Auto and per-request controls are preview; names can change.

## ✅ How to verify

- Example 2 lists the model per prompt and more than one distinct model.
- Example 4 shows the 400 error for the invalid list.
- Example 6 prints tokens, seconds, quality and a model share table; cost is filled in after adding prices.
- Example 7 lists the model used for each agent turn.
