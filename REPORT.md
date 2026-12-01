# Báo cáo Lab Day 17 — Agent Knowledge Base

**Họ tên:** Dương Minh Tân · **MSSV:** 2A202603464 · **Provider / model:** `LLM_PROVIDER=openai` (endpoint OpenAI-compatible chạy local), `MODEL_STRONG=qwen2.5:3b`, `MODEL_FAST=qwen2.5:3b`

## 0. Đọc repo (mục 0.1)

1. **Công bằng:** mọi hệ thống dùng chung `generate()` và cùng `MODEL_STRONG`, cùng judge; mọi lời gọi đi qua `kb/llm.py` nên token/latency được đếm một chỗ. Cache hit vẫn trả lại latency gốc (`sec`), nên chạy lại không làm hệ thống nào "nhanh hơn" giả. Token của thread song song nằm trong `Usage` thread-local (`threading.local`), sau đó được `_merge` vào `Usage` của thread cha dưới `_lock`, nên không mất và không đếm trùng.
2. **Metadata trang** (front-matter): `url, title, section, prev, next, links, symbols`. `prev/next` → cạnh `NEXT` (Part 5); `links` → `tool_follow_links` (Part 3) và cạnh `LINKS_TO` (Part 5); `symbols` → node `Symbol`, cạnh `MENTIONS`/`MEMBER_OF` (Part 5) và seed của GraphRAG (Part 6); `section` → breadcrumb chunk (Part 2) và `IN_SECTION`.
3. **Loại câu** (25): single_hop 13, multi_hop 4, cross_component 3, aggregation 2, unanswerable 2, conflict 1. Dự đoán flat thua ở `conflict` (chọn một phía), `cross_component` và `aggregation` (thông tin rải nhiều trang). Đối chiếu ở mục 7: đúng với conflict (flat 0%) và aggregation (flat 0%), sai với cross_component (flat 33%, ngang graph).

## 1. Khám phá corpus

| Section | Số trang |
|---|---|
| timeline-js | 24 |
| timeline-react | 21 |
| examples | 13 |
| features | 12 |
| installing | 10 |
| basics | 8 |
| best-practices | 7 |
| integrations | 6 |
| about | 5 |
| graph-nexus | 3 |
| site | 1 |
| **Tổng** | **110** |

Dài nhất: `graph-nexus-timeline-js-api` (41 246 ký tự) / ngắn nhất: `examples-teammessages` (105 ký tự) · Số cặp gần trùng: 16 · Top symbol: `Chart.load` (12), `Chart.layout` (10), `Chart.foreground` (8), `Chart.expand`/`Chart.merge`/`Chart.options`/`Chart.setProperties`/`Graph.neighbours` (6).

Nhận xét: 45/110 trang là hai bản song song `timeline-js` và `timeline-react`, cộng 16 cặp gần trùng, nên top-k dễ bị lấp bởi bản sao và đẩy trang khác ra ngoài. Thông tin rải nhiều trang: chuyện PDF cần thư viện gì nằm ở ít nhất 4 trang (`features-pdf-export`, `about-security`, `integrations-third-party-libraries`, `installing-upgrading`) và các trang này mâu thuẫn nhau (q11). Độ dài lệch gần 400 lần nên chunk cố định cắt trang API dài ra rất nhiều mảnh, còn trang ngắn chỉ có một chunk.

## 2. Chunking, BM25, flat RAG

| Câu hỏi | Gold page | `fixed` top-6 có gold? | `heading` top-6 có gold? |
|---|---|---|---|
| q01 | integrations-webgl | ✓ | ✓ |
| q06 | features-self-links, features-graph-centrality | ✓ | ✓ |
| q10 | features-3d-view, basics-map-mode | ✓ | ✓ |
| q11 | features-pdf-export, about-security, integrations-third-party-libraries | ✓ | ✓ |
| q14 | timeline-react-migration, timeline-js-migration | ✓ | ✓ |
| q22 | features-aggregate-links | ✓ | ✓ |
| q23 | about-performance, basics-combos, basics-layout-basics | ✓ | ✓ |
| **Tổng 23 câu có gold** | | **23/23** | **23/23** |

Ở mức "gold page có trong top-6" hai cách chunk hoà nhau (23/23), vì corpus nhỏ và câu hỏi chứa từ khoá rõ. Khác biệt nằm ở chất lượng chunk chứ không ở recall: `heading` giữ nguyên một mục nên ngữ cảnh đưa cho generator liền mạch hơn.

