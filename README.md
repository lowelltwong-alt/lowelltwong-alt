# Lowell T. Wong

**I build AI systems that people can trust:** agent workflows, knowledge graphs, and MCP tools where every answer can be traced back to its source and a human stays in charge of the decisions that matter.

Most of my public work applies this to legal operations (LawFirm OS) and to structured study of Scripture (Logos). Everything here runs locally on synthetic or public data, and every featured repository ships with automated tests.

## Centerpiece projects

### Logos: a governed AI knowledge system for Scripture and theology

Logos is my most ambitious project. It explores how an AI can work with a domain where truth, authority, and interpretation really matter, without blurring the source text with commentary or guesswork.

- [**Logos Scripture Graph**](https://github.com/lowelltwong-alt/logos-scripture-graph) is a deterministic knowledge graph of the 66-book Bible, with passage records, chunking, a concordance, and a retrieval layer that AI agents query through a read-only MCP server.
- [**Logos Governance Architecture**](https://github.com/lowelltwong-alt/logos-governance-architecture) defines who and what counts as an authority, how sources are trusted, and how any AI-derived claim gets reviewed before it is accepted.
- Companion repositories keep [noncanonical and commentary literature](https://github.com/lowelltwong-alt/logos-boundary-literature) and [doctrine lineage](https://github.com/lowelltwong-alt/logos-doctrine-genealogy) separate from Scripture, so the graph never treats an interpretation as the text itself.

Built with Python, knowledge graphs, JSON Schema contracts, MCP, and thousands of automated tests.

### Digital Asset Directory (DAD)

[**DAD**](https://github.com/lowelltwong-alt/Digital-Assett-Directory) is the system that ties my work together. It scans my local drives and GitHub repositories, catalogs every reusable asset (agents, skills, prompts, workflows, schemas, tests, lessons learned) into a governed knowledge graph, and answers questions like *"What have I already built that solves this?"*, *"Which two assets combine into something new?"*, and *"What should an AI agent read before it starts this build?"* AI agents reach it through a local, read-only-by-default MCP server.

Built with Python and Rust, SHA-256 content identity, lifecycle tracking, MCP, and a large automated test suite.

## Featured projects

| Project | What it does | Built with |
|---|---|---|
| [LawFirm OS Intake](https://github.com/lowelltwong-alt/LawFirm-os-intake) | Takes messy inbound material for a new legal matter and turns it into a source-cited budget proposal for a lawyer to review. | Python, JSON Schema, contract tests |
| [LawFirm OS Orchestrator](https://github.com/lowelltwong-alt/LawFirm-os-orchestrator) | Routes AI tasks through versioned contracts, validates every structured output, and writes an append-only audit ledger. | Python, structured outputs, 200+ tests |
| [LawFirm OS Skills Registry](https://github.com/lowelltwong-alt/LawFirm-os-skills-registry) | A supply chain for AI agent skills: quarantines new skills, scans them for prompt injection and hidden network calls, grades them, then installs the approved ones. | Python, static and semantic scanning |
| [Orphan Radar](https://github.com/lowelltwong-alt/orphan-radar) | Finds forgotten or disconnected notes in a knowledge graph and ranks which ones are worth a human's review. | Python, graph analysis, TF-IDF |
| [Albert Copilot Studio Design](https://github.com/lowelltwong-alt/albert-copilot-studio-design) | A four-role Microsoft Copilot Studio workflow that turns case files into witness preparation, plus a small asset catalog with its own MCP server and API. | Copilot Studio, MCP, Python |

## How I think about AI

As AI makes answers cheap, the scarce resource becomes **decision capacity**: knowing who decides, on what evidence, and who is accountable. [AIRCA](https://github.com/lowelltwong-alt/airca-fractal-decision-architecture) is my framework for that. It adapts the familiar RACI model for teams where AI agents do part of the work, and [Logos Governance Architecture](https://github.com/lowelltwong-alt/logos-governance-architecture) applies it to the Logos project.

The same principles show up across every project:

- **Contracts first.** Agents read and write against versioned schemas, so a bad output fails loudly instead of spreading.
- **Provenance everywhere.** Every claim keeps a link back to the source that supports it.
- **Humans approve the important steps.** AI proposes; people promote.
- **Tests as proof.** Deterministic validation ships with the code, so the claims in each README can be checked.

## Honest scope

These are reference builds and prototypes. They use synthetic or public data only, and none of them is claimed as a production deployment or as validated on real client data. Multi-agent workflows here are bounded and human-supervised, not autonomous.

## More

- [Full map of public repositories](./PUBLIC_REPO_MAP.md)
- [Capability evidence](./registry/portfolio-capability-evidence.json)
- Private system, available for review on request: [Albert Mock Trial](https://github.com/lowelltwong-alt/Albert-Trial-Simulation-System), a synthetic case graph with deterministic replay and audit.
- For AI reviewers and coding agents: start at the [AI Front Door](./AI_FRONT_DOOR.md). It routes to the source files and tests behind each claim.
