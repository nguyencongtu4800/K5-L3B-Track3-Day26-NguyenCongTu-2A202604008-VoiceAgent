# Voice Agent Architecture Record

Team cập nhật tài liệu này cùng source. Ghi quyết định kiểm chứng được (số liệu, file, lệnh),
không ghi API key. `voice-agent submission-check` fail nếu còn chữ `TODO`.

> 👀 Xem bài mẫu đã điền đầy đủ, có sơ đồ và biểu đồ: [`ARCHITECTURE.example.md`](docs/examples/ARCHITECTURE.example.md)

## 1. System overview

Mô tả luồng từ âm thanh người dùng đến âm thanh trả lời, gồm transport, VAD, STT, LLM, tool,
TTS và nơi ghi transcript. Sửa sơ đồ nếu bạn thay đổi pipeline.

```text
Mic ─► WebRTC (SmallWebRTC, localhost:7860/client)
        │
        ▼
   Silero VAD + smart-turn ─► STT Deepgram nova-3 ─► LLM gpt-4.1-mini (OpenRouter)
   (chốt lượt nói)                                     │        ▲
                                                       │        │ found / results
                                                       ▼        │
                                              search_knowledge ─► knowledge/faq.md (26 mục)
                                                       │
Loa ◄── WebRTC ◄── TTS Cartesia (voice tiếng Việt) ◄───┘
                         │
                         └─► assistant aggregator ─► logs/transcript-<session>.jsonl
```

Pipeline trong `src/voice_agent/bot.py`: `transport.input → STT → user aggregator (VAD) → LLM →
TTS → transport.output → assistant aggregator`. User aggregator và assistant aggregator ghi
từng lượt (chữ) vào `logs/transcript-<session>.jsonl`; không ghi âm thanh.

**Domain:** Quy chế đào tạo của Đại học Bách khoa Hà Nội (bản 2025, áp dụng từ học kỳ 1 năm học
2025-2026). **Người dùng mục tiêu:** sinh viên chương trình cử nhân hệ chính quy muốn hỏi nhanh
bằng giọng nói về quy định học vụ. **Phạm vi:** thời gian học, tín chỉ, cách tính điểm, điểm liệt,
hoãn thi, phúc khảo, đăng ký học phần, rút môn, học phí, xếp loại, cảnh báo học tập, buộc thôi
học, nghỉ tạm thời, chuyển ngành, song bằng, đồ án và điều kiện tốt nghiệp. **Ngoài phạm vi:**
học bổng, ký túc xá, tuyển sinh, chương trình kỹ sư/thạc sĩ/tiến sĩ và mọi chủ đề không có trong
`knowledge/faq.md` — agent từ chối.

## 2. Thành phần và cấu hình chốt

| Thành phần | Provider / model | Tham số chính | Lý do chọn |
| --- | --- | --- | --- |
| STT | Deepgram `nova-3` | `language=vi` | Chỉ có key OpenRouter nên không dùng được STT của OpenAI; Deepgram có credit miễn phí và nhận tiếng Việt. TTFB ~0.5 s. Điểm yếu: nghe sai từ tiếng Anh và vài từ ("học bổng" → "học bấm") |
| LLM | `openai/gpt-4.1-mini` qua OpenRouter (`LLM_BASE_URL=https://openrouter.ai/api/v1`) | temperature 0.3, max tokens 300 | Hỗ trợ function calling, gọi `search_knowledge` 5/5 câu trong CP4. `gpt-4.1-nano` nhanh hơn nhưng bỏ qua tool và bịa (mục 4) |
| TTS | Cartesia (model mặc định của Pipecat) | voice "Linh - Soft Presence" `935a9060-…`, `language=vi` | Có sẵn 13 voice tiếng Việt; TTFB ~0.2 s, nhanh nhất trong pipeline |
| VAD / turn-taking | Silero VAD + smart-turn của Pipecat | `VAD_STOP_SECS=0.2`, `VAD_CONFIDENCE=0.8`, `ALLOW_INTERRUPTIONS=true` | Cấu hình 2 ở mục 4: không cắt lời khi người dùng ngừng ~1 s, latency như baseline |
| Knowledge base | `knowledge/faq.md`, 26 mục, viết lại từ Quy chế đào tạo ĐHBK Hà Nội 2025 (Điều 2–19) | `KB_TOP_K=3`, `KB_MIN_SCORE=0.2` | Top 3 đủ cho câu hỏi chạm hai mục gần nhau; ngưỡng 0.2 giữ retrieval 94% (29/31) và cả 5 câu ngoài phạm vi điểm 0. Rủi ro: CP4 có câu ngoài phạm vi đạt 0.23 (xem mục 3) |

