# Báo cáo Lab Day 17 — Agent Knowledge Base

**Họ tên:** Dương Minh Tân · **MSSV:** 2A202603464 · **Provider / model:** `LLM_PROVIDER=openai` (endpoint local), `MODEL_STRONG=qwen2.5:3b`, `MODEL_FAST=qwen2.5:3b`

## 0. Đọc repo (mục 0.1)

1. Mọi hệ thống dùng chung `generate()`, cùng model và cùng judge. Mọi lời gọi đi qua `kb/llm.py`, cache hit trả lại latency gốc. Token của các thread song song được ghi vào `Usage` thread-local, rồi `_merge` vào `Usage` của thread cha dưới `_lock`.
2. Metadata trang gồm `url, title, section, prev, next, links, symbols`. `prev/next` sinh cạnh `NEXT`. `links` dùng cho `follow_links` (Part 3) và cạnh `LINKS_TO`. `symbols` sinh node `Symbol` và cạnh `MENTIONS`/`MEMBER_OF`, đồng thời làm seed cho GraphRAG. `section` dùng cho breadcrumb và cạnh `IN_SECTION`.
3. Loại câu: single_hop 13, multi_hop 4, cross_component 3, aggregation 2, unanswerable 2, conflict 1. Dự đoán flat thua ở conflict, aggregation và cross_component. Kết quả đúng với hai loại đầu (flat 0%), sai với cross_component (flat 33%, ngang graph).

## 1. Khám phá corpus

| Section | timeline-js | timeline-react | examples | features | installing | basics | best-practices | integrations | about | graph-nexus | site |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Số trang | 24 | 21 | 13 | 12 | 10 | 8 | 7 | 6 | 5 | 3 | 1 |

Tổng 110 trang · Dài nhất `timeline-js-api` (41 246 ký tự), ngắn nhất `examples-teammessages` (105 ký tự) · 16 cặp gần trùng · Top symbol: `Chart.load` (12), `Chart.layout` (10), `Chart.foreground` (8).

Nhận xét: 45/110 trang là hai bản song song JS/React, cộng thêm 16 cặp gần trùng, nên bản sao dễ chiếm hết top-k. Thông tin rải trên nhiều trang và có chỗ mâu thuẫn: chuyện PDF có cần thư viện ngoài không nằm ở 4 trang khác nhau (q11).

## 2. Chunking, BM25, flat RAG

| Câu | Gold page | `fixed` top-6 | `heading` top-6 |
|---|---|---|---|
| q01 | integrations-webgl | ✓ | ✓ |
| q06 | self-links, graph-centrality | ✓ | ✓ |
| q10 | 3d-view, map-mode | ✓ | ✓ |
| q11 | pdf-export, about-security, third-party-libraries | ✓ | ✓ |
| q14 | timeline-react-migration, timeline-js-migration | ✓ | ✓ |
| q22 | aggregate-links | ✓ | ✓ |
| **Tổng** | 23 câu có gold | **23/23** | **23/23** |

Hai cách chunk hoà nhau về recall. Khác biệt chỉ ở chỗ chunk `heading` giữ trọn một mục, nên ngữ cảnh liền mạch hơn. Breadcrumb gắn tên trang và tên mục vào mỗi chunk, nên chunk ở giữa trang vẫn khớp được truy vấn "PDF export". Tokenizer tách camelCase (`getAggregateInfo` → `get aggregate info`) giúp câu hỏi viết bằng lời khớp được với tên API (q22).

## 3. Agentic loop

| Câu | Số bước | Chuỗi hành động | Dừng vì |
|---|---|---|---|
| q05 | 1 | `answer` | sufficient=True |
| q20* | 2 | `search "GraphNexus.info()"` → `answer` | sufficient=True |
| q24 | 2 | `search` (+1 chunk) → cùng `search` (+0) | không có bằng chứng mới |

\* Không câu nào dùng `follow_links`. Judge 3B chỉ chọn `search`, 18/25 câu dừng vì lặp lại query.

So với flat, agentic tốn 2.7 lời gọi/câu thay vì 1.0, token in/out 2508/119 thay vì 1012/56, latency 8.45 s thay vì 3.55 s. Đổi lại accuracy tăng 8 điểm (54% so với 46%).

## 4. Compiled wiki

- `_lint.md` không có dòng `CONFLICT:` nào, model 3B không phát hiện được. Kiểm tra tay thì thấy mâu thuẫn có thật:
  - `features-pdf-export` viết *"None. The PDF writer is built into Nexus…"*.
  - `about-security` viết *"Using PDF chart export requires importing PDFKit…"*, và `third-party-libraries` cùng `installing-upgrading` cũng nói như vậy.
- Chi phí index: 121 lời gọi, 147 854 token vào / 20 033 token ra.

## 5. Knowledge graph

631 node, 2 099 cạnh.

| Lớp | Quan hệ (số lượng) | Tổng |
|---|---|---|
| deterministic | MENTIONS 434, LINKS_TO 347, MEMBER_OF 256, IN_SECTION 110, NEXT 95 | 1 242 |
| derived | MENTIONED_IN 334, RELATED 220 | 554 |
| llm | PART_OF 127, REQUIRES 104, CONFIGURED_BY 30, DEFAULT_IS 21, khác 21 | 303 |

