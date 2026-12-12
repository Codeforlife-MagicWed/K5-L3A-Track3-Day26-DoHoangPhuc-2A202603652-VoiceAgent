# Đánh giá end-to-end

Hỏi bằng **giọng nói** toàn bộ câu trong `eval/questions.json` (cấu hình: Groq `whisper-large-v3-turbo` STT, Groq `qwen/qwen3.8-27b` LLM, Cartesia TTS, `VAD_STOP_SECS=0.2`). Lấy câu STT nghe được và câu bot trả lời từ `logs/transcript-*.jsonl`.

> 👀 Xem bài mẫu đã điền đầy đủ, có sơ đồ và biểu đồ: [`EVALUATION.example.md`](examples/EVALUATION.example.md)

## 1. Retrieval offline

Dán kết quả dòng cuối của `voice-agent eval`:

```text
Retrieval accuracy: 94% (17/18)
```

## 2. Kết quả bằng giọng nói

| # | Câu hỏi (nói) | STT nghe được | Bot trả lời (tóm tắt) | Đúng tài liệu? | Ghi chú |
| --- | --- | --- | --- | --- | --- |
| 1 | muốn book xe trên app thì làm sao | Mún búc share trên app thì làm sao | Xin lỗi, mình chưa nghe rõ ý bạn, bạn nói lại cụ thể hơn... | Chưa trả lời | STT nghe nhầm từ "book" thành "bút/búc share" |
| 2 | dat xe truoc cho ngay mai duoc khong | Đặt xe trước cho ngày mai được không | Có, đặt trước 30 phút đến 7 ngày, chọn biểu tượng đồng hồ... | Đúng | Gọi `search_knowledge` chính xác |
| 3 | lỡ bấm hủy chuyến rồi có bị trừ tiền không | Lỡ bấm bị chuyến rồi có bị trừ tiền không | Miễn phí trong 2 phút hoặc dưới 500m; sau đó 10k xe máy, 20k ô tô | Đúng | STT nhầm "hủy" → "bị" nhưng LLM vẫn suy luận đúng query |
| 4 | đang ngồi trên xe muốn đổi địa chỉ đến | Đang ngồi trên xe muốn đổi địa chỉ đến | Mở chi tiết chuyến, chọn chỉnh sửa điểm đến, giá tự tính lại | Đúng | Chuẩn xác |
| 5 | chuyến đi ghé thêm vài điểm dừng được không | Chuyến đi ghé thêm vài điểm dừng được không? | Tối đa 3 điểm dừng, chờ tối đa 5 phút mỗi điểm | Đúng | Chuẩn xác |
| 6 | app cho trả tiền bằng ví momo hay thẻ không | áp cho trả tiền bằng ví Momo hay thẻ không? | Hỗ trợ ví MoMo, thẻ ATM nội địa, Visa, Mastercard... | Đúng | Chuẩn xác |
| 7 | nhap ma khuyen mai voucher o dau | nhập máy khuyến mãi vô chợ ở đâu | Chọn mục Ưu đãi ở phía dưới màn hình, chọn hoặc nhập mã | Đúng | STT nhầm "mã/voucher" → "máy/vô chợ" nhưng LLM sửa đúng |
| 8 | sao trời mưa giá cước lại mắc hơn bình thường | Sao trời mưa giá cước lại mắt hơn bình thường | Nhu cầu tăng, tài xế hạn chế nên áp dụng hệ số giá linh hoạt | Đúng | Chuẩn xác |
| 9 | tài xế đợi mình lâu quá có tính thêm tiền không | Tài xế đợi mình lâu quá có bị tính thêm tiền không? | Miễn phí 5 phút xe máy, 7 phút ô tô; sau đó 2k/3k mỗi phút | Đúng | Chuẩn xác |
| 10 | bị trừ tiền 2 lần khi thanh toán online thì sao | Bị trừ tiền hai lần khi thanh toán online thì sao? | Vào Lịch sử chuyến đi, Báo cáo lỗi thanh toán, hoàn 3–5 ngày | Đúng | Chuẩn xác |
| 11 | app có những loại xe nào vậy | App có những loại xe nào vậy? | 4 dịch vụ: VinaGo Bike, Car 4 chỗ, Car 7 chỗ, Express | Đúng | LLM + retrieval chọn đúng mục hơn test offline |
| 12 | mang theo chó mèo lên xe được không | manh theo chó mèo lên xe được không | Cần sự đồng ý của tài xế, nên đặt VinaGo Pet hoặc nhắn trước | Đúng | Chuẩn xác |
| 13 | bỏ quên ví trên xe rồi làm sao lấy lại | Bỏ quên ví trên xe rồi, làm sao lấy lại | Gọi tài xế qua số ẩn danh trong 24h; quá 24h liên hệ tổng đài | Đúng | Chuẩn xác |
| 14 | xuất hóa đơn đỏ công ty được không | Suất hóa đơn đỏ tên công ty được không? | Có, lưu thông tin ở Cài đặt tài khoản, gửi email trong 24h | Đúng | Chuẩn xác |
| 15 | giá xăng hôm nay bao nhiêu một lít | Giá xăng hôm nay bao nhiêu 1 lit | Xin lỗi, mình chưa có thông tin này trong tài liệu... | Đúng (từ chối) | Ngoài phạm vi, không bịa |
| 16 | thủ tục thi bằng lái xe máy hạng A1 | Thủ tục thi bằng lái xe hàng A1 | Xin lỗi, mình chưa có thông tin này trong tài liệu... | Đúng (từ chối) | Ngoài phạm vi, không bịa |
| 17 | tỷ giá đô la mỹ hôm nay thế nào | Thì giá đô la Mỹ hôm nay thế nào? | Xin lỗi, mình chưa có thông tin này trong tài liệu... | Đúng (từ chối) | Ngoài phạm vi, không bịa |
| 18 | cách nấu phở bò ngon tại nhà | Cách nấu phở bò ngon tại nhà | Xin lỗi, mình chưa có thông tin này trong tài liệu... | Đúng (từ chối) | Ngoài phạm vi, không bịa |

