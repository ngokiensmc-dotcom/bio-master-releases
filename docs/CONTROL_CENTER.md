# BIO MASTER Control Center 1.0

Công cụ quản trị cục bộ, bổ sung vào Admin Studio 2.2. Không phải bản nâng cấp ứng dụng học sinh và không tự xuất bản.

## Vận hành
1. Giải nén Control Center cạnh ADMIN_STUDIO.bat; chạy START_CONTROL_CENTER.bat. Chọn app nguồn, app đối chiếu nguyên vẹn, thư mục lưu, và khóa ký riêng. Repo mặc định: ngokiensmc-dotcom/bio-master-releases.
2. Kiểm tra / so sánh. Lần đầu tạo gói thử 2.2.1 từ app 2.2.0 nguyên gốc. Các lần sau chọn mã nguồn đã chỉnh sửa và phiên bản cao hơn; công cụ tạo bản sao, ký và xác minh ZIP đầy đủ/chênh lệch. Không ghi đè bản nguồn.
3. Chọn gói phát hành và xác minh lại. Nghiệm thu trên máy Windows thật: cài/chạy, nhập offline, bài học/âm thanh/AI, thi và hồ sơ, rollback, quyền phân phối, nội dung chuyên môn. Biên bản do quản trị viên xác nhận, gắn với manifest SHA-256 và vân tay khóa; không thay thế thẩm định độc lập.
4. Đăng nhập GitHub CLI cục bộ bằng gh auth login. Chọn tải bản NHÁP. Chỉ manifest và các ZIP được tải, không tải khóa riêng, hồ sơ hay biên bản. Kiểm tra GitHub và Publish thủ công khi đủ điều kiện.
5. Giữ repo private trong giai đoạn thử. Updater 2.2 cần nguồn tải HTTPS đọc được không cần token. Chưa bật cập nhật trực tuyến cho máy học sinh từ kho private; tiếp tục dùng gói offline hoặc thiết lập nguồn HTTPS phù hợp. Chỉ công khai học liệu khi có quyền phân phối.

## Trạng thái nghiệm thu
- Backend Control Center: 10 bài kiểm thử Go đạt trên Linux, gồm dựng gói với dữ liệu thật và rollback; upload GitHub được mô phỏng, chưa tải tài sản thật.
- Dữ liệu nguồn: 123 bài, 3.341 câu, 247 MP3; kiểm tra cấu trúc và SHA-256, không phải thẩm định khoa học.
- Windows x64: đã biên dịch backend; giao diện Windows Forms và quy trình cài/chạy trên máy Windows thật chưa nghiệm thu.
- Chưa phát hành 2.2.1 công khai, chưa thiết lập CI/CD hoặc giám sát máy học sinh từ xa. Không commit khóa ký, token, dữ liệu học sinh hoặc các bản dựng thử nghiệm.
