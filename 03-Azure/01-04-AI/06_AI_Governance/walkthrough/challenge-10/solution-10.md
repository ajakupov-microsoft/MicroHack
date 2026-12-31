# Solution 10 — Agent Optimizer

**[← Back to Challenge 10](../../challenges/challenge-10.md)** · [Home](../../README.md) · [← Solution 09](../challenge-09/solution-09.md) · [Solution Extra 1 →](../challenge-extra-01/solution-extra-01.md)

Duration: 25 min

> **Coach-facing spoiler content.** Do not share this folder with participants before they
> have attempted the challenge.

## Reference notebook

`challenges/workshop/10. foundry-agent-optimizer.ipynb` is the authoritative solution.

## Expected end state

- [ ] `hr-optimizer-agent` version 1 (weak baseline) exists, plus a promoted version 2.
- [ ] The estimate prints about **USD 0.34 low / 0.93 typical / 3.10 ceiling** for 6 rows, 1 evaluator and 3 candidates.
- [ ] The job succeeds with 3 completed candidates. Typical scores: **baseline about 0.5**, candidates **close to 1.0**.
- [ ] Candidates differ in cost per task (for example about USD 0.0015 to 0.0024 against about 0.0022 for the baseline), because the prompts differ in length.
- [ ] The promoted version declines to invent policy numbers and refuses to disclose another person's salary.
- [ ] Measured token usage is reported for three stages: `agent`, `evaluation` and `optimization` (about 80K to 100K tokens in total).

## 🧭 Coaching notes

- **Time:** a job takes 5 to 15 minutes. Have teams start it, then explore the **Optimize** tab in the portal.
- **The evaluator matters.** `builtin.task_adherence` scores the weak baseline 1.0 (it judges whether the answer addresses the question, not whether it is true), so the optimizer has nothing to improve and the candidate fails with `candidate_screening_stalled`. `builtin.similarity` compares with the `ground_truth` and exposes the problem. Good discussion: *who decides what "better" means?*
- **Optimization model:** it must be GPT-5 class (here GPT-5.4). A mini model is not on the supported list.
- **Cost is a design choice.** The score is not the only column. Ask which candidate they would promote: the highest score, or the cheapest one with the same score?
- **Prompt overfitting.** One generated prompt may echo the evaluator ("match the expected answer style"). Ask whether that belongs in a production prompt.
- **Safety.** The optimizer calls the agent during evaluation. This agent has no tools. With write-capable tools, use read-only or test resources.
- **Portal-only path.** *Insights > Select insights > Fix insights* sends challenge 9 insights to the optimizer. It is a stretch goal: it is not covered by the notebook.
- **Preview.** Names and screens can change; the SDK needs `azure-ai-projects>=2.11`.

## ✅ How to verify

- Section 4 prints the three cost values.
- Section 6 shows `baseline` with a lower score than the best candidate and a USD-per-task column.
- Section 8 lists a new version and the answers no longer contain invented policy numbers.
- Section 9 prints non-zero tokens for `agent`, `evaluation` and `optimization`.
