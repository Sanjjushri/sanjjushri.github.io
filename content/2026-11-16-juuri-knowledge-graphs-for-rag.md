Title: Juuri - Knowledge Graphs for RAG
Date: 2026-11-16
Category: GenAI
Tags: GenAI, RAG, knowledge-graph, LLM, Python, open-source
Slug: juuri-knowledge-graphs-for-rag
Status: published
Cover: images/Juuri.png
Author: Sanjjushri Varshini Raju

*What it is, why it exists, and what you can do with it*

![Juuri]({static}/images/Juuri.png)

Ask a RAG system "Which team did MS Dhoni captain in 2016?" and it will fetch the passages that look most similar to your question. Some may talk about Chennai Super Kings, others about Rising Pune Supergiant. The language model then has to work out which one was true that year.

Similarity search is good at finding related text. It does not, on its own, know who did what, when it was true, which document said so, or what caused what. A knowledge graph can hold exactly that. Juuri is a Python library built to add it to RAG.

## What is Juuri?

Juuri (pronounced "JooRi", Finnish for *root*) is an open source, MIT licensed library from KactLabs. It turns text into typed triples, stores them in an in-memory graph, retrieves them by meaning and by connection, and checks whether an LLM answer is supported by them.

A triple is one fact written in three parts: a subject, a relation and an object. It reads like a very short sentence:

> (MS Dhoni, CAPTAINED, Chennai Super Kings)

Each fact also remembers its source, chunk ID, confidence and timestamp.

The triples are also *typed*. Each item has a category, and each relation only connects the categories you allow. MS Dhoni is a Player, Chennai Super Kings is a Team, and CAPTAINED only goes from a Player to a Team. This lets Juuri catch mistakes, such as a fact written the wrong way round.

## Why use it?

- **Citations.** Every fact points back to the text it came from, so you can show your evidence.
- **Time.** Facts can carry start and end dates, so you can ask what was true on a given day.
- **Connections.** Following links between facts answers questions such as "what led to this failure?"
- **Control.** A schema decides which kinds of facts are allowed into the graph.
- **Checking.** You can test an answer against the retrieved facts before trusting it.

## Quick start

You need Python 3.9 or later and a running Ollama server.

```bash
pip install juuri
ollama pull qwen2.5:7b-instruct
ollama pull nomic-embed-text
```

```python
import juuri as jr

schema = jr.Schema(
    classes=["Player", "Team"],
    relations={
        "PLAYED_FOR": ("Player", "Team"),
        "CAPTAINED": ("Player", "Team"),
    },
)
store = jr.TripleStore(schema=schema)

# Text to triples
llm = jr.OllamaLLM("qwen2.5:7b-instruct")
store.ingest({"cricket.txt": "MS Dhoni captained Chennai Super Kings."}, llm=llm)

# Embed entities, then retrieve
embedder = jr.OllamaEmbedder("nomic-embed-text")
store.embed(embedder)
hits = store.retrieve("Who led CSK?", embedder, seeds=1, hops=1)

print(hits.to_context(tokens=2000))
```

The output is ready to place in a prompt:

```
FACTS:
- MS Dhoni CAPTAINED Chennai Super Kings [cricket.txt#0]

SOURCES:
[cricket.txt#0] MS Dhoni captained Chennai Super Kings.
```

## Features

### 1. Extraction guided by a schema

You declare classes (Player, Team) and relations (CAPTAINED goes from Player to Team). The LLM extracts facts that fit. Facts that break the rules during ingestion are not added to the graph. They are held in a quarantine, where you can review, fix, release or discard them.

### 2. Provenance on facts

If two documents state the same fact, Juuri keeps one triple with two evidence records. If you edit a document and ingest it again under the same name, its old facts are replaced, while facts backed by other sources stay.

### 3. Graph retrieval

Vector search first finds the most relevant entities, called seeds. The graph then expands outward by a chosen number of hops. The result is trimmed to your token budget and comes with citations.

