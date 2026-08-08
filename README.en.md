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

So I broke AI engineering down into questions that must each be verified independently:

* **Is what it sees true?** → [Local Code Intelligence](https://github.com/linjuhon/local-code-intelligence-toolkit): before an agent enters a codebase, compiler evidence, structural analysis, and text fallback must not be conflated into one kind of "found it"; a failed atomic rebuild must not destroy the previous valid index.
* **Does what it builds actually run?** → [b9128](https://github.com/linjuhon/b9128-reconstruction): multiple llama.cpp inference acceleration tracks integrated onto a single baseline and verified — CUDA execution, PPL, memory, throughput. Compiling is not success.
* **Where did the artifact it generated come from?** → [Video20 AI Workbench](https://github.com/linjuhon/video20-ai-workbench): prompt, model branch, fingerprint, and source identity are preserved; current settings cannot retroactively rewrite historical output.
* **Did what it claims to have done actually happen?** → [TRI-100R](https://github.com/linjuhon/tri-100r-reconstruction) / [AI Collaboration Forensics](https://github.com/linjuhon/ai-collaboration-forensics): `PLANNED_NOT_EXECUTED`, `HYPOTHESIS`, and `MENTIONED` must not be silently promoted to "done." My own gates also stop me from over-claiming — 151 paper eligibility cards were held at formal qualification 0 because the evidence was not sufficient.
* **What goals, state, and boundaries should it follow now?** → [Personal Context OS](https://github.com/linjuhon/ai-engineering-journal/blob/main/articles/004-personal-context-os/): before AI executes, who holds Purpose, Criteria, Boundary, and Current State — and why Skills must not become their own source of truth.
* **What is it authorized to do, and which capability should it activate?** → [Codex Personal Skills](https://github.com/linjuhon/codex-personal-skills): research, diagnosis, implementation, evidence — with install, validation, receipt, and rollback, not just prompts.
* **Can these principles become a product real people use?** → [FunClip Local Editor](https://github.com/linjuhon/funclip-local-editor) (in planning): source identity, immutable reference, human review, rollback, and Data Oracle converging into an end-user editing workbench.

## Why I Record These Conversations

Human-AI interaction is the most authentic material in AI engineering, and the raw conversation trail of human-AI collaboration is its source code.

I treat every human-AI collaboration as a database problem — preserving provenance, status, traceability, and de-identified custody line by line, never allowing "said" to become "done." On one hand this demonstrates my data-processing ability (the 58,070-line TRI-100R full rebuild, forensic inventory of a 29 GB collaboration snapshot); on the other it expresses my taste for how language models should be trained: **only corpora that can distinguish plans, hypotheses, mentions, and actual execution deserve to teach a model.**

Full explanation in [Project Ecosystem of the AI Engineering Journal](https://github.com/linjuhon/ai-engineering-journal/blob/main/PROJECT_ECOSYSTEM.md).

---

## Results

| Area | Result |
|---|---|
| Code retrieval | Structured queries replace repeated grep, reducing context overhead for AI agents |
| Video production | 35/35 governance tests pass, 7 model branches run end-to-end |
| Engineering recovery | Goal drift detected, project recovered in one day |
| Inference acceleration | 11 features implemented on a llama.cpp baseline and verified through layered validation |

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

See the [Project Ecosystem](https://github.com/linjuhon/ai-engineering-journal/blob/main/PROJECT_ECOSYSTEM.md) for the complete relationship and working-copy boundaries.

---

## Contact

Lin Juhon | Taoyuan, Taiwan | Open to Taipei / Taoyuan
xup65k6cjo22@gmail.com
