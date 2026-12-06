# GraphIndex architecture

GraphIndex is three components that together build and query a concept index over documents kept in other systems. This page is the map. The detail lives in each component's own docs, linked at the end of each section.

```
  source systems                      ladyGraph (Python)                          store
 (databases, config      read     ┌─────────────────────────────┐   write    ┌──────────────────┐
  stores, file folders) ───────►  │ chunking → extraction (LLM) │ ─────────► │ LadybugDB        │
                                  │ embedding (EmbeddingGemma)  │  one       │ served over Arrow│
        ▲                         │ index build                 │  transaction│ Flight by        │
        │ read the words back     └─────────────────────────────┘            │ ladybug-adbc-rs  │
        │ and check the fingerprint        │ ▲                               └──────────────────┘
        │                                  │ │ choose among options
        │                                  ▼ │
        │                         decision-lite (Python)
        │                         small local model: binary / choice / score
        │
   search: embed the question → pick starting contexts → small model chooses → walk the index
           → answer carries an address + fingerprint that points back to the source text
```

## The idea

- **The index points, it never copies.** A piece of evidence is an address, a span and a fingerprint of the exact words. The text stays in the source system and is read back when a hit is shown. If the words changed, the fingerprint no longer matches and the hit is dropped.
- **Concepts are equal, contexts nest.** A concept sits in one context; contexts form a tree of topics. Typed relations link concepts across contexts.
- **Vectors choose where to start, small models decide.** The embedder picks starting contexts. Each choice between topics, and between concepts, is made by a small decision model that reads the question and the options, with "none of these" always available.
- **A document is saved all or nothing.** Its concepts and its version record go into the index in one transaction, even when the index is on another machine.
- **Only documents in force are indexed.** Access labels travel with the data; ladyGraph does not enforce them.

## Components

### ladyGraph — the index (`ladyGraph/`)
Reads documents from a source, finds concepts and relations with an LLM, embeds them, and writes the result to a store. Answers a question by walking the index. Every domain detail (concept types, relation types, prompts, source schema) is data: an ontology file plus a `ladygraph.yaml` per deployment, or a plugin.

Modules (under `ladygraph/`): `sources` and `chunking` (ingest), `extractors`, `llm`, `ner`, `translation` (extraction), `embedding` (LiteRT local, Vertex, or a fake for tests), `decision` (the deciders), `core` (concepts, addresses, validity, merge), `stores`, `retrieval`, and `authoring` (a tool that runs Claude Code against a model gateway you provide).

Docs: [`ladyGraph/README.md`](ladyGraph/README.md), [`docs/INTERFACE.md`](ladyGraph/docs/INTERFACE.md), [`docs/DATA_STRUCTURE.md`](ladyGraph/docs/DATA_STRUCTURE.md), [`CONTEXT.md`](ladyGraph/CONTEXT.md) (terms), [`docs/invariant.md`](ladyGraph/docs/invariant.md).

### decision-lite — the small decision model (`decision_lite/`)
`decision-sdk`: turns text in any language into a structured decision. It translates to English with a small local model (LiteRT-LM) when needed, then decides with the MediaPipe Decision Maker. Three kinds of decision: binary, choice, scoring. It is one of several deciders ladyGraph can use (the others include lexical, LLM-judge and a fake for tests), and it is optional.

Docs: [`decision_lite/decision_sdk.md`](decision_lite/decision_sdk.md) (functional requirements), [`decision_lite/decision_sdk/README.md`](decision_lite/decision_sdk/README.md).

### ladybug-adbc-rs — the store server (`ladybug-adbc-rs/`)
A fork of LadybugDB's Arrow Flight / ADBC server, with the `ladygraph` branch adding what ladyGraph needs to write safely: a `transaction` action (statements run once, in order, between BEGIN and COMMIT, with bound parameters, rolled back on any failure), an optional `check` for optimistic concurrency, bearer-token auth with separate read and write tokens, and read-only plain queries. The Python client is `LadybugFlightStore` in `ladygraph/stores/ladybug_flight.py`.

Docs: the "LadyGraph additions" section of [`ladybug-adbc-rs/README.md`](ladybug-adbc-rs/README.md).

## Dependencies between components

| From | To | How |
|---|---|---|
| ladyGraph | decision-lite | optional: `pip install -e ../decision_lite`, used by `DecisionLiteDecider` |
| ladyGraph | ladybug-adbc-rs | over the network: `LadybugFlightStore` talks Arrow Flight to the server; ladyGraph also has in-process and in-memory stores |
| ladyGraph | model files | `embedding_model/embeddinggemma-2-text-270m.litertlm` for local embedding (not in git) |
| ladyGraph (authoring) | a model gateway | you run an Anthropic-Messages-compatible endpoint; ladyGraph ships none ([`gateway_contract.md`](ladyGraph/docs/gateway_contract.md)) |

## Versions

The umbrella pins a commit of each component (`git submodule status`). The `ladygraph` branch of the Rust fork must match the Python `ladybug` package's engine version (`lbug` 0.23.1 at this pin).