- Triple bị loại (trên 600 triple thô): 1.2% sai ontology, 48.2% sai evidence.
- 3 triple hữu ích:
  - `Nexus -[REQUIRES]-> PDF chart export` (about-security) và `Chart.export -[REQUIRES]-> Nexus` (pdf-export, "writer built in"). Hai triple này đưa cả hai phía mâu thuẫn của q11 vào ngữ cảnh.
  - `chart.export -[DEFAULT_IS]-> 'chart'`.
- Triple sai lọt lưới: `JPGs -[REQUIRES]-> SVGs`, evidence *"use PNGs or JPGs"*. Nó lọt vì `evidence_ok` chỉ kiểm câu trích có thật trên trang, không kiểm câu đó có đỡ quan hệ hay không.

## 6. GraphRAG

- **q11:** seed gồm `pdf export`, `export`, `nexus` và 3 trang BM25. Subgraph có 102 node và 38 trang. Trang `pdf-export` không vào phần passage, nhưng phía "built-in" của nó vẫn vào qua graph fact, nhờ vậy graph được 0.5. Top-6 của flat có đủ 3 gold page nhưng câu trả lời không nêu mâu thuẫn, nên được 0.0.
- **Bỏ hub cut-off:** subgraph tăng lên 233 node và 90/110 trang, vì node hub `Nexus` kéo theo trang lạc đề (`examples-paymentsinvestigation`). Không chạy lại LLM cho cấu hình này.

## 7. Benchmark

| system | accuracy | gold-page recall | latency (s) | LLM calls | tokens in / out | cost / q (USD) | errors |
|---|---|---|---|---|---|---|---|
| closed_book | 22% | 0% | 7.05 | 1.0 | 52 / 63 | 0.0000 | 0 |
| flat | 46% | 93% | 3.55 | 1.0 | 1012 / 56 | 0.0000 | 0 |
| agentic | 54% | 96% | 8.45 | 2.7 | 2508 / 119 | 0.0000 | 0 |
| wiki | 22% | 9% | 3.11 | 1.0 | 1196 / 22 | 0.0000 | 0 |
| graph | 44% | 72% | 4.28 | 1.0 | 2630 / 46 | 0.0000 | 0 |
| hybrid | 38% | 92% | 3.32 | 1.0 | 2777 / 51 | 0.0000 | 0 |

1. **Thắng theo loại câu:**
   - single_hop: agentic 58% (search lần hai cứu được q13, q16).
   - aggregation: agentic 50% (q21).
   - conflict: agentic, graph và hybrid cùng 50%, flat 0% (q11).
   - cross_component: flat, graph và hybrid hoà 33%, nhưng mỗi bên đúng câu khác nhau. Graph đúng q10 vì 3D view và map mode được nối bằng cạnh. Flat đúng q14.
   - Nhóm bonus (multi_hop + cross_component + conflict): graph 37.5%, flat 31.2%, chỉ hơn 6.3 điểm, không đạt ngưỡng 15.
2. **Recall và accuracy:** flat có recall 93% nhưng accuracy chỉ 46%. Ở q06, q10 và q11, gold page đã nằm trong top-6 mà vẫn bị chấm 0. Model 3B có đủ trang nhưng không ghép được thông tin.
3. **Hoà vốn:** `N* = chi phí index / phần tiết kiệm mỗi câu`, tính theo token có trọng số `in + 4×out`.
   - Wiki và graph đều tốn nhiều token mỗi câu hơn flat, nên không bao giờ hoà vốn với flat.
   - So với agentic: wiki hoà vốn sau khoảng 134 câu, graph sau khoảng 1 520 câu, nhưng cả hai đều có accuracy thấp hơn agentic.
4. **Kiểm tra tay 5 câu (flat):** đồng ý với judge 2/5 (q24, q11). Ở q03, q04 và q22, câu trả lời đúng đủ nhưng judge chỉ cho 0.5, lý do judge đưa ra còn tự mâu thuẫn. Judge dùng chung model 3B với generator nên chấm thấp có hệ thống và nén khoảng cách giữa các hệ thống.

**Giới hạn:** chỉ 25 câu, mỗi loại 1–4 câu. Chỉ chạy một lần. Judge cùng model với generator. Giá token để 0 vì chạy model local.

## 8. Khuyến nghị

> *"Với một bộ tài liệu SDK thật của công ty, tôi sẽ chọn **flat BM25 + vòng agentic** vì nó có accuracy (54%) và recall (96%) cao nhất mà không tốn chi phí index."*

Wiki (22%) và graph (44%) tốn 150–260 nghìn token để index nhưng không vượt được flat. Graph chỉ có ích ở câu cross_component hoặc conflict (q10, q11), nên tôi chỉ bật graph cho các câu này qua router. Với model lớn hơn cần chạy lại benchmark, vì phần lớn lỗi ở đây do model 3B, không phải do retrieval.
    