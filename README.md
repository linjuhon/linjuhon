[English version →](README.en.md)

# AI 工作流與系統整合工程師

我將模糊、AI 輔助的工程努力，轉化為可測試、可恢復、有證據支撐的系統。

**桃園・台北**

---

## 30 秒摘要

我負責恢復與整合分散於不同版本、工具與代理的 AI 工程碎片，將其轉化為可測試、有證據支撐的系統。我的工作涵蓋底層推理加速（llama.cpp、CUDA）、端到端影片生產管線（ComfyUI、多模型路由），以及本地程式碼智慧工具（SQLite 圖形索引、MCP 查詢）。我不以程式生成為終點：每項功能必須經過建置、執行與分層驗證，才算完成。

---

## 關於我

我的工作位於 AI 輔助開發與系統工程的交會點。在長期迭代的 llama.cpp 專案中，11 組推理加速與模型壓縮功能分散於不同版本、分支與工作樹；隨著上游 API、CUDA 執行路徑和建置方式持續變動，原有功能無法直接合併到同一套系統中。

我負責鎖定統一基線、盤點各版本功能來源、整理依賴與整合順序，並協調多個 AI Agent 進行研究、實作、交叉審查與問題修復。每項功能均需經過實際建置、模型執行與分層測試，不能只以程式生成或編譯成功作為完成標準。

我的驗證流程涵蓋：

**目標與版本鎖定 → 功能依賴盤點 → 隔離建置 → Smoke Test → Backend 驗證 → PPL 與品質比較 → 記憶體與速度測量 → 長上下文執行 → 證據封裝**

除了底層推理系統，我也完成本地 AI 影片工作台的端到端整合，將 20 段故事板、60 個關鍵幀槽位、多模型工作流、候選管理、影片生成與最終組裝，整合到單一瀏覽器操作介面。

### 技術範圍

C++／CUDA、Python、PowerShell、CMake、Git、REST API、JSON、HTML／CSS／JavaScript、ComfyUI、本地模型部署與 GPU 執行環境。

### 核心價值

我擅長在不完整、混亂或高度不確定的工程環境中，保持原始目標、建立可理解的系統模型、拆解問題、協調 AI 實作、辨認假成功，並用實際執行與證據判斷系統是否真正完成。

---

## 專業能力

### 前端開發

具備表單、狀態管理、候選選擇與管理介面開發能力。實作過 20 段故事板 × 前/中/後三視角的關鍵幀管理 UI、批量提示詞編輯器、LoRA 配置面板、資產管理員與最終組裝對話框。

### 後端整合

熟悉 Python API 設計、檔案系統操作、模型佇列與路由整合。實作過多模型影片生產後端，支援 7 條模型分支的動態路由、候選圖來源追溯、持久化計劃與狀態管理。

### 系統維護

掌握版本管理、配置管理、錯誤紀錄、測試架構與系統可回退性。實作過 35/35 治理測試套件、證據化測試架構、隔離政策與系統恢復程序。

### AI 應用開發

熟悉 ComfyUI 工作流設計與自訂節點開發、Ollama 與 llama.cpp 本地模型部署、多代理協作工作流、以及從論文到 CUDA 實作的推論加速技術整合。

---

## 架構能力總覽

| 領域 | 能力 | 代表案例 |
|---|---|---|
| 系統架構 | 多階段 × 多模塊 × 多資料庫的大型平台設計 | [占星系統](https://github.com/linjuhon/ai-engineering-journal/blob/main/articles/002-astrology-system-architecture/README.md)：9 階段、12 模塊、7 資料庫、1,631 標籤 |
| AI 治理 | 目標主權、上下文管理、多代理協調、衝突偵測 | [Context OS](https://github.com/linjuhon/ai-engineering-journal/blob/main/articles/004-personal-context-os/README.md)、[b9128 工程恢復](https://github.com/linjuhon/b9128-reconstruction) |
| 驗證設計 | 分層測試、證據分類、假成功辨識、fingerprint 綁定 | [b9128](https://github.com/linjuhon/b9128-reconstruction) 35/35 治理測試、[Video20](https://github.com/linjuhon/video20-ai-workbench) 證據化測試架構 |
| 技術廣度 | C++/CUDA → Python → TypeScript → 資料庫 → K8s → 觀測 | [38 章全技術棧研究總綱](https://github.com/linjuhon/ai-engineering-journal/blob/main/articles/003-astrology-full-stack-learning-roadmap/README.md) |
| AI 方法論 | 全局智能循環、探索與利用、創造力六階段、後訓練架構 | [全局智能後訓練提案](https://github.com/linjuhon/ai-engineering-journal/blob/main/articles/005-global-intelligence-post-training/README.md) |
| 文檔治理 | 單一事實來源、標記系統、自動生成、版本化知識 | [占星文檔處理器](https://github.com/linjuhon/ai-engineering-journal/blob/main/articles/002-astrology-system-architecture/README.md)、[Context OS Skills](https://github.com/linjuhon/ai-engineering-journal/blob/main/articles/004-personal-context-os/README.md) |
| Local code intelligence | Local SQLite index, provenance-bearing JSON, MCP retrieval, read-only publication checks | [Local Code Intelligence Toolkit](https://github.com/linjuhon/local-code-intelligence-toolkit) |

---

## 旗艦成果

| 系統重建 | 產品落地 | Local AI Tooling | 工程恢復 |
|---|---|---|---|
| **b9128** | **Video20 AI Workbench** | **Local Code Intelligence Toolkit** | **Case Study** |
| 11 recovered + 1 retained | 20 segments × 60 slots | 6 languages, 9 MCP tools | Goal drift detected |
| RTX 5090, evidence chain | 35/35 bounded tests, 7 model branches | 36 golden scenarios, local SQLite index | Sunk cost rejected, one-day recovery |
| [檢視證據 →](https://github.com/linjuhon/b9128-reconstruction) | [觀看展示 →](https://github.com/linjuhon/video20-ai-workbench) | [探索 LCI →](https://github.com/linjuhon/local-code-intelligence-toolkit) | [閱讀案例 →](https://github.com/linjuhon/ai-engineering-journal) |

---

## 工作流程

```
問題定義
→ 系統建模
→ 任務拆解
→ 多代理執行
→ 交叉審查
→ 執行觀察
→ 結果判定
→ 證據封裝
```

---

## 工程恢復案例

![Engineering Recovery Case](assets/recovery-case.png)

一個多代理工程專案中偵測目標漂移並在一天內恢復的真實案例。完整證據鏈請見 [b9128-reconstruction](https://github.com/linjuhon/b9128-reconstruction)。

---

## 參考文獻

兩個旗艦專案的文件中均包含精選學術參考文獻，請見 [b9128-reconstruction/docs/REFERENCES.md](https://github.com/linjuhon/b9128-reconstruction/blob/master/docs/REFERENCES.md) 與 [video20-ai-workbench/docs/REFERENCES.md](https://github.com/linjuhon/video20-ai-workbench/blob/main/docs/REFERENCES.md)。

---

## 聯絡方式

Lin Juhon | 桃園・台北
xup65k6cjo22@gmail.com
