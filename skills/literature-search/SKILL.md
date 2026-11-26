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

Use DBLP, Semantic Scholar, arXiv, OpenReview, venue proceedings, and similar sources to find papers and confirm their identity and version. A paper's problem, mechanism, and conclusions come from the paper itself: search snippets, citation counts, institutional reputation, and awards are not evidence. Read at least the method section before judging overlap with this paper; an entry verified only from its abstract marks its relation to this paper as provisional. Deduplicate versions of one paper by identifier and title while keeping their differences.

Every entry needs a stable link that was actually opened. A paper that could not be opened stays a lead to verify: it cannot establish overlap, and it is not evidence that no related work exists.

A standard search starts with a budget of 15–30 screened papers and 8–15 kept; this is a starting point, not a quota. Stop when the questions are covered and further searching adds nothing; widen only for a specific gap.

## Relate each paper to this one

For each kept paper, state which core claim it bears on, whether it overlaps, partly overlaps, or differs, and where the difference lies. Keep the closest competing work, borrowable mechanisms, and counterexamples distinct. A strong close paper lowers direct novelty but may also reveal a better problem boundary or baseline; a crowded direction does not mean no opportunity remains.

When surveying a direction, label each cluster of work with one or more of: crowded but still open, core claim already covered, missing benchmark, missing explanation of the mechanism, missing validation in real settings, missing theory, or room for a negative result. For a core claim already covered, state what covers it and return to `paper-storyline` to change the angle or drop the candidate; never invent a module to rescue it.

## Record

Write to `related-work.md` in the storyline Spec's directory, following [assets/related-work-template.md](assets/related-work-template.md) or [assets/related-work-template.zh_CN.md](assets/related-work-template.zh_CN.md). Update it in place rather than creating dated files. Give each entry a stable `RW-NN` for the storyline and reviews to cite. Open the file with the search coverage: queries, sources, dates, and directions not yet searched. When no storyline Spec exists yet, write it where the user says or give it in the reply; once the Spec is created, move `related-work.md` beside it with its `RW-NN` numbers unchanged.

## Report

Answer the current question first, such as which closest papers bear on which core claims and how they differ; then list the entries added or updated and the limits of the search's coverage. Keep what a paper says separate from your interpretation of it.
