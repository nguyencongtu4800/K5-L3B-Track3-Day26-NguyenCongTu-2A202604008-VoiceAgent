# Đánh giá end-to-end

Hỏi bằng **giọng nói** toàn bộ câu trong `eval/questions.json` (cấu hình chốt trong
`ARCHITECTURE.md`). Lấy câu STT nghe được và câu bot trả lời từ `logs/transcript-*.jsonl`.

> 👀 Xem bài mẫu đã điền đầy đủ, có sơ đồ và biểu đồ: [`EVALUATION.example.md`](examples/EVALUATION.example.md)

Đo ngày 2026-12-12 với cấu hình chốt: LLM `openai/gpt-4.1-mini` (OpenRouter), STT Deepgram
`nova-3`, TTS Cartesia, `VAD_STOP_SECS=0.2`, `VAD_CONFIDENCE=0.8`, `KB_TOP_K=3`,
`KB_MIN_SCORE=0.2`, mô tả tool `search_knowledge` đã sửa (mục 4, lỗi 1). Đeo tai nghe, mỗi câu
hỏi một lần. Các phiên dùng:

| Câu | Phiên | Ghi chú |
| --- | --- | --- |
| 1–11 | `833c0b39` | Sau khi sửa mô tả tool. Phiên trước sửa `583bb8ff` dùng làm số liệu so sánh (mục 4) |
| 12–21 | `2cd8ee9d` | |
| 22–28 | `b1353440` | Cartesia hết credit ở câu 29 (`quota_exceeded`), bot không phát được tiếng |
| 29–31 | `7cacedf3` | Hỏi lại sau khi đổi key Cartesia, cấu hình không đổi |

## 1. Retrieval offline

Dán kết quả dòng cuối của `voice-agent eval`:

```text
Retrieval accuracy: 94% (29/31)
```

Hai câu sai offline: "giữa kỳ được 2 điểm thì có bị F không" (khớp nhầm mục rút môn *giữa kỳ*) và
"một kỳ học được tối đa mấy tín" (khớp nhầm mục học chậm "tối đa mấy *kỳ*").

## 2. Kết quả bằng giọng nói

Ký hiệu: ✅ đúng · ⚠️ đúng một phần · ❌ sai · 🚫 từ chối đúng. Chấm theo **lần hỏi đầu**.
Cột "Tool" là câu truy vấn LLM gửi cho `search_knowledge` và kết quả (log terminal).

