# Salesforce: A pretraining page is not RL data until the answer can be checked

*A Salesforce ICLR 2026 recipe for turning web pages into verifiable RL questions.*

![Salesforce: A pretraining page is not RL data until the answer can be checked.](assets/cover.png)

Pretraining corpora are huge and diverse. RL datasets are smaller, narrower, and harder to reward. A Wikipedia page already holds facts. Those facts become RL data only after someone writes a short question whose answer can be checked against the page.

The useful question is how to turn pretraining documents into verifiable QA at something closer to web scale.

## One Wikipedia paragraph

```text
Armond Duck Chief is a Canadian singer and songwriter of country music, who
was a Juno Award nominee for Aboriginal Album of the Year at the Juno Awards
of 2016 for his album The One.
```

The page supports a checkable question: which award category, or which album. It does not yet provide a reward. The answer has to be short, grounded in the source, and absent from the question itself.

Salesforce AI Research and CMU’s [Webscale-RL](https://arxiv.org/abs/2510.06499) paper (Cen et al., ICLR 2026) builds that conversion pipeline.

## What the paper actually does

The pipeline filters pretraining documents, identifies a domain and personas, generates persona-conditioned verifiable QA with domain few-shot examples, then checks correctness, context, and leakage. The result is an RL dataset, not continued-pretraining text.

![Paper Figure 1: RL is bottlenecked by scarce, narrow data; Webscale-RL converts pretraining pages into diverse checkable pairs.](assets/paper-rl-bottleneck.png)

*Figure from Cen et al., “Webscale-RL: Automated Data Pipeline for Scaling RL Data to Pretraining Levels,” ICLR 2026.*

![Paper Figure 2: filter, identify domain and persona, generate QA, then check leakage and correctness.](assets/paper-rl-pipeline.png)

*Figure from Cen et al., ICLR 2026.*

The paper’s Webscale-RL dataset contains 1.2 million examples across more than 9 domains. RL training on that data reaches the performance of continual pretraining with up to 100× fewer tokens. Figure 4 reports +4.5% on MMLU-pro, +3.7% on Big-Bench, and +3.9% average versus continual pretraining at the marked token scale. Those numbers come from the paper’s Qwen2.5-3B runs. They are the paper’s results.

![Paper Figure 4: Webscale-RL scales more steeply than continual pretraining on MMLU-pro, Big-Bench, and the average.](assets/paper-rl-scaling.png)

*Figure from Cen et al., ICLR 2026.*

## One fixture, from Wikipedia page to checkable QA

The committed stand-in in DataMaker-Origin filters three fixture documents, assigns personas, writes short answers, and keeps pairs that pass the checker.

![One committed Origin fixture: Duck Chief page, Juno question, checkable answer.](assets/fixture-walkthrough.png)

On the Duck Chief fixture, the committed README example keeps the Wikipedia page, labels the domain Travel & Lifestyle, and writes a music-enthusiast question: “For which award category was Canadian country singer Armond Duck Chief nominated at the Juno Awards of 2016?” The answer is `Aboriginal Album of the Year`. A second persona asks which album, and the answer is `The One`.

Inspect the answer against the source paragraph. A kept RL row needs a short checkable answer that the question itself does not reveal.

## Pick this when

**You have pretraining-style pages and want verifiable RL QA.** Filter, assign a persona, write a short answer, then check it.

**The target is continued-pretraining text.** Keep the page, or rewrite it ([`wrap`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/wrap), [`active_reading`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/active_reading)).

**You already have instruction pairs and want another RL data recipe.** See [`rlpt`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/rlpt) and [`synthetic_data_rl`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/synthetic_data_rl).

**The source is a schema, not a page.** Build Text-to-Cypher rows ([`cyphersmith`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/cyphersmith)).

## Where the runnable versions live

The runnable versions live in [DataMaker-Origin](https://github.com/TokenLeapAI/datamaker-origin), an open collection of SDG and data-curation pipelines from papers, with the same layout, smoke-scale fixtures, and Apache-2.0 license. Open [`webscale_rl`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/webscale_rl). The paper is [Webscale-RL](https://arxiv.org/abs/2510.06499), also on [OpenReview](https://openreview.net/forum?id=hOJS9RB1NU).
