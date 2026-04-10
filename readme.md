# VibeVoice (Microsoft) - Mổ Xẻ Nền Tảng AI Xử Lý Giọng Nói

Đây là tài liệu phân tích kỹ thuật chuyên sâu về mã nguồn dự án **VibeVoice** của Microsoft, một hệ sinh thái AI xử lý giọng nói mã nguồn mở (bao gồm ASR và TTS).

## 1. Giới thiệu
VibeVoice được viết hoàn toàn bằng Python, cung cấp các mô hình nền tảng cho cả hai lĩnh vực:
- **ASR (Automatic Speech Recognition)**: Nhận dạng giọng nói tự động.
- **TTS (Text-to-Speech)**: Tổng hợp giọng nói từ văn bản.

## 2. Kiến trúc Công nghệ Cốt lõi
- **Bộ mã hóa liên tục (Continuous Tokenizers) 7.5 Hz**: Ép tần số khung hình xuống cực thấp để giải quyết bài toán OOM cho các chuỗi audio dài tới 60 phút, nhét vừa cửa sổ ngữ cảnh 64.000 token.
- **Next-token Diffusion Framework**: Kết hợp giữa sức mạnh đọc hiểu của LLM (Qwen2.5 1.5B) và Đầu khuếch tán (Diffusion Head) để tái tạo chi tiết âm thanh chân thực, thay vì chỉ xuất văn bản thô.

## 3. Tính năng Nổi bật
### Nhận dạng giọng nói (VibeVoice-ASR-7B)
- **Xử lý nguyên khối (Single-pass):** Nạp toàn bộ 60 phút âm thanh một lần, không cắt vụn dữ liệu.
- **Học đa nhiệm:** Xử lý đồng thời Diarization (nhận diện người nói) và Timestamp (gán nhãn thời gian). Đầu ra được định dạng sẵn: **Who - When - What**.
- **Tùy chỉnh Hotwords:** Định hướng ưu tiên nhận dạng các từ khóa chuyên ngành.

### Tổng hợp giọng nói (VibeVoice-TTS)
- **VibeVoice-TTS-1.5B:** Sinh podcast 90 phút (4 người nói) trong một lần chạy duy nhất, tự động phân vai và đổi tông giọng mượt mà.
- **VibeVoice-Realtime-0.5B:** Ép tham số xuống 0.5B để xử lý luồng (streaming) văn bản liên tục với độ trễ (First Audible Latency) siêu thấp, chỉ ở mức 300ms.

## 4. Responsible AI & Động thái phòng ngừa Deepfake
- Nhằm ngăn chặn nguy cơ tạo Deepfake lừa đảo do chất lượng giả giọng xuất sắc của mô hình, Microsoft đã **chủ động xóa bỏ mã nguồn thực thi phần TTS** vào tháng 09/2025. 
- Việc này tạo ra **"rào cản ma sát kỹ thuật" (Technical Friction)**, ép người dùng phải có chuyên môn cao (tự viết luồng inference từ file weights) thay vì chạy các đoạn mã "1-click", góp phần hạn chế sự lạm dụng của kẻ xấu.

---

## 🛠 Cách xem báo cáo bản HTML
Báo cáo chi tiết có giao diện thân thiện đã được cấu trúc thành trang web tĩnh trong dự án này.
1. Đảm bảo bạn đã tải file ảnh sơ đồ kiến trúc lưu dươi tên `vibevoice_flow.png.png` vào cùng thư mục.
2. Mở file `index.html` bằng bất kỳ trình duyệt web nào (Chrome, Edge, Safari...).
