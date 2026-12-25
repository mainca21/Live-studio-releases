# LIVE Studio — Windows Auto Updates

Repository phát hành ứng dụng LIVE Studio cho TikTok LIVE.

## Bản mới: v0.9.8 — Creator Cockpit
Upload source ZIP chính xác tại:
`source_bundle/live-studio-windows-creator-cockpit-v0.9.8.zip`

Workflow kiểm tra SHA-256 và version trong `package.json` trước khi build. ZIP v0.9.8 không chứa `.env`, API key, dữ liệu người dùng hoặc `node_modules`.

## Tính năng v0.9.8
- Dashboard Creator Cockpit làm mới, thẻ số liệu và trạng thái kết nối LIVE.
- Tìm kiếm và lọc sự kiện trực tiếp theo loại, người xem, bình luận hoặc tên quà.
- Lời cảm ơn có mẫu riêng theo quà và biến cá nhân hoá.
- Cột mốc kim cương và tuỳ chọn đọc lời chúc.
- Vinh danh khi đổi người dẫn đầu Top 1.
- Giới hạn âm thanh quà tặng theo số kim cương.
- TikTok LIVE Only, chế độ LITE; không tích hợp OBS/Browser Source.

## Build Windows Setup.exe và tạo Release
1. Mở tab **Actions**.
2. Chọn **Build and publish LIVE Studio for Windows**.
3. Chọn **Run workflow** trên nhánh `main`.
4. Workflow xác minh ZIP, giải nén, tạo tag `v0.9.8`, cài dependencies, kiểm tra JavaScript và build NSIS.
5. Khi thành công, GitHub Releases sẽ có Setup.exe, `latest.yml` và `.blockmap`.

## Cấu hình cập nhật trong ứng dụng
Trong LIVE Studio Desktop, mở **Thiết lập cập nhật tự động** và nhập:
- GitHub owner: `mainca21`
- Repository: `Live-studio-releases`

Ứng dụng dùng public GitHub Releases để kiểm tra và tải cập nhật, không cần nhúng GitHub token vào ứng dụng.

## Phát hành phiên bản sau
1. Tăng `version` trong `package.json` của source.
2. Tạo ZIP source mới, cập nhật đường dẫn và SHA-256 trong workflow.
3. Upload ZIP mới vào `source_bundle/`.
4. Chạy workflow thủ công trong tab Actions.
5. GitHub Actions tạo tag, Setup.exe và update feed.

## Lưu ý
- Repository cần Public để ứng dụng người dùng tải bản cập nhật mà không cần token.
- Build installer chạy trên GitHub Actions Windows runner.
- Chưa có code-signing certificate; Windows SmartScreen có thể cảnh báo nhà phát hành chưa xác minh.
- Dữ liệu LIVE và cấu hình riêng nằm trong AppData của máy, không thuộc repository phát hành.
- Đây là công cụ cộng đồng độc lập; không phải ứng dụng chính thức của TikTok hay DT-STUDIO.
