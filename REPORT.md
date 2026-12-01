# Báo cáo Lab Day 17 — Agent Knowledge Base

**Họ tên:** Cao Trung Hiếu · **MSSV:** 2A202603993 · **Provider / model:** `LLM_PROVIDER=openai` (endpoint tương thích OpenAI của Gemini), `MODEL_STRONG=gemini-3.8-flash`, `MODEL_FAST=gemini-3.5-flash-lite`
## 0. Đọc repo (mục 0.1)

1. **Công bằng:** mọi hệ thống gọi cùng `llm.chat()`, cùng model/`max_tokens`/`ANSWER_SYSTEM`; chỉ khác ngữ cảnh. Token của các thread song song được **cộng vào bộ đếm của thread cha** trong `llm.imap` (`_merge`, có lock). Cache hit cộng lại latency gốc nên chạy lại cho số so sánh được.
2. **Metadata trang:** `url, title, section, prev, next, links, symbols`. `prev/next` → cạnh `NEXT`; `links` → `LINKS_TO` và tool `follow_links`; `symbols` → cạnh `MENTIONS`/`MEMBER_OF` (không cần LLM).
3. **Loại câu:** single_hop 13, multi_hop 4, cross_component 3, aggregation 2, unanswerable 2, conflict 1. Dự đoán flat thua ở `conflict`, `multi_hop`, `cross_component`, `aggregation` (đối chiếu ở mục 7).

## 1. Khám phá corpus

| Section | Số trang | | Section | Số trang |
|---|---|---|---|---|
| timeline-js | 24 | | installing | 10 |
| timeline-react | 21 | | basics | 8 |
| examples | 13 | | best-practices | 7 |
| features | 12 | | integrations / about / graph-nexus / site | 6 / 5 / 3 / 1 |

Dài nhất: `graph-nexus-timeline-js-api` (41.2K ký tự), `timeline-react-api` (34.8K), `graph-nexus-api` (19.0K). Ngắn nhất: `examples-teammessages` (105), `examples-projecttimeline` (119). Cặp gần trùng (Jaccard shingle-5 ≥ 0.5, khác section): **16**, gần như toàn `timeline-react-*` ↔ `timeline-js-*`. Top symbol: `Chart.load` (12 trang), `Chart.layout` (10), `Chart.foreground` (8).

Nhận xét: 45/110 trang thuộc hai bộ Timeline gần như song song nên top-k dễ bị bản sao chiếm chỗ; nhiều câu cần ≥ 2 trang (q06, q09, q10, q14, q17, q18, q23); có trang mâu thuẫn nhau (PDF: q11); symbol như `Chart.load` rải 12 trang nên khớp từ khoá không cho biết trang "chính chủ".

## 2. Chunking, BM25, flat RAG

BM25 only, top-6, 23 câu có gold page:

| Câu | Gold page | `fixed` có gold (tỉ lệ) | `heading` có gold (tỉ lệ) |
|---|---|---|---|
| q11 | pdf-export, security, third-party (3) | 0.67 | **1.00** |
| q09 | map-mode, combos (2) | 0.50 | 0.50 |
| q10 | 3d-view, map-mode (2) | 0.50 | 0.50 |
| q18 | deprecation-process, upgrading (2) | 0.50 | 0.50 |
| q01 | webgl (1) | 1.00 | 1.00 |
| q06 | self-links, centrality (2) | 1.00 | 1.00 |

Tổng: recall trung bình `fixed` 0.920 (19/23 câu đủ gold) vs `heading` 0.935 (20/23). Hai chiến lược gần ngang nhau; khác biệt đến từ một câu (q11), nên chưa đủ để kết luận mạnh. Breadcrumb (`Title > H2 > H3`) đưa tên trang/mục vào chính văn bản chunk nên đoạn ngắn kiểu "None." vẫn mang từ khoá; tokenizer tách `camelCase`/`dotted.names` (`setMapMode` → `set map mode`) để câu hỏi tự nhiên khớp tên API. Chưa thử embedding.

## 3. Agentic loop

