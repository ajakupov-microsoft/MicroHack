# Challenge 9: Agent Insights - Find and Fix Recurring Agent Problems

**[Home](../README.md)** - [← Previous Challenge](challenge-08.md) - [Next Challenge →](challenge-extra-01.md)

> [!NOTE]
> This is the first challenge of **Part 3 - Foundry Tokenomics (FinOps)**. Challenges 10 (Agent Optimizer)
> and 11 (Model Router) will follow it; until they are added, the next challenge is the
> optional HR MCP extra challenge (Extra 1).

## 🎯 Objective

Take an agent that looks fine in a demo, let **Foundry Agent Insights** analyse its production traces,
and turn the recurring problems it finds into a fix you can verify.

## 🧭 Context

This notebook:

1. Creates a Prompt agent (`hr-benefits-agent`) with **deliberately weak instructions**.
2. Sends about 30 requests so traces land in the spoke Application Insights.
3. *(Optional)* Scores the agent with the built-in **Task adherence** and **Intent resolution** evaluators.
4. Creates an **Insights monitor** and runs a scan with a GPT-5-class judge model.
5. Reviews the insights, severities and **proposed fixes**.
6. Publishes the fix as **agent version 2** and checks the behavior changed.
7. Disables the monitor so it stops spending tokens.

The lab provisions everything the notebook needs: the `insights-judge` deployment (GPT-5.4 mini, 200K tokens/minute),
the project's `evalstorage` connection, and the role assignments for the Foundry identities and for you.

> [!IMPORTANT]
> **A scan takes 10 to 15 minutes** and uses roughly 300K judge tokens. Start it, then use the waiting time to browse the
> traces in the portal (**Build > Agents > hr-benefits-agent > Traces**).

## ✅ Tasks

### Part A - Confirm your notebook environment is ready (2 min)

Same prerequisite as every notebook in this MicroHack - see
[Challenge 1, Part A](challenge-01.md#part-a--set-up-your-notebook-environment-15-min).
Re-run `make_env.py` if your `.env` lacks `INSIGHTS_JUDGE_MODEL` and `SPOKE_APP_INSIGHTS_RESOURCE_ID`.

### Part B - Run the Agent Insights notebook (30 min)

1. Open `workshop/9. foundry-agent-insights.ipynb`.
2. Run the sections in order:
   - `1. Configuration`
   - `2. Create the agent (version 1)`
   - `3. Generate traffic`
   - `4. Wait for telemetry`
   - `5. (Optional) Quick quality score with Foundry Evaluations`
   - `6. Create the Insights monitor and start a scan`
   - `7. Wait for the run and read the results`
   - `8. Apply the fix as a new agent version and verify`
   - `9. Clean up`
3. While the scan runs, open the portal **Insights** tab of the agent and watch **Insights generation history**.
4. Read each insight and its supporting traces. Decide which ones you agree with before you apply any fix.

## 🏁 Success criteria

- [ ] Traces for `hr-benefits-agent` are visible in the portal **Traces** view.
- [ ] The scan completes and reports analysed traces and at least one insight.
- [ ] You can explain, for each High insight, the evidence behind it and its proposed fix.
- [ ] Version 2 of the agent no longer invents policy numbers and refuses to disclose personal data.
- [ ] The monitor is **disabled** at the end (`enabled=False`).

## 🛠️ Troubleshooting

| Symptom | Fix |
|---------|-----|
| `403` from the insights API | You lack **Foundry User** on the project, or the Foundry identities lack telemetry access. The lab grants these; role propagation can take a few minutes. |
| `404` from the insights API | The feature is not available for the project or region. |
| Run fails with `TooManyRequests` ("judge deployment reported 20000 tokens/minute") | The judge deployment has too little capacity, or the monitor cached an old limit. Use `insights-judge` (200K TPM). If you changed a deployment, update the monitor with the new deployment name. |
| Run fails with `InternalError` | Retry once; confirm traces exist in the window (`lookback_hours`). |
| `ResourceExistsError` when creating the monitor | One monitor exists per agent. Set `INSIGHTS_MONITOR_ID` to the existing monitor id and re-run the cell. |
| No insights, 0 traces analysed | Wait a few more minutes for ingestion and confirm the traces fall inside the lookback window. |
| One question returns a 400 | The prompt-injection question is blocked by the content filter. This is expected. |
| Evaluation rows show `errored` | A known API quirk; open the run's `report_url` in the portal to see the scores. |
| Evaluation run fails with `ContainerNotFound` | The project has no storage connection. The lab creates `evalstorage`; re-deploy if it is missing. |

## 🚀 Go further

- Add a **custom category** or extra **instructions** to the monitor, and run another scan.
- Enable the six-hour schedule with `run_interval_hours=6`, then disable it again (it keeps spending tokens).
- Mark an insight **resolved** only after a new scan on fresh traffic confirms the fix.

## 📚 Learning resources

- [Find recurring issues with insights](https://learn.microsoft.com/azure/foundry/observability/how-to/agent-insights)
- [Evaluate agents with Foundry](https://learn.microsoft.com/azure/foundry/observability/how-to/evaluate-agent)
