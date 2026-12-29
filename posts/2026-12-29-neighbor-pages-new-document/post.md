# Apple and Stanford: Neighbor pages can seed a new document

*An Apple and Stanford ICLR 2026 recipe for writing companion pretraining text from documents you already have.*

![Apple and Stanford: Neighbor pages can seed a new document.](assets/cover.png)

Repeating a corpus is the usual answer when unique text runs short. Repetition spends compute on the same wording. A second page on the same idea is already a hint: the corpus knows more than one document at a time.

The useful question is whether neighboring pages can seed a new document that is more than a paraphrase.

## One Transformer note, one neighbor

```text
The Transformer architecture replaces recurrence with self-attention.
Multi-head attention lets the model jointly attend to information from
different representation subspaces. Positional encodings inject order
information into otherwise permutation-invariant attention.
```

If this note sits next to a second page about attention, the pair already shares a concept. A synthesizer can read the seed, glance at the neighbor, and write a companion document.

Apple and Stanford’s [Synthetic Bootstrapped Pretraining](https://arxiv.org/abs/2509.15248) paper (Yang et al., ICLR 2026) turns that pairing into a pretraining procedure.

## What the paper actually does

The paper calls this **SBP**. First it finds nearest-neighbor document pairs. Then it trains a conditional synthesizer to write one document from the other. Finally it applies that synthesizer across the pretraining corpus and jointly trains on real plus synthetic text.

![Paper Figure 1: SBP pairs nearest neighbors, tunes a synthesizer, then synthesizes at scale.](assets/paper-sbp-pipeline.png)

*Figure from Yang et al., “Synthetic Bootstrapped Pretraining,” ICLR 2026.*

The synthesized pages go beyond paraphrase. The paper’s examples keep the topic and change the narration: a coffee note becomes a cafe review, then a discussion of San Diego coffee culture.

![Paper Figure 3: synthesized documents keep the topic and change the narration.](assets/paper-sbp-examples.png)

*Figure from Yang et al., ICLR 2026.*

Under a compute-matched setup against 20-epoch repetition, average QA accuracy rises by +2.32, +0.84, and +1.32 at the 200B, 1T-3B, and 1T-6B scales. That is about 43% of the 3B oracle gap and 58% of the 6B oracle gap, where the oracle has 20× more unique data. Those numbers come from the paper’s pretraining runs. They are the paper’s results.

## One fixture, from neighbor pair to companion text

The committed stand-in in DataMaker-Origin pairs six fixture documents, synthesizes one companion per pair, then drops paraphrases and failed relevance or factuality checks.

![One committed Origin fixture: Transformer seed, neighbor page, companion document.](assets/fixture-walkthrough.png)

On the Transformer fixture, the committed README example pairs `transformer_intro` with `attention_is_all` at similarity 0.26. The kept companion is titled “Foundations of the Transformer Mechanism,” with core concept “Self-attention mechanism enabling parallel sequence modeling.” The fixture also pairs the photosynthesis pages and the Python pages.

Inspect the companion against the seed. A kept row should stay on the same concept and still read as a new document.

## Pick this when

**You have a document corpus and want more related pretraining text.** Pair neighbors, write companions, then mix them with the source.

**Each fact appears once, and you want entity-relation paragraphs.** Stretch the same document ([`entigraph`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/entigraph)) or write document-specific study text ([`active_reading`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/active_reading)).

**The corpus is a mixed crawl.** Filter first ([`gneissweb`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/gneissweb), [`ask_llm_density`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/ask_llm_density)).

**Users only need the page at question time.** Keep RAG.

## Where the runnable versions live

The runnable versions live in [DataMaker-Origin](https://github.com/TokenLeapAI/datamaker-origin), an open collection of SDG and data-curation pipelines from papers, with the same layout, smoke-scale fixtures, and Apache-2.0 license. Open [`sbp`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/sbp). The paper is [Synthetic Bootstrapped Pretraining](https://arxiv.org/abs/2509.15248), also on [OpenReview](https://openreview.net/forum?id=5CfsI9FoAs).
