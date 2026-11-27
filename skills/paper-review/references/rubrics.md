# Rubrics

Version: v1. Each review entry records the version it used; increment the version when this file changes.

## Idea Review

| Dimension | Weight | Question |
| --- | ---: | --- |
| Problem importance and specificity | 20 | Is there a concrete unmet need, unexplained phenomenon, or capability gap with real consequences? |
| Novelty against the closest work | 25 | Against the verified closest work, what remains new? |
| Insight | 20 | Is there a non-obvious explanation, formulation, or connection? |
| Mechanism coherence | 20 | Can the assumptions and mechanism logically resolve the problem, and are departures from the framework they build on stated, with a derivation or a planned test? |
| Necessity of each component | 10 | Does every component serve the central idea? |
| Fit with the target community | 5 | If realized, would the target community value this contribution? |

Score each dimension from 1 to 5:

- **5:** compelling on this dimension: a specific problem, a substantive difference, and a coherent mechanism.
- **4:** strong, with one localized, repairable gap.
- **3:** plausible, but with a material ambiguity or a modest difference that needs a concrete refinement.
- **2:** a demonstrated weakness: overlap with existing work or a self-contradictory assumption.
- **1:** the current formulation fails on this dimension for an identified reason.

Weighted score = Σ(score × weight) ÷ Σ(weights of assessed dimensions), stating the share of weight assessed. Mark a dimension that cannot be assessed as not assessed and one outside the agreed scope as not applicable; neither counts as zero. Do not compare the weighted scores of two ideas whose assessed weights differ materially.

Novelty in wording, a distant citation, or an arbitrary combination is not novelty by itself. Look at which assumption or operation changes and what follows: familiar components can form a new interaction, and a renamed mechanism may be unchanged.

## Manuscript Review

| Dimension | Strong | Weak |
| --- | --- | --- |
| Novelty | A substantive new contribution or insight, with a verified difference from the closest work | Demonstrated overlap, an overstated novelty claim, or an unclear contribution |
| Soundness | Assumptions, derivations, algorithms, implementation, or study design hold for the stated claims | A logical contradiction, invalid assumption, proof gap, or flawed evaluation protocol |
| Evidence | Evidence matched to the claims and contribution type, and inspectable | A core claim is unsupported or contradicted by the inspected material |
| Significance | Meaningful new knowledge, capability, formulation, data, or practical value for the target community | The claimed importance clearly exceeds the actual contribution |
| Clarity | Contribution, mechanism, evidence, and boundaries can be recovered from the manuscript | Specific organization, notation, or explanation problems obstruct understanding |
| Reproducibility | Definitions, proof steps, protocols, data, and code details suffice to check the claims | Omissions prevent a relevant claim from being checked independently |
| Ethics and limitations | Relevant risks and material limitations are handled and disclosed | An evident risk or limitation is left unaddressed |

Score each dimension from 1 to 5: 5 clear strength, 4 good, 3 mixed, 2 weak, 1 fatal or near-fatal. Positioning against related work is evidence for novelty, not a separate deduction; do not deduct for the same concern in several dimensions.

Overall score from 1 to 10:

| Score | Band | Typical situation |
| --- | --- | --- |
| 9–10 | Strong accept | No fatal concern; most dimensions 5, with novelty or significance standing out |
| 8 | Accept | No fatal concern; most dimensions 4–5 |
| 7 | Weak accept | No fatal concern; one or two moderate concerns |
| 5–6 | Borderline | Merits and risks balanced |
| 4 | Weak reject | One major concern, or several moderate ones |
| 1–3 | Reject | A fatal technical, novelty, evidence, or submission-policy concern |

## Confidence

Confidence from 1 to 5 states only how certain the judgment is; it does not affect the quality scores:

- **5:** decisive evidence and counterarguments were checked; little uncertainty remains.
- **4:** the main judgment is well checked; the remaining uncertainty is unlikely to change it.
- **3:** an assumption, source, or interpretation that could change the conclusion is unresolved.
- **2:** substantial uncertainty remains on a decisive point.
- **1:** the basis is too thin for more than a tentative judgment.

## Check before scoring

1. Does the overall score match the most serious unresolved concern?
2. Would a skeptical reviewer raise the same fatal concern?
3. Does every claimed strength rest on specific evidence in the manuscript?
