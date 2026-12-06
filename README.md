# GraphIndex

A graph-based index that connects your data with your agent's platform.

GraphIndex reads documents that live in other systems, finds the concepts in them with an LLM, and records those concepts, how they relate, and exactly where each one is grounded. A question is answered by walking that index, and the answer points back to the original text. The index points; it never copies the source.

This repository is the umbrella: it ties the components together, holds the architecture overview and the documentation site, and pins a known-good version of each component as a git submodule. Planning lives on the [GraphIndex project board](https://github.com/users/DTJ-Tran/projects/4).

## Components

| Component | Folder | What it is | Language |
|---|---|---|---|
| [ladyGraph](https://github.com/DTJ-Tran/ladyGraph) | `ladyGraph/` | The knowledge-graph index: ingestion, extraction, retrieval, authoring tool | Python |
| [decision-lite](https://github.com/DTJ-Tran/decision-lite) | `decision_lite/` | `decision-sdk`: a small local model that makes structured decisions (binary, choice, score) | Python |
| [ladybug-adbc-rs](https://github.com/DTJ-Tran/ladybug-adbc-rs) | `ladybug-adbc-rs/` | Fork of [LadybugDB/ladybug-adbc-rs](https://github.com/LadybugDB/ladybug-adbc-rs): the Arrow Flight server for LadybugDB, with a safe write path for ladyGraph (branch `ladygraph`) | Rust |

How they fit together is in [ARCHITECTURE.md](ARCHITECTURE.md).

## Get the code

```bash
git clone --recurse-submodules https://github.com/DTJ-Tran/GraphIndex.git
cd GraphIndex
```

Already cloned without submodules? Run `git submodule update --init --recursive`.

The submodule folders are named `decision_lite/`, `ladyGraph/` and `ladybug-adbc-rs/` on purpose: the ladyGraph README and tests refer to its siblings by those paths (`../decision_lite`).

### The local model files (not in git)

ladyGraph and decision-lite use small local models (`.litertlm` / `.tflite` files, several GB in total). They are never committed. Put the embedding model in a folder next to ladyGraph:

```
GraphIndex/
├── ladyGraph/
├── decision_lite/
├── ladybug-adbc-rs/
└── embedding_model/      embeddinggemma-2-text-270m.litertlm (160 MB)
```

The EmbeddingGemma file comes from [litert-community/embeddinggemma-2-text-270m-litert-lm](https://huggingface.co/litert-community/embeddinggemma-2-text-270m-litert-lm) (Apache-2.0, not gated). `embedding_model/` is in `.gitignore`.

## Set up

Each component has its own setup. Start with the one you need:

- **ladyGraph** (Python 3.12): see [`ladyGraph/README.md`](ladyGraph/README.md), "Getting started". The test suite runs without any service; tests that need a model file or the Flight server skip themselves.
- **decision-lite**: `pip install -e ./decision_lite` (needs Python 3.12+, `litert-lm-api`, `mediapipe`, `numpy`, PyYAML). Optional for ladyGraph.
- **ladybug-adbc-rs**: see the "LadyGraph additions" section of [`ladybug-adbc-rs/README.md`](ladybug-adbc-rs/README.md) for the build and the write API.

## Working on the components

Each component is its own repository with its own history. To change one:

```bash
cd ladyGraph                  # a submodule: work and push inside it
git switch -c my-change
# ...edit, commit, push, open a PR in the ladyGraph repo...
cd ..
git add ladyGraph             # then record the new pinned commit here
git commit -m "Bump ladyGraph"
```

The umbrella only records which commit of each component works together. Changes here go through pull requests.

## License

Apache-2.0 for this repository, [decision-lite](https://github.com/DTJ-Tran/decision-lite) and [ladyGraph](https://github.com/DTJ-Tran/ladyGraph). `ladybug-adbc-rs` is a fork and keeps its upstream license (MIT, per its `Cargo.toml`).