| Câu | Số bước | Chuỗi hành động | Dừng vì |
|---|---|---|---|
| q01 | 1 | `answer()` | judge: đủ ngữ cảnh ngay |
| q07 | 3 | `search(centrality directed undirected)` → `open_page(…graph-centrality)` → `answer()` | judge: đủ |
| q24 | 3 | `search(pricing…)` ×3 (3 query khác nhau) | không thêm bằng chứng mới; `sufficient=False` → generator từ chối |

q25: 1 bước `search(Svelte)`, không thêm bằng chứng, từ chối. **Không câu nào trong 25 câu dùng `follow_links`**, nên mình không có trace "phải follow_links" để dẫn (22/25 câu dừng ở bước 1, trung bình 1,2 bước).

Chi phí so với flat: **2,2 lời gọi/câu vs 1,0**; 2156 vs 1123 token/câu (+92%); +0,0003 USD/câu (+28%). Đổi lại accuracy 96% vs 94%.

## 4. Compiled wiki

- Chi phí index (`out/index_costs.json`): **132 lời gọi** (110 fast + 22 strong), 184 665 token vào / 45 593 ra, **0,2249 USD**; 22 chủ đề, 16 bản sao bị gộp.
- `data/wiki/_lint.md` có 12 mục (`conflict_lines: 12`; 11 mục chứa chữ `CONFLICT`). Dòng PDF, trích nguyên văn: *"CONFLICT: PDF export has no external dependencies and requires nothing extra to install [graph-nexus-features-pdf-export] vs Using PDF chart export requires importing PDFKit and optionally SVG-to-PDFKit plugins [graph-nexus-about-security] vs PDF export optionally uses PDFKit and can also use SVG-to-PDFKit [graph-nexus-integrations-third-party-libraries]"*.
- **Kiểm chứng trên trang gốc:** `pdf-export.md:20` "None. The PDF writer is built into Nexus…"; `about-security.md:27` "Using PDF chart export requires importing PDFKit…"; `third-party-libraries.md:25` "PDF export uses PDFKit…" → mâu thuẫn **thật**. Thật nữa: "Core library never defines global variables" (`basics-architecture.md:26`) vs "UMD module also sets a `GraphNexus` global" (`installing-importing.md:32`); alpha/beta support (`about-alpha-beta:20,42` vs `timeline-js-alpha-beta:18`). **Không phải mâu thuẫn:** dòng troubleshooting "v7.0 promisified, callbacks deprecated vs methods accept trailing callback" — trang gốc ghi callback chỉ deprecated nhưng vẫn dùng được (`asynchronous-javascript.md:164-168`); dòng data-loading không phải `CONFLICT:` mà chỉ là hai option khác nhau (`merge` vs `expand`).

## 5. Knowledge graph

729 node / 2996 cạnh. Node: Page 110, Section 11, Symbol 266, Object 11, Option 112, Feature 66, Method 40, Library 30, Value 29, Event 28, Component 18, Mode 8. Cạnh theo lớp: deterministic 1242 (MENTIONS 434, LINKS_TO 347, MEMBER_OF 256, IN_SECTION 110, NEXT 95), llm 536 (CONFIGURED_BY 201, PART_OF 128, REQUIRES 66, DEFAULT_IS 52, ALTERNATIVE_TO 30, IGNORES 21, INCOMPATIBLE_WITH 20, REPLACED_BY 18), derived 1218 (MENTIONED_IN 690, RELATED 528). Chi phí: 110 lời gọi strong, 123 375 token vào / 42 641 ra, 0,2524 USD.

- **Tỉ lệ triple bị loại:** 536 triple thấy / 536 giữ → **0% sai ontology, 0% sai evidence** trong lần này (tính lại từ cache). Nghĩa là bộ lọc không loại gì: Gemini luôn dùng đúng 8 quan hệ và trích dẫn có thật; bộ lọc chỉ bắt được lỗi cấu trúc, không bắt lỗi ngữ nghĩa.
- **3 triple hữu ích:** `PDF chart export -REQUIRES-> PDFKit` [about-security]; `chart.layout -DEFAULT_IS-> Organic` [layout-basics]; `bind -REPLACED_BY-> on` [events-basics].
- **1 triple sai lọt lưới:** `GraphNexus.setSize -INCOMPATIBLE_WITH-> container` [best-practices-resizing-components], evidence *"If you haven't set the container, Nexus components have to do internal calculations…"*. Câu có thật trên trang nên `evidence_ok` cho qua, nhưng quan hệ bị đảo nghĩa (câu nói thiếu container thì phải tính toán thêm, không nói `setSize` xung khắc với container).

