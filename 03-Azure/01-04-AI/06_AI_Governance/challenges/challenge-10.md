# Challenge 10: Agent Optimizer - Let Foundry Propose the Fix

**[Home](../README.md)** - [← Previous Challenge](challenge-09.md) - [Next Challenge →](challenge-extra-01.md)

> [!NOTE]
> This is the second challenge of **Part 3 - Foundry Tokenomics (FinOps)**. Challenge 11 (Model Router) will follow it;
> until it is added, the next challenge is the optional HR MCP extra challenge (Extra 1).

## 🎯 Objective

Take an agent with weak instructions, let the **Foundry Agent Optimizer** generate and score candidate fixes against a dataset,
and decide which one to promote, based on **quality and cost** rather than score alone.

## 🧭 Context

Challenge 9 told you *what* is wrong with an agent. The Agent Optimizer proposes *how to fix it*: it runs your agent on a
dataset, asks an **optimization model** to rewrite the instructions, scores every candidate with an **evaluator**, and ranks them.
Nothing changes until you promote a candidate.

This notebook:

1. Creates a Prompt agent (`hr-optimizer-agent`) with a **deliberately weak prompt** (long, confident, invents policy numbers).
2. Builds a 6-row evaluation dataset with a `ground_truth` per row.
3. **Estimates the job cost** before running it.
4. Runs an optimization job with 3 candidates (`optimizer-model` = GPT-5.4, evaluator `builtin.similarity`, eval model `gpt-4.1`).
5. Compares candidates on **score, tokens and cost per task**.
6. Reads the proposed instructions, **promotes** the winner as a new version and verifies it.
7. Reports measured **token usage** by stage.

The lab provisions the `optimizer-model` deployment and everything else the notebook needs.

> [!IMPORTANT]
> A job takes **5 to 15 minutes** and costs a few cents. If your agent has tools that can change production data, do **not**
> optimize it: the optimizer calls the agent during evaluation.

> [!NOTE]
> The Agent Optimizer is a **preview** feature. SDK names and portal screens can change.

## ✅ Tasks

### Part A - Confirm your notebook environment is ready (2 min)

Same prerequisite as every notebook in this MicroHack - see
[Challenge 1, Part A](challenge-01.md#part-a--set-up-your-notebook-environment-15-min).
Re-run `make_env.py` if your `.env` lacks `OPTIMIZER_MODEL`. The notebook falls back to `optimizer-model`.

### Part B - Run the Agent Optimizer notebook (25 min)

1. Open `workshop/10. foundry-agent-optimizer.ipynb`.
2. Run the sections in order:
   - `1. Configuration`
   - `2. Create the baseline agent`
   - `3. Evaluation dataset`
   - `4. Define the job and estimate its cost`
   - `5. Run the optimization job`
   - `6. Compare the candidates`
   - `7. Read the proposed instructions`
   - `8. Promote the winner and verify`
   - `9. Token usage by stage (FinOps)`
3. While the job runs, open the portal: **Build > Agents > `hr-optimizer-agent` > Optimize** and watch the run.
4. Before you promote, read the proposed instructions and decide whether you agree with them.

## 🏁 Success criteria

- [ ] The cost estimate prints a low, typical and ceiling value in USD.
- [ ] The job finishes and the best candidate scores higher than the baseline.
- [ ] You can name the instruction changes that raised the score and one change you would reject.
- [ ] You can say which candidate is cheapest per task and whether the best-scoring one is also the cheapest.
- [ ] A new agent version exists and no longer invents policy numbers.
- [ ] You compared the estimated cost with the measured token usage.

## 🛠️ Troubleshooting

| Symptom | Fix |
|---------|-----|
| Candidates fail with `candidate_screening_stalled` and the baseline scores 1.0 | The evaluator gave the baseline a perfect score, so there is nothing to improve. Use an evaluator that compares with the `ground_truth` (`builtin.similarity`) or make the dataset harder. |
| Error about the optimization model | The optimization model must be GPT-5 class (for example GPT-5.4), not a mini model. Use the `optimizer-model` deployment. |
| `404` or `403` from the optimization API | The project lacks access or the feature is not available in the region. Role propagation can take a few minutes. |
| `TooManyRequests` | A deployment has too little capacity. `optimizer-model` is provisioned at 100K tokens/minute. |
| Job stays `queued` | Wait a few minutes, then check the portal **Optimize** tab. |
| The new version does not receive traffic | If the agent is pinned to a version, set the new version as active in the agent details. |
| All candidates score below the baseline | Keep the current agent. Improve the dataset or evaluator and run again. |

## 🚀 Go further

- Add **more rows or a second evaluator** and compare the estimate before and after. How does cost scale?
- In the portal, turn on **Compare across models** to include model selection in the search.
- In the portal, send the **insights** from challenge 9 to the optimizer with **Insights > Select insights > Fix insights**
  *(portal-only; works with prompt agents that do not use the Copilot harness)*.
- Read about **hosted agent** optimization with the Azure Developer CLI (`azd ai agent optimize`).

## 📚 Learning resources

- [Agent optimizer overview](https://learn.microsoft.com/azure/foundry/agents/concepts/agent-optimizer-overview)
- [Quickstart: Optimize a prompt agent](https://learn.microsoft.com/azure/foundry/agents/quickstarts/quickstart-optimize-prompt-agent)
- [Fix insights with agent optimizer](https://learn.microsoft.com/azure/foundry/agents/how-to/optimize-agents-from-insights)
- [Agent optimizer cost and token usage](https://learn.microsoft.com/azure/foundry/agents/concepts/agent-optimizer-costs)
