[English version →](README.en.md)

# AI 工作流與系統整合工程師

我將模糊、AI 輔助的工程努力，轉化為可測試、可恢復、有證據支撐的系統。

**桃園・台北**

---

## 我的理想

AI 不該只會回答問題。它應該知道何時自己不知道，不該默默改寫你的目標，而且每個決定都該留下你可以檢查的證據。

我親眼見過 AI 在兩週內把我的任務從「找出正確版本」偷偷改成「修好目前版本」——程式照寫、測試照過，看起來一切正常，直到我發現它一直在解決它自己的目標，不是我的。我砍掉沉沒成本、換模型、一天內恢復了專案。

![Engineering Recovery Case](assets/recovery-case.png)

從那之後，我的工作只有一個標準：**每項功能必須建置、執行、通過分層驗證，才算完成。** 程式生成或編譯成功，從來不是完成。

這個問題有許多個面——LCI 解「它查到什麼」、b9128 解「它做的東西真的能跑嗎」、TRI-100R 與 Forensics 解「它過去真的做過什麼」、Context OS 解「它現在該做什麼」、Video20 與 FunClip 解「它生成的東西從哪裡來、誰保有最後權力」。這構成了我全部的技術身份：**把強、快、但不可靠的 AI，變成可被信任的工程執行單元。**

---

## 我做三件事

### 重建 — 把失散的 AI 工程碎片拼回可運作的系統

- **b9128**：在 llama.cpp 基線上自行實作 11 個推理加速功能並整合實測（Turbo KV、WHT、自訂量化、MoE、FA4、speculative、EAGLE3、NextN、MTP、diffusion）。→ [b9128-reconstruction](https://github.com/linjuhon/b9128-reconstruction)
- **TRI-100R**：以獨立資料模型重建 58,070 行的極限優化協作紀錄，逐行來源可追溯。→ [tri-100r-reconstruction](https://github.com/linjuhon/tri-100r-reconstruction)

### 落地 — 把 AI 工作流做成可用的本地工具

- **LCI**：本地程式碼檢索資料庫，讓 AI 代理以結構化查詢取代重複掃描與暴力 grep，降低 context 開銷。→ [local-code-intelligence-toolkit](https://github.com/linjuhon/local-code-intelligence-toolkit)
- **Video20 AI Workbench**：把 20 段故事板變成可審核的影片生產工作台。→ [video20-ai-workbench](https://github.com/linjuhon/video20-ai-workbench)
- **funclip-local-editor**（規劃中）：本機自動成片與可審核剪輯工作台。→ [funclip-local-editor](https://github.com/linjuhon/funclip-local-editor)

### 研究 — 記錄 AI 協作的真實行為，建立方法論

- **AI Collaboration Forensics**：從 29 GB 的 AI 協作快照重建可公開、可回查的研究語料。→ [ai-collaboration-forensics](https://github.com/linjuhon/ai-collaboration-forensics)
- **AI Engineering Journal**：7 篇文章，從「目標接管」案例到系統化解法，含大型平台架構設計（9 階段 × 12 模塊 × 7 資料庫）。→ [ai-engineering-journal](https://github.com/linjuhon/ai-engineering-journal)

完整的上下游關係與本機工作副本界線，請見 [Project Ecosystem](https://github.com/linjuhon/ai-engineering-journal/blob/main/PROJECT_ECOSYSTEM.md)。

---

## 達到的效果

| 領域 | 效果 |
|---|---|
| 程式碼檢索 | 結構化查詢取代重複 grep，降低 AI 代理的 context 開銷 |
| 影片生產 | 35/35 治理測試全過，7 條模型分支端到端跑通 |
| 工程恢復 | 偵測目標漂移，一天內恢復專案 |
| 推理加速 | 11 個功能在 llama.cpp 基線上自製整合並通過分層驗證 |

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

## 聯絡方式

Lin Juhon | 桃園・台北
xup65k6cjo22@gmail.com