## 3. Grounding và an toàn

- **System prompt** (`src/voice_agent/prompts.py`) bắt buộc: trả lời bằng tiếng Việt; không
  markdown, emoji, bảng; tối đa 3 câu ngắn; với mọi câu hỏi kiến thức **phải gọi
  `search_knowledge` trước** và chỉ dùng thông tin tool trả về; câu chào hỏi, cảm ơn thì không cần
  tool; không nghe rõ thì hỏi lại một câu ngắn. Persona (`AGENT_PERSONA` trong `.env`) chỉ đặt
  giọng điệu cán bộ phòng đào tạo, không chứa kiến thức.
- **Tool** (`src/voice_agent/tools.py`): `search_knowledge(query)` tìm từ khoá có IDF, bỏ dấu
  (`knowledge.py`), trả `found`, `query` và tối đa `KB_TOP_K` mục kèm điểm. Mục dưới
  `KB_MIN_SCORE` bị loại.
  Mô tả tham số `query` yêu cầu chỉ giữ từ khoá, không thêm tên trường — sửa sau khi CP5 phát
  hiện LLM gắn "đại học bách khoa hà nội" làm retrieval từ chối sai (`docs/EVALUATION.md` mục 4).
- **`found=false`**: prompt yêu cầu nói "Xin lỗi, mình chưa có thông tin này trong tài liệu." và
  gợi ý hỏi chủ đề khác. Tool trả `results` rỗng nên LLM không có dữ liệu để dựa vào.
- **Tránh trả lời ngoài tài liệu**: temperature 0.3; chọn model gọi tool ổn định (`gpt-4.1-mini`
  thay vì `nano`, mục 4); bộ eval có 5 câu ngoài phạm vi gần domain (học bổng, ký túc xá, điểm
  chuẩn…) đều được điểm 0.
- **Rủi ro còn lại (quan sát thật)**: (1) retrieval từ khoá có thể khớp nhầm khi câu ngoài phạm vi
  trùng từ — CP4 cấu hình 2 câu học bổng khớp 0.23, chỉ nhờ LLM mới từ chối đúng; (2) LLM đôi khi
  thêm lời khuyên chung không có trong tài liệu ("giữ giấy tờ chứng minh"). Hướng giảm: tăng
  `KB_MIN_SCORE` lên ~0.3 sau khi kiểm tra lại `voice-agent eval`.
- **Log**: transcript chỉ ghi chữ của từng lượt (`ts`, `session`, `role`, `text`, cờ
  `interrupted`), không ghi âm thanh, không ghi API key; log terminal in key ở dạng che
  (chỉ hiện vài ký tự đầu và cuối). Thư mục `logs/` và `.env` nằm trong `.gitignore`; chỉ đưa trích đoạn transcript
  vào `docs/EVALUATION.md`.

## 4. Thí nghiệm tuning

Đo ngày 2026-12-12, mỗi cấu hình một phiên nói thật qua `localhost:7860/client`, đeo tai nghe,
cùng phòng. Mỗi lần chỉ đổi **một** tham số so với baseline. Baseline là cấu hình chạy được với
key OpenRouter (khác `.env.example` ở provider STT/TTS): LLM `openai/gpt-4.1-mini` qua OpenRouter,
temperature 0.3, max tokens 300; STT Deepgram `nova-3`; TTS Cartesia (voice tiếng Việt "Linh");
`VAD_STOP_SECS=0.2`, `VAD_CONFIDENCE=0.7`, `ALLOW_INTERRUPTIONS=true`; `KB_TOP_K=3`,
`KB_MIN_SCORE=0.2`.

Cùng 5 câu cho mọi cấu hình (câu 2 cố ý ngừng ~1 giây giữa câu; câu 5 ngoài phạm vi):

