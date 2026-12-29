# Amazon: A database schema is not Text-to-Cypher training data

*An Amazon ACL 2026 recipe for turning relational schemas into Cypher instruction rows.*

![Amazon: A database schema is not Text-to-Cypher training data.](assets/cover.png)

A product that queries a property graph needs Text-to-Cypher rows: a question, an ontology, and a query the graph can run. What many teams actually have is a relational schema. Tables, columns, and foreign keys describe the data. They are not yet training examples.

Public Text-to-Cypher sets are small and narrow. The useful question is how to turn schemas you already have into diverse, filterable Cypher instruction data.

## One library schema

```text
TABLE Author(author_id INT PK, name TEXT, country TEXT);
TABLE Book(book_id INT PK, title TEXT, year INT, author_id INT FK->Author.author_id);
TABLE Loan(loan_id INT PK, book_id INT FK->Book.book_id, borrower TEXT, due_date DATE);
```

This schema can support a question about Alice’s loans. The trainer still needs the ontology, the question, the reasoning, and a Cypher query that uses only names from that ontology.

Amazon AGI and the University of Oregon’s [CypherSmith](https://aclanthology.org/2026.acl-long.1601/) paper (Zhang et al., ACL 2026) builds that instruction set from schemas.

## What the paper actually does

CypherSmith starts from SynSQL-2.5M schemas. An open LLM converts tables into property-graph ontologies, then writes a Cypher query, a natural-language question, and step-by-step reasoning. Each example samples one of four ontology formats, eight query-complexity levels, and seven question types.

The filters do not execute against a live graph. Syntax validation uses the Neo4j library. Ontological alignment checks that labels, properties, and relationships appear in the ontology. A likelihood filter keeps a tuple only when the full context raises the query’s generation likelihood above ablated contexts.

![Paper Figure 1: CypherSmith covers query complexity, question types, and ontology formats.](assets/paper-cypher-diversity.png)

*Figure from Zhang et al., “CypherSmith: Transforming Text-to-Cypher Generation for LLMs with Synthetic Data,” ACL 2026.*

After filtering, the paper keeps 518,730 examples, more than 12× prior public Text-to-Cypher sets. On CypherBench, the paper’s fine-tuned LLM scores 74.8 exact match, against 18.8 for the base LLM and 34.2 after CypherBench training. Those numbers come from the paper’s fine-tuning runs. They are the paper’s results.

## One fixture, from library schema to Cypher

The committed stand-in in DataMaker-Origin samples ontology format, complexity, and question type for three schemas, synthesizes the tuple, then filters by syntax, ontology alignment, and a token-F1 likelihood proxy.

![One committed Origin fixture: library schema, Alice question, MATCH query.](assets/fixture-walkthrough.png)

On the library fixture, the committed README example asks for authors, book titles, and due dates for loans by Alice, and writes:

```text
MATCH (a:Author)-[:WROTE]->(b:Book)<-[:BORROWED]-(l:Loan)
WHERE l.borrower = 'Alice'
RETURN a.name, b.title, l.due_date
```

The three fixture schemas all passed syntax and alignment on that README example. Inspect the query against the ontology before treating the row as instruction data. Labels such as `Author` and `BORROWED` have to exist in the generated ontology.

## Pick this when

**You have relational schemas and need Text-to-Cypher instruction rows.** Convert the schema, write the tuple, then filter.

**The target is Text-to-SQL or a live graph query product.** Use a SQL instruction recipe, or execute against the real graph after generation.

**The source is documents, not schemas.** Build grounded QA from pages ([`webscale_rl`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/webscale_rl), [`easy_dataset`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/easy_dataset)).

**You need a knowledge graph from text first.** Extract a graph ([`synthkg`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/synthkg)).

## Where the runnable versions live

The runnable versions live in [DataMaker-Origin](https://github.com/TokenLeapAI/datamaker-origin), an open collection of SDG and data-curation pipelines from papers, with the same layout, smoke-scale fixtures, and Apache-2.0 license. Open [`cyphersmith`](https://github.com/TokenLeapAI/datamaker-origin/tree/main/algorithms/cyphersmith). The paper is [CypherSmith](https://aclanthology.org/2026.acl-long.1601/).
