# LIVE Studio — Automatic Windows Updates

Repository phát hành Windows Desktop cho LIVE Studio (TikTok LIVE).

## Upload source một lần
Tải gói source ZIP đúng phiên bản v0.9.6 và upload lên repository tại đúng đường dẫn:

`source_bundle/live-studio-windows-subathon-v0.9.6.zip`

Workflow có bước kiểm tra SHA-256 và phiên bản `package.json`; nếu file không đúng gói đã chuẩn bị, workflow sẽ dừng trước khi build. Gói ZIP này không chứa `.env`, API key, dữ liệu người dùng hoặc `node_modules`.

## Build Windows Setup.exe và tạo Release đầu tiên
1. Mở tab **Actions**.
2. Chọn **Build and publish LIVE Studio for Windows**.
3. Nhấn **Run workflow** trên nhánh `main`.
4. Chờ workflow xác minh source, cài dependencies, kiểm tra JavaScript và build NSIS.
5. Khi thành công, GitHub Releases sẽ có Windows Setup.exe cùng metadata `latest.yml`.

## Cấu hình cập nhật trong LIVE Studio
Trong ứng dụng Windows, mở **Thiết lập cập nhật tự động** và nhập:
- GitHub owner: `mainca21`
- Repository: `Live-studio-releases`

Ứng dụng dùng public GitHub Releases để kiểm tra và tải bản cập nhật, không cần đưa GitHub token vào ứng dụng.

## Phát hành phiên bản sau
Khi cập nhật source:
1. Tăng `version` trong `package.json`.
2. Tạo source ZIP mới, cập nhật file trong `source_bundle/` và SHA-256 tương ứng trong workflow.
3. Chạy workflow thủ công hoặc push tag `v*`.
4. GitHub Actions build và phát hành Windows installer/update feed mới.

## Lưu ý
- Repository cần Public để ứng dụng cài trên máy người dùng tải bản cập nhật mà không cần token.
- Build installer chạy trên GitHub Actions Windows runner.
- Chưa có code-signing certificate; Windows SmartScreen có thể cảnh báo nhà phát hành chưa xác minh.
- Dữ liệu LIVE và cấu hình riêng nằm trong AppData của máy, không thuộc repository phát hành.
- Connector TikTok LIVE là adapter cộng đồng không chính thức; cần kiểm tra bằng tài khoản LIVE thực tế sau khi cài.
