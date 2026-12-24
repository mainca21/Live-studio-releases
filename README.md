# LIVE Studio — Automatic Windows Updates

Repository phát hành Windows Desktop cho LIVE Studio (TikTok LIVE).

## Source đang được chuẩn bị
Mã nguồn v0.9.6 nằm trong sáu phần Base64:
- `source_bundle/part01.b64`
- `source_bundle/part02.b64`
- `source_bundle/part03.b64`
- `source_bundle/part04.b64`
- `source_bundle/part05.b64`
- `source_bundle/part06.b64`

Workflow kiểm tra SHA-256 của từng phần, ghép thành ZIP, kiểm tra SHA-256 tổng thể rồi mới giải nén và build. Gói nguồn không chứa `.env`, API key, dữ liệu người dùng hoặc `node_modules`.

## Tạo bản Windows đầu tiên
1. Mở tab **Actions**.
2. Chọn **Build and publish LIVE Studio for Windows**.
3. Nhấn **Run workflow** trên nhánh `main`.
4. Chờ job kiểm tra source, cài dependencies, kiểm tra JavaScript và build NSIS.
5. Khi job thành công, GitHub Releases sẽ có Setup.exe và metadata `latest.yml`.

## Cấu hình cập nhật trong LIVE Studio
Trong ứng dụng Windows, mở **Thiết lập cập nhật tự động** và nhập:
- GitHub owner: `mainca21`
- Repository: `Live-studio-releases`

Ứng dụng dùng public GitHub Releases để tìm và tải cập nhật, không cần đưa GitHub token vào ứng dụng.

## Phát hành bản mới
Khi source đã được cập nhật:
1. Tăng `version` trong `package.json`.
2. Đóng gói source ZIP mới và cập nhật sáu phần `source_bundle/part*.b64` cùng SHA-256 mới trong workflow.
3. Chạy workflow thủ công hoặc push tag `v*`.
4. GitHub Actions tạo installer Windows và update feed tương ứng.

## Lưu ý an toàn và vận hành
- Repository Public là cần thiết để ứng dụng người dùng tải update mà không nhúng token.
- Chưa có code-signing certificate; Windows SmartScreen có thể cảnh báo nhà phát hành chưa xác minh.
- Cấu hình AI/dịch và dữ liệu LIVE nằm trong AppData của máy, không thuộc repository phát hành.
- Connector TikTok LIVE là adapter cộng đồng không chính thức; kiểm tra bằng tài khoản LIVE thực tế sau khi cài.
