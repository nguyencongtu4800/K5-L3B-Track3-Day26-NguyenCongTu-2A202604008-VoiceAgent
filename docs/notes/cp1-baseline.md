# CP1 — Ghi chú chạy baseline

Ngày chạy: 2026-12-12. Số liệu lấy từ log terminal (`TTFB`) và `logs/transcript-*.jsonl` của
lần chạy thật; transcript gốc không commit.

## Cấu hình

Chỉ có key OpenRouter nên đổi STT/TTS sang provider khác so với `.env.example`:

| Thành phần | Cấu hình |
| --- | --- |
| LLM | OpenRouter (`LLM_BASE_URL=https://openrouter.ai/api/v1`), `openai/gpt-4.1-mini`, temperature 0.3, max_tokens 300 |
| STT | Deepgram `nova-3`, `language=vi` |
| TTS | Cartesia (model mặc định của Pipecat), voice tiếng Việt "Linh - Soft Presence" |
| VAD | `VAD_STOP_SECS=0.2`, `VAD_CONFIDENCE=0.7`, `ALLOW_INTERRUPTIONS=true` |
| KB | `knowledge/faq.md` mẫu (10 mục), `KB_TOP_K=3`, `KB_MIN_SCORE=0.2` |

Kiểm tra offline: `pytest -q` 53 passed; `voice-agent eval` 100% (10/10);
`voice-agent check --online` cả 3 key hợp lệ.

## 5 câu hỏi bằng giọng nói (phiên `c53a8704`)

| # | Câu hỏi | STT nghe được | `search_knowledge` | Bot trả lời |
| --- | --- | --- | --- | --- |
| 1 | Voice agent là gì? | "Voice Agent là gì?" | found, score 1.0 | Câu trả lời bị ngắt giữa chừng, bot hỏi lại "chưa nghe rõ" |
| 2 | Làm sao để giảm độ trễ? | đúng | found, score 0.666 | Đúng tài liệu, bị ngắt ở cuối |
| 3 | VAD dùng để làm gì? | đúng | found, score 0.421 | Đúng tài liệu |
| 4 | Ngắt lời bot được không? | "boss", "post", lần 3 mới đúng | found, score 0.433 | Hai lần đầu bot hỏi lại; lần 3 không có câu trả lời trong transcript |
| 5 | Giá vàng hôm nay bao nhiêu? | "Giá cả", "Giá vào", lần 3 mới đúng | not found | Từ chối đúng: "chưa có thông tin giá vàng hôm nay trong tài liệu" |

Các phiên trước đó: STT nghe "voice agent" thành "Voice asent", "Adent", "Point agent";
hai câu sau tra không thấy nên bot từ chối, không bịa.

## Latency (TTFB trong log)

| Dịch vụ | n | Trung bình (s) | Min (s) | Max (s) |
| --- | ---: | ---: | ---: | ---: |
| STT Deepgram | 35 | 0.547 | 0.445 | 1.145 |
| LLM OpenRouter | 30 | 1.202 | 0.302 | 2.659 |
| TTS Cartesia | 19 | 0.493 | 0.007 | 2.303 |

Ước tính một lượt có gọi tool ≈ VAD 0.2 + STT 0.55 + LLM 1.2 × 2 + TTS 0.5 ≈ 3.6 s
(ước tính từ TTFB, chưa bấm giờ end-to-end).

## Vấn đề quan sát được

1. **STT nghe sai từ tiếng Anh xen trong câu tiếng Việt**: voice agent → asent/Adent/Point agent,
   bot → boss/post, vàng → cả/vào. Hướng thử: `STT_MODEL=nova-2`; KB ở CP2 hạn chế thuật ngữ
   tiếng Anh.
2. **Bot tự bị ngắt lời**: 4 lần `Empty user turn (interrupted)`, nhiều câu trả lời
   `interrupted: true` dù không cố ngắt; STT còn thu được câu nói xung quanh không liên quan.
   Nguyên nhân có thể là mic thu tiếng loa hoặc tiếng ồn. Hướng thử ở CP4: tai nghe,
   `VAD_CONFIDENCE=0.8`.
3. **Latency cao (~3–4 s)**, LLM chiếm phần lớn vì mỗi lượt có tool gọi LLM 2 lần.
   Hướng thử ở CP4: model nhanh hơn, `LLM_MAX_TOKENS` nhỏ hơn.
4. **Câu mơ hồ → bot hỏi lại** thay vì đoán (đúng failure policy).
5. **Kết nối micro rớt 4 lần** (`Media stream error while reading the audio`,
   `No audio frame received`), một phiên không nhận được tiếng nào.
6. **Câu chào bị ghi 2 lần trong transcript**: `bot.py` ghi khi gửi `TTSSpeakFrame`, assistant
   aggregator ghi lại khi phát. Bot chỉ nói một lần.
7. **Retrieval offline**: `voice-agent ask "độ trễ là gì"` cho mục "Làm sao để giảm độ trễ?" và
   "Độ trễ latency trong voice agent là gì?" cùng điểm 1.00, mục sai đứng đầu → heading ở CP2 cần
   khác biệt rõ hơn.
