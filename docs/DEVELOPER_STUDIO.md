# BIO MASTER Developer Studio 1.2

Bản quản trị nâng cấp Control Center 1.1; không thay thế app học sinh 2.2.

- Content Pro: sửa phần văn bản của 123 bài, 124 chuyên mục và chú thích 15 sơ đồ qua đề xuất gắn SHA-256 nguồn. Giữ ID, cấu trúc bước, dữ kiện/đáp án câu cũ. Duyệt chuyên môn trước khi tạo bản sao.
- Voice Manager: kiểm tra 247 kịch bản so với văn bản hiện tại, tái tạo đúng một MP3 nếu cần bằng Kokoro đã cài cục bộ. Nghe duyệt, kiểm tra hash, giải mã FFmpeg, từ chối MP3 cũ, đồng bộ manifest/kịch bản và chặn đóng gói nếu nội dung đọc lệch. Không tự xác nhận nội dung âm thanh.
- AI Builder: Ollama Local sinh câu trắc nghiệm mới có dẫn nguồn; lưu JSON chờ thẩm định, không tự sửa app. Nhập sau duyệt với ID mới vào nhóm luyện tập. Benchmark so sánh cùng 12 câu, cùng nguồn; chưa tự chấm khoa học.
- Kết quả cục bộ: 14 bài kiểm thử Go đạt trên Linux (kể cả pilot chạy riêng), kiểm tra 123 bài/3.341 câu/247 MP3 nguồn, ký và kiểm tra delta mẫu 1.016.055 byte sau sửa lời giảng và âm thanh giả lập; không phát hành. Kiểm thử AI fixture và cú pháp Node/Python đạt. Backend cross-compile Windows x64; Windows Forms chưa chạy hoặc parse bằng PowerShell thật. Kokoro/Ollama thật chưa chạy, nội dung cần giáo viên duyệt.
- Gói source-only riêng kèm mẫu GitHub Actions kiểm tra Go, PowerShell, JS, Python cho repo phát triển PRIVATE `bio-master-dev`; chưa tạo repo đó hoặc chạy CI. Không đưa mã nguồn quản trị vào repo release-only. Stable hiện là kênh duy nhất; Beta và sửa runtime từ xa chưa triển khai.

## Bước nghiệm thu
Cài Developer Studio 1.2 trên máy quản trị, tạo đề xuất, nghe/duyệt audio mới nếu cần, thử AI local, chạy QA, tạo gói đã ký, thử offline và rollback trên máy Windows thật. Chỉ tải bản NHÁP sau nghiệm thu và xác minh quyền phân phối. Kho hiện private, không có gói học sinh hoặc khóa ký được tải lên; cập nhật online vẫn cần nguồn HTTPS đọc được phù hợp. Xem `docs/RELEASE_CHECKLIST.md`.
