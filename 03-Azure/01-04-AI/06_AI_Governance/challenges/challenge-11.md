# Challenge 11: Model Router - Pick the Right Model for Every Prompt

**[Home](../README.md)** - [← Previous Challenge](challenge-10.md) - [Next Challenge →](challenge-extra-01.md)

> [!NOTE]
> This is the last challenge of **Part 3 - Foundry Tokenomics (FinOps)**. The next one is the optional HR MCP extra challenge.

## 🎯 Objective

Use **Azure OpenAI model router in Foundry** to send each prompt to a suitable model automatically, see **which model answered and why**,
control the routing with modes and a model subset, and compare the **cost and quality** with a single fixed model.

## 🧭 Context

Using one big model for every request is expensive; using one small model for everything hurts quality. A **model router** is a
deployable model that reads each prompt and picks the best underlying model from a pool. You call it like any chat model, and the
response tells you which model was used.

This notebook walks through seven examples:

1. **Auto and the deployment** - call `model="auto"` and your `model-router` deployment; read the model that answered.
2. **A prompt ladder** - eight prompts from a greeting to a design question: which model gets which?
3. **Routing modes** - `cost`, `balanced` and `quality` on the same prompts (per-request controls).
4. **Governance** - restrict routing to an allowed model list, pin a model, and see the error for an invalid list.
5. **Routing trace and failover** - read `model_selection_details` for the decision.
6. **FinOps comparison** - router against a fixed `gpt-4.1` baseline on tokens, cost and a judged quality score.
7. **An agent that uses the router** - a Foundry prompt agent with a tool, whose model is the router.

The lab provisions the `model-router` deployment (10K tokens/minute).

> [!NOTE]
> Model router is billed as the **selected model's rate plus a routing fee per 1M input tokens**. Auto and per-request routing
> controls are **preview** features. The model chosen for a prompt can change between runs.

## ✅ Tasks

### Part A - Confirm your notebook environment is ready (2 min)

Same prerequisite as every notebook in this MicroHack - see
[Challenge 1, Part A](challenge-01.md#part-a--set-up-your-notebook-environment-15-min).
Re-run `make_env.py` if your `.env` lacks `MODEL_ROUTER_DEPLOYMENT`. The notebook falls back to `model-router`.

### Part B - Run the Model Router notebook (30 min)

1. Open `workshop/11. foundry-model-router.ipynb`.
2. Run the sections in order, reading the output of each example before moving on.
3. For every example, write down the model the router picked and whether it matches your expectation.
4. In Example 6, fill in the model prices from the [Foundry Models pricing page](https://azure.microsoft.com/pricing/details/ai-foundry-models/)
   so the cost column is complete.
5. Open the portal: **Build > Models > `model-router` > Monitor** and look at **requests by model**.

## 🏁 Success criteria

- [ ] You can show that at least two **different models** answered your prompt ladder.
- [ ] You can explain how `cost`, `balanced` and `quality` modes changed the selected model.
- [ ] A request restricted to a model list is only served by a listed model, and you triggered the `invalid_routing_models` error on purpose.
- [ ] You can read the routing trace and say which model was tried first.
- [ ] You compared the router with the fixed baseline on tokens, cost and quality, and can say when the router is **not** cheaper.
- [ ] The router-backed agent answers a question and calls its tool.

## 🛠️ Troubleshooting

| Symptom | Fix |
|---------|-----|
| `400 invalid_routing_models` | None of the models in `routing_config.models` is available in this deployment. Use names from the model list in the docs, or remove the list. |
| Routing mode or trace is missing from the response | Send the header `Foundry-Features: ModelRouterControls=V1Preview`. Controls are preview. |
| `404 DeploymentNotFound` | The `model-router` deployment is missing. Check `MODEL_ROUTER_DEPLOYMENT` in `.env` and the deployment in the portal. |
| `401` or `403` | The Foundry User role is still propagating (a few minutes), or you are signed in with another account. Run `az login` again. |
| `429` | The deployment is 10K tokens/minute. Wait a few seconds and re-run the cell. |
| Different model than in the solution | Expected. The router decides per prompt, and the pool changes over time. |
| Cost column is empty | A selected model has no price in `PRICES`. Add it and re-run the cell. |

## 🚀 Go further

- Set a **routing mode and a model subset on the deployment** (portal: deployment settings) so every caller is governed, not just yours.
- Restrict the pool with **Azure Policy** on allowed deployment models.
- Compare the router with a different baseline (`ROUTER_BASELINE_MODEL`), for example a small model.
- Try the **Model-Router-Auto-Evaluation** sample from the Foundry samples repository for a larger evaluation.
- Add **content filters** to the router deployment: they apply to all models behind it.

## 📚 Learning resources

- [Model router concepts](https://learn.microsoft.com/azure/foundry/openai/concepts/model-router)
- [Use model router (quickstart)](https://learn.microsoft.com/azure/foundry/openai/how-to/model-router)
- [Configure model router](https://learn.microsoft.com/azure/foundry/openai/how-to/model-router-configure)
- [Routing controls](https://learn.microsoft.com/azure/foundry/openai/how-to/model-router-routing-controls)
- [Foundry Models pricing](https://azure.microsoft.com/pricing/details/ai-foundry-models/)
