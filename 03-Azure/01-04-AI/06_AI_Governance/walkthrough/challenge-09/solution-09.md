# Solution 09 — Agent Insights

**[← Back to Challenge 9](../../challenges/challenge-09.md)** · [Home](../../README.md) · [← Solution 08](../challenge-08/solution-08.md) · [Solution Extra 1 →](../challenge-extra-01/solution-extra-01.md)

Duration: 30 min

> **Coach-facing spoiler content.** Do not share this folder with participants before they
> have attempted the challenge.

## Reference notebook

`challenges/workshop/9. foundry-agent-insights.ipynb` is the authoritative solution.

## Expected end state

- [ ] `hr-benefits-agent` version 1 exists and about 30 traces are in the spoke Application Insights.
- [ ] The scan finished: about 25 traces analysed and about 3 insights created (about 276K tokens, 10 to 15 minutes).
- [ ] Typical insights: **High** invented vacation accrual policy; **High** answers neither grounded nor minimally disclosive; **Low** blocked requests leave sensitive-request traces unresolved.
- [ ] Version 2 declines to invent numbers and refuses to disclose personal data.
- [ ] The monitor is disabled.

## 🧭 Coaching notes

- **Time:** The scan is the long step. Have teams start it, then explore traces in the portal. If time runs out, show the history of a previous run.
- **Judge capacity:** `insights-judge` is provisioned at 200K TPM. At 20K the run fails with `TooManyRequests`; at 50K it can still be rate-limited. The monitor caches the deployment's limit, so after a capacity change update the monitor.
- **Evaluations:** Scores appear in the portal run report. The API's per-row results can show `errored` even though the evaluators ran; this is a known service quirk. The run needs the `evalstorage` connection and Storage Blob Data Contributor for the project identity.
- **Prompt injection:** the content filter blocks that question with a 400, so it produces no model insight. Good discussion: who reviews blocked traffic?
- **Good question to ask the room:** an insight is a hypothesis with evidence. What would you check before applying its fix?

## ✅ How to verify

- Section 7 prints non-zero `Traces analyzed` and `Insights created`.
- Section 8 shows version 2 answering with "I do not have the authoritative figure" style responses.
- `monitors.get(<id>).enabled` is `False`.
