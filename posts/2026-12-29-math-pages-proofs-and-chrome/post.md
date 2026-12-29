# NVIDIA: Math web pages are full of useful proofs and useless chrome

*An NVIDIA ICLR 2026 recipe for turning math pages into pretraining text.*

![NVIDIA: Math web pages are full of useful proofs and useless chrome.](assets/cover.png)

A math page on the open web rarely arrives as clean lesson text. The proof is there. So are Home, Login, Ads, a subscribe banner, and three encodings of the same equation. HTML-to-text extractors often drop the LaTeX, flatten the code, or keep the chrome.

The useful question is how to recover the math, drop the page furniture, and keep a document a trainer can actually read.

## One fractions page, before cleaning

```text
Home | Login | Ads
Fractions
A fraction a/b represents a parts of b. Example: 1/2 + 1/3 = 5/6.
Also write $\frac{1}{2}+\frac{1}{3}=\frac{5}{6}$.
Subscribe for more!
```

The lesson is the fractions paragraph and the equation. The navigation and the subscribe line are page chrome. A second copy of the same page is a mirror, not a second lesson.

NVIDIA and Boston University’s [Nemotron-CC-Math](https://arxiv.org/abs/2508.15096) paper (Karimi Mahabadi et al., ICLR 2026) builds a math pretraining corpus from Common Crawl for this job.

## What the paper actually does

The paper renders pages with the Lynx text browser so layout, equations, and code indentation survive. An LLM then removes boilerplate and standardizes math into LaTeX. A FineMath-style quality score keeps the high-scoring pages. MinHash near-dedup and benchmark decontamination come last.

Math on the web shows up as LaTeX delimiters, `<pre>` blocks, image tags, and MathML. The cleaning stage exists because those formats defeat a plain text extractor.

![Paper Figure 1: Nemotron-CC-Math filters math URLs, renders pages, cleans text, then dedups and decontaminates.](assets/paper-math-pipeline.png)

*Figure from Karimi Mahabadi et al., “Nemotron-CC-Math: A 133 Billion-Token-Scale High Quality Math Pretraining Dataset,” ICLR 2026.*

![Paper Figure 2: math on HTML pages appears as LaTeX, pre blocks, image tags, and MathML, then is standardized to LaTeX.](assets/paper-math-formats.png)

*Figure from Karimi Mahabadi et al., ICLR 2026.*

The paper reports Nemotron-CC-Math-3+ at 133B tokens and Nemotron-CC-Math-4+ at 52B tokens. The 4+ slice is 5.5× FineMath-4+. Pretraining a Nemotron-T 8B model on the corpus yields +4.8 to +12.6 on MATH and +4.6 to +14.3 on MBPP+ over strong baselines. Those numbers come from the paper’s pretraining runs. They are the paper’s results.

## One fixture, from chrome to a kept math page

The committed stand-in in DataMaker-Origin cleans five lynx-like pages, scores quality, drops near-duplicates, and decontaminates against tiny benchmark strings.

![One committed Origin fixture: raw page, cleaned math, kept corpus row.](assets/fixture-walkthrough.png)

On the fractions fixture, the committed README example removes Home, Login, Ads, and the subscribe line, and writes the equation as LaTeX. The cleaned page scores quality 3 and stays in `corpus.jsonl`. The near-duplicate `page_frac_dup` is rejected as a mirror.

Inspect the cleaned text before mixing it into continued pretraining. A kept page should still contain the lesson, with the equation readable and the chrome gone.

## Pick this when

**You have extracted math pages mixed with navigation and ads.** Clean the page, keep LaTeX, then dedup and decontaminate.

**The pages are general web documents.** Score quality and coverage first ([`ask_llm_density`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/ask_llm_density)), or filter a FineWeb-style crawl ([`gneissweb`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/gneissweb)). An earlier math-page recipe lives in [`openwebmath`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/openwebmath).

**The target is instruction pairs or checkable math QA.** Build math instruction rows ([`openmathinstruct2`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/openmathinstruct2)).

**The source is a classroom standard, not a web page.** Generate standards-aligned word problems ([`edumath`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/edumath)).

## Where the runnable versions live

The runnable versions live in [DataMaker-Origin](https://github.com/TokenLeapAI/datamaker-origin), an open collection of SDG and data-curation pipelines from papers, with the same layout, smoke-scale fixtures, and Apache-2.0 license. Open [`nemotron_cc_math`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/nemotron_cc_math). The paper is [Nemotron-CC-Math](https://arxiv.org/abs/2508.15096), also on [OpenReview](https://openreview.net/forum?id=rhPnkTKfMy).
