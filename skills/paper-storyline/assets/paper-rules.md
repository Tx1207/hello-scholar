## Paper Storyline

This project's paper storyline is `<storyline Spec path>`.

- Before starting a new experiment or adding a module, state which core claim (`AC-NN`) it supports, directly or by making that claim's experiments possible. For work that supports no core claim, tell the user first; the user decides whether to do it.
- Judge whether prior work covers a core claim with the coverage levels of `literature-search`: only level 3, systematic evidence under comparable conditions, counts as covered; a mention or a qualitative example leaves room for this paper.
- After each batch of experiments, run a drift check with `paper-review`.
- When results do not support a core claim, first confirm the experiment was done correctly: code, data, evaluation, baseline settings, fairness of the comparison, and soundness of the judgment criterion. Consider adjusting the storyline only once the experiment is confirmed reliable.
- When the research question, core insight, or core claims need to change, revise the storyline with `paper-storyline` first, then change code and experiments.