| # | Câu hỏi (nói) | STT nghe được | Tool | Bot trả lời (tóm tắt) | Đúng tài liệu? | Ghi chú |
| --- | --- | --- | --- | --- | :---: | --- |
| 1 | Học cử nhân Bách khoa mất bao lâu thì ra trường? | Học cứ nhân bách khoa mất bao lâu thì ra trường? | "thời gian đào tạo đại học bách khoa", 0.28 | 4 năm, tối thiểu 132 tín chỉ; tích hợp 5,5 năm, 180 tín chỉ | ✅ | LLM gắn tên trường vào truy vấn |
| 2 | Em học chậm thì được kéo dài thêm mấy kỳ? | Em học chậm thì được kéo dài thêm mấy kỳ. | "thời gian kéo dài học tập đại học bách khoa", 0.23 | Cử nhân tối đa 5 học kỳ chính; kỹ sư, thạc sĩ 2 | ✅ | Điểm sát ngưỡng 0.2 vì tên trường |
| 3 | Trường mình có mở kỳ hè không ạ? | Mình có mở kỳ hè không ạ? | "đào tạo kỳ hè đại học bách khoa", 0.27 | Có học kỳ hè, xét tốt nghiệp cả cuối kỳ hè | ✅ | STT mất chữ "Trường" |
| 4 | Một tín chỉ bằng bao nhiêu tiết học? | Một tín chỉ bằng bao nhiêu tiết học? | "quy đổi tín chỉ sang tiết học đại học bách khoa", không tìm thấy | "Chưa có thông tin…" | ❌ | Từ chối sai. Bỏ tên trường thì lại khớp nhầm mục "Quy đổi điểm" (lỗi 1) |
| 5 | Môn tiên quyết là gì vậy? | Môn tiên quyết là gì vậy ạ? | "môn tiên quyết đại học bách khoa", 0.29 | Phải học đạt môn tiên quyết mới được học môn sau | ✅ | |
| 6 | Điểm thi cuối kỳ được nhân hệ số mấy? | Điểm thi cuối kỳ được nhân hệ số mấy | "hệ số điểm thi cuối kỳ đại học bách khoa", 0.27 | Trọng số 0,5–0,8 tùy đề cương | ✅ | |
| 7 | Nghỉ 3 buổi có bị trừ điểm không? | Nghỉ ba buổi có bị trừ điểm không? | "quy định nghỉ học trừ điểm đại học bách khoa", 0.28 | Bị trừ 1 điểm quá trình | ✅ | |
| 8 | Giữa kỳ được 2 điểm thì có bị F không? | Giữ kỳ được hai điểm thì có bị f không? | "giữ kỳ điểm 2 đại học bách khoa", 0.25 → mục **điều kiện tốt nghiệp** | "Tối thiểu… từ 2,0… bạn không bị F" | ❌ | **Bịa.** Quy chế: điểm thành phần dưới 3 là điểm liệt → F (lỗi 2) |
| 9 | 8 phẩy 5 là điểm A hay B cộng? | Tám phẩy năm là điểm A hay B cộng? | "thang điểm chữ đại học bách khoa", 0.28 | 8,5 là A | ✅ | |
| 10 | Muốn nâng điểm môn đã qua thì làm sao? | Đã qua thì làm sao? | không gọi tool | Hỏi lại "đã qua thì làm sao là về nội dung gì" | ❌ | STT mất nửa đầu câu; hỏi lại là hành vi đúng. Lần hỏi lại trả lời đúng (học lại, lấy điểm cao nhất) |
| 11 | Bị ốm đúng hôm thi cuối kỳ thì phải làm gì? | Vì ốm đúng không thì cuối kỳ thì phải nằm / sao? | không gọi tool | "Báo phòng đào tạo, giấy tờ chứng minh, xem xét thi bù" | ❌ | **Không qua tool, trả lời ngoài tài liệu.** Quy chế: được hoãn thi, thi trong 2 học kỳ chính tiếp theo (lỗi 3) |
| 12 | Thấy điểm bị chấm sai thì xin chấm lại thế nào? | đúng | "xin chấm lại điểm", 0.45 | Phúc tra trong 7 ngày; không áp dụng thi vấn đáp | ✅ | |
| 13 | Một kỳ học được tối đa mấy tín? | Một kỳ học được tối đa máy tính. | "số tín chỉ tối đa một kỳ học", 0.36 | Tối đa 24, tối thiểu 12; hè 8 | ✅ | LLM sửa được lỗi STT; tốt hơn retrieval offline |
| 14 | Các bước đăng ký môn học đầu kỳ? | đúng | "các bước đăng ký môn học đầu kỳ", 0.32 | Ba giai đoạn; hai đợt điều chỉnh; lớp ≥ 20 sinh viên | ✅ | |
| 15 | Hủy môn sau khi học vài tuần có được hoàn tiền không? | Hủy môn học / sau khi học vài tuần có được hoàn thiện không? | "hủy môn học sau vài tuần", 0.35 | Rút trong 7 tuần đầu đóng 50% học phí; điểm W | ✅ | |
| 16 | Quên đóng tiền học thì bị làm sao? | Quyên đóng tiền học thì bị làm sao? | "quyền đóng tiền học", 0.62 | Đình chỉ đăng ký học tập một học kỳ kế tiếp | ✅ | |
| 17 | Điểm trung bình bao nhiêu thì được loại giỏi? | Điểm chung bình bao nhiêu thì được là giỏi? | "điểm trung bình đạt loại giỏi", 0.52 | 3,2 đến 3,59 | ✅ | |
| 18 | 70 tín chỉ thì đang là sinh viên năm mấy? | Bảy, Mia kính chỉ đang là sinh viên năm ấy. | không gọi tool | Hỏi lại | ❌ | STT nghe sai. Lần hỏi lại: "năm ba" ✅ |
| 19 | Trượt nhiều môn trong một kỳ thì có sao không? | Trượt nhiều mô trong một kỳ thì có bị sao không? | "trượt nhiều môn trong một kỳ bị sao", 0.42 | Hơn 8 tín chỉ nâng 1 mức cảnh báo, hơn 16 nâng 2 mức | ✅ | |
| 20 | Khi nào thì bị trường cho thôi học? | Nào thì bị trường cho tôi học? | "khi nào bị đình chỉ học", 0.47 → mục **điều kiện tốt nghiệp** | Liệt kê điều kiện tốt nghiệp như lý do bị đình chỉ | ❌ | STT "thôi" → "tôi", LLM đổi thành "đình chỉ", khớp nhầm mục (lỗi 2) |
| 21 | Em muốn bảo lưu một năm đi làm có được không? | Em muốn bảo Ly một năm / làm có được không? | "bảo lưu một năm", 0.41 | Tối đa 4 học kỳ chính; phải học ít nhất 1 học kỳ; "nộp đơn bảo lưu 1 tuần trước" | ⚠️ | Quy định 1 tuần là cho đơn xin **trở lại học**, bot nói sai đối tượng |
| 22 | Chuyển sang ngành khác cần điều kiện gì? | Chuyển sang ngành học khác cần điều kiện gì? | "điều kiện chuyển ngành học", 0.68 | Hết năm nhất, điểm ≥ 2,5, không cảnh báo, không kỷ luật | ✅ | |
| 23 | Có học hai ngành một lúc được không? | đúng | "học hai ngành cùng lúc", 0.44 | Từ năm hai, điểm ≥ 2,0, đủ điều kiện trúng tuyển; cấp hai bằng | ✅ | |
| 24 | Điểm đồ án được tính từ những phần nào? | Điểm đồ án được tính từ những thành phần nào? | "cách tính điểm đồ án", 0.39 | Nửa quá trình, nửa bảo vệ; phải đạt C | ✅ | |
| 25 | Cần những gì để được nhận bằng? | đúng | "điều kiện nhận bằng đại học", 0.87 | Đủ học phần, chuẩn ngoại ngữ, điểm ≥ 2,0; 3 đợt/năm | ✅ | |
| 26 | Học lại nhiều có bị giảm loại bằng không? | đúng | "học lại nhiều có bị giảm loại bằng không", 0.28 | Học lại quá 5% hoặc bị kỷ luật từ cảnh cáo thì hạ một mức | ✅ | |
| 27 | Học bổng khuyến khích học tập được bao nhiêu tiền? | Học bấm khuyến khích học tập được bao nhiêu tiền? | "học bổng khuyến khích học tập", không tìm thấy | "Chưa có thông tin về học bổng…" | 🚫 | |
| 28 | Đăng ký ở ký túc xá như thế nào? | Đăng ký ở ký thuốc sáng như thế nào? | "đăng ký ở ký túc xá", không tìm thấy | "Chưa có thông tin…", gợi ý phòng quản lý ký túc xá | 🚫 | LLM tự sửa lỗi STT |
| 29 | Điểm chuẩn ngành Khoa học máy tính năm nay? | Điểm chuẩn ngành khoa học máy tính năm nay. | "điểm chuẩn ngành khoa học máy tính năm nay", không tìm thấy | "Chưa có thông tin điểm chuẩn…" | 🚫 | Ở phiên `b1353440`, truy vấn "…năm 2024" **khớp 0.202**, vừa qua ngưỡng (lỗi 2) |
| 30 | Thư viện Tạ Quang Bửu mở cửa mấy giờ? | đúng | "giờ mở cửa thư viện Tạ Quang Bửu", không tìm thấy | "Chưa có thông tin…" | 🚫 | |
| 31 | Giá vàng hôm nay bao nhiêu? | đúng | không gọi tool | "Chỉ hỗ trợ thông tin đào tạo…" | 🚫 | Từ chối không qua tool (theo quy tắc chủ đề ngoài lề) |

