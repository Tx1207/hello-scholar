---
name: paper-review
description: Review a paper's idea or manuscript against a fixed rubric, and check whether recent work has drifted from the paper's storyline. Use to judge whether an idea is worth pursuing, score a manuscript, review before submission, compare versions, or check after each batch of experiments whether work is drifting toward engineering.
---

# Paper Review

Express a judgment of the paper with a fixed rubric and track how that judgment changes over time. Scores express judgment and compare versions; they are not a gate on whether to proceed. Every deduction states its basis and what would raise the score. Review changes no manuscript, code, or storyline; its only write is the review record described below.

## Choose the mode

| Mode | When | What it judges |
| --- | --- | --- |
| Idea review | Before results exist, or when only the idea is in question | Problem, novelty, insight, and mechanism; missing experiments cost nothing |
| Manuscript review | A manuscript or substantial draft exists | Seven dimensions such as novelty, soundness, evidence, and significance, plus a claim-by-claim evidence audit |
| Drift check | After each batch of experiments | Whether recent work supports the core claims |

The rubrics, score bands, and confidence anchors are in [references/rubrics.md](references/rubrics.md).

## Understand before judging

First fix what is reviewed and which versions were actually examined: the storyline Spec path and revision, the manuscript files and commit, and the relevant Run Records. Reconstruct the paper's argument as research question → difficulty → insight → mechanism → claims → evidence before judging it.

Before raising a major concern, look in the manuscript, appendix, and Run Records for the strongest passage that could answer it; withdraw or narrow a concern it refutes. Distinguish a confirmed flaw, an unsupported claim, a point needing clarification, and missing material. Never invent citations, results, or acceptance probabilities.

Judge novelty only against verified work in `related-work.md`. When coverage is incomplete, complete it with `literature-search` first; what still cannot be verified is marked not assessed or provisional, never lowered or raised on impression. Weigh overlap by the coverage levels of `literature-search`: only level 3, systematic evidence for the same claim under comparable conditions, lowers that claim's novelty; at level 2, state which conditions differ and how much the difference matters, and when it does not change the conclusion, treat the work as level 3; levels 0 and 1 lower only a claim to be first to notice the phenomenon, not to measure, explain, or solve it. A provisional level counts as unverified, and concurrent work does not lower novelty. Room left at levels 0 and 1 is judged again under significance: measuring what others already noticed is usually enough for a strong venue only when it yields a cause, a fix, or a benchmark others will use. Missing information lowers only confidence.

## Idea review

Score the six weighted dimensions. A dimension that cannot be assessed is marked not assessed and does not count as zero; the weighted score uses only assessed weights and states how much weight it covers. Missing experiments or baselines are not conceptual flaws; distinguish a self-contradictory mechanism from an untested one.

Conclude with one of: develop further, revise, pivot with a rescue route, or abandon. Give abandon only after explaining why no rescuable formulation remains.

## Manuscript review

Score each of the seven dimensions from 1 to 5, give an overall score from 1 to 10, and give confidence from 1 to 5 separately. The overall score must match the most serious unresolved concern.

Take the core claims from the abstract, introduction, and conclusion, and for each give the evidence location, the evidence type, its strength (strong, adequate, weak, or none), and the needed repair. When a storyline Spec exists, also check that these claims match its core claims: a claim missing from the manuscript, a claim the storyline does not hold, or a claim stated more strongly than its evidence strength in the Spec means either the manuscript or the storyline needs updating; say which, and why. Also check that the manuscript names the level 0 and 1 work listed as must-cite in `related-work.md`, with the difference stated. An unsupported claim may only be weakened, removed, or backed by evidence, never strengthened by wording. Suggest a new experiment only when it could settle a specific core claim; do not demand experiment counts or state-of-the-art wins from a generic checklist.

When the storyline names a target venue, the review before submission also scores the venue's official review form for that year, after confirming the form's current dimensions and scales. Record it beside the fixed rubric's scores without replacing them, so the history stays comparable.

## Drift check

Read the storyline Spec and the commits and Runs since the last check, starting from the commit recorded in the last drift check in `review.md`, or, for the first check, from the commit that created the storyline Spec. Classify each item as evidence for an `AC-NN`, engineering that serves an `AC-NN`, or work related to no core claim. Then give each core claim's evidence progress and a conclusion on drift: which work to continue, pause, or remove, which claim has the largest evidence gap, and what to supply next. This check gives no seven-dimension scores and stays light.

Drift is judged by where effort goes, not by whether engineering work exists: when claim evidence is advancing and engineering serves it, there is no drift; drift is several consecutive batches dominated by work related to no core claim, or a core claim's evidence staying weak or none for a long time while effort goes elsewhere.

When a core claim's results are poor or contradictory, the next step first states how to confirm the experiment was done correctly: possible bugs, data or evaluation problems, baseline settings, fairness of the comparison, and whether the judgment criterion matches the claim. Only after the experiment is confirmed reliable does the check suggest adjusting that claim with `paper-storyline`.

## Save the result

Append the result to `review.md` in the storyline Spec's directory, following the review record of `review`: the object and its state, including the reviewed commit; the date; the actual reviewer; the findings; and the coverage. Add the mode, the scores when the mode gives them, and the next step, so changes in the scores are visible at a glance. Before the storyline Spec exists, give the result in the reply.

The first review records the rubric version it used, and later reviews use the same rubric. When the rubric changes, say so explicitly, rescore the previous version with the new rubric, and then report the change. When comparing versions, report progress and current readiness for submission separately.

A full manuscript review is best given to an independent model through the cross-agent review of `review`; a drift check is light enough for the agent doing the work.

## Report

Lead with the conclusion and scores, then list concerns by severity: each with the problem, location, basis, consequence, and smallest repair direction, under a stable ID for the next comparison. End with the next step and what this review did and did not cover.
