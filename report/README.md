# Báo cáo nộp bài

## Người nộp

- Họ tên và MSSV: Nguyễn Công Tú - 2A202604008
- Lớp (L3A / L3B): L3B
- Domain đã chọn: Quy chế đào tạo Đại học Bách khoa Hà Nội (bản 2025) — trợ lý học vụ cho sinh viên cử nhân

## Video demo

Dài 1–2 phút, có đủ: một câu trả lời đúng, một câu ngoài phạm vi bị từ chối, một lần ngắt lời bot.
Đặt quyền *Bất kỳ ai có đường liên kết đều xem được*.

Link video: https://drive.google.com/file/d/1gkrfEQEjd8PI1gHB-96g4pX54cg8RxV9/view?usp=sharing

## Khai báo sử dụng AI

| Công cụ | Dùng cho phần nào |
| --- | --- |
| Claude Code (Claude Opus 5.5) | Phân tích đề và chia việc theo checkpoint; cài đặt môi trường và cấu hình `.env` cho OpenRouter + Deepgram + Cartesia; viết `knowledge/faq.md` từ file PDF Quy chế đào tạo 2025 (em cung cấp) và `eval/questions.json`; đọc log/transcript để tính latency và chấm từng câu; viết `ARCHITECTURE.md`, `docs/EVALUATION.md`, `docs/notes/cp1-baseline.md`; sửa mô tả tool trong `src/voice_agent/tools.py` |
| — | Phần em tự làm: chọn domain và tài liệu nguồn, nói toàn bộ câu hỏi bằng giọng (CP1, CP4, CP5), quay video demo, kiểm tra lại nội dung tài liệu và commit. Mọi số liệu latency, transcript, kết quả đánh giá đều lấy từ lần chạy thật, không do AI tạo ra |

Không dùng AI thì ghi "Không sử dụng".