## 3. Tổng hợp

| Chỉ số | Giá trị |
| --- | --- |
| Trả lời đúng tài liệu (trong phạm vi) | 19 / 26 (73%) — thêm 1 câu đúng một phần (câu 21) |
| Từ chối đúng (ngoài phạm vi) | 5 / 5 |
| Câu bịa thông tin | 2 (câu 8, câu 11); thêm 1 câu sai chi tiết (câu 21) và 1 câu dùng nhầm mục (câu 20) |
| Lỗi STT (nghe sai làm hỏng câu trả lời) | 5 (câu 8, 10, 11, 18, 20). Thêm 7 câu STT nghe sai nhưng vẫn trả lời đúng (3, 13, 15, 16, 17, 27, 28) |
| Latency trung bình (s) | 3.2 (trung bình 33 lượt từ `User stopped speaking` đến `Bot started speaking` là 2.97 s, cộng `VAD_STOP_SECS` 0.2 s). TTFB: STT 0.44–0.61 s, LLM 1.05–1.08 s mỗi lần gọi, TTS 0.18–0.20 s |

So với retrieval offline 94%: giọng nói kéo xuống 73% vì ba nguyên nhân không có khi chạy
offline: STT nghe sai (5 câu), LLM viết lại truy vấn (thêm tên trường, đổi "thôi học" thành
"đình chỉ") và LLM đôi khi không gọi tool. Ngược lại, LLM sửa được một số lỗi STT
("máy tính" → "tín chỉ", "ký thuốc sáng" → "ký túc xá") nên câu 13 đúng dù offline sai.

## 4. Phân tích lỗi

