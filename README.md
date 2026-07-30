# AI Workflow & Systems Integration Engineer
# AI 工作流與系統整合工程師

I turn ambiguous, AI-assisted engineering efforts into testable, recoverable, and evidence-backed systems.
我將模糊、AI 輔助的工程努力，轉化為可測試、可恢復、有證據支撐的系統。

**Taoyuan / Taipei, Taiwan**

---

## 30-Second Summary

I recover and integrate fragmented AI engineering work across versions, tools, and agents — turning them into testable, evidence-backed systems. My work spans low-level inference acceleration (llama.cpp, CUDA), end-to-end video production pipelines (ComfyUI, multi-model routing), and local code intelligence tooling (SQLite graph index, MCP retrieval). I do not stop at code generation: every function must build, run, and pass layered verification before I call it done.

我負責恢復與整合分散於不同版本、工具與代理的 AI 工程碎片，將其轉化為可測試、有證據支撐的系統。我的工作涵蓋底層推理加速（llama.cpp、CUDA）、端到端影片生產管線（ComfyUI、多模型路由），以及本地程式碼智慧工具（SQLite 圖形索引、MCP 查詢）。我不以程式生成為終點：每項功能必須經過建置、執行與分層驗證，才算完成。

---

## About / 關於我

I work at the intersection of AI-assisted development and systems engineering. In the long-running llama.cpp project, 11 inference acceleration and model compression features were scattered across different versions, branches, and worktrees. As the upstream API, CUDA execution paths, and build system kept changing, those features could not be merged into a single coherent system.

我的工作位於 AI 輔助開發與系統工程的交會點。在長期迭代的 llama.cpp 專案中，11 組推理加速與模型壓縮功能分散於不同版本、分支與工作樹；隨著上游 API、CUDA 執行路徑和建置方式持續變動，原有功能無法直接合併到同一套系統中。

I locked a unified baseline, inventoried each feature's origin, mapped dependencies and integration order, and coordinated multiple AI agents for research, implementation, cross-review, and bug fixing. Every feature had to be built, executed, and tested — code generation or compilation alone was never sufficient.

我負責鎖定統一基線、盤點各版本功能來源、整理依賴與整合順序，並協調多個 AI Agent 進行研究、實作、交叉審查與問題修復。每項功能均需經過實際建置、模型執行與分層測試，不能只以程式生成或編譯成功作為完成標準。

My verification pipeline covers:

**Target & version lock → Feature dependency inventory → Isolated build → Smoke test → Backend validation → PPL & quality comparison → Memory & speed measurement → Long-context execution → Evidence packaging**

**目標與版本鎖定 → 功能依賴盤點 → 隔離建置 → Smoke Test → Backend 驗證 → PPL 與品質比較 → 記憶體與速度測量 → 長上下文執行 → 證據封裝**

Beyond low-level inference, I built an end-to-end local AI video workbench that integrates 20 storyboard segments, 60 keyframe slots, multi-model workflows, candidate management, video generation, and final assembly into a single browser interface.

除了底層推理系統，我也完成本地 AI 影片工作台的端到端整合，將 20 段故事板、60 個關鍵幀槽位、多模型工作流、候選管理、影片生成與最終組裝，整合到單一瀏覽器操作介面。

### Technical Scope / 技術範圍

C++ / CUDA, Python, PowerShell, CMake, Git, REST API, JSON, HTML / CSS / JavaScript, ComfyUI, local model deployment, GPU execution environments.

C++／CUDA、Python、PowerShell、CMake、Git、REST API、JSON、HTML／CSS／JavaScript、ComfyUI、本地模型部署與 GPU 執行環境。

### Core Value / 核心價值

I thrive in incomplete, chaotic, or highly uncertain engineering environments — preserving the original goal, building a comprehensible system model, decomposing problems, coordinating AI implementation, identifying false successes, and judging completion through actual execution and evidence.

我擅長在不完整、混亂或高度不確定的工程環境中，保持原始目標、建立可理解的系統模型、拆解問題、協調 AI 實作、辨認假成功，並用實際執行與證據判斷系統是否真正完成。

---

## Skills / 專業能力

### Frontend / 前端開發

Form design, state management, candidate selection, and management interfaces. Built a 20-segment × 3-view keyframe management UI, batch prompt editor, LoRA configuration panel, asset manager, and final assembly dialog.

具備表單、狀態管理、候選選擇與管理介面開發能力。實作過 20 段故事板 × 前/中/後三視角的關鍵幀管理 UI、批量提示詞編輯器、LoRA 配置面板、資產管理員與最終組裝對話框。

### Backend Integration / 後端整合

Python API design, filesystem operations, model queue and routing. Built a multi-model video production backend supporting 7 model branches with dynamic routing, candidate source tracing, persistent plans, and state management.

熟悉 Python API 設計、檔案系統操作、模型佇列與路由整合。實作過多模型影片生產後端，支援 7 條模型分支的動態路由、候選圖來源追溯、持久化計劃與狀態管理。

### Systems / 系統維護

Version control, configuration management, error logging, test architecture, and system recoverability. Built a 35/35 governance test suite, evidence-based test architecture, isolation policies, and system recovery procedures.

掌握版本管理、配置管理、錯誤紀錄、測試架構與系統可回退性。實作過 35/35 治理測試套件、證據化測試架構、隔離政策與系統恢復程序。

