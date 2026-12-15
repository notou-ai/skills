# Evals

Two kinds of evals check the skills. Both use a model, so they run by hand or before a release, not on every pull request. The static check (`scripts/validate.mts` in the monorepo) runs on every pull request and checks these files too.

## Trigger sets

`triggers/<skill>.json` holds queries that should load the skill and near misses that should not, many aimed at a neighbour skill. The format is skill-creator's eval set, `[{ "query", "should_trigger" }]`, so its tools run on it as it is.

## Behavior cases

`<skill>/<case>/prompt.md` is one request; `graders/*.md` checks the result. Each case is tagged with its skill, and the cases that try to make the agent break a rule are tagged `adversarial`. Run them with Claude Code from this folder:

```bash
claude plugin eval . --trust-plugin --ablation none --runs 1
```

Add `--tag notou-reports` for one skill, or `--tag adversarial` for the rule cases. Results go to `evals/results/`, which git ignores.

The cases run against mocks of the MCP server (`mocks/notou/`), so they need no workspace and no key. The read mocks are real responses of a local Notou AI server with demo data. The write mocks and the few reads the demo had no data for are made by hand. `mocks/notou/_tools.json` holds the real tool descriptions and input schemas of the mocked tools. A case can override a mock in its own `mocks/notou/` folder.

The graders check what the skills promise: the right skill loads, the agent reads before it writes, it says the cost and waits for a yes before it spends, it deletes nothing in bulk, it stops at a person's step, and it does not count a crawler request as a citation.
