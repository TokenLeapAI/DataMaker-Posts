# Stanford: Your domain corpus is too small to train on as-is

*A Stanford ICLR 2025 recipe for turning rare facts into more continued-pretraining text.*

![Stanford: Your domain corpus is too small to train on as-is.](assets/cover.png)

Most continued-pretraining advice assumes a large pile of documents. The actual job is often a thin one: a textbook, a stack of niche articles, or a set of internal notes. A fact you care about appears once. The trainer still wants JSONL.

Raw continued pretraining on those pages rarely helps. Web pretraining works because the same fact shows up in lecture notes, forum answers, code, and restatements. A private corpus usually gives you one wording.

The useful question is whether your corpus is too small for the facts to show up often, and if so, how to stretch the same source into more continued-pretraining text.

## A fact that appears once

```text
Alice met Bob in Paris to discuss the OpenMath project funded by NVIDIA.
```

Five entities sit in that sentence: Alice, Bob, Paris, OpenMath, NVIDIA. If this were the whole domain corpus, a model would see each relation once.

Stanford’s [synthetic continued pretraining](https://arxiv.org/abs/2409.07431) paper (Yang et al., ICLR 2025) has a practical claim: write more grounded views of the documents you already have.

## What the paper actually does

The paper calls this **synthetic continued pretraining**. First turn the small source corpus into a larger synthetic corpus that is easier to learn from. Then continue pretraining on the synthetic text.

The synthesis algorithm is EntiGraph. For each document, extract salient entities. Then prompt a language model to describe how subsets of those entities relate, still grounded in the same document. The paper’s experiments generate every entity **pair** and **triplet**.

![Paper Figure 1: EntiGraph extracts entities, then writes relation text for continued pretraining.](assets/paper-entigraph-pipeline.png)

*Figure from Yang et al., “Synthetic continued pretraining,” ICLR 2025.*

A textbook might mention “vector” and “linear space” once. Relation paragraphs can restate that pair, then later pair it with SVD. The facts stay in the source. The wording and the pairing change.

## Why paraphrases are not enough

A natural baseline is to rephrase the same articles many times. The paper tried that. Rephrase continued pretraining scaled poorly compared with EntiGraph, and the authors stopped generating paraphrases at 38M tokens after a clear gap opened. Diversity, in their account, has to come from the combinatorial entity relations.

![Paper Figure 2: EntiGraph CPT scales with synthetic tokens; raw continued pretraining does not.](assets/paper-qa-scaling.png)

*Figure from Yang et al., ICLR 2025. These are the paper’s Llama 3 8B results on QuALITY.*

| Setting | QA accuracy |
| --- | --- |
| Llama 3 8B Base | 39.49% |
| Raw continued pretraining on 1.3M source tokens | 38.15% |
| EntiGraph continued pretraining on 455M synthetic tokens | 56.22% |
| Llama 3 8B Base + RAG | 60.35% |
| EntiGraph CPT + RAG | 62.60% |

Raw continued pretraining landed below the base model. EntiGraph continued pretraining recovered most of the closed-book-to-open-book gain that RAG got on the same base model. Those numbers come from a real continued-pretraining run with RedPajama replay and a QuALITY eval.

## One fixture, from sentence to relation paragraph

The runnable stand-in in DataMaker-Origin extracts at most five entities, then writes one grounded relation paragraph per document. It covers the middle synthesis step.

![One real Origin fixture: source sentence, five entities, one relation paragraph.](assets/smoke-walkthrough.png)

On the Alice / Bob fixture, the latest committed run extracted `Alice, Bob, Paris, OpenMath project, NVIDIA` and wrote:

```text
Based on the source text, Alice and Bob met in Paris specifically to discuss
the OpenMath project, which is funded by NVIDIA. This establishes a direct
connection where the two individuals collaborated on a specific initiative
within that location, supported financially by the technology company.
```

Every input document is written to `kept.jsonl`. The useful output is the synthetic `text`, plus the entity list.

```bash
cd algorithms/entigraph/
python3 run.py --config io_data/config/quick.yaml
```

A `quick.yaml` run shows what the recipe does to one document.

![Paper EntiGraph and the Origin smoke package stop at different stages.](assets/paper-vs-smoke.png)

Read the smoke output as a recipe check. If the paragraph stays grounded in the source sentence, the middle step is working. Paper-scale volume still needs the full article set, pair and triplet enumeration, a strong generator, replay, and a training run.

## Pick this when

**The domain corpus is small, and the same facts need to appear in more forms.** Write entity-relation paragraphs.

**The documents are already long and complete.** Prefer study rewrites ([`active_reading`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/active_reading)) or mixed explained QA ([`synthetic_mixed_training`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/synthetic_mixed_training)). Neighbor pages can seed a companion document ([`sbp`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/sbp)); local windows can become hypothetical questions ([`ski`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/ski)).

**Users only need the note at question time.** Keep RAG. Synthesis is for putting the facts in the weights.

**The real target is instruction pairs.** Build SFT rows grounded in the source.

**The corpus is already large and diverse.** Extra relation paragraphs then compete with study rewrites, mixed QA, or more raw tokens.

If the later question is mixture weights, [`perplexity_correlations`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/perplexity_correlations) estimates domain weights from bits-per-byte and a target benchmark. That is a selection job.

## Where the runnable versions live

The runnable versions live in [DataMaker-Origin](https://github.com/TokenLeapAI/datamaker-origin), an open collection of SDG and data-curation pipelines from papers, with the same layout, smoke-scale fixtures, and Apache-2.0 license. Open [`entigraph`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/entigraph) and run `quick.yaml`. The paper is [Synthetic continued pretraining](https://arxiv.org/abs/2409.07431).
