[中文版本 →](README.md)

# AI Workflow & Systems Integration Engineer

I turn ambiguous, AI-assisted engineering efforts into testable, recoverable, and evidence-backed systems.

**Taoyuan / Taipei, Taiwan**

---

## 30-Second Summary

I recover and integrate fragmented AI engineering work across versions, tools, and agents — turning them into testable, evidence-backed systems. My work spans low-level inference acceleration (llama.cpp, CUDA), end-to-end video production pipelines (ComfyUI, multi-model routing), and local code intelligence tooling (SQLite graph index, MCP retrieval). I do not stop at code generation: every function must build, run, and pass layered verification before I call it done.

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
| Local Code Intelligence | SQLite index, provenance-bearing JSON, MCP retrieval, read-only publication checks | [Local Code Intelligence Toolkit](https://github.com/linjuhon/local-code-intelligence-toolkit) |

---

## Flagship Outcomes

| System Recovery | Product Launch | Local AI Tooling | Engineering Recovery |
|---|---|---|---|
| **b9128** | **Video20 AI Workbench** | **Local Code Intelligence Toolkit** | **Case Study** |
| 11 recovered + 1 retained | 20 segments × 60 slots | 6 languages, 9 MCP tools | Goal drift detected |
| RTX 5090, evidence chain | 35/35 bounded tests, 7 model branches | 36 golden scenarios, local SQLite index | Sunk cost rejected, one-day recovery |
| [View evidence →](https://github.com/linjuhon/b9128-reconstruction) | [Watch demo →](https://github.com/linjuhon/video20-ai-workbench) | [Explore LCI →](https://github.com/linjuhon/local-code-intelligence-toolkit) | [Read case study →](https://github.com/linjuhon/ai-engineering-journal) |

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
