# LIVE Studio — Automatic Windows Updates

Repository phát hành ứng dụng LIVE Studio cho TikTok LIVE.

## Cách phát hành bản Windows đầu tiên
1. Mở tab **Actions** của repository và cho phép workflow chạy.
2. Chọn workflow **Build and publish LIVE Studio for Windows**.
3. Chọn **Run workflow** trên nhánh `main`.
4. Workflow giải mã source bundle, cài dependencies, kiểm tra JavaScript và build Windows NSIS installer.
5. GitHub Release sẽ chứa Setup.exe cùng metadata `latest.yml` để ứng dụng đang cài kiểm tra bản mới.

## Source bundle
Mã nguồn ứng dụng được đóng gói trong `source_bundle.zip.b64`. Đây là base64 của ZIP source, workflow sẽ giải mã trong runner Windows trước khi build. Không chứa file `.env`, API key, dữ liệu người dùng hay `node_modules`.

## Cấu hình trong ứng dụng
Trong LIVE Studio Desktop, mở **Thiết lập cập nhật tự động** và nhập:
- GitHub owner: `mainca21`
- Repository: `Live-studio-releases`

Ứng dụng dùng GitHub Releases để kiểm tra và tải bản cập nhật. Repository cần để Public để không cần nhúng token GitHub vào ứng dụng.

## Phát hành các phiên bản sau
Khi source bundle được cập nhật, chạy workflow từ tab Actions. Trước mỗi lần phát hành, tăng `version` trong `package.json` bên trong ZIP và đặt đúng version mới. Không commit `.env` hoặc credentials.

## Lưu ý
- Build installer chạy trên GitHub Actions Windows runner.
- Chưa có code-signing certificate; Windows SmartScreen có thể cảnh báo nhà phát hành chưa xác minh.
- GitHub Releases là nguồn tải installer/update feed. Người dùng cuối chỉ cần bấm cập nhật trong ứng dụng, không phải tải ZIP source.