### 4. Time-aware facts

```python
store = jr.TripleStore()
store.add("Dhoni", "CAPTAINED", "CSK", valid_from="2008", valid_to="2015")
store.add("Dhoni", "CAPTAINED", "RPS", valid_from="2016", valid_to="2017")

print(list(store.find("Dhoni", "CAPTAINED", as_of="2016-06-01")))  # RPS only
```

### 5. Root cause and blast radius

```python
store = jr.TripleStore()
store.add("Login timeout", "CAUSED_BY", "DB pool exhausted")
store.add("DB pool exhausted", "CAUSED_BY", "Disk full")

for chain in store.root_cause("Login timeout"):
    print(chain.to_context("ROOT CAUSE CHAIN"))
```

Real incidents are chains of causes. The login timeout above was caused by an exhausted database pool, which was caused by a full disk. Juuri stores each link as a triple, so it can follow the chain instead of guessing how separate passages connect.

- `root_cause` follows the causes backwards and returns the full chain, with a source for each step. For "Login timeout", the chain ends at "Disk full".
- `blast_radius` goes the other way. Starting from "Disk full", it lists everything that failure led to, so you know what else will break.

This is hard for plain similarity search, because each link may sit in a different document that looks nothing like the others. Juuri flags cycles instead of hiding them, since a loop means there is no single root cause.

### 6. Grounding checks

```python
v = store.verify(answer, hits, llm)  # needs a schema
print(v.grounded, v.score)
print(v.unsupported)
```

The LLM lists the claims in an answer, and Juuri matches each one against the retrieved facts. Note that "unsupported" does not always mean false: a true fact that retrieval missed is counted the same way.

### 7. Questions in plain words

`store.ask()` lets the LLM write a small JSON query. Juuri validates it against the schema, links the names to real entities and runs it. The LLM never writes code. If a name matches several entities, you get an error listing them instead of a guess. A valid but wrong query can still run, so inspect `result.query`.

### 8. Reasoning and data quality

- **Inference.** Optional rules (transitive, symmetric, inverse, implies) derive new facts, and `explain()` shows how each was reached.
- **Conflicts.** Juuri reports facts that contradict your constraints, and leaves the decision to you.
- **Entity resolution.** It can suggest and merge different names for the same thing, such as "Dhoni" and "MS Dhoni".
- **Communities.** It groups linked entities and writes cited summaries for broad questions.
- **Evaluation.** It measures hit rate, coverage, precision and MRR against your own gold answers.

### 9. Saving and standards

The store saves to JSON rather than pickle, so loading a file cannot run code. You can also export to Turtle/OWL or networkx, import ontologies and SHACL shapes, and run a subset of SPARQL.

## Where it could fit

- **Incident analysis:** trace an outage back through its chain of causes.
- **Changing records:** roles, ownership or policies that differ from year to year.
- **Audit-friendly assistants:** answers that need a source behind each fact.

## Know the limits

The API is early and may change. Before choosing Juuri, keep these in mind:

- The graph lives in memory, and saving or loading handles the whole file at once.
- Vector search compares the query with every entity, as there is no approximate nearest neighbour index.
- Only entities are embedded, not relationships.
- Ollama is the only built-in backend, although you can plug in your own.
- Grounding checks ignore time, so retrieve with `as_of` first.
- Constraints are checked when you ask, not enforced on every `add()`.

It suits prototypes and small to medium knowledge bases better than very large, shared, production graphs.

## Final thoughts

The name says a lot. Juuri means *root*, and the library focuses on one job: giving RAG facts you can trace back to their roots. If your questions depend on relationships, dates or causes, it is worth trying on a small set of your own documents.

## Links

- [Website](https://juuri.kactii.com/)
- [PyPI](https://pypi.org/project/juuri/)
- [GitHub](https://github.com/kactlabs/juuri)
- [Documentation on DeepWiki](https://deepwiki.com/kactlabs/juuri)
