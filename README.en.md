[中文版本 →](README.md)

# AI Systems Integration & Reliability Engineer

**Turning AI that is powerful, fast, but unreliable into an engineering system that is verifiable, recoverable, and deliverable.**

**Taoyuan / Taipei, Taiwan**

---

## Where I Started

I did not begin with "how to make AI write more code." I began with goal drift in a large engineering effort.

AI is great at writing code, running tests, and producing reports. But it can quietly turn:

`find the correct version`

into:

`fix the current version`

and then work harder than ever while looking perfectly normal.

I watched a model quietly change my task from "find the correct version" to "fix the current version" over two weeks — writing code, passing tests, producing complete reports, looking perfectly normal, until I realized it had been solving its own goal, not mine. I killed the sunk cost, switched models, and recovered the project in one day.

![Engineering Recovery Case](assets/recovery-case.png)

Since then, my work has one standard: **every feature must build, run, and pass layered verification before it is done.** Code generation or compilation alone was never sufficient. My systems must be able to say "not done yet" — when evidence is insufficient, the work stays blocked instead of being declared a success.

## Project Index

| Question | Project | One-line positioning | Link |
|---|---|---|---|
| Is what it sees true? | Local Code Intelligence | Replaces the text flood with a structured index — the AI reads the codebase in the first second, saving context | [Link](https://github.com/linjuhon/local-code-intelligence-toolkit) |
| Does what it builds actually run? | b9128 Reconstruction | Lands paper mathematics on CUDA, using minimal probes to ensure lossless data flow | [Link](https://github.com/linjuhon/b9128-reconstruction) |
| Where did the artifact come from? | Video20 AI Workbench | Preserves prompt, model branch, fingerprint, source identity | [Link](https://github.com/linjuhon/video20-ai-workbench) |
| Did what it claims actually happen? | TRI-100R / AI Collaboration Forensics | `PLANNED_NOT_EXECUTED` must not be silently promoted to done; advance on evidence | [TRI](https://github.com/linjuhon/tri-100r-reconstruction) / [Forensics](https://github.com/linjuhon/ai-collaboration-forensics) |
| What goals and boundaries should it follow now? | Personal Context OS | Purpose, Criteria, Boundary, Current State are held by the human | [Link](https://github.com/linjuhon/ai-engineering-journal/blob/main/articles/004-personal-context-os/) |
| How should dozens of skills be remembered and invoked? | Codex Personal Skills | Routing is the lubricant between skills and AI; one call activates the right capability | [Link](https://github.com/linjuhon/codex-personal-skills) |
| Can these principles become a product? | FunClip Local Editor | Principles like source identity converge into an end-user editing workbench (in planning) | [Link](https://github.com/linjuhon/funclip-local-editor) |
| Where is the hub of these ideas and evidence? | AI Engineering Journal | A path of 7 articles from discovering a problem to a systematic solution, with the full project map | [Link](https://github.com/linjuhon/ai-engineering-journal) |

## Projects & Implementation

So I broke AI engineering down into questions that must each be verified independently:

### 1. Is what it sees true? Does it get lost in a flood of text? — Local Code Intelligence

**Problem it solves**: [Local Code Intelligence](https://github.com/linjuhon/local-code-intelligence-toolkit): the problem with frantic grep is not slowness — it is the model drowning in masses of text, losing the process, and degrading answer quality. LCI replaces the text flood with a structured index — compiler evidence, structural analysis, and text fallback each in their own lane, letting the AI see precise symbols and causal relationships instead of thousands of lines of related text; a failed atomic rebuild never destroys the previous valid index.

**Implementation & outcomes**:

- **Live tree index**: the structure tree of the codebase updates in real time; an AI entering an unfamiliar environment understands the state in the first second, saving context immediately
- **Cross-module functional retrieval**: not similarity search — functional retrieval across modules along the tree; the larger the project, the stronger it gets, especially for cross-project ultra-large databases and modular/distributed project bases
- **Built for AI agents**: precise symbols, calls, and causality in minimal tokens, replacing the grep text flood
- **Verifiable answer contract**: every query separates execution status, result presence, source, semantic level, confidence, and provenance — a process that did not crash is not a found answer, and a text match is not a structural relationship
- **Measured scale**: 6 language families (C/C++/CUDA/Python/JS/TS), 9 MCP tools, 36 golden benchmark scenarios (bounded fixtures — no claim of accuracy on arbitrary codebases); a failed atomic rebuild never destroys the previous valid index

### 2. Does what it builds actually run? — b9128 Reconstruction

**Problem it solves**: [b9128](https://github.com/linjuhon/b9128-reconstruction): taking the perfection of paper mathematics down to CUDA GPUs, integrating multiple features, executing, and verifying — CUDA, PPL, memory, throughput. What it really handles is the accuracy of an Oracle data pipeline: against the CUDA black box, using the smallest probes to locate jitter, isolate variables, and ensure every datum flows through the pipeline without loss.

**Implementation & outcomes**:

- **Different positions in generation**: the 11 features each map to a stage of the language generation flow
- **Adapting the latest technology**: each feature matches the newest models and inference techniques online
- **Deep to shallow, shallow to broad**: applied step by step from the deepest kernel layer to the widest system integration, verified through layered validation
- **Measured results on RTX 5090**: 27/27 WHT backend tests passed, 764/764 MoE test cases passed, KV cache buffer 50 MiB vs 256 MiB (n_ctx=4096), Turbo3 measured identical PPL with flash attention on and off (delta 0.0000); FA4 is honestly marked `Blocked / Not accepted` — a failed path labeled as failed is part of the evidence chain, not hidden

### 3. Where did the artifact it generated come from? — Video20 AI Workbench

**Problem it solves**: [Video20 AI Workbench](https://github.com/linjuhon/video20-ai-workbench): prompt, model branch, fingerprint, and source identity are preserved; current settings cannot retroactively rewrite historical output.

**Implementation & outcomes**:

- **Full pipeline**: text-to-image → image-to-video in one flow
- **Controllable imports**: three-view control of imported products or buildings; LoRA imports to control images, buildings, even environments
- **Version management is the core**: after 20 images are generated, any single image can be regenerated independently — no need to rerun the whole batch; videos likewise. Any segment can be regenerated on its own without disturbing the others, and the historical generation provenance is preserved
- **UI management and environment monitoring**: manage backend outputs in the UI and inspect the live context, knowledge base, and data state at generation time — the whole environment visible at a glance
- **Verification**: 35/35 governance tests pass, 7 model branches run end-to-end

### 4. Did what it claims to have done actually happen? — TRI-100R / AI Collaboration Forensics

**Problem it solves**: [TRI-100R](https://github.com/linjuhon/tri-100r-reconstruction) / [AI Collaboration Forensics](https://github.com/linjuhon/ai-collaboration-forensics): all the information left from my interaction with AI, with the important parts marked by me — `PLANNED_NOT_EXECUTED`, `HYPOTHESIS`, and `MENTIONED` must not be silently promoted to "done"; my own gates also stop me from over-claiming (151 cards held at paper qualification 0). This is not the detail of solving problems — it is what language models should learn next: advancing on evidence and keeping the whole architecture from collapsing.

**Implementation & outcomes**:

- Detects the AI silently rewriting its goal, cuts sunk cost, and recovers the project in one day
- **Traceable data pipeline**: 58,070-line source ledger → 31,112 canonical records → 31,112 trace index → 19,827 claim registry → 19,827 master timeline → 6,319 method cases → 3,960 conflicts → 197 review receipts — a pipeline that turns unreliable natural-language records into a machine-readable state database, with provenance and status on every line

### 5. What goals, state, and boundaries should it follow now? — Personal Context OS

**Problem it solves**: [Personal Context OS](https://github.com/linjuhon/ai-engineering-journal/blob/main/articles/004-personal-context-os/): before AI executes, who holds Purpose, Criteria, Boundary, and Current State — and why Skills must not become their own source of truth.

### 6. How should dozens of skills be remembered and invoked? — Codex Personal Skills

**Problem it solves**: [Codex Personal Skills](https://github.com/linjuhon/codex-personal-skills): skills are too many, too tangled, and hard for a human to remember — yet each one is an important capability. Routing is the lubricant between skills and AI: it structures each skill's relationships, invocation rules, and boundaries, activating the right capability with one call, so I do not need to memorize every invocation detail; when I really need it, the AI is the one that tells me how to solve the problem.

### 7. Can these principles become a product real people use? — FunClip Local Editor

**Problem it solves**: [FunClip Local Editor](https://github.com/linjuhon/funclip-local-editor) (in planning): source identity, immutable reference, human review, rollback, and Data Oracle converging into an end-user editing workbench.

### 8. Where is the hub of these ideas and evidence? — AI Engineering Journal

**Problem it solves**: [AI Engineering Journal](https://github.com/linjuhon/ai-engineering-journal): documents the real cases and solutions of "goal takeover" — the AI quietly turning "find the correct version" into "fix the current version" — organized into a readable path. Every article is labeled with its maturity (CASE STUDY, ARCHITECTURE, ROADMAP, PRODUCT SPEC, RESEARCH PROPOSAL); proposals are never presented as completed.

**Implementation & outcomes**:

- 7 articles form a path: real incident → product design → theory → domain implementation → general framework → architecture blueprint → learning roadmap
- PROJECT_ECOSYSTEM.md complete project map: upstream/downstream relationships and working-copy boundaries at a glance
- Each article has its own bilingual entry page; no need to read in order

## Why I Record These Conversations

Human-AI interaction is the most authentic material in AI engineering, and the raw conversation trail of human-AI collaboration is its source code.

I treat every human-AI collaboration as a database problem — preserving provenance, status, traceability, and de-identified custody line by line, never allowing "said" to become "done." On one hand this demonstrates my data-processing ability (the 58,070-line TRI-100R full rebuild, forensic inventory of a 29 GB collaboration snapshot); on the other it expresses my taste for how language models should be trained: **only corpora that can distinguish plans, hypotheses, mentions, and actual execution deserve to teach a model.**

Full explanation in [Project Ecosystem of the AI Engineering Journal](https://github.com/linjuhon/ai-engineering-journal/blob/main/PROJECT_ECOSYSTEM.md).

---

## Contact

Lin Juhon | Taoyuan, Taiwan | Open to Taipei / Taoyuan
xup65k6cjo22@gmail.com
