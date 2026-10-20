# Run Results

9B model (qwen3.5, MacBook), 40 dev questions, 2026-10-20. Full detail: docs/eval-results.md in the repo.

| Condition | Number | Verdict | Refusal | Grounding |
|---|---|---|---|---|
| LLM only | 0% | 10% | 0% | 0% |
| Agent, first run | 92.3% | 40.0% | 50.0% | 85.7% |
| Agent, after four fix rounds | 100% | 90% | 100% | 76.5% |

Held-out (10 questions, run once): 9 of 10 (8 of 10 before a scorer correction). The held-out set is now spent.
The 27B model on the 5090 is untested.
