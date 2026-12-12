# Voice Agent Architecture Record

Team cập nhật tài liệu này cùng source. Ghi quyết định kiểm chứng được (số liệu, file, lệnh),
không ghi API key. `voice-agent submission-check` fail nếu còn chữ `TODO`.

> 👀 Xem bài mẫu đã điền đầy đủ, có sơ đồ và biểu đồ: [`ARCHITECTURE.example.md`](docs/examples/ARCHITECTURE.example.md)

## 1. System overview

Luồng xử lý âm thanh thời gian thực đi qua WebRTC trên trình duyệt (`http://localhost:7860/client`):
micro gửi âm thanh qua WebRTC vào pipeline Pipecat → **Silero VAD** phát hiện lúc người dùng bắt đầu và ngừng nói → **STT** chuyển giọng nói thành văn bản → **LLM** quyết định gọi tool `search_knowledge` để tra cứu `knowledge/faq.md` (hoặc trả lời trực tiếp với câu chào hỏi/cảm ơn) → **TTS** tổng hợp giọng nói trả về loa qua WebRTC. Mỗi phiên hội thoại được ghi transcript vào `logs/transcript-<session>.jsonl`.

```text
Mic ─► WebRTC ─► VAD ─► STT ─► LLM ◄──► search_knowledge
                                │
Loa ◄── WebRTC ◄──────── TTS ◄──┘
```

- **Domain đã chọn:** FAQ chăm sóc khách hàng ứng dụng đặt xe **VinaGo**.
- **Người dùng mục tiêu:** Hành khách sử dụng ứng dụng đặt xe VinaGo cần tra cứu nhanh thông tin hỗ trợ qua giọng nói.
- **Phạm vi câu hỏi:** 18 chủ đề xoay quanh đặt xe, đặt lịch hẹn, hủy chuyến, đổi điểm đến, nhiều điểm dừng, thanh toán, mã giảm giá, phụ phí giờ cao điểm/chờ xe, hoàn tiền, loại dịch vụ xe, thú cưng, hành lý, quên đồ, chia sẻ hành trình, nút SOS, xuất hóa đơn VAT, và quản lý tài khoản. Các câu hỏi ngoài phạm vi tài liệu được từ chối lịch sự.

## 2. Thành phần và cấu hình chốt

| Thành phần | Provider / model | Tham số chính | Lý do chọn |
| --- | --- | --- | --- |
| STT | `groq` / `whisper-large-v3-turbo` | `AGENT_LANGUAGE=vi` | Nhận dạng tiếng Việt nhanh qua Groq Whisper, có free tier |
| LLM | `openai` (Groq) / `qwen/qwen3.8-27b` | `LLM_TEMPERATURE=0.3`, `LLM_MAX_TOKENS=150` | Hỗ trợ function calling ổn định, TTFB trung bình ~0.39s |
| TTS | `cartesia` / default | `TTS_VOICE=b1ef4710-125e-4304-923e-ec243fbe0f9c`, `TTS_SPEED=1.15` | Streaming độ trễ thấp (~0.20s), tốc độ 1.15x tự nhiên |
| VAD / turn-taking | `SileroVADAnalyzer` | `VAD_STOP_SECS=0.6`, `VAD_CONFIDENCE=0.7`, `ALLOW_INTERRUPTIONS=true` | Cân bằng giữa tốc độ phản hồi và tránh cắt lời sớm; vẫn cho phép barge-in |
| Knowledge base | `knowledge/faq.md` (18 mục, tự biên soạn) | `KB_TOP_K=3`, `KB_MIN_SCORE=0.2` | Tìm kiếm từ khóa có IDF + bỏ dấu tiếng Việt, đạt 94% trên `eval` |

## 3. Grounding và an toàn

- **System prompt (`src/voice_agent/prompts.py`):** Bắt buộc bot trả lời bằng tiếng Việt, không dùng markdown/emoji/bảng/gạch đầu dòng, độ dài tối đa 3 câu ngắn để phù hợp đọc thành tiếng.
- **Gọi tool & grounding:** Với mọi câu hỏi kiến thức, LLM bắt buộc phải gọi `search_knowledge` trước khi trả lời và chỉ sử dụng thông tin tool trả về, không tự suy đoán hoặc bịa thông tin.
- **Xử lý `found=false`:** Khi `search_knowledge` không tìm thấy mục nào đạt ngưỡng `KB_MIN_SCORE=0.2`, bot trả lời đúng mẫu `"Xin lỗi, mình chưa có thông tin này trong tài liệu."` và gợi ý người dùng hỏi chủ đề khác.
- **Bảo mật dữ liệu:** API key chỉ lưu trong `.env` (đã có trong `.gitignore`), không đưa vào code, tài liệu hay log; thông tin nhạy cảm không ghi vào `docs/EVALUATION.md`.