**Breadcrumb** (`title > section > heading` gắn đầu chunk) đưa tên trang và tên mục vào từng chunk, nên một chunk giữa trang (vd. mục "Running PDF export") vẫn khớp được truy vấn "PDF export" dù thân chunk không lặp lại cụm đó. **Tokenizer tách camelCase** (`getAggregateInfo` → `get aggregate info`) cho phép câu hỏi viết bằng lời ("aggregate info", q22) khớp với tên API trong code, và ngược lại; không tách thì BM25 coi `getaggregateinfo` là một token hiếm, không khớp gì.

## 3. Agentic loop

| Câu | Số bước | Chuỗi hành động | Dừng vì |
|---|---|---|---|
| q05 (dừng ngay bước 1) | 1 | `answer` (sufficient=True) | judge nói đủ |
| q20 (không câu nào dùng `follow_links`, thay bằng câu có thêm hành động) | 2 | `search "GraphNexus.info()"` → `answer` (sufficient=True) | judge nói đủ sau khi search thêm |
| q24 (unanswerable) | 2 | `search "commercial Nexus license cost…"` (+1 chunk troubleshooting) → `search` lặp lại cùng query (+0) | hành động không thêm gì mới (kẹt) |

Trên cả 25 câu, judge 3B **không lần nào chọn `follow_links` hay `open_page`**, chỉ `search`; 18/25 câu dừng vì lặp lại query không thêm bằng chứng mới (vd. q02, q13, q24), chỉ q05 và q20 dừng vì sufficient=True, không câu nào chạm `max_steps=4`. Vì vậy câu "phải `follow_links`" không có trace thật để dẫn.

**Chi phí so với flat:** 2.7 vs 1.0 lời gọi LLM/câu (+1.7), 2508/119 vs 1012/56 token in/out (≈2.5× in, 2.1× out), latency 8.45 s vs 3.55 s. Đổi lại accuracy +8 điểm (54% vs 46%), recall 96% vs 93%.

## 4. Compiled wiki

- **Dòng `CONFLICT:`:** `_lint.md` tự động ra **0 dòng** (`conflict_lines: 0`), model 3B không phát hiện được. Kiểm tra tay trên trang gốc thấy mâu thuẫn có thật:
  - `graph-nexus-features-pdf-export`: *"None. The PDF writer is built into Nexus, so there is nothing extra to install, import or load with a script tag."*
  - `graph-nexus-about-security`: *"Using PDF chart export requires importing PDFKit and optionally SVG-to-PDFKit as third-party plugins."*
  - `graph-nexus-integrations-third-party-libraries`: *"PDF export uses PDFKit and can also use SVG-to-PDFKit."*
  - `graph-nexus-installing-upgrading`: bảng file ghi `pdfkit.standalone.js` là *"Required for PDF export"*.

  Một trang nói không cần gì, ba trang nói cần PDFKit. Đây chính là q11.
- **Chi phí index wiki** (`out/index_costs.json`): **121** lời gọi, **147 854** token vào / **20 033** token ra, 648 s LLM; 110 trang → 21 topic, 16 near-duplicate bị gộp.

## 5. Knowledge graph

Tổng: **631 node, 2 099 cạnh**. Node: Symbol 266, Feature 121, Page 110, Option 36, Library 25, Method 19, Event 13, Section 11, Object 11, Value 10, Component 7, Mode 2.

| Loại quan hệ | Số lượng | Lớp |
|---|---|---|
| MENTIONS | 434 | deterministic |
| LINKS_TO | 347 | deterministic |
| MEMBER_OF | 256 | deterministic |
| IN_SECTION | 110 | deterministic |
| NEXT | 95 | deterministic |
| MENTIONED_IN | 334 | derived |
| RELATED | 220 | derived |
| PART_OF / REQUIRES / CONFIGURED_BY / DEFAULT_IS | 127 / 104 / 30 / 21 | llm |
| REPLACED_BY / ALTERNATIVE_TO / IGNORES / INCOMPATIBLE_WITH | 8 / 7 / 5 / 1 | llm |
| **Theo lớp** | deterministic 1 242 · derived 554 · llm 303 | |

