# You Already Have the Documents. Here's How to Turn Them into Training Data

*A job map of >100 open SDG and curation pipelines for data scientists and data engineers.*

![You already have the documents. Here is how to turn them into training data.](assets/cover.png)

Most training-data advice starts with a paper name. The actual job starts earlier.

You have a company wiki. Or a folder of PDFs. Or a crawl that looks like C4. The trainer wants JSONL. Between those two facts sits a pile of methods that all sound similar: filter, rewrite, synthesize, mix, decontaminate.

This post is a map of that middle step. It covers the committed pipelines in [DataMaker-Origin](https://github.com/TokenLeapAI/datamaker-origin): >100 open implementations of synthetic data generation and data curation methods from papers. The useful question is which job you actually have.

The article should still be useful if you never open the repo. Start from the dataset you need. Then pick a pipeline.

## Three starting points

**A company wiki.** Retrieval may already answer questions. If you want the facts in the weights, you need continued-pretraining text: rewrites, explained QA, or entity-relation paragraphs, usually mixed with a little replay so the model does not forget the rest of the world.

**A folder of PDFs or DOCX.** You probably want SFT rows grounded in the source text.

**A C4-like crawl.** First make the pool smaller and cleaner. Then, if you still want more signal from the same pages, rephrase them instead of collecting another dump.

Those three jobs already split the catalog. The rest of the map is the same idea applied to RAG, agents, math web text, and domain SFT.

![Start from the dataset you need, then pick a pipeline.](assets/start-from-the-job.png)

## What a pipeline actually is

Each package is one paper’s data path, written in the same layout: load documents, filter or synthesize, write JSONL.

![Every package follows the same data path.](assets/package-shape.png)

These are smoke-scale reference implementations. They are for reading the method and prototyping on sample fixtures. Paper-scale corpora, full crawls, and training loops stay out of scope. A `quick.yaml` run tells you what the recipe does to one document. It does not tell you that a model was retrained.

A typical run looks like this:

```bash
cd algorithms/<id>/
pip install -r requirements.txt
export OPENAI_API_KEY=your_key_here
python3 run.py --config io_data/config/quick.yaml
```

Some curation packages are LLM-free. The interesting part is still the recipe: what gets kept, what gets rewritten, and what the output row looks like.

## Four paths, one document each

The fastest way to read a method is to watch one fixture become one training row.

![Four real sample paths from the committed packages.](assets/four-walkthroughs.png)

### Wiki → CPT: Synthetic Mixed Training

[`synthetic_mixed_training`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/synthetic_mixed_training) takes domain documents plus a FineWeb-style replay pool. It writes two streams: open-ended QA with explained answers, and Focal Rewriting Active Reading documents. Those streams mix 1:1, then about 10% replay is added.

One fixture is a short story:

```text
In the coastal town of Harborwick, the Aurora Clock stood in the square.
Every winter solstice, its copper hands glowed blue for exactly seven minutes.
```

The QA stream becomes training text like:

```text
Document "The Aurora Clock" of QuaLITY Fiction by Mira Ellison.
Question: Where is the Aurora Clock located?
Explanation: The first sentence of the article explicitly states that
"the Aurora Clock stood in the square" within the coastal town of Harborwick.
Answer: In the square
```

Use this when the source of truth is your own documents and you want CPT data, not another RAG index.

### Document → SFT: Genie

If you already use [Easy Dataset](https://github.com/ConardLi/easy-dataset) to turn PDFs into SFT data, keep using it. That is a standalone open-source tool, and this map does not re-explain it. The Origin [`easy_dataset`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/easy_dataset) package is only a smoke-scale reading of the same recipe.

For a content-grounded QA path in this collection, [`genie`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/genie) is the clearer walkthrough. It writes one QA pair per passage, then filters on length, faithfulness, and quality.

One fixture is a short encyclopedia sentence:

```text
The Eiffel Tower was completed in 1889 for the World's Fair in Paris.
It stands about 330 meters tall.
```

A kept row looks like:

```text
Question: When was the Eiffel Tower completed and what is its approximate height?
Answer: The Eiffel Tower was completed in 1889 and stands about 330 meters tall.
```

A photosynthesis answer, `Glucose and oxygen.`, was dropped by the length filter. Use this when faithfulness to the passage matters more than volume.

### Crawl → cleaner pretrain text: GneissWeb, then WRAP

[`gneissweb`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/gneissweb) is a FineWeb-style quality ensemble. The smoke fixture keeps an education page about photosynthesis and drops a repeated-spam page whose quality and readability both fail.

If the kept pages are still thin, [`wrap`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/wrap) rephrases the same crawl. One C4-style survey blurb:

```text
First round on stress at work survey. Answering the questionnaire is voluntary...
```

becomes an easy-style paraphrase:

```text
First, we ask about work.
You can say yes or no.
Your name is safe. No one knows who you are.
Only answer if you have a job.
```

WRAP then mixes real and synthetic documents 1:1. Clean first if the crawl is dirty. Rephrase if the crawl is already decent and you want more training signal from the same URLs.

### Domain docs → RAG SFT: RAFT

[`raft`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/raft) builds retrieval-augmented SFT rows. It chunks domain documents, writes a question per chunk, then builds a noisy context: the oracle passage plus distractors, with the oracle kept at probability \(P\).

From a Berkeley intro paragraph, one question is:

```text
When was the University of California, Berkeley founded?
```

The training prompt concatenates a distractor, the oracle chunk, and that question. The completion is a short CoT that quotes the founding sentence and ends at `1868`.

Use this when the model must learn to answer from retrieved passages, including the case where retrieval returns junk.

## The eight jobs

The committed set currently groups into eight training-data jobs. Each section names every committed package once, then points at the first package to try.

### 1. Clean, filter, or audit a pretraining corpus

You already have documents. You want a smaller, cleaner pool.

Try [`gneissweb`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/gneissweb) first for FineWeb-style quality filtering.

| Package | Use it when |
| --- | --- |
| [`gneissweb`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/gneissweb) | You want a quality ensemble that balances quantity and quality. |
| [`common_corpus`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/common_corpus) | You need open-license text with rights checks, OCR triage, PII, toxicity, and dedup. |
| [`silo`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/silo) | You should drop restricted licenses, dedup, and tag rare domains. |
| [`bigdocs`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/bigdocs) | You are license-gating document or code text into a fixed schema. |
| [`prior_filter`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/prior_filter) | Perplexity scoring is too expensive. |
| [`perplexity_pruning`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/perplexity_pruning) | You can keep a PPL band from a tiny reference split. |
| [`select`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/select) | You want to delete webpage chrome at token level, not drop the whole page. |
| [`noise_robust_dedup`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/noise_robust_dedup) | MinHash fails on OCR or abridged news. |
| [`wiki_audit_filter`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/wiki_audit_filter) | You are auditing multilingual Wikipedia. |
| [`wimbd`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/wimbd) | You need a corpus audit: duplicates, n-grams, PII, contamination. |
| [`cqf_pitfalls`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/cqf_pitfalls) | You want to know if Wikipedia-style rephrasing would flip a keep/drop. |
| [`deep_ignorance`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/deep_ignorance) | You are reducing hazardous knowledge in pretraining data. |
| [`synrank`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/synrank) | You are curating low-resource target-language web text. |
| [`openwebmath`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/openwebmath) | You want math pretraining text from web pages, mostly with heuristics. |
| [`nemotron_cc_math`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/nemotron_cc_math) | You want LLM cleaning, quality scores, and decontamination on math pages. |
| [`scipedia`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/scipedia) | You are cleaning extracted scientific books and papers. |
| [`biomed_enriched`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/biomed_enriched) | You want paragraph-level biomedical annotations before upsampling. |

### 2. Select, score, or mix pretraining data

The pool is already collected. The question is which slice or mixture to train on.

Try [`dataman`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/dataman) when you want LLM quality and domain tags, then a balanced high-quality slice. On the smoke fixture, a short note about Transformers is scored and tagged before the keep step.

| Package | Use it when |
| --- | --- |
| [`dataman`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/dataman) | You want quality + domain tags, then a balanced slice. |
| [`ask_llm_density`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/ask_llm_density) | You want both an informative slice and a coverage slice. |
| [`diversity_selection`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/diversity_selection) | You care about reference-set usefulness and cluster coverage. |
| [`diversity_diet`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/diversity_diet) | You would rather grow a high-entropy subset than take a random slice. |
| [`pds`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/pds) | Downstream quality should guide offline selection. |
| [`miniplm`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/miniplm) | You want to upsample hard, informative text. |
| [`perplexity_correlations`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/perplexity_correlations) | You need domain mixture weights from bits-per-byte and a target benchmark. |
| [`got_d`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/got_d) | You need a cheap warm-up subset close to a small target-task sample. |
| [`metaclip`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/metaclip) | You are balancing image-text pairs over metadata concepts. |
| [`dfn`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/dfn) | You should drop weakly aligned image-text pairs. |

### 3. Rewrite or synthesize pretraining / CPT text

You want new text from documents you already have.

Try [`wrap`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/wrap) for C4-style rephrasing. Try [`mgareformulate`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/mgareformulate) if the rewrite should change genre and audience, not only wording.

| Package | Use it when |
| --- | --- |
| [`wrap`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/wrap) | You want WRAP-style rephrases mixed 1:1 with real web text. |
| [`mgareformulate`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/mgareformulate) | You want massive genre–audience reformulation of high-quality docs. |
| [`sbp`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/sbp) | You want companion documents synthesized from nearest-neighbor pairs. |
| [`swallow_rewrite`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/swallow_rewrite) | Noisy code or math text is worth rewriting instead of discarding. |
| [`mind`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/mind) | Math passages should become short instructional dialogues. |
| [`outlandish`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/outlandish) | You want keyword-centered synthetic paragraphs with controlled context. |
| [`quest`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/quest) | Short docs should be packed into long-context sequences by shared queries. |
| [`hspd`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/hspd) | Toxic text should be rewritten in place, with meaning kept. |
| [`scilitllm`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/scilitllm) | Scientific excerpts need cleaning, then task-conditioned instructions. |

### 4. Domain continued pretraining from your documents

The goal is to put a private or domain corpus into the weights.

Try [`synthetic_mixed_training`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/synthetic_mixed_training) when you can mix explained QA with focal rewrites. Try [`active_reading`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/active_reading) when you mainly want document-specific study text.

| Package | Use it when |
| --- | --- |
| [`synthetic_mixed_training`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/synthetic_mixed_training) | You have domain docs + replay, and want QA plus focal rewrites. |
| [`active_reading`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/active_reading) | You want strategies first, then study rewrites, then a small replay mix. |
| [`entigraph`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/entigraph) | The domain corpus is small, and entity-relation text can stretch it. |
| [`ski`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/ski) | You want hypothetical questions and interleaved QA over document windows. |
| [`rlpt`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/rlpt) | You want next-segment RL prompts from unlabeled text. |

### 5. Documents or seeds → SFT / instruction / QA

The target is instruction-tuning data.

If you already use Easy Dataset for your own PDFs and DOCX, keep using it. For a grounded QA recipe in this collection, try [`genie`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/genie). Try [`webr`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/webr) when the source is raw web pages. On the WEBR fixture, a credit-union news page becomes a policy-brief instruction and a three-sentence rewrite.

| Package | Use it when |
| --- | --- |
| [`easy_dataset`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/easy_dataset) | Popular standalone tool for unstructured docs → SFT; Origin only has a smoke-scale reading. |
| [`webr`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/webr) | You want instruction data reconstructed from raw web pages. |
| [`dataflow`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/dataflow) | You want a toolkit-style quick run across several SFT recipes. |
| [`dataarc`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/dataarc) | Domain QA should be rewritten for difficulty and solvability. |
| [`genie`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/genie) | Faithfulness to the passage matters more than volume. |
| [`difra`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/difra) | You want diverse QA that still stays faithful to a short passage. |
| [`equal`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/equal) | You need to choose which docs to mine, aligned to a reference set. |
| [`instruction_backtranslation`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/instruction_backtranslation) | You have a small seed set plus unlabeled text. |
| [`hierarchical_synth`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/hierarchical_synth) | Long documents should become long-context instruction conversations. |
| [`optimsyn`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/optimsyn) | You want rubric-guided synthetic QA with later refinement. |
| [`synthesizrr`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/synthesizrr) | You are expanding a small labeled classification seed. |
| [`adadpsyn`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/adadpsyn) | Real labeled examples cannot go in the prompt. |
| [`fictionalqa`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/fictionalqa) | You need fictional knowledge and blind-infeasible QA. |
| [`hopweaver`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/hopweaver) | Questions should hop across documents. |
| [`linkqa`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/linkqa) | New QA should grow from seed questions that share knowledge points. |
| [`boostqa`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/boostqa) | You are synthesizing mid-training QA, including harder items. |
| [`commonsyn`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/commonsyn) | You want diverse commonsense sentences covering seed keywords. |
| [`rsda`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/rsda) | An old Alpaca-style set needs renovation. |
| [`docta`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/docta) | A labeled classification set has noisy labels. |
| [`error_norm_truncation`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/error_norm_truncation) | You should drop the noisiest supervised generation pairs. |
| [`mds`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/mds) | You want a smaller multi-turn dialogue set that still covers intents. |
| [`cosy`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/cosy) | You need multi-turn grounded QA with coreference across turns. |
| [`grounded_dialog_graphs`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/grounded_dialog_graphs) | Forum Q&A should become information-seeking transcripts. |
| [`hss_synth`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/hss_synth) | You want persona-conditioned humanities and social-science instructions. |
| [`typed_position_unitization`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/typed_position_unitization) | Concept spans must be recovered from cheaper typed-position labels. |
| [`lineage_tracer`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/lineage_tracer) | Overlapping SFT sources should be sampled from leaf origins. |
| [`herald`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/herald) | Formal math statements need informal natural language. |
| [`openmathinstruct2`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/openmathinstruct2) | You want extra math solutions and new questions from seed problems. |
| [`edumath`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/edumath) | You need standards-aligned math word problems. |
| [`designer`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/designer) | Multidisciplinary reasoning QA should stay grounded in retrieved docs. |
| [`cyphersmith`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/cyphersmith) | You are synthesizing Text-to-Cypher tuples from schemas. |
| [`omniodata`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/omniodata) | You need execution-checked Text-to-OData questions. |
| [`graphsynth`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/graphsynth) | A knowledge graph should become fact-checked JSON records. |
| [`synthkg`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/synthkg) | Documents should become decontextualized propositions or KG triplets. |
| [`microtheories`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/microtheories) | QA items should distill into a short list of topical facts. |
| [`sci2pol`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/sci2pol) | Scientific text should become policy-brief SFT pairs. |

### 6. RAG training data

The model has to answer with retrieved context, or learn which passage or ID to retrieve.

Try [`raft`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/raft) for oracle-plus-distractor answer training.

| Package | Use it when |
| --- | --- |
| [`raft`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/raft) | You want domain RAG SFT with oracle ± distractors. |
| [`ragen`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/ragen) | You want domain QAC with supportive evidence and distractors. |
| [`instructrag`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/instructrag) | You already have QA pairs and a passage corpus, and need denoising rationales. |
| [`gainrag`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/gainrag) | You are training a passage selector, not the generator. |
| [`syn2id`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/syn2id) | Retrieval is generative: Context2ID / Query2ID plus hard negatives. |
| [`mtr_suite`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/mtr_suite) | You need multi-turn conversational retrieval data. |
| [`infoseek`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/infoseek) | You want multi-hop deep-research trees from linked wiki pages. |
| [`dp_synrag`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/dp_synrag) | The notes are sensitive, and the RAG corpus must stay private. |

### 7. Agents, RL, and tool use

The output is a trajectory, a tool-use transcript, or verifiable RL data.

Try [`agent_trek`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/agent_trek) when you have how-to pages. The smoke fixture is a Gmail sign-in tutorial. The package keeps tutorial-like pages, standardizes the steps, then simulates a guided replay. This stand-in does not drive a live browser.

| Package | Use it when |
| --- | --- |
| [`agent_trek`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/agent_trek) | Public how-to pages should become web-agent trajectories. |
| [`learn_by_interact`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/learn_by_interact) | Environment docs should become instruction–trajectory pairs. |
| [`gem_text2traj`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/gem_text2traj) | Procedural text should become multi-turn tool-use trajectories. |
| [`extractor_instruct`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/extractor_instruct) | You need tool-use ShareGPT trajectories for paper-QA agents. |
| [`graph_s3_instruct`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/graph_s3_instruct) | Agentic graph retrieval needs stepwise supervision. |
| [`spell`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/spell) | You want grounded long-context QA from unlabeled document clusters. |
| [`webscale_rl`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/webscale_rl) | Pretraining-style web text should become verifiable QA RL data. |
| [`synthetic_data_rl`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/synthetic_data_rl) | A task definition plus passages should yield high-potential RL samples. |
| [`trouter`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/trouter) | You need cold-start router data from domain descriptions. |

### 8. Medical, legal, and other domain SFT

The source is already specialized: notes, papers, codes, or statutes.

Try [`emsdialog`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/emsdialog) if you have structured emergency-care reports and need multi-speaker transcripts. The smoke fixture is a synthetic chest-pain ePCR with GCS 15, vitals, and a short narrative.

| Package | Use it when |
| --- | --- |
| [`llm_care`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/llm_care) | EMR records should be synthesized with critic–adviser–reviser loops. |
| [`dualalign`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/dualalign) | Cohort tables should become SOAP notes plus symptom labels. |
| [`medssr`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/medssr) | You want medical multiple-choice items, optionally steered to rare diseases. |
| [`deepmed`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/deepmed) | You need medical multi-hop search QA with obfuscated entities. |
| [`ryze`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/ryze) | Biomedical QA should stay grounded in figures, tables, and captions. |
| [`promedical`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/promedical) | You want rubric-scored medical preference pairs. |
| [`medco`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/medco) | Visit-level codes should become medical concept KG edges. |
| [`annohid`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/annohid) | Low-resource clinical posts need NER and concept linking. |
| [`emsdialog`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/emsdialog) | ePCRs should become multi-speaker EMS transcripts. |
| [`medvl_synther`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/medvl_synther) | Document figures should become medical VQA items. |
| [`legaldrill`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/legaldrill) | Legal preference pairs should target diagnosed student errors. |
| [`quantumqa`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/quantumqa) | Textbook-style notes should become task-typed scientific QA. |

## Pick this when two methods look the same

Close names hide different jobs.

**WRAP vs Active Reading vs Synthetic Mixed Training.** WRAP rephrases a web pool and mixes real + synthetic text. Active Reading writes document-specific study rewrites for domain CPT. Synthetic Mixed Training mixes explained QA with focal Active Reading rewrites, plus replay. Pick WRAP for a crawl. Pick Active Reading or Synthetic Mixed Training for a wiki.

**Easy Dataset vs WEBR.** Easy Dataset is the usual pick when the source of truth is your own documents. WEBR reconstructs instruction data from raw web pages.

**RAFT vs RAGen vs GainRAG vs Syn2ID.** RAFT trains RAG answers with oracle ± distractors. RAGen builds domain QAC with evidence and distractors. GainRAG synthesizes passage-selector preference data. Syn2ID targets generative retrieval IDs. Choose by the component you are training: generator, evidence QA, selector, or ID retriever.

**OpenWebMath vs Nemotron-CC-Math.** Both curate math web text. OpenWebMath is heuristic-heavy. Nemotron-CC-Math adds LLM cleaning, quality scoring, and decontamination. Start with heuristics if the budget is tight. Add the LLM path if boilerplate and benchmark leakage are the real problem.

## When to stop

A pipeline is the wrong next step in three common cases.

Retrieval is enough. If users only need the wiki page at question time, keep RAG and skip CPT synthesis.

The corpus is already clean. Another filter pass can throw away useful tokens. Audit first with something like [`wimbd`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/wimbd), then decide.

You need paper-scale volume. These packages show the recipe on fixtures. Scaling up means the original crawl, the original model budget, and a training run. That work sits outside the smoke configs.

## Where the runnable versions live

The runnable versions live in [DataMaker-Origin](https://github.com/TokenLeapAI/datamaker-origin). It is an open collection of SDG and data-curation pipelines from papers, with the same layout, smoke-scale fixtures, and Apache-2.0 license. Start from the job: clean web data, wiki CPT, PDF → SFT, or RAG. Then open the matching package and run `quick.yaml`.
