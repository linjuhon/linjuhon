[中文版本 →](README.md)

# AI Workflow & Systems Integration Engineer

I turn ambiguous, AI-assisted engineering efforts into testable, recoverable, and evidence-backed systems.

**Taoyuan / Taipei, Taiwan**

---

## 30-Second Summary

I recover and integrate fragmented AI engineering work across versions, tools, and agents — turning them into testable, evidence-backed systems. My work spans low-level inference acceleration (llama.cpp, CUDA), end-to-end video production pipelines (ComfyUI, multi-model routing), and local code retrieval databases (LCI). I do not stop at code generation: every function must build, run, and pass layered verification before I call it done.

I built a local code retrieval database (LCI) that replaces brute-force grep with structured queries, reducing token consumption by ~20x. I completed an EAGLE3 draft model training data pipeline with observed loss reduction and ~20% acceptance. I abstracted FA4 attention's stage-level oracle validation into a general data pipeline verification methodology.

---

## Connected AI Engineering Work

These repositories are not isolated portfolio pieces. They are different layers of one approach to goal preservation, evidence governance, engineering reconstruction, and local AI tooling:

| Project | Role | Primary content |
|---|---|---|
| [AI Engineering Journal](https://github.com/linjuhon/ai-engineering-journal) | Ideas and methodology hub | Goal takeover, Context OS, post-training architectures, and the complete project map |
| [Local Code Intelligence Toolkit](https://github.com/linjuhon/local-code-intelligence-toolkit) | Executable product | Local multi-language code graph, SQLite index, CLI, and MCP queries |
| [AI Collaboration Forensics](https://github.com/linjuhon/ai-collaboration-forensics) | Collaboration research and evidence | Long-running AI collaboration reconstructed into execution, methodology, technical candidates, and traceable evidence |
| [TRI-100R Reconstruction](https://github.com/linjuhon/tri-100r-reconstruction) | Full reconstruction case | 58,070 source lines, 38 semantic batches, Canonical DB, bidirectional traceability, and three final reports |

See the [Project Ecosystem](https://github.com/linjuhon/ai-engineering-journal/blob/main/PROJECT_ECOSYSTEM.md) for the complete relationship and working-copy boundaries.

---

## About

I work at the intersection of AI-assisted development and systems engineering. In the long-running llama.cpp project, 11 inference acceleration and model compression features were scattered across different versions, branches, and worktrees. As the upstream API, CUDA execution paths, and build system kept changing, those features could not be merged into a single coherent system.

I locked a unified baseline, inventoried each feature's origin, mapped dependencies and integration order, and coordinated multiple AI agents for research, implementation, cross-review, and bug fixing. Every feature had to be built, executed, and tested — code generation or compilation alone was never sufficient.

My verification pipeline covers:

**Target & version lock → Feature dependency inventory → Isolated build → Smoke test → Backend validation → PPL & quality comparison → Memory & speed measurement → Long-context execution → Evidence packaging**

Beyond low-level inference, I built an end-to-end local AI video workbench that integrates 20 storyboard segments, 60 keyframe slots, multi-model workflows, candidate management, video generation, and final assembly into a single browser interface.

### Technical Scope

C++ / CUDA, Python, PowerShell, CMake, Git, REST API, JSON, HTML / CSS / JavaScript, ComfyUI, local model deployment, GPU execution environments.

### Core Value

I thrive in incomplete, chaotic, or highly uncertain engineering environments — preserving the original goal, building a comprehensible system model, decomposing problems, coordinating AI implementation, identifying false successes, and judging completion through actual execution and evidence.

---

## Skills

### Frontend

Form design, state management, candidate selection, and management interfaces. Built a 20-segment × 3-view keyframe management UI, batch prompt editor, LoRA configuration panel, asset manager, and final assembly dialog.

### Backend Integration

Python API design, filesystem operations, model queue and routing. Built a multi-model video production backend supporting 7 model branches with dynamic routing, candidate source tracing, persistent plans, and state management.

### Systems

Version control, configuration management, error logging, test architecture, and system recoverability. Built a 35/35 governance test suite, evidence-based test architecture, isolation policies, and system recovery procedures.

### AI Application Development

ComfyUI workflow design and custom node development, Ollama and llama.cpp local model deployment, multi-agent collaboration workflows, and inference acceleration integration from paper to CUDA implementation.

### Code Retrieval Database

Designed and built the Local Code Intelligence Toolkit (LCI), a SQLite-based local code graph database. Supports structured indexing for 6 languages, FTS5 full-text search, 8 CLI query commands, and 9 MCP tools. Every query result carries provenance (source, semantic level, confidence), eliminating the need for AI agents to repeatedly grep or re-parse code. In 36 golden scenario validations, LCI's structured queries consume approximately 20x fewer tokens than equivalent grep operations, and results are directly consumable for downstream decisions without post-processing.

### AI Data Pipeline Validation

Designed a stage-level oracle validation contract that decomposes complex GPU attention computation into P0–P9 checkable stages. The pipeline locks input conditions, versions the validation contract, assigns per-stage numerical tolerances, and applies a first-divergence rule so later outputs cannot mask earlier transformation failures. This methodology maps directly to data pipeline validation, reconciliation, schema contracts, and staged ETL debugging.

---

## Architecture Overview

| Domain | Capability | Representative Case |
|---|---|---|
| System Architecture | Multi-stage × multi-module × multi-database large platform design | [Astrology System](https://github.com/linjuhon/ai-engineering-journal/blob/main/articles/002-astrology-system-architecture/README.md): 9 stages, 12 modules, 7 databases, 1,631 tags |
| AI Governance | Goal sovereignty, context management, multi-agent coordination, conflict detection | [Context OS](https://github.com/linjuhon/ai-engineering-journal/blob/main/articles/004-personal-context-os/README.md), [b9128 Recovery](https://github.com/linjuhon/b9128-reconstruction) |
| Validation Design | Layered testing, evidence classification, false-success detection, fingerprint binding | [b9128](https://github.com/linjuhon/b9128-reconstruction) 35/35 governance tests, [Video20](https://github.com/linjuhon/video20-ai-workbench) evidence-based test architecture |
| Technical Breadth | C++/CUDA → Python → TypeScript → Database → K8s → Observability | [38-Chapter Full-Stack Roadmap](https://github.com/linjuhon/ai-engineering-journal/blob/main/articles/003-astrology-full-stack-learning-roadmap/README.md) |
| AI Methodology | Global intelligence loop, exploration & exploitation, six creativity stages, post-training architecture | [Global Intelligence Post-Training](https://github.com/linjuhon/ai-engineering-journal/blob/main/articles/005-global-intelligence-post-training/README.md) |
| Documentation Governance | Single source of truth, tagging system, auto-generation, versioned knowledge | [Astrology Doc Processor](https://github.com/linjuhon/ai-engineering-journal/blob/main/articles/002-astrology-system-architecture/README.md), [Context OS Skills](https://github.com/linjuhon/ai-engineering-journal/blob/main/articles/004-personal-context-os/README.md) |
| Code Retrieval Database | SQLite graph index + FTS5 full-text search, MCP structured queries, provenance-bearing JSON result contract, ~20x token savings vs grep | [Local Code Intelligence Toolkit](https://github.com/linjuhon/local-code-intelligence-toolkit) |
| LLM Training Data Pipeline | Draft model training data pipeline, loss tracking, GGUF conversion, acceptance evidence | [b9128 EAGLE3](https://github.com/linjuhon/b9128-reconstruction/tree/master/evidence/eagle3) |
| Data Pipeline Validation | Stage-level oracle validation, contract versioning, per-stage tolerance, first-divergence rule | [b9128 FA4](https://github.com/linjuhon/b9128-reconstruction/tree/master/evidence/fa4-p0-p9) |

---

## Flagship Outcomes

| System Recovery | Product Launch | Local AI Tooling | Engineering Recovery | LLM Data Pipeline |
|---|---|---|---|---|
| **b9128** | **Video20 AI Workbench** | **Local Code Intelligence Toolkit** | **Case Study** | **EAGLE3 Draft Pipeline** |
| 11 recovered + 1 retained | 20 segments × 60 slots | 6 languages, 9 MCP tools, SQLite graph DB | Goal drift detected | DoRA training, loss 0.837→0.142 |
| RTX 5090, evidence chain | 35/35 bounded tests, 7 model branches | 36 golden scenarios, ~20x fewer tokens vs grep | Sunk cost rejected, one-day recovery | ~20% tree acceptance, GGUF bug identified |
| [View evidence →](https://github.com/linjuhon/b9128-reconstruction) | [Watch demo →](https://github.com/linjuhon/video20-ai-workbench) | [Explore LCI →](https://github.com/linjuhon/local-code-intelligence-toolkit) | [Read case study →](https://github.com/linjuhon/ai-engineering-journal) | [View evidence →](https://github.com/linjuhon/b9128-reconstruction/tree/master/evidence/eagle3) |

---

## How I Work

```
Problem framing
→ System modeling
→ Task decomposition
→ Multi-agent execution
→ Cross-agent review
→ Runtime observation
→ Result evaluation
→ Evidence packaging
```

---

## Engineering Recovery Case

![Engineering Recovery Case](assets/recovery-case.png)

A real case of goal drift detection and one-day recovery in a multi-agent engineering project. See the [b9128-reconstruction](https://github.com/linjuhon/b9128-reconstruction) repository for the full evidence chain.

---

## References

Both flagship projects include curated academic references in their documentation — see [b9128-reconstruction/docs/REFERENCES.md](https://github.com/linjuhon/b9128-reconstruction/blob/master/docs/REFERENCES.md) and [video20-ai-workbench/docs/REFERENCES.md](https://github.com/linjuhon/video20-ai-workbench/blob/main/docs/REFERENCES.md).

---

## Contact

Lin Juhon | Taoyuan, Taiwan | Open to Taipei / Taoyuan
xup65k6cjo22@gmail.com