1. Một kỳ học được đăng ký tối đa bao nhiêu tín chỉ?
2. Nếu em… (ngừng) …nghỉ ba buổi thì có bị trừ điểm không?
3. Bị ốm đúng hôm thi cuối kỳ thì phải làm gì?
4. Điểm trung bình bao nhiêu thì được loại giỏi?
5. Học bổng khuyến khích học tập được bao nhiêu tiền?

Cách đo:

- **Latency** = thời điểm log Pipecat ghi `User stopped speaking` → `Bot started speaking` kế
  tiếp, trung bình mọi lượt của phiên, **cộng `VAD_STOP_SECS`** (Pipecat chỉ báo "user stopped"
  sau khi đã chờ im lặng). Vẫn chưa gồm độ trễ mạng WebRTC về loa.
- **Bị cắt lời** = số lần bot chốt lượt khi câu chưa nói xong (câu bị tách thành hai lượt và bot
  trả lời phần đầu), hoặc tự dừng khi không ai cố ngắt.
- **Đúng / tổng** = số câu trả lời đúng tài liệu (hoặc từ chối đúng với câu 5) **ngay lần hỏi
  đầu**, không tính lần hỏi lại.

| # | Thay đổi so với baseline | Latency TB (s) | Số lần bị cắt lời | Đúng / tổng | Nhận xét |
| --- | --- | ---: | ---: | ---: | --- |
| 0 | Baseline (phiên `a382e1b6`) | 3.2 | 1 | 4/5 | Câu 2 bị tách sau "Nếu em", bot hỏi lại; 4 câu còn lại đúng, câu 5 từ chối đúng. Gọi `search_knowledge` 5/5 câu |
| 1 | `VAD_STOP_SECS=0.6` (phiên `88f8a46d`) | 3.3 | 1 | 2/5 | Không sửa được chỗ ngừng ~1 s ở câu 2. STT mất đầu câu 3 ("Bị ốm…" → "Đúng không thi cuối kỳ") và câu 5 (chỉ còn "Được bao nhiêu tiền?") nên bot trả lời lệch; TTFB STT phiên này 1.03 s, gấp đôi các phiên khác, chưa rõ do VAD hay mạng |
| 2 | `VAD_CONFIDENCE=0.8` (phiên `1ce8c7b8`) | 3.2 | 0 | 5/5 | Câu 2 được gộp thành một lượt. Câu 3 STT nghe "thi wiki" nhưng vẫn trả lời đúng hoãn thi (có thêm ý "giữ giấy tờ chứng minh" không có trong tài liệu). Câu 5 retrieval khớp 0.23, vừa qua `KB_MIN_SCORE`, LLM vẫn từ chối đúng |
| 3 | `LLM_MODEL=openai/gpt-4.1-nano` (phiên `4258fa6d`) | 2.2 | 0 | 3/5 | Nhanh hơn ~1 s nhưng chỉ gọi tool 2/5 câu: câu 2 từ chối sai dù tài liệu có; câu 3 trả lời không qua tool, nói "xin thi lại hoặc hoãn thi" trong khi quy chế không có thi lại. Một phiên trước đó (`7bd6ba5c`, chỉ tới câu 3) còn bịa "ngày thi quốc tế… làm đơn xin thi bù" |

TTFB trung bình từng dịch vụ (log `TTFB` của Pipecat, giây):

| # | STT Deepgram | LLM (mỗi lần gọi) | TTS Cartesia |
| --- | ---: | ---: | ---: |
| 0 | 0.51 | 0.95 | 0.25 |
| 1 | 1.03 | 1.07 | 0.26 |
| 2 | 0.55 | 0.94 | 0.23 |
| 3 | 0.53 | 1.13 | 0.19 |

Kết luận cấu hình chốt và trade-off: chọn **cấu hình 2** (baseline + `VAD_CONFIDENCE=0.8`). Đây là
cấu hình duy nhất không cắt lời và đúng 5/5 ngay lần đầu, latency bằng baseline (~3.2 s). Tăng
`VAD_STOP_SECS` lên 0.6 làm chậm thêm mà không giải quyết chỗ ngừng dài hơn 0.6 s; ngưỡng tin
cậy cao hơn mới giúp hơi thở và tiếng ồn khi ngập ngừng không bị coi là lời nói. Không chọn
`gpt-4.1-nano` dù nhanh nhất: phần lớn khoản nhanh hơn đến từ việc **bỏ qua tool**
(TTFB mỗi lần gọi LLM không giảm), đổi lại từ chối sai và trả lời ngoài tài liệu — vi phạm
yêu cầu grounding. Latency ~3.2 s vẫn cao so với mức dưới 1 giây của hội thoại tự nhiên; phần lớn
là hai lần gọi LLM qua OpenRouter (chọn tool rồi trả lời, mỗi lần ~0.95 s) cộng STT ~0.5 s. Hướng
giảm tiếp mà vẫn giữ grounding: provider LLM gần hơn hoặc nhanh hơn có function calling, hoặc
giảm `LLM_MAX_TOKENS`. Giới hạn của phép đo: mỗi cấu hình chỉ một phiên 5 câu, nên chênh lệch
latency dưới ~0.3 s chưa đủ để kết luận.