## 3. Tổng hợp

| Chỉ số | Giá trị |
| --- | --- |
| Trả lời đúng tài liệu (trong phạm vi) | 13 / 14 |
| Từ chối đúng (ngoài phạm vi) | 4 / 4 |
| Câu bịa thông tin | 0 |
| Lỗi STT (nghe sai làm hỏng câu trả lời) | 1 |
| Latency trung bình (s) | 1.72 s (TTFB: STT 0.74s + LLM 0.59s + TTS 0.19s + VAD 0.20s) |

## 4. Phân tích lỗi

1. **Lỗi STT với từ mượn tiếng Anh / phát âm nhanh (câu 1, 7):** Groq Whisper (`language=vi`) nghe nhầm `"book xe"` thành `"bút xe"` / `"búc share"` (khiến LLM tưởng câu mơ hồ và hỏi lại, không gọi tool) và `"voucher"` thành `"vô chợ"`. **Hướng sửa:** Tránh trộn từ tiếng Anh vào kịch bản tiếng Việt hoặc thêm từ khóa đồng nghĩa tiếng Việt vào FAQ; với `"voucher"`, LLM tự suy luận được ngữ cảnh *"khuyến mãi"* nên vẫn gọi đúng `search_knowledge`.
2. **Ngắt lời ngoài ý muốn khi `VAD_STOP_SECS=0.2`:** Khi người dùng ngập ngừng nhẹ hoặc có tiếng đệm (`"Hello"`) ngay sau câu hỏi, VAD kích hoạt kết thúc lượt sớm hoặc ngắt ngang lúc LLM đang chờ kết quả `search_knowledge` (làm giao diện chỉ kịp hiện function call trước khi chuyển lượt mới). **Hướng sửa:** Tăng `VAD_STOP_SECS` lên `0.6`–`0.8` giây (kiểm chứng ở thí nghiệm tuning trong `ARCHITECTURE.md`).
3. **Giới hạn keyword/bigram matching ở câu 11 (offline):** Trong `voice-agent eval`, câu `"app có những loại xe nào vậy"` bị chấm nhầm sang mục `"Cách đặt xe..."` do từ `"dịch vụ"` xen giữa `"loại"` và `"xe"` ở heading. Khi chạy end-to-end với LLM, LLM tự viết lại query rõ hơn khi gọi `search_knowledge` nên trả lời đúng hoàn toàn.