## 4. Thí nghiệm tuning

Đo latency = từ lúc ngừng nói đến lúc nghe tiếng đầu tiên của bot (bấm giờ hoặc đọc TTFB
trong log). Mỗi cấu hình hỏi cùng ≥ 5 câu.

| # | Thay đổi so với baseline | Latency TB (s) | Số lần bị cắt lời | Đúng / tổng | Nhận xét |
| --- | --- | ---: | ---: | ---: | --- |
| 0 | Baseline (`VAD_STOP_SECS=0.2`, `qwen/qwen3.8-27b`, `LLM_MAX_TOKENS=300`) | 1.72 | 3 | 17 / 18 | Phản hồi nhanh nhưng `0.2s` dễ bị cắt/ngắt ngang khi ngập ngừng hoặc có tiếng đệm |
| 1 | `VAD_STOP_SECS=0.6` | 2.59 | 1 | 4 / 5 | Ít bị cắt giữa câu hơn `0.2s`, nhưng độ trễ tăng thêm ~0.87s do chờ im lặng lâu hơn |
| 2 | `VAD_STOP_SECS=0.6`, `LLM_MAX_TOKENS=150`, `TTS_SPEED=1.15` | 2.80 | 1 | 5 / 5 | LLM phản hồi nhanh hơn (`0.39s`), câu trả lời súc tích; TTS đọc nhanh 1.15x |
| 3 | `VAD_STOP_SECS=0.5`, `LLM_MAX_TOKENS=200`, `TTS_SPEED=1.0`, `ALLOW_INTERRUPTIONS=false` | 2.01 | 0 | 4 / 5 | Không bao giờ bị cắt lời giữa chừng, nhưng người dùng không thể chen ngang khi bot nói dài |

**Kết luận cấu hình chốt và trade-off:** Chọn **Cấu hình 2** (`VAD_STOP_SECS=0.6`, `LLM_MAX_TOKENS=150`, `TTS_SPEED=1.15`, `ALLOW_INTERRUPTIONS=true`). Trade-off: tăng `VAD_STOP_SECS` từ `0.2s` lên `0.6s` làm độ trễ cộng thêm ~0.4s nhưng giảm hẳn lỗi cắt ngang khi người dùng ngập ngừng; giảm `LLM_MAX_TOKENS=150` giúp LLM trả lời ngắn gọn, đúng trọng tâm và giữ được khả năng ngắt lời (barge-in) tự nhiên khi hội thoại.

## 5. Failure policy

| Tình huống | Hành vi mong muốn | Đã kiểm tra? |
| --- | --- | --- |
| Câu hỏi ngoài tài liệu | Từ chối lịch sự (`"Xin lỗi, mình chưa có thông tin này trong tài liệu."`), gợi ý chủ đề khác | Đã kiểm tra offline (`eval` 4/4) và giọng nói (`4/4` câu ngoài phạm vi đều từ chối đúng) |
| STT nghe sai / câu mơ hồ | Hỏi lại một câu ngắn để làm rõ (theo quy tắc 6 trong `prompts.py`) | Đã kiểm tra bằng giọng nói (ví dụ câu *"muốn book xe"* nghe nhầm → bot hỏi lại) |
| Người dùng ngắt lời | Bot dừng phát âm thanh ngay và lắng nghe câu mới (`ALLOW_INTERRUPTIONS=true`) | Đã kiểm tra trực tiếp trên WebRTC |
| Provider lỗi 401/429/timeout | `voice-agent check --online` báo rõ mã lỗi HTTP; khi chạy thật log lỗi và không bịa câu trả lời | Đã kiểm tra `check --online` và xử lý thực tế khi mất mạng |
| Người dùng im lặng lâu | VAD không kích hoạt gửi audio rỗng lên STT/LLM, bot giữ trạng thái chờ | Đã kiểm tra trong các phiên chạy trên trình duyệt |

## 6. Reproducibility

- **Môi trường:** Windows 11, Python `3.12.4`, `pipecat-ai==1.18.0`, `onnxruntime==1.20.1` (hạ từ 1.32.0 để tránh lỗi access violation trên Windows).
- **Lệnh kiểm tra & chạy:**
  - `voice-agent check --online`
  - `voice-agent eval`
  - `voice-agent run` (truy cập `http://localhost:7860/client`, thử nghiệm trên iPhone Safari qua Cloudflare Tunnel)
- **Mạng khi đo latency:** Wi-Fi nội bộ tại Việt Nam, kết nối API Groq (STT/LLM) và Cartesia (TTS).
