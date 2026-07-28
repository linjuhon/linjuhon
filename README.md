# AI Workflow & Systems Integration Engineer

I turn ambiguous, AI-assisted engineering efforts into testable, recoverable, and evidence-backed systems.

## 中文簡介

AI 工作流與系統整合工程師。擅長在 AI 輔助開發環境中進行系統診斷、多代理協調、驗證設計與產品工作流整合。

### 系統重建 — b9128

重建 11 個功能包的 llama.cpp 歷史分支，在 RTX 5090 上完成 CUDA SM120 執行與完整驗證。核心技術涵蓋：

- **TurboQuant（線上向量量化）** — 把高維向量隨機旋轉後，各維度分佈變得集中且接近獨立，再對每個維度獨立做最佳量化。用在 KV cache 上，3.5 bits 就能做到品質完全無損。這是整個專案最困難的部分——我把它從論文搬到 CUDA 實作，解決了旋轉矩陣的 GPU 適配、Blackwell 架構的 Tensor Core 路徑缺失、以及 CUDA Graph 因驅動 bug 無法啟用等問題。結果：KV cache 從 256 MiB 壓到 50 MiB（5.12×），短上下文生成速度完全不受影響，長上下文（47K）反而因為記憶體壓力降低，提示處理吞吐量提升近一倍。

- **QuaRot（旋轉量化）** — 不是硬壓，而是先透過旋轉把 LLM 隱藏狀態中的離群值消除，讓後續 4-bit 量化變得可行。旋轉不改變輸出（數學等價），但讓量化誤差大幅降低。WHT（Walsh-Hadamard Transform）就是這個旋轉的實作方式。

- **FlashAttention（IO-aware 注意力）** — 注意力計算本身沒變少，但透過 tiling 在 GPU 晶片上的 SRAM 完成完整計算，大幅減少 HBM 的讀寫次數。FA4 更進一步把 FP4 反量化、WHT 旋轉、Flash Attention、MMA 四者融合為單一 CUDA kernel。

- **EAGLE-3（樹狀投機解碼）** — 放棄傳統的「預測特徵」方式，改為直接預測 token，並用多層特徵融合提升準確率。比 EAGLE-2 快 1.4 倍，最高可達 6.5 倍加速。

- **Speculative Decoding（投機解碼）** — 小模型先快速產生多個候選 token，大模型平行驗證。對的話一次前進多步。

- **Multi-token Prediction（多 Token 預測）** — 訓練時就讓模型一次預測未來 n 個 token，強迫建立長程理解。推理時自然能一次產生多個 token。

- **Sparsely-Gated MoE（混合專家）** — 把巨大網路拆成數千個專家子網路，每個輸入只啟動少數相關專家。

- **Online Softmax（在線 Softmax）** — 分塊計算 softmax，邊掃邊累計，省一次記憶體往返。

### 產品落地 — Video20 AI Workbench

本地端 AI 影片生產工作台，支援 20 段故事板 × 前/中/後三視角關鍵幀管理。核心功能：

- **全站式控制台** — 單一網頁介面即可控制 20 段影片的完整生產流程：從圖片生成、候選挑選、LoRA 配置、模型路由，到最終組裝
- **批量提示詞編輯** — 直接在瀏覽器中開啟 JSON 文件，一次編輯全部 20 段 × 3 角色的提示詞
- **三視角角色定位** — 每段獨立管理 front（前段）/ mid（中段）/ back（後段）三組關鍵幀，支援各自獨立的提示詞、模型、LoRA 與種子
- **多模型路由** — 支援 Wan 2.2、LTX 2.3、SkyReels V3、Wan 5B、HunyuanVideo 1.5 等 7 條影片模型分支，每條分支有獨立的解析度策略與生成模式
- **完整輸出控管** — 候選圖、影片、最終成片三層儲存架構，附資產管理員（分頁瀏覽、刪除保護、來源追溯）
- **高強度測試矩陣** — 42 個測試檔、65 個測試案例、579 個 assertion，涵蓋 API、狀態、圖片選擇、儲存、工作流、種子追溯、模型設定、候選與影片參數合約

現居台灣桃園，開放台北／桃園工作機會。

## Flagship Outcomes

| System Reconstruction | Product Delivery | Engineering Recovery |
|---|---|---|
| **b9128** | **Video20 AI Workbench** | **Case Study** |
| 12-slot inventory, 11 packages recovered | 20 segments × 60 slots | Goal drift detected |
| RTX 5090, evidence chain | 35/35 bounded tests, 5 model routes | Sunk cost rejected, one-day recovery |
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

## Engineering Recovery Case

![Engineering Recovery Case](assets/recovery-case.png)

## References

Both flagship projects include curated academic references in their documentation — see [b9128-reconstruction/docs/REFERENCES.md](https://github.com/linjuhon/b9128-reconstruction/blob/master/docs/REFERENCES.md) and [video20-ai-workbench/docs/REFERENCES.md](https://github.com/linjuhon/video20-ai-workbench/blob/main/docs/REFERENCES.md).

## Contact

Lin Juhon | Taoyuan, Taiwan | Open to Taipei / Taoyuan
xup65k6cjo22@gmail.com