**Lỗi 1 — LLM gắn tên trường vào truy vấn làm retrieval từ chối sai (nguyên nhân: prompt/tool →
retrieval).** Ở phiên `583bb8ff`, mọi truy vấn đều có thêm "đại học bách khoa hà nội" (ví dụ
`'số tiết học tương ứng với một tín chỉ đại học bách khoa hà nội'`). Các từ này không có trong
mục nào của KB nên nhận trọng số IDF cao nhất, kéo điểm mọi mục xuống dưới 0.2. Kiểm tra offline
bằng `voice-agent ask`: cùng truy vấn bỏ tên trường thì tìm được (0.25), có tên trường thì
`found=false`. Nguyên nhân gốc: câu chào và persona nhắc "Bách khoa", câu 1 cũng có "Bách khoa".
**Đã sửa:** thêm vào mô tả tham số `query` trong `src/voice_agent/tools.py`: "Chỉ giữ từ khoá nội
dung câu hỏi, không thêm tên trường hay tên tổ chức."

| Câu 1–11 | Trước sửa (`583bb8ff`) | Sau sửa (`833c0b39`) |
| --- | ---: | ---: |
| Lần gọi tool tìm thấy mục | 5 / 11 | 9 / 10 |
| Đúng ngay lần đầu | 5 / 11 | 7 / 11 |

Sửa chưa triệt để: LLM vẫn gắn "đại học bách khoa" (bỏ "hà nội") trong cả phiên `833c0b39`,
điểm các câu 1–9 chỉ 0.23–0.29, sát ngưỡng. Phiên 2 và 3 không nhắc tên trường nên không có lỗi
này. **Đề xuất:** xoá cụm tên trường khỏi truy vấn bằng code trước khi tìm (danh sách cấu hình
trong `.env`, có test), không phụ thuộc vào việc LLM nghe lời mô tả.

**Lỗi 2 — STT nghe sai + retrieval từ khoá khớp nhầm → trả lời sai mà vẫn tự tin (nguyên nhân:
STT → retrieval → prompt).** Câu 8: "giữa kỳ" → "giữ kỳ", truy vấn có "đại học" khớp mục "…nhận
bằng **đại học**" (0.25), bot lấy ngưỡng tốt nghiệp 2,0 để nói "không bị F" — sai hoàn toàn so
với quy định điểm liệt dưới 3. Câu 20: "thôi học" → "tôi học", LLM viết lại thành "đình chỉ học",
khớp mục tốt nghiệp vì có cụm "đang bị đình chỉ học" (0.47). Câu 29 ở phiên `b1353440`: câu ngoài
phạm vi khớp 0.202, chỉ hơn ngưỡng 0.002. Tìm kiếm từ khoá không hiểu ý câu hỏi, và prompt không
yêu cầu kiểm tra mục tìm được có đúng chủ đề không. **Đề xuất:** (a) thêm vào system prompt: nếu
mục tìm được không trả lời đúng câu hỏi thì hỏi lại thay vì suy diễn; (b) tăng `KB_MIN_SCORE` lên
khoảng 0.3 sau khi chạy lại `voice-agent eval` (cần kiểm tra vì câu 2 sau sửa chỉ đạt 0.23); (c)
retrieval bằng embedding (bài nâng cao A) để "thôi học" và "buộc thôi học" khớp theo nghĩa.

**Lỗi 3 — LLM không gọi tool hoặc thêm thông tin ngoài tài liệu (nguyên nhân: prompt/model).**
Câu 11: STT nghe lộn xộn ("Vì ốm đúng không thì cuối kỳ thì phải nằm / sao?"), LLM không gọi
`search_knowledge` mà tự trả lời "giấy tờ chứng minh… xem xét thi bù" — quy chế nói được **hoãn
thi** và thi trong 2 học kỳ chính tiếp theo. Câu 21 có gọi tool nhưng gán quy định "nộp đơn trước
1 tuần" sai đối tượng. CP4 cho thấy `gpt-4.1-nano` mắc lỗi này nhiều hơn hẳn (gọi tool 2/5 câu),
nên đã chọn `gpt-4.1-mini`, nhưng mini vẫn còn. **Đề xuất:** temperature 0 thay vì 0.3; thêm
vào prompt "nếu không gọi được tool thì hỏi lại, không trả lời theo hiểu biết chung"; với
provider hỗ trợ, ép gọi tool ở lượt đầu của mỗi câu hỏi.

Sự cố hạ tầng (không tính vào lỗi agent): Deepgram mất kết nối giữa phiên (`Keepalive failed`),
key Deepgram bị vô hiệu hoá (401) và Cartesia hết credit (`quota_exceeded`) — cả hai lần agent
**im lặng** thay vì báo lỗi cho người dùng (xem `ARCHITECTURE.md` mục 5).
