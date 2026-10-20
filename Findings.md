# Findings

Open findings are GitHub issues with the `finding` label: https://github.com/Soba101/ask-hdb/issues?q=label%3Afinding

Key lessons so far
- A 9B local model fills required tool fields and skips optional ones. Make fields required (with `not_applicable` / `unknown` values) instead of defaults.
- Returning an error for a missing field did not work; the model asked the user for facts they had already given (run 2 regression).
- Scoring code needs the same review as the agent: a first scorer gave false passes (decline words, "yes" matching a "No" answer, any number in an answer).
- OneMap search works without a token today but warns it will need one.