- **Tỉ lệ triple bị loại** (600 triple thô từ 110 lời gọi, tính lại từ cache): sai ontology **7 (1.2%)**, sai evidence **289 (48.2%)**; 9/110 câu trả lời không parse được JSON. Còn lại 303 triple từ 74/110 trang (36 trang không có triple nào).
- **3 triple hữu ích nhất:**
  1. `Nexus -[REQUIRES]-> PDF chart export` [about-security], evidence *"Using PDF chart export requires importing PDFKit…"*
  2. `Chart.export -[REQUIRES]-> Nexus` [features-pdf-export], evidence *"The PDF writer is built into Nexus…"*. Cùng với (1), hai triple này đưa **cả hai phía** của mâu thuẫn q11 vào ngữ cảnh GraphRAG.
  3. `chart.export -[DEFAULT_IS]-> 'chart'` [features-pdf-export], evidence *"'chart' (default): what is on screen"*: giá trị mặc định, đúng loại fact mà chunk dễ cắt mất.
- **Triple sai lọt lưới:** `(JPGs) -[REQUIRES]-> (SVGs)` [best-practices-image-formats], evidence *"for the most reliable cross-browser support, use PNGs or JPGs."* Lọt vì `evidence_ok` chỉ kiểm câu trích **có thật trên trang** (substring hoặc ≥70% từ), không kiểm câu đó **có nói đúng quan hệ** hay không. Tương tự `Access-Control-Allow-Origin header -[REPLACED_BY]-> GraphNexus.corsAdapter` có evidence nói về WebGL, không liên quan.

## 6. GraphRAG

- **q11:** seed = `ent:pdf export`, `ent:export`, `ent:nexus` + 3 trang BM25 (`third-party-libraries`, `about-security`, `basics-architecture`). Expand 2 hop (hub cut-off 40): **102 node, 259 cạnh, 38 trang**. Passage dùng: `cross-origin-images-cors`, `obfuscation-requirements`, `importing-graph-nexus`, `third-party-libraries`, `about-security`, `chart-export`. Trang `features-pdf-export` **không** vào passage, nhưng phía "built-in" của nó vẫn vào qua graph fact (triple 2 ở mục 5). Flat top-6 có đủ cả 3 gold page (`pdf-export` ở hạng 6) mà vẫn được 0.0 vì trích cả hai trang nhưng không nói chúng mâu thuẫn; graph và hybrid được 0.5.
- **Bỏ hub cut-off:** subgraph phình lên **233 node, 500 cạnh, 90/110 trang** (≈2.3×), hầu như cả corpus. Passage bị lẫn trang lạc đề (`examples-paymentsinvestigation`) vì node hub `Nexus` nối tới mọi thứ; fact list cũng đã bị các cạnh lặp `Graph Engine -[PART_OF]-> Nexus` chiếm chỗ ngay cả khi có cut-off. Không chạy lại LLM cho cấu hình này, nên chưa có điểm trả lời; kết luận chỉ dựa trên kích thước và độ nhiễu của ngữ cảnh.

## 7. Benchmark

25 câu · generator = judge = `qwen2.5:3b` · giá token = 0 (model local).

| system | accuracy | gold-page recall | latency (s) | LLM calls | tokens in / out | cost / q (USD) | errors |
|---|---|---|---|---|---|---|---|
| closed_book | 22% | 0% | 7.05 | 1.0 | 52 / 63 | 0.0000 | 0 |
| flat | 46% | 93% | 3.55 | 1.0 | 1012 / 56 | 0.0000 | 0 |
| agentic | 54% | 96% | 8.45 | 2.7 | 2508 / 119 | 0.0000 | 0 |
| wiki | 22% | 9% | 3.11 | 1.0 | 1196 / 22 | 0.0000 | 0 |
| graph | 44% | 72% | 4.28 | 1.0 | 2630 / 46 | 0.0000 | 0 |
| hybrid | 38% | 92% | 3.32 | 1.0 | 2777 / 51 | 0.0000 | 0 |

1. **Thắng theo loại câu:**
   - single_hop (n=13): agentic 58% > flat 54%. Search lần hai đôi khi kéo về đúng mục (q13, q16: 0.5 → 1.0).
   - aggregation (n=2): agentic 50%, nhờ q21 (1.0) khi search thêm "languages not supported by WebGL renderer" gom được danh sách; wiki 25% nhờ q07 (trang tổng hợp).
   - conflict (n=1): agentic, graph, hybrid đều 50%, flat 0%. Ở q11 graph đưa cả hai phía vào context (mục 6).
   - cross_component (n=3): flat, graph, hybrid hoà 33%, nhưng do câu khác nhau. Graph thắng q10 (1.0 so với flat 0.0) vì trang 3D view và map mode được nối qua cạnh trong graph. Flat thắng q14 (0.5 so với graph 0.0).
   - multi_hop (n=4): agentic và **closed_book** cùng 50%. Closed-book ngang hàng cho thấy judge chấm 0.5 khá dễ dãi.
   - unanswerable: mọi hệ thống có retrieval đều 100%.
   - Nhóm bonus multi_hop + cross_component + conflict: graph = hybrid = agentic = 37.5%, flat 31.2%, chênh +6.3 điểm, **không đạt ngưỡng 15 điểm** của bonus.
