# BIO MASTER Control Center 1.1 — DevOps

## Phạm vi
Bản quản trị mở rộng từ Control Center 1.0; không thay thế bản học sinh 2.2. Kho phát hành giữ nguyên private, không có gói phát hành mới hoặc khóa ký được tải lên.

- Content Studio: chỉnh gợi ý/lời giải câu luyện hoặc thêm MC có ID mới trên bản sao. Không sửa dữ kiện/đáp án câu cũ, không tự đưa câu mới vào bài thi. Đồng bộ learning.json và learning.js; giữ âm thanh và bản đối chiếu.
- Auto QA Pro: kiểm tra đáp án theo kiểu dữ liệu, 1.249 tham chiếu trong bộ học liệu 2.2, đối chiếu dữ kiện/đáp án/ID cũ với bản gốc. Chặn tạo bản phát hành khi phát hiện sai cấu trúc hoặc thay đổi hợp đồng chấm điểm cũ. Nội dung chuyên môn vẫn cần giáo viên duyệt.
- AI Quality Monitor: 12 tình huống tổng hợp ở ba lớp, chạy API giả lập hoặc Ollama thật trên máy quản trị (Node.js 22+). Không gửi dữ liệu học sinh hay gọi cloud. Báo cáo từng tình huống, chưa tự chấm khoa học.
- Build: preflight trước khi tạo gói đầy đủ/chênh lệch, ký Ed25519 và xác minh lại. Vẫn yêu cầu xác nhận nghiệm thu trên Windows và quyền phân phối trước khi tải bản nháp.

## Kết quả kiểm thử cục bộ
12 bài kiểm thử Go đạt trên Linux, bao gồm 2.2.0 → 2.2.1 và rollback trên dữ liệu thật; 123 bài, 3.341 câu, 247 MP3 bảo toàn. Truy xuất và cấu trúc API giả lập đạt 12/12; chưa đánh giá suy luận Ollama thật. Thử build 2.2.2 chỉ dùng kiểm thử, đã xác minh gói và chặn sửa đáp án cũ. Không phát hành.

## CI/CD
Gói quản trị 1.1 có `ci/devops-check.yml` làm mẫu GitHub Actions cho kho mã nguồn riêng, chạy Go test/vet/build trên Linux và Windows, phân tích cú pháp PowerShell. Kho release-only hiện không chứa nguồn backend nên chưa kích hoạt CI. Không tải mã nguồn/học liệu lên kho này để tránh trộn nơi phát triển và phát hành. Không đưa khóa ký vào GitHub. Stable vẫn là kênh hiện có; Beta và tự động sửa từ xa chưa triển khai.

## Nghiệm thu tiếp theo
Chạy Control Center 1.1 trên máy Windows thật, kiểm tra giao diện Content Studio và QA, chạy Ollama thật, xác nhận bản cập nhật offline và khôi phục hồ sơ. Sau đó mới thiết lập nguồn HTTPS được phép đọc để thử cập nhật trực tuyến. Xem `docs/RELEASE_CHECKLIST.md`.
