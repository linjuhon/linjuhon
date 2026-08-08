[中文版本 →](README.md)

# AI Workflow & Systems Integration Engineer

I turn ambiguous, AI-assisted engineering efforts into testable, recoverable, and evidence-backed systems.

**Taoyuan / Taipei, Taiwan**

---

## What I Believe

AI should not just produce answers. It should know when it does not know. It should not silently redefine your goal. And every decision it makes should leave evidence you can check.

I watched a model quietly change my task from "find the correct version" to "fix the current version" over two weeks — writing code, passing tests, looking perfectly normal, until I realized it had been solving its own goal, not mine. I killed the sunk cost, switched models, and recovered the project in one day.

![Engineering Recovery Case](assets/recovery-case.png)

Since then, my work has one standard: **every feature must build, run, and pass layered verification before it is done.** Code generation or compilation alone was never sufficient.

This problem has many faces — LCI answers "what did it find?", b9128 answers "does what it built actually run?", TRI-100R and Forensics answer "what did it actually do in the past?", Context OS answers "what should it do now?", and Video20 and FunClip answer "where did what it generated come from, and who holds final authority?". Together they form my technical identity: **turning AI that is powerful, fast, but unreliable into an engineering execution unit that can be trusted.**

---

## What I Do

### Recover — reassemble scattered AI engineering work into working systems

- **b9128**: Implemented 11 inference acceleration features on a llama.cpp baseline — Turbo KV, WHT, custom quantization, MoE, FA4, speculative decoding, EAGLE3, NextN, MTP, and diffusion scaffolding — integrated and measured on an RTX 5090. → [b9128-reconstruction](https://github.com/linjuhon/b9128-reconstruction)
- **TRI-100R**: Rebuilt a 58,070-line extreme-optimization collaboration record with an independent data model and line-level traceable provenance. → [tri-100r-reconstruction](https://github.com/linjuhon/tri-100r-reconstruction)

### Build — turn AI workflows into usable local tools

- **LCI**: A local code retrieval database that lets AI agents replace repeated repository scanning and brute-force grep with structured queries, reducing context overhead. → [local-code-intelligence-toolkit](https://github.com/linjuhon/local-code-intelligence-toolkit)
- **Video20 AI Workbench**: Turns a 20-segment storyboard into an auditable video production workbench. → [video20-ai-workbench](https://github.com/linjuhon/video20-ai-workbench)
- **funclip-local-editor** (in planning): A local auto-editing and auditable video assembly workbench. → [funclip-local-editor](https://github.com/linjuhon/funclip-local-editor)

### Research — document how AI collaboration actually behaves, and build methodology

- **AI Collaboration Forensics**: Reconstructs a public, traceable research corpus from a 29 GB snapshot of AI collaboration. → [ai-collaboration-forensics](https://github.com/linjuhon/ai-collaboration-forensics)
- **AI Engineering Journal**: 7 articles, from the goal-takeover case to systematic solutions, including large platform architecture design (9 stages × 12 modules × 7 databases). → [ai-engineering-journal](https://github.com/linjuhon/ai-engineering-journal)

See the [Project Ecosystem](https://github.com/linjuhon/ai-engineering-journal/blob/main/PROJECT_ECOSYSTEM.md) for the complete relationship and working-copy boundaries.

---

## Results

| Area | Result |
|---|---|
| Code retrieval | Structured queries replace repeated grep, reducing context overhead for AI agents |
| Video production | 35/35 governance tests pass, 7 model branches run end-to-end |
| Engineering recovery | Goal drift detected, project recovered in one day |
| Inference acceleration | 11 features implemented on a llama.cpp baseline and verified through layered validation |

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

## Contact

Lin Juhon | Taoyuan, Taiwan | Open to Taipei / Taoyuan
xup65k6cjo22@gmail.com