## 5. Failure policy

| Tình huống | Hành vi mong muốn | Đã kiểm tra? |
| --- | --- | --- |
| Câu hỏi ngoài tài liệu | Từ chối lịch sự, gợi ý chủ đề khác | Có — CP1 "giá vàng" và CP4 "học bổng" (cả 4 cấu hình) đều được từ chối, ví dụ phiên `a382e1b6`: "Xin lỗi, mình chưa có thông tin về học bổng khuyến khích học tập trong tài liệu…" |
| STT nghe sai / câu mơ hồ | Hỏi lại một câu ngắn | Có — CP4 phiên `a382e1b6`: STT chỉ nghe "Nếu em", bot hỏi "Bạn vui lòng nói lại câu hỏi…"; CP1: "Ngắt lời boss được không?" → bot hỏi lại. Chưa xử lý được khi STT nghe sai thành câu hợp lệ nhưng khác nghĩa (CP4 cấu hình 1, câu 3) |
| Người dùng ngắt lời | Bot dừng nói ngay, nghe câu mới (`ALLOW_INTERRUPTIONS=true`) | Có — CP1 phiên `c53a8704` có các lượt bot `interrupted: true` và bot trả lời câu mới. Không đeo tai nghe thì bot tự bị ngắt bởi tiếng loa; video demo CP5 sẽ có một lần ngắt chủ động |
| Provider lỗi 401/429/timeout | `voice-agent check --online` phát hiện key sai trước khi chạy; khi đang chạy, Pipecat ghi `ERROR` và bỏ service hỏng | Một phần — CP4 lần đầu Deepgram trả 401 "Deactivated token": log ghi `DeepgramSTTService can no longer do its job`, bot vẫn đọc câu chào nhưng **không báo lỗi cho người dùng** mà im lặng. Hướng sửa: bắt lỗi STT và phát câu thông báo. Chưa thử 429/timeout |
| Người dùng im lặng lâu | Bot chờ, không tự nói | Chưa kiểm tra riêng; pipeline không có xử lý idle (bài nâng cao D) |

## 6. Reproducibility

- Python 3.12.9 (venv `.venv`), `pipecat-ai` 1.18.0, cài bằng `python -m pip install -e ".[dev]"`.
- Model: LLM `openai/gpt-4.1-mini` qua OpenRouter; STT Deepgram `nova-3`; TTS Cartesia, voice
  `935a9060-373c-49e4-b078-f4ea6326987a`.
- `.env` (không commit) khác `.env.example` ở các dòng: `LLM_MODEL`, `LLM_BASE_URL`,
  `STT_PROVIDER=deepgram`, `STT_MODEL=nova-3`, `TTS_PROVIDER=cartesia`, `TTS_MODEL=` (trống),
  `TTS_VOICE`, `VAD_CONFIDENCE=0.8`, `AGENT_NAME`, `AGENT_GREETING`, `AGENT_PERSONA`; cần
  `OPENAI_API_KEY` (key OpenRouter), `DEEPGRAM_API_KEY`, `CARTESIA_API_KEY`.
- Lệnh: `voice-agent check --online` → `voice-agent run` → mở `http://localhost:7860/client`;
  offline: `voice-agent eval` (94%, 29/31), `pytest -q` (53 passed).
- Đo latency: Windows 11, chạy local, trình duyệt trên cùng máy, đeo tai nghe; mạng internet
  dân dụng (không đo băng thông). Số liệu lấy từ log `TTFB` và mốc `User stopped speaking` /
  `Bot started speaking` của Pipecat ngày 2026-12-12.
