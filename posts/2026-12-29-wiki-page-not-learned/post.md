# Meta: A wiki page is not learned just because the model can retrieve it

*A Meta ICLR 2026 recipe for turning wiki and internal notes into continued-pretraining text.*

![Meta: A wiki page is not learned just because the model can retrieve it.](assets/cover.png)

Most RAG setups can already fetch the wiki page. Retrieval helps at question time. Continued pretraining is a different job: the facts need to live in the weights.

Repeating the same pages is a weak way to do that. A fact that appears once, in one wording, is easy to miss. The useful question is how to turn the same documents into more study text the trainer can absorb.

## One wiki paragraph, two jobs

```text
The European fan worm (Sabella spallanzanii) is a marine polychaete native to
the northeastern Atlantic Ocean, the North Sea, and the Mediterranean Sea.
The species was introduced to Australian waters, where it is considered invasive.
```

If the product only needs this paragraph at question time, keep RAG. If the model should answer without the page in context, the page has to become training text.

Meta FAIR and UC Berkeley’s [Active Reading](https://arxiv.org/abs/2508.09494) paper (Lin et al., ICLR 2026) has a practical claim: have the model invent study strategies for that document, then write new text from those strategies.

## What the paper actually does

The paper calls this **Active Reading**. First the model proposes document-specific learning strategies, such as a timeline, a contrast map, or an association with related facts. Then it applies each strategy to the same source and writes a new study document. Those synthetic documents are mixed with a little replay and used for factual finetuning or continued pretraining.

![Paper Figure 1: Active Reading generates study strategies, then writes diverse synthetic documents.](assets/paper-active-reading-pipeline.png)

*Figure from Lin et al., “Learning Facts at Scale with Active Reading,” ICLR 2026.*

Each document gets its own strategies. The paper finds that this two-stage process recovers paraphrases, synthetic QA, and concept maps, and keeps generating more varied views of the same page.

## Why paraphrases and synthetic QA plateau

A natural baseline is to rephrase the wiki, or to write question-answer pairs from it. The paper tried both. On SimpleWikiQA, paraphrase and synthetic QA improved over repeating the raw documents, then flattened as more synthetic words were added. Active Reading kept rising out to about 4 billion generated words.

![Paper Figure 2: Active Reading keeps improving with more synthetic words; paraphrase and synthetic QA plateau.](assets/paper-qa-scaling.png)

*Figure from Lin et al., ICLR 2026. These are the paper’s SimpleWikiQA scaling results.*

| Setting | SimpleWikiQA |
| --- | --- |
| Llama 3.1 8B Base | 7.42% |
| Repeat the raw documents | 15.92% |
| Paraphrase | 25.74% |
| Synthetic QA | 47.87% |
| Active Reading, task-specific | 66.25% |
| Gold context, Llama 3.1 8B Base | 65.85% |

Repeating the wiki lifted the base model from 7.42% to 15.92%. Active Reading matched the gold-context baseline on this Wikipedia-grounded set. Those numbers come from a real Llama 3.1 8B run with about 4 billion generated words and 10% DCLM replay. They are the paper’s results.

## One fixture, from wiki page to study text

The runnable stand-in in DataMaker-Origin writes one strategy and one study document per fixture page, then mixes in replay. It covers the data-generation middle of the recipe.

![One real Origin fixture: source page, study strategy, study text.](assets/smoke-walkthrough.png)

On the European fan worm fixture, the latest smoke run proposed a native-versus-invasive contrast map and wrote a two-column study note:

```text
Native Range: Northeastern Atlantic Ocean, North Sea, Mediterranean Sea.
Invasive Range: Australian waters. Considered invasive; foul marine
infrastructure.
```

The table kept the source ranges. The surrounding commentary added extra wording, so treat the smoke output as a recipe check and inspect grounding.

The useful outputs are `synthetic.jsonl` for the study text and `mixture.jsonl` for study text plus replay. On this two-document fixture, the 10% replay mix becomes 2 study rows and 1 replay row.

```bash
cd algorithms/active_reading/
python3 run.py --config io_data/config/quick.yaml
```

A `quick.yaml` run shows what the recipe does to these fixture documents.

![Paper Active Reading and the Origin smoke package stop at different stages.](assets/paper-vs-smoke.png)

If the study text stays with the source facts, the middle step is working. Paper-scale volume still needs many strategies per document, a strong generator, replay, and a training run.

## Pick this when

**You have a wiki or internal notes, and the facts should live in the weights.** Write document-specific study text, then mix a little replay.

**The corpus is tiny, and each fact appears once.** Prefer entity-relation paragraphs ([`entigraph`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/entigraph)). If you can mix explained QA with study rewrites, use [`synthetic_mixed_training`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/synthetic_mixed_training). Neighbor pages can seed a companion document ([`sbp`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/sbp)).

**Users only need the page at question time.** Keep RAG. Synthesis is for putting the facts in the weights.

**The real target is instruction pairs.** Build SFT rows grounded in the source.

**The source is a web crawl.** Rephrase the pages ([`wrap`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/wrap)).

## Where the runnable versions live

The runnable versions live in [DataMaker-Origin](https://github.com/TokenLeapAI/datamaker-origin), an open collection of SDG and data-curation pipelines from papers, with the same layout, smoke-scale fixtures, and Apache-2.0 license. Open [`active_reading`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/active_reading) and run `quick.yaml`. The paper is [Learning Facts at Scale with Active Reading](https://arxiv.org/abs/2508.09494), also on [OpenReview](https://openreview.net/forum?id=mRi2cJDtIS).
