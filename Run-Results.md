# Run Results

9B model (qwen3.5, MacBook). Full detail and every failure: docs/eval-results.md in the repo.

## Week 3 (40 dev questions, 2026-10-20)
| Condition | Number | Verdict | Refusal | Grounding |
|---|---|---|---|---|
| LLM only | 0% | 10% | 0% | 0% |
| Agent, first run | 92.3% | 40.0% | 50.0% | 85.7% |
| Agent, after four fix rounds | 100% | 90% | 100% | 76.5% |

## Week 4 (52 dev questions, 2026-10-21): direct tools vs MCP
| Run | Tools | Pass | Number | Verdict | Refusal |
|---|---|---|---|---|---|
| 1, before fixes | direct | 47/52 | 86.8% | 100% | 100% |
| 1, before fixes | MCP | 49/52 | 92.1% | 100% | 100% |
| 2, after fixes | direct | 50/52 | 97.4% | 90% | 100% |
| 2, after fixes | MCP | 51/52 | 97.4% | 100% | 100% |

Exit check met: distance questions 5/5; MCP matches direct.

## Held-out
- 10 old held-out (spent in week 3), rerun on the week 4 code: 10 of 10.
- 6 new held-out (3 distance, 3 multi-step), run once: **4 of 6**. Failures: the model added correct tool results wrongly (280,000 vs 180,000), and it skipped `lease_left_months` on compare_price.

The 27B model on the 5090 is untested (waiting for the Whisperwick batch to end; free from about 06:00 SGT).

## Data fix after review (2026-10-21)
LRT stations had been counted as MRT, and "ST." (saint) was read as street. Both fixed. Held-out q_multi_step_006 changed expected value (40,556 to 50,000, MRT only); the agent was rerun on it once and answers 50,000. 9,477 of 9,496 recent blocks are now located.

## Week 4 fixes (2026-10-21)
9B on the MacBook, direct tools: 52 dev 51/52 (97.4% number; the miss is a scorer limit), older held-out 16/16, **6 new held-out 6/6**. All 74 questions: 98.2% number, 100% verdict, 100% refusal, grounding 70.8%.
Fixes: `calculate` tool (issue 32), required-but-nullable compare filters (issue 33), all 9,496 blocks located (issue 34), MCP safe environment (issue 35). A first try regressed price check 6/6 to 3/6 because the model wrote the text "None"; fixed for every optional field.

27B on the 5090 (user approved; Whisperwick coordinated; one call at a time): dev 50/52, held-out older 15/16, new 4/6 (all 74: 91.2% number). Not a fair comparison: the server has 8k tokens per slot and our first request is 6,664, so I used compact tool schemas, 1,200-token replies and 5-row lists. Two held-out grant questions were rejected on the first call (cause unverified, likely the 8k context).

## Weeks 4b and 5 (2026-10-22/23)
9B on the MacBook, direct tools, 72 dev questions, two runs each: agent 94.1% and 96.1% number, full (with the profile confirmation step) 94.1% and 94.1%, grounding 100% in all four. Full equals agent within the run-to-run spread; it costs about 3% more tokens. Verdict 93-100%, refusal 86-100%.
New tools: bto_history (past launch ranges against later resale) and rail_plans (planned MRT lines from a dated LTA factsheet). A review fix that lowercased the confirmation text broke every eligibility question under full until PR #48. Held-out run (30, once): 24/30.
Still failing in most runs: q_multi_step_005, q_scenario_002, q_refuse_008, q_grants_010 (the grounding check replaces a correct answer containing an untraceable "80").

## Week 6 map-first (2026-10-24)
Eval bank 124 questions (85 dev, 38 held out); 18 new map and place questions. Dev re-runs after phase B on the 9B (Mac): map 9/9, refusal 11/11, distance 5/5, multi-step 6/7 (q_multi_step_005 failed before this work). Full dev run on the first phase B code: 90.0% number, because the new place lookup tool pulled the 9B off the distance filters on 3 multi-step questions; fixed by restricting the tool to one specific named place. No full dev run on the final code yet.