## 6. GraphRAG

- **q11:** seed gồm 4 thực thể (`pdf export`, `library`, `export`, `nexus`, hai cái sau khá chung chung) và 3 trang BM25. Subgraph (hub cut-off = 40): **114 node / 277 cạnh**, đủ 3/3 trang gold (`pdf-export`, `about-security`, `third-party-libraries`) cùng nhiều trang nhiễu (`chart-export`, `graph-nexus`, `timeline-react-export`, `map-mode`…). Top-6 của flat: third-party, security, architecture, graph-nexus, chart-export, pdf-export, cũng 3/3.
- **Bỏ hub cut-off:** **269 node / 662 cạnh** (gấp ~2,4 lần), vẫn 3/3 gold; context chỉ 2647 vs 2620 token vì `MAX_FACTS`/`MAX_PAGES` cắt phía sau. Tức cut-off không đổi chất lượng ở q11 mà giảm chi phí duyệt đồ thị; chưa đo ảnh hưởng lên câu khác.
- Kết quả trả lời q11: graph/hybrid vẫn chọn một phía (0,5) dù đủ gold page: có đủ bằng chứng chưa đủ để nêu mâu thuẫn.

## 7. Benchmark

| system | accuracy | gold-page recall | latency (s) | LLM calls | tokens in / out | cost / q (USD) | errors |
|---|---|---|---|---|---|---|---|
| closed_book | 42% | 0% | 20.64 | 1.0 | 41 / 117 | 0.0005 | 0 |
| flat | 94% | 93% | 13.52 | 1.0 | 1051 / 72 | 0.0011 | 0 |
| agentic | **96%** | 92% | 14.60 | 2.2 | 2047 / 109 | 0.0014 | 0 |
| wiki | 68% | 96% | 14.50 | 1.0 | 2230 / 59 | 0.0019 | 0 |
| graph | 78% | 85% | 8.16 | 1.0 | 3063 / 63 | 0.0025 | 0 |
| hybrid | 92% | **98%** | 10.59 | 1.0 | 3193 / 71 | 0.0027 | 0 |

Giá: strong 0.75 / 3.75, fast 0.30 / 2.50 USD/1M token (đúng đến 31/12/2026, sang 2027 strong lên 1.50 / 7.50).

Theo loại câu (accuracy): single_hop (13): flat/agentic 100%, wiki 65%; multi_hop (4): flat/agentic/hybrid 88%, graph 50%; cross_component (3): flat/agentic/hybrid 100%, wiki 33%; aggregation (2): agentic/wiki 100%, còn lại 75%; conflict (1): **wiki 100%**, các hệ thống khác 50%; unanswerable (2): mọi hệ thống có retrieval 100%, closed_book 0%.

1. **Hệ thống thắng theo loại:** agentic (hoặc flat) thắng single/multi_hop và cross_component; **wiki thắng riêng q11** (conflict) vì bài `export` đã biên dịch sẵn dòng CONFLICT nên câu trả lời nêu mâu thuẫn, trong khi flat/agentic/graph/hybrid cùng chọn "PDFKit bắt buộc" (0,5). Agentic thắng aggregation q07: flat quên `betweenness` (0,5), agentic gọi thêm `open_page` và liệt kê đủ (1,0). Dự đoán "flat thua ở multi_hop/cross_component" **không đúng** ở corpus này (flat 88% / 100%).
2. **Recall có giải thích accuracy?** Một phần. Recall cao nhưng vẫn sai: flat q07, q11; graph/hybrid q03, q07, q11; **wiki recall 96% nhưng sai 9 câu** (q04, q08, q09, q14, q15, q16, q18, q19, q22): wiki nén facts nên mất chi tiết dù trích đúng trang. Ngược lại graph q14 recall 0.0 và từ chối ("The documentation does not cover this") dù tài liệu có câu trả lời.
3. **Điểm hoà vốn:** wiki tốn 0,0019 USD/câu và graph 0,0025 vs flat 0,0011; wiki và graph **đắt hơn flat ở cả chi phí lẫn token mỗi câu** (2290 / 3126 vs 1123 token), nên không có khoản tiết kiệm nào để bù chi phí index (0,2249 và 0,2524 USD): **không bao giờ hoà vốn** trong thiết lập này. Hoà vốn chỉ xảy ra nếu ngữ cảnh lúc hỏi rẻ hơn flat, điều không đúng ở đây.
4. **Kiểm tra tay 5 câu:**

