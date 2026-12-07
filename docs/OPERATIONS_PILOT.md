# BIO MASTER Operations Kit 1.0

## Mục tiêu
Đưa Developer Studio 1.2 vào vận hành. Kho release-only này vẫn Private. Chưa có bản phát hành học sinh mới, chưa có khóa ký thật hoặc học liệu tải lên GitHub.

## Thiết lập kho mã nguồn
1. Trên Windows, giải nén Operations Kit vào thư mục riêng. Cài Git for Windows và GitHub CLI nếu thiếu.
2. Chạy `THIET_LAP_KHO_GITHUB.bat`, đăng nhập đúng `ngokiensmc-dotcom`, đọc phạm vi và xác nhận tạo/dùng kho Private trống `bio-master-dev`. Công cụ chỉ tải 36 tệp mã nguồn quản trị và workflow đã đóng gói; không quét app, MP3, SGK, hồ sơ hoặc khóa. Không ghi đè kho có commit, không force push. CI có thể dùng quota/phí Actions; chỉ xác nhận nếu đồng ý.
3. Kiểm tra https://github.com/ngokiensmc-dotcom/bio-master-dev/actions sau khi push. CI chạy Go test/vet/build trên Linux/Windows, kiểm tra cú pháp PowerShell, Node/Python; quyền read-only, ghim SHA checkout/setup-go. Test cần app thật được skip trên CI không có học liệu. CI chưa được chạy trên GitHub. Không tự ký hay publish.

## Nghiệm thu Windows
1. Chạy `CHAY_NGHIEM_THU_WINDOWS.bat`, chọn thư mục app nguyên vẹn từ ZIP Admin Studio 2.2.0. Công cụ dùng bản sao tạm, khóa thử và hồ sơ giả lập, không sửa bản cài hoặc khóa thật.
2. Kiểm tra `QA_RESULT.json` và `QA_LOG.txt` trong `QA-Windows-*`. Nếu fail hoặc thiếu OPERATIONS_PILOT_PASS, không phát hành. Kiểm tra log trước khi chia sẻ vì có thể chứa đường dẫn cục bộ.
3. Tiếp tục nghiệm thu Electron, giọng đọc, Ollama Qwen3 thật, chống cập nhật khi thi, hồ sơ thật và rollback bằng bản ký riêng của quản trị viên. Xác minh quyền phân phối và thẩm định nội dung. Chỉ sau đó mới chuẩn bị release nháp.
4. Updater 2.2 không đọc được kho Private ẩn danh; cần nguồn HTTPS có quyền đọc phù hợp trước khi thử online. Không nhúng token quản trị vào máy học sinh. Không chuyển kho Public tự động.

## Trạng thái kiểm thử
- Bootstrap: 3 test Go và 5 kịch bản GitHub/Git giả lập đạt trên Linux, không gọi tạo repo thật.
- Backend: 10 fixture tests đạt; 3 test dữ liệu thật có kết quả PASS trước khi lệnh tổng hợp hết thời gian. Test OperationsPilot chạy riêng đạt trên app 2.2.0 nguyên gốc, ký/cập nhật/rollback 2.2.1, giữ 123 bài/3.341 câu/247 MP3 và hồ sơ mẫu. Delta 44.376 byte. Không dùng khóa thử để phát hành.
- Hai EXE cross-compile Windows x64; chưa chạy Windows thật, chưa ký Authenticode. CI YAML/JS/Python kiểm tra cục bộ; PowerShell chưa parse trên máy thật.
- Kho `bio-master-dev` chưa được xác nhận tồn tại trong kết nối hiện tại, chưa tạo CI thật. Tài liệu này không đánh dấu nghiệm thu đã đạt.

Xem `RELEASE_CHECKLIST.md` và `DEVELOPER_STUDIO.md` để thực hiện các bước còn lại.
