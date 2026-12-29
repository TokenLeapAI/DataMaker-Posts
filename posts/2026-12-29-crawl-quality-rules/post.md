# IBM: A crawl is not pretraining text until the quality rules agree

*An IBM Research ICLR 2026 recipe for keeping a large crawl without keeping the junk.*

![IBM: A crawl is not pretraining text until the quality rules agree.](assets/cover.png)

A FineWeb-style crawl is already extracted text. It is still not pretraining text. Repeated spans, spam, symbol soup, and pages that fail every quality signal sit next to a biology lesson.

One score is a weak gate. A technical page can look “hard to read” and still be valuable. A quality classifier can miss a repeated ad. The useful question is which rules have to agree before a page stays.

## One lesson, one spam page

```text
Photosynthesis is the process by which green plants convert light energy
into chemical energy. Chlorophyll absorbs sunlight. Carbon dioxide and
water are transformed into glucose and oxygen through enzymatic reactions
in the chloroplast.
```

```text
BUY BUY BUY CLICK NOW $$$$ BUY BUY BUY CLICK NOW $$$$
```

The lesson is education text. The second page is a repeated pitch. A crawl recipe has to keep the first and drop the second, while still leaving enough tokens for a long pretraining run.

IBM Research’s [GneissWeb](https://arxiv.org/abs/2502.14907) paper (Gohari et al., ICLR 2026) filters FineWeb for that tradeoff.

## What the paper actually does

The recipe starts from FineWeb-V1.1.0, about 15T tokens. Sharded exact substring dedup removes repeated spans longer than 50 tokens. Then an ensemble of filters scores category, readability, extreme tokenization, and two quality classifiers. Science, education, technology, and medical pages get more lenient readability and token-density thresholds, so useful technical text is less likely to be dropped as “hard.”

![Paper Figure 2: GneissWeb dedups FineWeb, then keeps a page when the quality ensemble agrees.](assets/paper-gneissweb-recipe.png)

*Figure from Gohari et al., “GneissWeb: Preparing High Quality Data for LLMs at Scale,” ICLR 2026.*

The kept set is about 10T tokens. On the paper’s 1.4B-parameter, 350B-token comparison, GneissWeb scores 58.40 on the high-signal eval, against 56.26 for FineWeb-V1.1.0 and 57.36 for FineWeb-Edu-Score-2. FineWeb-Edu scores 58.44 with 1.3T tokens. GneissWeb’s claim is the quality-quantity tradeoff: close to that high-signal score, with far more tokens left for stage-1 training.

![Paper Figure 1: GneissWeb outperforms larger open datasets on high-signal evals for 1.4B and 7B models.](assets/paper-gneissweb-results.png)

*Figure from Gohari et al., ICLR 2026. These are the paper’s training results.*

## One fixture, from crawl row to keep or drop

The committed stand-in in DataMaker-Origin flags later copies, annotates category, readability, tokens-per-character, and heuristic quality, then applies the paper’s ensemble Rule 5 on eight fixture pages.

![One committed Origin fixture: a kept photosynthesis lesson and a dropped spam page.](assets/fixture-walkthrough.png)

On the photosynthesis fixture, the committed README example keeps the page as education: readability 13, quality passed, Rule 5 kept. The spam page is `other`, readability 360, quality failed, and it leaves the corpus. A later copy `dup_copy` is dropped as an exact-substring duplicate of `dup_source`. The fixture summary is 8 documents, 5 kept, 1 dedup.

Inspect the `reason` field before mixing kept rows into a trainer. A keep should show quality and category-aware readability agreeing, not a single lucky score.

## Pick this when

**You have a FineWeb-style crawl and want a large high-signal slice.** Dedup repeated spans, then let the quality ensemble agree.

**The pool is mixed, and you can afford one LLM quality call per document.** Score informativeness and coverage ([`ask_llm_density`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/ask_llm_density)).

**The pages are math.** Recover equations and drop chrome ([`nemotron_cc_math`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/nemotron_cc_math)).

**The crawl is already clean, and you want more views of the same pages.** Rephrase the crawl ([`wrap`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/wrap)).

## Where the runnable versions live

The runnable versions live in [DataMaker-Origin](https://github.com/TokenLeapAI/datamaker-origin), an open collection of SDG and data-curation pipelines from papers, with the same layout, smoke-scale fixtures, and Apache-2.0 license. Open [`gneissweb`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/gneissweb). The paper is [GneissWeb](https://arxiv.org/abs/2502.14907), also on [OpenReview](https://openreview.net/forum?id=NRWUAo075J).