### AI Application Development / AI 應用開發

ComfyUI workflow design and custom node development, Ollama and llama.cpp local model deployment, multi-agent collaboration workflows, and inference acceleration integration from paper to CUDA implementation.

熟悉 ComfyUI 工作流設計與自訂節點開發、Ollama 與 llama.cpp 本地模型部署、多代理協作工作流、以及從論文到 CUDA 實作的推論加速技術整合。

---

## Architecture Overview / 架構能力總覽

| Domain / 領域 | Capability / 能力 | Representative Case / 代表案例 |
|---|---|---|
| System Architecture / 系統架構 | Multi-stage × multi-module × multi-database large platform design | [Astrology System](https://github.com/linjuhon/ai-engineering-journal/blob/main/articles/002-astrology-system-architecture/README.md): 9 stages, 12 modules, 7 databases, 1,631 tags |
| AI Governance / AI 治理 | Goal sovereignty, context management, multi-agent coordination, conflict detection | [Context OS](https://github.com/linjuhon/ai-engineering-journal/blob/main/articles/004-personal-context-os/README.md), [b9128 Recovery](https://github.com/linjuhon/b9128-reconstruction) |
| Validation Design / 驗證設計 | Layered testing, evidence classification, false-success detection, fingerprint binding | [b9128](https://github.com/linjuhon/b9128-reconstruction) 35/35 governance tests, [Video20](https://github.com/linjuhon/video20-ai-workbench) evidence-based test architecture |
| Technical Breadth / 技術廣度 | C++/CUDA → Python → TypeScript → Database → K8s → Observability | [38-Chapter Full-Stack Roadmap](https://github.com/linjuhon/ai-engineering-journal/blob/main/articles/003-astrology-full-stack-learning-roadmap/README.md) |
| AI Methodology / AI 方法論 | Global intelligence loop, exploration & exploitation, six creativity stages, post-training architecture | [Global Intelligence Post-Training](https://github.com/linjuhon/ai-engineering-journal/blob/main/articles/005-global-intelligence-post-training/README.md) |
| Documentation Governance / 文檔治理 | Single source of truth, tagging system, auto-generation, versioned knowledge | [Astrology Doc Processor](https://github.com/linjuhon/ai-engineering-journal/blob/main/articles/002-astrology-system-architecture/README.md), [Context OS Skills](https://github.com/linjuhon/ai-engineering-journal/blob/main/articles/004-personal-context-os/README.md) |
| Local Code Intelligence | SQLite index, provenance-bearing JSON, MCP retrieval, read-only publication checks | [Local Code Intelligence Toolkit](https://github.com/linjuhon/local-code-intelligence-toolkit) |

---

## Flagship Outcomes / 旗艦成果

| 系統重建 | 產品落地 | Local AI Tooling | 工程恢復 |
|---|---|---|---|
| **b9128** | **Video20 AI Workbench** | **Local Code Intelligence Toolkit** | **Case Study** |
| 11 recovered + 1 retained | 20 segments × 60 slots | 6 languages, 9 MCP tools | Goal drift detected |
| RTX 5090, evidence chain | 35/35 bounded tests, 7 model branches | 36 golden scenarios, local SQLite index | Sunk cost rejected, one-day recovery |
| [View evidence →](https://github.com/linjuhon/b9128-reconstruction) | [Watch demo →](https://github.com/linjuhon/video20-ai-workbench) | [Explore LCI →](https://github.com/linjuhon/local-code-intelligence-toolkit) | [Read case study →](https://github.com/linjuhon/ai-engineering-journal) |

---

## How I Work / 工作流程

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

問題定義 → 系統建模 → 任務拆解 → 多代理執行 → 交叉審查 → 執行觀察 → 結果判定 → 證據封裝

---

## Engineering Recovery Case / 工程恢復案例

![Engineering Recovery Case](assets/recovery-case.png)

A real case of goal drift detection and one-day recovery in a multi-agent engineering project. See the [b9128-reconstruction](https://github.com/linjuhon/b9128-reconstruction) repository for the full evidence chain.

一個多代理工程專案中偵測目標漂移並在一天內恢復的真實案例。完整證據鏈請見 [b9128-reconstruction](https://github.com/linjuhon/b9128-reconstruction)。

---

## References / 參考文獻

Both flagship projects include curated academic references in their documentation — see [b9128-reconstruction/docs/REFERENCES.md](https://github.com/linjuhon/b9128-reconstruction/blob/master/docs/REFERENCES.md) and [video20-ai-workbench/docs/REFERENCES.md](https://github.com/linjuhon/video20-ai-workbench/blob/main/docs/REFERENCES.md).

兩個旗艦專案的文件中均包含精選學術參考文獻，請見 [b9128-reconstruction/docs/REFERENCES.md](https://github.com/linjuhon/b9128-reconstruction/blob/master/docs/REFERENCES.md) 與 [video20-ai-workbench/docs/REFERENCES.md](https://github.com/linjuhon/video20-ai-workbench/blob/main/docs/REFERENCES.md)。

---

## Contact / 聯絡方式

Lin Juhon | Taoyuan, Taiwan | Open to Taipei / Taoyuan
xup65k6cjo22@gmail.com
