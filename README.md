# BIO MASTER AI — Release Center

Kho quản lý phát hành, bảo trì và cập nhật BIO MASTER AI Desktop cho Windows.

**Trạng thái:** thử nghiệm triển khai 2.2.1; chưa phát hành cho học sinh.

## Quy trình

1. Dùng Admin Studio 2.2 gốc và Release Pilot 2.2.1 trên máy quản trị để tạo gói đã ký.
2. Khóa Ed25519 riêng phải ở máy quản trị; sao lưu ngoại tuyến. Không commit khóa, token, API key hoặc hồ sơ học tập.
3. Chuyển `update-trust.json` và mã vân tay khóa công khai qua kênh tin cậy tới một máy Windows thử nghiệm.
4. Thử nhập gói offline, cài, kiểm tra bài học, âm thanh, AI Local và khôi phục 2.2.0.
5. Sau khi đạt nghiệm thu và có quyền phân phối học liệu, tạo GitHub Release nháp với tag `v2.2.1`, tải các tài sản đã ký và kiểm tra trước khi Publish.

## Tài sản của mỗi bản phát hành

- `latest.json` — manifest có chữ ký.
- `BIO-<version>-app.zip` — gói ứng dụng đầy đủ.
- `BIO-<base>-to-<version>.zip` — gói chênh lệch nếu có.
- `update-trust.json` — tệp xác lập nguồn tin cậy, gửi riêng cho người dùng qua kênh đáng tin cậy; không có khóa riêng.

Nguồn cập nhật dự kiến: https://github.com/ngokiensmc-dotcom/bio-master-releases/releases/latest/download/latest.json

**Kho hiện là private.** BIO MASTER 2.2 tải gói HTTPS không sử dụng token; do đó chưa thể dùng kho riêng tư này làm nguồn cập nhật tự động trên máy học sinh. Chỉ chuyển kho phát hành sang public sau khi nghiệm thu và xác minh quyền phân phối, hoặc triển khai một máy chủ tải HTTPS phù hợp. Giữ mã nguồn quản trị và khóa ký riêng bên ngoài kho phát hành.

## Các nguyên tắc phát hành

- Không tự cài hoặc khởi động lại khi học sinh đang thi.
- Sao lưu và giữ nguyên hồ sơ; không ghi đè dữ liệu người dùng hoặc mô hình Ollama.
- Không phát hành bản chưa qua kiểm thử Windows và xác minh chữ ký.
- Không chỉnh sửa tài sản sau khi ký; nếu cần sửa, phát hành phiên bản mới.
- Kiểm tra cấu trúc học liệu không thay thế thẩm định khoa học của giáo viên.

Xem [quy trình nghiệm thu](docs/RELEASE_CHECKLIST.md) và [Releases](https://github.com/ngokiensmc-dotcom/bio-master-releases/releases).
