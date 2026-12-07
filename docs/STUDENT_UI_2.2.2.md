# BIO MASTER AI 2.2.2 Student Edition

**Trạng thái: bản ứng viên, chưa phát hành online.** Nâng cấp giao diện từ 2.2.0 Professional, kế thừa hiển thị bảo trì của 2.2.1 Pilot.

- Sáu mục học tập chính: Hôm nay, Bài học, Luyện tập, Kiểm tra, Ôn câu sai, Gia sư AI. Tiến độ/Cài đặt ở nhóm riêng. Bài học theo lớp/chương; học từng bước và tiếp tục đúng vị trí; cấu hình AI và các công cụ chuyên sâu được phân nhóm.
- Không thay đổi học liệu, ID câu, đáp án, cấu trúc hồ sơ, AI core hay âm thanh. Toàn bộ tệp trong data/, voice/ và editor/ khớp SHA-256 với bản 2.2.0.
- QA cục bộ: 11 nhóm kiểm thử UI học sinh, 32 tổ hợp màn hình/khung nhìn không tràn ngang, 12 kiểm thử giao diện AI, 5 kiểm thử giao diện bảo trì; không có lỗi JS trong các kịch bản. Chromium Linux dùng JS/CSS thật nạp inline, lưu trữ/IPC mô phỏng. MP3 thật được phát thử; Ollama thật và Electron Windows chưa nghiệm thu.
- Gói thử cập nhật 2.2.0 → 2.2.2: 98.956 byte, dùng khóa Ed25519 tạm để kiểm thử trên Linux, xác minh inventory, cài/rollback toàn bộ tệp và giữ hồ sơ mẫu. Không phân phối khóa thử.
- Setup Windows x64 118.866.735 byte; SHA-256 `983e03857ae8f64a5b1f72305e86aab90d4edb22d39f4837689d3da8742463eb`. Đã cross-compile, kiểm tra payload 844 tệp; chưa ký Authenticode, chưa cài Windows thật. Electron/Ollama/Qwen3 tải nếu chưa có hoặc chưa chuẩn bị offline.

## Phát hành
Gói mã nguồn giao diện được cung cấp riêng, không phải gói đã ký. Sao chép app 2.2.0 hoặc 2.2.1 đã nghiệm thu; chép overlay vào bản làm việc, giữ baseline nguyên vẹn, dùng Developer Studio 1.2 tạo phiên bản 2.2.2 bằng khóa quản trị thật. Nghiệm thu Windows trước khi tải release nháp. Kho hiện Private, không có nguồn HTTPS đọc ẩn danh được thiết lập cho updater. Chưa tải setup, học liệu, MP3 hay khóa lên GitHub. Không tự publish.
