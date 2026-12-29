# Virginia: A math word problem is not classroom data until it matches the standard

*A University of Virginia ACL 2026 recipe for standards-aligned math word problems.*

![Virginia: A math word problem is not classroom data until it matches the standard.](assets/cover.png)

Teachers need math word problems that fit a grade and a standard. A generic puzzle can be solvable and still miss the classroom target. A problem can also match the topic and still have a wrong solution, a confusing story, or language that is wrong for the grade.

The useful question is how to generate a problem, write a readable solution, and keep the row only when it meets every classroom check.

## One grade-3 target

```text
Grade 3, standard 3.CE.1: single-step or multistep addition and/or
subtraction with whole numbers.
```

A classroom item for that target needs a story, the arithmetic the standard names, and a solution a student can follow. Optional student interests, such as dinosaurs, can sit on the same path.

The University of Virginia’s [EDUMATH](https://aclanthology.org/2026.acl-long.1973/) paper (Christ et al., ACL 2026) builds that generation and filtering recipe.

## What the paper actually does

The paper labels grade 3–5 ASDIV items for Virginia Standards of Learning, generates about 3,000 new problems, and asks teachers to judge four criteria: solvability, accuracy, educational appropriateness, and standards alignment. Only Meets-All-Criteria rows stay. A ModernBERT classifier, trained on those labels, can filter later generations.

![Paper Figure 1: a standard plus a student interest become a solvable, accurate, appropriate word problem.](assets/paper-edumath-example.png)

*Figure from Christ et al., “EDUMATH: Generating Standards-aligned Educational Math Word Problems,” ACL 2026.*

![Paper Figure 2: STEM labeling, teacher annotation, SFT/KTO, and classifier filtering for EDUMATH 12B and 30B.](assets/paper-edumath-pipeline.png)

*Figure from Christ et al., ACL 2026.*

On the paper’s topic table, EDUMATH 12B reaches 88.0 Meets-All-Criteria on addition and subtraction, against 63.0 for Gemma 3 12B. EDUMATH 30B reaches 94.3 on that topic. Students solved the generated problems about as well as human-written ones, and preferred the customized problems. Those numbers come from the paper’s evaluation. They are the paper’s results.

## One fixture, from grade target to kept problem

The committed stand-in in DataMaker-Origin writes missing ASDIV solutions, checks standards, generates problems for three targets, judges Meets-All-Criteria, and can add one interest item.

![One committed Origin fixture: grade-3 target, paperclip problem, kept row.](assets/fixture-walkthrough.png)

On the grade-3 fixture, the committed README example keeps:

```text
During the school science fair, the 3rd grade class collected a total of
450 paperclips on Monday and 280 paperclips on Tuesday. They used 615
paperclips to make a giant art sculpture. How many paperclips are left over?
```

The grade-4 library item received a column-addition solution ending in 424. The remainder-division target failed the judge twice and was dropped. The fixture export kept five rows: two labeled ASDIV items, two synthetic items, and one dinosaurs interest item.

Inspect the solution with the question. A kept classroom row needs the arithmetic, the grade language, and a final answer that matches the story.

## Pick this when

**You have grade and standard targets, and you need classroom word problems with readable solutions.** Generate, judge the four criteria, and keep Meets-All-Criteria rows.

**The source is math web pages for pretraining.** Clean the pages ([`nemotron_cc_math`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/nemotron_cc_math)).

**The target is competition-style math instruction data.** Build math instruction rows ([`openmathinstruct2`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/openmathinstruct2)).

**The source is a scientific paper and a policy brief.** Curate science-to-policy pairs ([`sci2pol`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/sci2pol)).

## Where the runnable versions live

The runnable versions live in [DataMaker-Origin](https://github.com/TokenLeapAI/datamaker-origin), an open collection of SDG and data-curation pipelines from papers, with the same layout, smoke-scale fixtures, and Apache-2.0 license. Open [`edumath`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/edumath). The paper is [EDUMATH](https://aclanthology.org/2026.acl-long.1973/).
