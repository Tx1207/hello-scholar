---
name: literature-search
description: Find and verify work related to a paper and record it in related-work.md in the storyline Spec's directory. Use to survey a direction before setting the paper's storyline, to verify the closest work before judging novelty, or to find related papers, datasets, and baselines.
---

# Literature Search

Find the literature that answers the current question and verify its content, so the storyline, novelty judgments, and related work rest on papers actually read.

## Decide what to answer

First fix the question the search answers, such as whether the closest work already establishes a core claim, whether a phenomenon has an explanation, whether a mechanism can be borrowed, or which datasets and baselines exist. Select literature by the question, not by count. Besides the latest nearby work, look for earlier foundational work that explains the phenomenon, work with conflicting conclusions, and similar mechanisms in other fields.

## Protect unpublished ideas

Build queries from public task names, method families, and descriptions of phenomena. Never put draft sentences, unpublished results, or specific values into a search. When the user forbids browsing, use only the material the user supplied and state the coverage honestly.

## Find and verify

Use DBLP, Semantic Scholar, arXiv, OpenReview, venue proceedings, and similar sources to find papers and confirm their identity and version. A paper's problem, mechanism, and conclusions come from the paper itself: search snippets, citation counts, institutional reputation, and awards are not evidence. Base each coverage level on what was actually read; the next section gives the reading each level requires. Deduplicate versions of one paper by identifier and title while keeping their differences.

Every entry needs a stable link that was actually opened. A paper that could not be opened stays a lead to verify: it cannot be given a coverage level, and it is not evidence that no related work exists.

A standard search starts with a budget of 15–30 screened papers and 8–15 kept; this is a starting point, not a quota. Stop when the questions are covered and further searching adds nothing; widen only for a specific gap.

## Relate each paper to this one

Judge a coverage level for each pair of paper and core claim: one paper can sit at different levels for different claims. The level follows the evidence the paper actually gives, not what it mentions or asserts.

| Level | Situation | Effect on this paper's novelty |
| --- | --- | --- |
| 0 Mention | A sentence or two in the introduction, discussion, or future work, without experiments | Almost none: cite it as having noticed the point; this paper's contribution is to confirm and measure it |
| 1 Qualitative example | A few figures or cases show the phenomenon, without statistics or controls | Lowers novelty only for being first to notice the phenomenon, not for measuring, explaining, or solving it |
| 2 Systematic, different conditions | Statistics and controls, but a different model, task setting, data, or metric | Partial coverage: show with evidence or a strong argument that the differing conditions change the conclusion; if they do not, the conditions are effectively comparable, so rate it level 3 |
| 3 Systematic, comparable conditions | The same claim established by experiment or proof under comparable settings | Covered: return to `paper-storyline` to change the angle or drop the claim |

Only level 3 counts as a core claim already covered. Levels 0 and 1 often mean someone noticed the point but nobody pursued it; state the room that remains, such as "examples exist; systematic measurement is missing". That room is not by itself enough for a strong venue: whether it is enough is judged under significance in `paper-review`. List level 0 and 1 work as work the paper must name in its introduction or related work, with the difference stated, so that reviewers do not read it as missed literature.

Before rating level 3, check when the paper appeared relative to the target venue's deadline. Work that the venue's current policy treats as concurrent is marked concurrent rather than covered and is still cited; check the actual window for that venue and year instead of assuming one.

Cite the source of every level: the section, figure, or table. Rate a paper's own statements by the evidence it gives for them: "our method reduces leakage" shows an effect, not the cause of leakage. Levels 2 and 3 require having read the paper's experiments; a level based only on the abstract or method is marked provisional and cannot establish coverage. Keep what the paper says separate from your inference.

Keep the closest competing work, borrowable mechanisms, and counterexamples distinct. A strong close paper lowers direct novelty but may also reveal a better problem boundary or baseline; a crowded direction does not mean no opportunity remains.

When surveying a direction, label each cluster of work with one or more of: crowded but still open, core claim already covered, missing benchmark, missing explanation of the mechanism, missing validation in real settings, missing theory, or room for a negative result. Use "core claim already covered" only for level 3: state what covers it and return to `paper-storyline` to change the angle or drop the candidate; never invent a module to rescue it.

## Record

Write to `related-work.md` in the storyline Spec's directory, following [assets/related-work-template.md](assets/related-work-template.md) or [assets/related-work-template.zh_CN.md](assets/related-work-template.zh_CN.md). Update it in place rather than creating dated files. Give each entry a stable `RW-NN` for the storyline and reviews to cite. Open the file with the search coverage: queries, sources, dates, and directions not yet searched. When no storyline Spec exists yet, write it where the user says or give it in the reply; once the Spec is created, move `related-work.md` beside it with its `RW-NN` numbers unchanged.

## Report

Answer the current question first, such as the coverage level each closest paper reaches for each core claim, its source, the room that remains, and which work the paper must name; then list the entries added or updated and the limits of the search's coverage. Keep what a paper says separate from your interpretation of it.
