# CMU: Drawing every span by hand is too expensive

*A CMU ACL 2026 Findings recipe for cheaper, more consistent concept spans.*

![CMU: Drawing every span by hand is too expensive.](assets/cover.png)

Expert annotation budgets are small. In biomedical, molecular-biology, and policy text, a large share of that budget goes to unitizing: deciding exactly where a mention starts and ends. Boundary decisions are slow, and they are a common source of disagreement.

The useful question is whether experts can mark a typed position, and a model can recover the span.

## One sentence, one mention

```text
The NF-kappa B protein binds the interleukin-2 promoter in activated T cells.
```

The concept is `NF-kappa B`, type protein. Drawing the start and end characters is the expensive part. Pointing at a character inside the mention is cheaper, if a boundary model can finish the span.

Carnegie Mellon and the University of Chicago’s [typed-position annotation](https://aclanthology.org/2026.findings-acl.1728/) paper (Gandhi et al., ACL 2026 Findings) splits the job that way.

## What the paper actually does

Annotators first fully label 100 to 200 seed sentences. Those gold spans are turned into typed positions by dropping a marker inside each mention. A span-boundary model learns to recover start and end from that marker. The remaining budget is spent on typed positions only. The model then infers gold-like spans for the mass-annotated rows, and the combined set trains the final concept model.

![Paper Figure 1: typed positions plus model-inferred boundaries beat full concept annotation on annotation time.](assets/paper-span-annotation.png)

*Figure from Gandhi et al., “Decomposing Unitization and Typing for Efficient and Consistent Span-Bound Concept Annotation,” ACL 2026 Findings.*

The paper evaluates CRAFT, GENIA, and POLIANNA. Typed-position annotation is the better use of time in low-resource settings. Model-inferred boundaries also raise agreement. When the budget grows past about 350 units of time, inferred-boundary errors can outweigh the extra labels.

![Paper Figure 3: at low annotation budgets, typed positions beat full concept annotation; the gap shrinks as the budget grows.](assets/paper-span-time.png)

*Figure from Gandhi et al., ACL 2026 Findings.*

Those curves are the paper’s annotation-time results.

## One fixture, from typed point to recovered span

The committed stand-in in DataMaker-Origin marks gold spans, infers boundaries for mass typed positions, and writes a tiny silver NER set from eight GENIA-style sentences.

![One committed Origin fixture: gold marker, mass position, recovered macrophages span.](assets/fixture-walkthrough.png)

On the gold fixture, the README example places a marker inside `NF-kappa B`. On mass row `m1`, one marker sits inside `macrophages`. The model returned `macro`, and token expansion recovered `macrophages` as a cell-type span. The merged mass row keeps `STAT1` and `macrophages`.

Inspect recovered spans against the sentence. A truncated model string should still expand to a token boundary that covers the marker.

## Pick this when

**Expert time is scarce, and the target is span-bound concepts.** Mark typed positions, then recover boundaries.

**You already have full gold spans and a large budget.** Full concept annotation can catch up once boundary errors dominate.

**The target is free-form instruction data.** Write grounded QA from documents ([`easy_dataset`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/easy_dataset)).

**The mentions are hidden or need a different annotation scheme.** See [`annohid`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/annohid) and [`biomed_enriched`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/biomed_enriched).

## Where the runnable versions live

The runnable versions live in [DataMaker-Origin](https://github.com/TokenLeapAI/datamaker-origin), an open collection of SDG and data-curation pipelines from papers, with the same layout, smoke-scale fixtures, and Apache-2.0 license. Open [`typed_position_unitization`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/typed_position_unitization). The paper is [Decomposing Unitization and Typing for Efficient and Consistent Span-Bound Concept Annotation](https://aclanthology.org/2026.findings-acl.1728/).