| Câu | Hệ thống | Judge | Kiểm tay | Lý do |
|---|---|---|---|---|
| q11 | flat | 0.5 | 0.5 | chọn một phía (PDFKit), không nêu mâu thuẫn |
| q14 | graph | 0.0 | 0.0 | từ chối dù trang `timeline-react-migration` có đáp án |
| q07 | flat | 0.5 | 0.5 | thiếu betweenness |
| q18 | flat | 0.5 | 0.5 | thiếu "major roughly once a year" |
| q24 | closed_book | 0.0 | 0.0 | suy đoán về sản phẩm khác thay vì từ chối |

   Đồng ý với judge **5/5**. Hạn chế: 5 câu do mình chọn (có chủ đích gồm nhiều loại, nhiều câu không đạt điểm tối đa), nên tỉ lệ đồng ý không đại diện toàn bộ. Judge cùng model với generator (`gemini-3.8-flash`): có nguy cơ tự ưu tiên câu trả lời của chính nó và ưu tiên câu dài; với 5 câu trên chưa thấy dấu hiệu lệch, nhưng chưa kiểm tra có hệ thống.
5. **Khoảng tin cậy 95% (bootstrap, 25 câu, 1000 lần, seed 0):** agentic − flat **+2,0 điểm [0,0; +6,0]** (chạm 0, chưa đủ bằng chứng); hybrid − flat −2,0 [−6,0; 0,0] (chạm 0); **graph − flat −16,0 [−30; −4] (loại 0)**; **wiki − flat −26,0 [−46; −8] (loại 0)**; flat − closed_book +52,0 [+34; +70]. Nghĩa là: flat/agentic/hybrid chưa phân biệt được; graph và wiki thua flat rõ ràng; retrieval hơn hẳn không retrieval.

Bonus +5 (graph/hybrid hơn flat ≥15 điểm trên multi_hop + cross_component + conflict, n=8): **không đạt** (flat 87,5%; hybrid 87,5%; graph 56,2%). Chưa làm global summaries.

Giới hạn: 25 câu, một lần chạy; Gemini không cho đặt temperature nên chạy lại có thể khác; judge cùng model; latency là max(thời gian thực, LLM time ghi trong cache) nên nhiễu (closed_book 20,6 s dù chỉ 1 lời gọi ngắn); giá strong là giá ưu đãi đến hết 2026; `gold-page recall` của wiki tính theo slug được trích dẫn trong bài, thiên rộng.

## 8. Khuyến nghị

> *"Với một bộ tài liệu SDK thật của công ty, tôi sẽ chọn **flat RAG (heading chunks + BM25)**, và thêm vòng agentic (sufficient-context) nếu câu hỏi cần tổng hợp nhiều chỗ, vì ở 25 câu này flat đạt 94% với 0,0011 USD/câu còn agentic 96% với +28% chi phí, trong khi graph (78%) và wiki (68%) vừa kém hơn vừa đắt hơn mỗi câu và không hoà vốn chi phí index."*

Wiki chỉ đáng giữ như một lớp phụ cho các câu "có mâu thuẫn không?" (q11), nơi nó là hệ thống duy nhất nêu đúng cả hai phía; để dùng trên toàn bộ câu hỏi thì cần cải thiện việc nén facts. Kết luận dựa trên một corpus nhỏ (110 trang) có nhiều từ khoá API rõ ràng, tức là kiểu corpus BM25 làm tốt; trên corpus lớn hoặc câu hỏi mơ hồ hơn, kết quả có thể khác.