2. **Recall không giải thích hết accuracy.** Flat recall 93% nhưng accuracy chỉ 46%. Các câu có gold trong top-6 mà vẫn 0.0: q06, q10, q11. Model 3B có đủ trang nhưng không ghép được hai trang, hoặc không nêu mâu thuẫn. Chiều ngược lại, wiki recall 9% vẫn được 22%, do wiki trích slug wiki chứ không trích trang gốc nên recall bị đếm thấp, và hai câu unanswerable vẫn được 1.0. Ngoài ra judge ồn (xem câu 4) nên một phần khoảng cách là do chấm.
3. **Điểm hoà vốn.** Công thức: `N* = chi phí index / (chi phí/câu của hệ thống so sánh − chi phí/câu của wiki hoặc graph)`. Vì giá thật bằng 0, tính theo token có trọng số `in + 4×out` (output đắt gấp khoảng 4 lần input).
   - Wiki: index tốn 227 986. Mỗi câu wiki tốn 1 284, flat 1 236, nên so với flat wiki đắt hơn mỗi câu và **không bao giờ hoà vốn**. So với agentic (2 984/câu) thì hoà vốn sau **≈134 câu**, nhưng accuracy wiki thấp hơn 32 điểm nên không đáng.
   - Graph: index tốn 258 586, mỗi câu 2 814 > flat nên **không hoà vốn với flat**. So với agentic chỉ tiết kiệm 170/câu, hoà vốn sau **≈1 520 câu**, mà accuracy lại thấp hơn 10 điểm.
4. **Kiểm tra tay 5 câu (flat): đồng ý với judge 2/5.**
   - q24 (1.0, bỏ qua đúng) và q11 (0.0, không nêu mâu thuẫn): đồng ý.
   - q04 ("lens"/"grid"), q03 ("organic", "force-directed") và q22 (đủ cả 3 trường hợp, node trả về null): câu trả lời đúng và đủ, tôi chấm 1.0, judge cho 0.5 với lý do tự mâu thuẫn. Ví dụ ở q03 judge nói "incorrectly states it is force-directed" trong khi đáp án mẫu chính là force-directed.
   - Thiên lệch: judge cùng model 3B với generator nên vừa ưu ái văn phong của chính nó, vừa không đủ năng lực đọc đáp án. Ở đây judge **chấm thấp có hệ thống** (dồn về 0.5), nên accuracy tuyệt đối của mọi hệ thống bị kéo xuống, khoảng cách giữa các hệ thống bị nén lại.

**Giới hạn:** chỉ 25 câu và mỗi loại có 1–4 câu (conflict chỉ có 1 câu), nên một câu đổi điểm là đủ làm tỉ lệ của loại đó dao động 25–100 điểm. Chỉ chạy một lần, có cache nên không đo được phương sai. Generator và judge là cùng một model 3B, và mức đồng ý với judge chỉ 2/5. Giá token là placeholder 0 (model local), nên hoà vốn tính theo token có trọng số giả định chứ không phải USD thật.

## 8. Khuyến nghị

> *"Với một bộ tài liệu SDK thật của công ty, tôi sẽ chọn **flat BM25 (heading chunk + breadcrumb + tách camelCase) có thêm vòng agentic** vì nó có accuracy cao nhất (54%) và recall cao nhất (96%) mà không tốn chi phí index."*

Flat một mình đã đạt 46% với 1 lời gọi/câu. Agentic thêm 8 điểm với giá ~2.4× token, và nếu đổi sang một judge mạnh hơn biết dùng `follow_links` thì còn có thể tốt hơn. Wiki (22%) và graph (44%) tốn 150–260 nghìn token để index mà không vượt flat; graph chỉ đáng thêm ở câu nối hai component (q10) và câu mâu thuẫn (q11). Tôi sẽ để graph làm nguồn bổ sung, chỉ bật cho các câu được router phân loại là cross_component hoặc conflict. Với model generator và judge lớn hơn, cần chạy lại benchmark, vì phần lớn thất bại ở đây là do model 3B không ghép được thông tin, không phải do retrieval.
