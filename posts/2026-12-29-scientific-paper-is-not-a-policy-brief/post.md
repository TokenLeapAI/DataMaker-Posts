# Northwestern: A scientific paper is not a policy brief

*A Northwestern ICLR 2026 recipe for turning a cited paper into a four-section policy brief.*

![Northwestern: A scientific paper is not a policy brief.](assets/cover.png)

A policy office can cite a paper and still lack a brief. The paper has methods, estimates, and caveats. The brief needs a problem, the findings a decision-maker can use, the study methods in plain language, and implications.

Dumping the PDF into a prompt is a weak shortcut. Many policy documents cite several papers, wander off the science, or copy the abstract. The useful question is which paper-policy pairs are tight enough to become training data.

## One cited paper

```text
Heat Islands and Mortality. Nighttime urban heat islands raise elderly
mortality by 12% during heat waves. Cool roofs and targeted shade reduce
exposure.
```

A citing brief can stay with that study: cool-roof programs, shade in elderly housing, and early-warning systems tied to nighttime temperature. A brief that cites a dozen papers, or that barely discusses the science, is a poor training pair.

Northwestern and Brown’s [Sci2Pol](https://arxiv.org/abs/2509.21493) paper (Wu et al., ICLR 2026) curates those pairs, then fine-tunes models to write the brief.

## What the paper actually does

The paper defines a five-stage taxonomy for brief writing: autocompletion, understanding, summarization, generation, and verification. For training data, it links 5.6 million policy documents to cited papers, keeps policies that cite at most three papers, and retrieves about 140,000 candidates. Two LLM-judge stages, plus a length adjustment for long policies, leave 639 high-quality pairs. In-context polishing against three expert briefs rewrites each pair into four sections.

![Paper Figure 1: Sci2Pol-Taxonomy and the sources of the 85 expert pairs.](assets/paper-sci2pol-taxonomy.png)

*Figure from Wu et al., “Sci2Pol: Evaluating and Fine-tuning LLMs on Scientific-to-Policy Brief Generation,” ICLR 2026.*

![Paper Figure 2: citation retrieval, two-stage LLM filtering, then in-context polishing into 639 paper-brief pairs.](assets/paper-sci2pol-curation.png)

*Figure from Wu et al., ICLR 2026.*

Fine-tuning LLaMA-3.1-8B, Gemma-12B, and Gemma-27B on Sci2Pol-Corpus improved Sci2Pol-Bench. After fine-tuning, Gemma-27B surpassed GPT-4o and DeepSeek-V3 on that bench. Those numbers come from the paper’s fine-tuning runs. They are the paper’s results.

## One fixture, from cited paper to polished brief

The committed stand-in in DataMaker-Origin starts from five citation candidates and three expert references, applies the citation heuristic and two judge stages, then polishes a four-section brief.

![One committed Origin fixture: heat-island paper, draft policy, polished four-section brief.](assets/fixture-walkthrough.png)

On the heat-island fixture, the committed README example keeps `cand_aligned_short`: one cited paper, a three-page policy, coarse and fine verdicts of Yes. The polished brief uses Policy Problem, Scientific Research Findings, Scientific Research Study Methods, and Policy Implications, and keeps the 12% mortality finding and the cool-roof, shade, and early-warning recommendations.

Inspect the polished brief against the paper. A kept pair should stay with the cited study and keep the four sections.

## Pick this when

**You have policy documents that cite papers, and you need brief-writing SFT pairs.** Filter for tight citations, judge alignment, then polish.

**The target is a generic summary of a PDF.** Use a document-to-instruction recipe ([`easy_dataset`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/easy_dataset)).

**The source is classroom math, not a scientific paper.** Generate standards-aligned word problems ([`edumath`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/edumath)).

**Users only need the paper at question time.** Keep RAG.

## Where the runnable versions live

The runnable versions live in [DataMaker-Origin](https://github.com/TokenLeapAI/datamaker-origin), an open collection of SDG and data-curation pipelines from papers, with the same layout, smoke-scale fixtures, and Apache-2.0 license. Open [`sci2pol`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/sci2pol). The paper is [Sci2Pol](https://arxiv.org/abs/2509.21493), also on [OpenReview](https://openreview.net/forum?id=S6gJESWNSX).
