# Google DeepMind: You cannot train on the whole crawl

*A Google DeepMind ICLR 2026 look at keeping fewer pretraining tokens without giving up coverage.*

![Google DeepMind: You cannot train on the whole crawl.](assets/cover.png)

A crawl looks like more data than you can afford to train on. Some pages are informative. Some are questions with no answers, repeated nonsense, or spam. Training on the whole pile spends tokens on rows the model cannot learn from.

The useful question is which documents to keep. Quality sampling keeps the pages that look informative. Coverage sampling keeps rare neighborhoods so the subset still spans the crawl.

## One mixed pool, two keep decisions

```text
The mitochondrion is a double-membrane-bound organelle found in most
eukaryotic organisms. Mitochondria generate most of the cell's supply of
adenosine triphosphate (ATP), used as a source of chemical energy.
```

A wiki paragraph like this belongs in a pretraining pool. A spam page in the same pool does not. The next step is a keep rule, then a second keep rule for diversity.

Google DeepMind, UC San Diego, and Texas A&M’s [How to Train Data-Efficient LLMs](https://arxiv.org/abs/2402.09668) paper (Sachdeva et al., ICLR 2026) studies that choice on C4.

## What the paper actually does

The paper names two samplers. **ASK-LLM** asks an instruction-tuned model whether a training example contains informative signal, then keeps the top slice by the yes probability. **DENSITY** embeds documents and inverse-samples rare neighborhoods, so the kept set still covers the pool.

The comparison covers 19 samplers. Coverage sampling can recover full-data performance. Quality sampling can beat it. On the paper’s T5-Large run, training on 60% ASK-LLM data trained both better and 70% faster than training on 100% of the dataset. ASK-LLM data also outperformed full-data training after rejecting 90% of the original dataset.

![Paper Figure 1: ASK-LLM on 60% of C4 trains T5-Large better and 70% faster than the full dataset.](assets/paper-ask-llm-speedup.png)

*Figure from Sachdeva et al., “How to Train Data-Efficient LLMs,” ICLR 2026.*

The two goals sit on a spectrum. ASK-LLM pushes quality. DENSITY pushes coverage. A mixed crawl usually needs both ideas, even when a recipe keeps them as separate slices.

![Paper Figure 2: samplers trade quality against coverage; ASK-LLM sits high on quality, DENSITY sits far on coverage.](assets/paper-quality-vs-coverage.png)

*Figure from Sachdeva et al., ICLR 2026.*

Those numbers come from the paper’s T5 pretraining runs on C4. They are the paper’s results.

## One fixture, from wiki paragraph to two kept slices

The committed stand-in in DataMaker-Origin scores eight short documents, keeps a quality slice, and independently keeps a coverage slice. It covers the data-selection middle of the recipe.

![One committed Origin fixture: source paragraph, quality keep, coverage keep.](assets/fixture-walkthrough.png)

On the mitochondrion fixture, the committed README example labels the paragraph `yes`, scores it `1.0`, and keeps it in the ASK-LLM slice. Density scoring also keeps the same paragraph in the coverage slice. The two outputs stay separate: `askllm_kept.jsonl` for quality, `density_kept.jsonl` for coverage.

Inspect both slices before mixing them into a trainer. A quality yes is a document-level judgment. A density keep prefers rare rows, which can include odd pages that a quality pass would drop.

## Pick this when

**You have a mixed pretraining pool and a limited training budget.** Score quality, then keep a coverage slice.

**The next job is math pages or FineWeb-style cleaning.** Clean math pages ([`nemotron_cc_math`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/nemotron_cc_math)). Filter a FineWeb-style crawl with category-aware quality rules ([`gneissweb`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/gneissweb)).

**The corpus is already clean, and each fact appears once.** Write more study text ([`active_reading`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/active_reading)) or a neighbor companion ([`sbp`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/sbp)).

**Users only need the page at question time.** Keep RAG.

## Where the runnable versions live

The runnable versions live in [DataMaker-Origin](https://github.com/TokenLeapAI/datamaker-origin), an open collection of SDG and data-curation pipelines from papers, with the same layout, smoke-scale fixtures, and Apache-2.0 license. Open [`ask_llm_density`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/ask_llm_density). The paper is [How to Train Data-Efficient LLMs](https://arxiv.org/abs/2402.09668), also on [OpenReview](https://openreview.net/forum?id=yKUbw7q1IA).
