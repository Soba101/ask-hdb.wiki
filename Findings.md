# Findings

Open findings are GitHub issues with the `finding` label: https://github.com/Soba101/ask-hdb/issues?q=label%3Afinding

Key lessons so far
- A 9B local model fills required tool fields and skips optional ones. Make fields required (with `not_applicable` / `unknown` values) instead of defaults.
- Returning an error for a missing field did not work; the model asked the user for facts they had already given (run 2 regression).
- Scoring code needs the same review as the agent: a first scorer gave false passes (decline words, "yes" matching a "No" answer, any number in an answer).
- OneMap search works without a token today but warns it will need one.

Added 2026-10-21
- The model does arithmetic wrongly on multi-step answers (held-out q_multi_step_002): needs a calculate tool.
- It keeps skipping optional tool fields (as_of, category, lease_left_months). Required-but-nullable fields are the next candidate.
- MCP returns the same results as direct tools.
- 40 of 9,496 recent blocks could not be geocoded (mostly Towner Rd and St. George's Rd).
- Board: https://github.com/users/Soba101/projects/11 (Backlog, Todo, In Progress, In Review, Done; Week and date fields).

Added 2026-10-21 (week 4 fixes)
- A required field fixes a skipped optional field, but the model then writes the text "None": accept it in code.
- The calculate tool removes the model's own arithmetic from multi-step answers.
- Small context servers (8k per slot) cannot hold 10 tools of schema plus tool results; a larger per-slot context is needed for a fair 27B comparison.
- A 'last number counts' scorer rule looks natural but breaks the false-pass guards; keep first-number plus the '=' rule.
