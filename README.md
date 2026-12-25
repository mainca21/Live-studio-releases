# LIVE Studio — v0.10.2 Gaming Pro Red · Auto Update Fix

Bản sửa lỗi tự cập nhật cho LIVE Studio Gaming Pro đỏ–đen.

## Sửa lỗi v0.10.2
- Đặt GitHub publish config mặc định trong Electron Builder để mọi bản cài Windows đều có `resources/app-update.yml`.
- Build workflow truyền owner/repository rõ ràng và dừng nếu file cấu hình cập nhật không tồn tại hoặc sai nguồn.
- Khởi tạo `NsisUpdater()` theo cách chuẩn và dùng `setFeedURL()` để áp dụng GitHub owner/repo đã lưu trong ứng dụng.
- Kiểm tra trước file cấu hình nhúng để bản cài cũ thiếu file không còn ném lỗi ENOENT khó hiểu.

## Cách khắc phục cho người đang gặp ENOENT
Bản cài cũ thiếu `resources/app-update.yml` không thể tự tải bản sửa bằng updater đó. Cần cài thủ công Setup.exe v0.10.2 một lần. Sau khi cài bản này, có thể kiểm tra cập nhật trong ứng dụng cho các phiên bản tiếp theo.

## Build và phát hành
Upload source ZIP tại:
`source_bundle/live-studio-windows-gaming-pro-v0.10.2.zip`

Mở GitHub Actions → **Build and publish LIVE Studio for Windows** → **Run workflow** trên nhánh `main`.
Workflow kiểm tra SHA-256, version 0.10.2, cú pháp JavaScript, kiểm tra `dist/win-unpacked/resources/app-update.yml`, build installer và upload tuần tự Setup.exe, blockmap, latest.yml.

## Giữ nguyên
- Giao diện Gaming Pro đỏ–đen.
- TikTok LIVE connector, Creator Toolkit, preview, chế độ LITE, Soundboard, lệnh chat, milestones, Subathon, giveaway, poll, lucky wheel và các công cụ hiện có.
- Không tích hợp OBS/Browser Source.

## Lưu ý
- Repository phát hành cần Public.
- Không đưa `.env`, API key, token, cookie hoặc dữ liệu LIVE riêng lên GitHub.
- Chưa có code-signing certificate nên Windows có thể hiển thị cảnh báo SmartScreen.
- Đây là công cụ cộng đồng độc lập, không phải ứng dụng chính thức của TikTok hay DT-STUDIO.
