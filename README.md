# AI Workflow & Systems Integration Engineer

I turn ambiguous, AI-assisted engineering efforts into testable, recoverable, and evidence-backed systems.

**AI 工作流與系統整合工程師｜桃園・台北**

## 中文簡介

我專注於 AI 輔助工程中的問題定義、系統診斷、多代理協調、驗證設計、產品工作流整合與工程恢復。

我不把「AI 產生程式碼」視為完成，而是持續核對原始目標、真實執行路徑、品質、效能、失敗邊界與可重現證據。

程式實作大量由 AI 輔助完成；我負責問題定義、系統模型、方案取捨、執行方向、驗證範圍與最終整合。

### 系統重建 — b9128

我協調 AI Agent 從論文、歷史來源樹與既有 CUDA 實作中，恢復並整合 Turbo KV、WHT、FA4、EAGLE3、MTP 等功能，負責版本選擇、執行路徑診斷、驗證範圍與證據封裝。

12-slot historical inventory：11 個可恢復功能包，1 個保留槽位。

完成 CUDA SM120 建置與執行，並對可驗證功能包完成 backend、PPL、量化、記憶體與受限 runtime 測試。

技術範圍涵蓋旋轉量化、KV cache、Flash Attention、自訂量化格式、MoE、投機解碼與 Multi-token Prediction。

[查看功能包、技術解釋與完整驗證 →](https://github.com/linjuhon/b9128-reconstruction)

### 產品落地 — Video20 AI Workbench

本地端 AI 影片生產工作台，支援 20 段故事板 × 前/中/後三視角關鍵幀管理。

- **全站式控制台** — 單一網頁介面控制 20 段影片的完整生產流程
- **批量提示詞編輯** — 在瀏覽器中一次編輯全部 20 段 × 3 角色的提示詞
- **三視角角色定位** — 每段獨立管理 front / mid / back 三組關鍵幀
- **多模型路由** — 7 條模型分支全數打通並完成 smoke test 與組裝驗證：Wan 2.2、LTX 2.3、LTX 2.3 10Eros、SkyReels V3、SkyReels V3 R2V、Wan 5B、Hunyuan 1.5
- **完整輸出控管** — 候選圖、影片、最終成片三層儲存架構
- **35/35 受限治理測試通過**；公開 source-only checkout 可執行 34/34 靜態／無 GPU contracts；7 條模型分支全數通過 smoke test 與組裝驗證，其中 Wan 5B 與 Hunyuan 1.5 有專屬 runtime 測試腳本與 fresh MP4 證據

[查看產品與測試 →](https://github.com/linjuhon/video20-ai-workbench)

現居台灣桃園，開放台北／桃園工作機會。

## Flagship Outcomes

| 系統重建 | 產品落地 | 工程恢復 |
|---|---|---|
| **b9128** | **Video20 AI Workbench** | **Case Study** |
| 11 recovered + 1 retained | 20 segments × 60 slots | Goal drift detected |
| RTX 5090, evidence chain | 35/35 bounded tests, 5 model families / 7 branches | Sunk cost rejected, one-day recovery |
| [View evidence →](https://github.com/linjuhon/b9128-reconstruction) | [Watch demo →](https://github.com/linjuhon/video20-ai-workbench) | [Read case study →](https://github.com/linjuhon/ai-engineering-journal) |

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

問題定義 → 系統建模 → 任務拆解 → 多代理執行 → 交叉審查 → 執行觀察 → 結果判定 → 證據封裝

## Engineering Recovery Case

![Engineering Recovery Case](assets/recovery-case.png)

## References

Both flagship projects include curated academic references in their documentation — see [b9128-reconstruction/docs/REFERENCES.md](https://github.com/linjuhon/b9128-reconstruction/blob/master/docs/REFERENCES.md) and [video20-ai-workbench/docs/REFERENCES.md](https://github.com/linjuhon/video20-ai-workbench/blob/main/docs/REFERENCES.md).

## Contact

Lin Juhon | Taoyuan, Taiwan | Open to Taipei / Taoyuan
xup65k6cjo22@gmail.com
