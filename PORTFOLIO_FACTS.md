# Portfolio Facts

All numbers in the profile README, PDF, and interview materials are sourced from this file.

## Classification

| Label | Meaning |
|---|---|
| Current verified | Tested in current checkout with documented build identity |
| Historical measurement | Archived log with documented workload; reproducible with documented steps |
| Research background | Number from paper or upstream project, not measured in this project |
| Pending validation | Source recovered but not yet fully verified |

## b9128

| ID | Claim | Type | Value | Condition | Source |
|---|---|---|---|---|---|
| B9128-01 | WHT backend tests | Current verified | 27/27 | head_dim 128/256/512 | TEST_RESULTS |
| B9128-02 | MoE backend tests | Current verified | 764/764 | MUL_MAT_ID | TEST_RESULTS |
| B9128-03 | Quantization tests | Current verified | 0 failures | 10+ custom formats | TEST_RESULTS |
| B9128-04 | KV buffer | Historical measurement | 50 MiB vs 256 MiB | n_ctx=4096 | Archived log |
| B9128-05 | Short-context generation | Historical measurement | 28.9-31.5 t/s | Compared to q4_0 | Archived log |
| B9128-06 | 93K full-fill | Historical measurement | 16.9 t/s, 4.6x KV saving | vs q4_0 | Archived log |
| B9128-07 | MTP bounded run | Historical measurement | 33.3% accept, 23.78 t/s | draft_n=3, single-model | Archived log |
| B9128-08 | PPL parity (FA on/off) | Current verified | Delta 0.0000 | Turbo3, WHT paths | TEST_RESULTS |
| B9128-09 | Speculative plumbing | Current verified | n_draft=4 | Same-model pipeline | TEST_RESULTS |

## Video20

| ID | Claim | Type | Value | Condition | Source |
|---|---|---|---|---|---|
| V20-01 | Governance tests | Current verified | 35/35 | Original portable environment | VALIDATION.md |
| V20-02 | Static contracts | Current verified | 34/34 | Source-only, no GPU | VALIDATION.md |
| V20-03 | Model routes functional | Current verified | 7 routes | All branches smoke-tested and assembled | User verification + test scripts |
| V20-04 | Test files | Inventory count | 42 files | All .py/.mjs in tests/ | Test manifest |
| V20-05 | Test cases | Inventory count | 65 cases | Scenario/case count | Test manifest |
| V20-06 | Assertions | Inventory count | 579 | Total assert statements | Code analysis |
| V20-07 | Model families | Product scale | 5 | Wan, LTX, SkyReels, Wan 5B, Hunyuan | README |
| V20-08 | Workflow branches | Product scale | 7 | Per-model route configs | README |
| V20-09 | Wan 2.2 route | Current verified | Functional | Smoke test + assembly verified | User verification |
| V20-10 | LTX 2.3 route | Current verified | Functional | Smoke test + assembly verified | User verification |
| V20-11 | LTX 2.3 10Eros route | Current verified | Functional | GPU profiling + visibility test | profile_new_video_models.py |
| V20-12 | SkyReels V3 route | Current verified | Functional | Smoke test + assembly verified | User verification |
| V20-13 | SkyReels V3 R2V route | Current verified | Functional | GPU profiling + visibility test | profile_new_video_models.py |
| V20-14 | Wan 5B route | Current verified | Functional | Dedicated runtime script + fresh MP4 | one_segment_720_runtime.py |
| V20-15 | Hunyuan 1.5 route | Current verified | Functional | Dedicated runtime script + fresh MP4 | one_segment_720_runtime.py |

## Local Code Intelligence Toolkit

| ID | Claim | Type | Value | Condition | Source |
|---|---|---|---|---|---|
| LCI-01 | Supported language families | Product scale | 6 | C, C++, CUDA, Python, JavaScript, TypeScript | README / extract.py |
| LCI-02 | MCP tools | Product scale | 9 | stdio tools exposed by mcp_server.py | README / mcp_server.py |
| LCI-03 | Golden benchmark scenarios | Inventory count | 36 | Supported-language fixture scenarios | tests/fixtures/golden.json |
| LCI-04 | Top-level pytest modules | Inventory count | 4 | CLI, service, validation, benchmark | tests/ |
| LCI-05 | Collected test functions | Inventory count | 11 | Includes the fixture test file under pytest testpaths | pytest collection |

## Research Background

| ID | Paper | Claim | Source |
|---|---|---|---|
| PAPER-01 | EAGLE-3 | 1.4x vs EAGLE-2, up to 6.5x vs autoregressive | arXiv 2503.01840 |
| PAPER-02 | TurboQuant | 3.5-bit near-lossless KV cache quantization | arXiv 2504.19874 |
