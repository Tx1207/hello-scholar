---
name: paper-storyline
description: Establish, develop, or adjust a paper's storyline: the research question, the difficulty, the core insight, and two to four core claims, kept as a Spec of type `paper`, with rules written into the project that keep work tied to those claims. Use when the paper's direction is open and needs ideas, when its direction is set or changed, or when work has drifted from the paper and needs realigning.
---

# Paper Storyline

The storyline is the fixed reference for judging whether a piece of work serves the paper. It answers four questions: what problem is studied, why it is hard, what changes, and which few things the paper must establish. Without a written storyline, new modules, tuning, and speedups keep accumulating without anyone being able to say which conclusion they support.

## Start from the problem, not from a module

First find a concrete need or an unexplained phenomenon, then ask what distinction, information, objective, or computation prevents the desired behavior. Describe how far the closest work goes and which assumption it is stuck on, using verified entries in `related-work.md`; when no search has been done or its coverage is incomplete, complete it with `literature-search` first. Write "existing methods perform poorly" as a specific behavior and the conditions under which it occurs; a low score alone does not explain a cause.

The core insight is a changed relationship or formulation that can be stated without naming modules. The method must follow from it: what it computes, represents, or optimizes, and why that resolves the difficulty. Adding a module or making a method easier to run is not progress by itself. When the method changes how an existing framework works, such as its training objective, supervision target, or sampling process, write the framework's original relations and the changed ones in the Spec, as equations where they exist, stating where each quantity comes from, such as which sample, and name each requirement of the framework the change departs from. A departure is not a defect by itself; many effective methods depart on purpose, such as classifier-free guidance or the straight-through estimator. For each departure, state how it is handled: a derivation of the conditions under which it is harmless or helpful; a hypothesis with the experiment that tests it and the signal that would show harm; or a redesign. A weighting or extra term added to suppress a symptom states the cause it compensates for; when the cause is unknown, mark it as an empirical choice rather than part of the method's rationale.

## Develop the direction

When the direction is open, give two or three substantively different storyline candidates, for example one starting from the problem, one from the mechanism, and one from a phenomenon; candidates that differ only in wording while sharing a mechanism do not count as different. For each candidate, state:

- the main question and how its contributions relate;
- its difference from the closest work;
- the evidence it needs, and which existing Runs and artifacts already support it;
- its largest risk, and the earliest observation that could refute it.

The user chooses or combines them. When a comparison needs help, score each candidate with the idea review of `paper-review`; before the storyline Spec exists, these scores and the search results stay in the reply or where the user says, and move beside the Spec once it is created. Keep the user's research objective and hard constraints; when a candidate's core claim is already covered by existing work, meaning level 3 of the coverage levels in `literature-search` (systematic evidence under comparable conditions), state what covers it and drop the candidate instead of inventing a module to rescue it. A mention or a qualitative example in prior work leaves room for the claim.

## Write the storyline Spec

Save it through `manage-specs` as a Spec of type `paper`. Use [assets/paper-spec-template.md](assets/paper-spec-template.md) for English or [assets/paper-spec-template.zh_CN.md](assets/paper-spec-template.zh_CN.md) for Chinese.

Keep two to four core claims, each an `AC-NN` that states the claim, the evidence that could support it (a comparison, analysis, or proof) with its judgment criterion, the corresponding Runs, and the current strength of the evidence (strong, adequate, weak, or none). State each claim so that evidence could refute it; a claim without results stays pending rather than written as established. A claim that rests on room left by prior work at coverage level 0 or 1 states what it adds beyond measuring the phenomenon: a cause, a method, or a benchmark.

List the work that does not count as a contribution, such as engineering, tuning, speedups, and tools. It may be done when it serves a core claim, such as by making its experiments possible, but it is not presented as a contribution.

When the storyline changes, revise this Spec: increment its revision and record in the Revision Notes the change as before → after and its cause, whether evidence, a review finding, or the user's decision. Never change direction silently in code or experiments. Filling in a claim's Runs and evidence strength as results arrive is an evidence update and keeps the revision; changing a claim, its judgment criterion, the question, or the insight increments it.

## Adjust the storyline as results arrive

The storyline changes as experiments develop. When results do not support a core claim, work in this order:

1. **First confirm the experiment was done correctly.**
   - Whether code and config ran as designed: bugs, wrong data or splits, a faulty evaluation script, and baselines not tuned to the settings of their papers or public code.
   - Whether the comparison conditions are fair.
   - Whether the judgment criterion is sound: whether it matches what the paper actually needs to establish, or is too strict, such as requiring a lead in settings unrelated to the claim.
   - When a problem is found, fix it and rerun as a new Run with `derived_from` pointing to the original; the original Run's Record stays unchanged. Changing a judgment criterion needs a reason independent of this result, recorded in the Revision Notes; never relax a criterion to make a result pass.
2. **Once the experiment is confirmed reliable and the result still does not support the claim, adjust the storyline.** Narrow the claim's conditions or scope, change it to the claim the results actually support, or drop it. Negative results stay in their Run Records and can become analysis in the paper.
3. **When a result is unexpected, judge whether it is worth more than the original claim.** A reliable, unexpected phenomenon may suit the paper's storyline better than the original plan; compare candidates again as in developing the direction, and let the user decide.

Record each adjustment in the Revision Notes: before → after, which Run's result caused it, and which checks were done.

## Write the project's rules

When the storyline is first established, append [assets/paper-rules.md](assets/paper-rules.md) or [assets/paper-rules.zh_CN.md](assets/paper-rules.zh_CN.md) to the project's AGENTS.md and CLAUDE.md outside the hello-scholar managed block, with the storyline Spec path filled in. These rules load on every turn, so new experiments and modules are checked against the core claims before they start. When the section already exists, only update the path.

## Finish

In the reply, state the storyline: the research question, the difficulty, the core insight, each core claim with its current evidence, and the decisions still left to the user. When revising an existing storyline, give each change as before → after with its cause. End with the Spec path, revision, and status.
