# LIVE Studio — Windows Auto Updates

Repository phát hành ứng dụng LIVE Studio cho TikTok LIVE.

## Bản mới: v0.10.1 — Gaming Pro Red
Upload source ZIP chính xác tại:
`source_bundle/live-studio-windows-gaming-pro-v0.10.1.zip`

Workflow kiểm tra SHA-256 và version trong `package.json` trước khi build. ZIP không chứa `.env`, API key, dữ liệu người dùng hay `node_modules`.

## Thay đổi v0.10.1
- Giao diện Gaming Pro đỏ–đen, điểm nhấn đỏ crimson và màu vàng đồng cho bảng xếp hạng.
- Sidebar điều hướng rõ nhóm Studio, công cụ tương tác, thư viện Creator và hệ thống.
- Header Creator Live Studio và shortcut tới Creator Toolkit.
- Tăng độ rõ của trạng thái kết nối, thẻ thống kê, feed sự kiện, sân khấu hiệu ứng và Creator cards.
- Giữ nguyên toàn bộ ID/handler chức năng hiện có; không thay connector hoặc xử lý sự kiện TikTok LIVE.
- Chế độ LITE mặc định bật: giảm chuyển động/transition, bỏ animation trang trí, dừng TTS/âm thanh theo logic hiện tại; vẫn hiển thị sân khấu preview ở dạng tĩnh.

## Tính năng giữ nguyên
- TikTok LIVE connector, event feed, gift effects, soundboard, custom chat commands, engagement milestones.
- Creator Toolkit, preset, URL effect, Top 3 gifts, overlay preview, Subathon, ranking, giveaway, poll, lucky wheel, TTS và translation (nếu provider đã cấu hình).
- Tự cập nhật qua GitHub Releases.

## Build Windows Setup.exe và tạo Release
1. Upload source ZIP đúng đường dẫn ở trên.
2. Mở tab **Actions**.
3. Chọn **Build and publish LIVE Studio for Windows**.
4. Chọn **Run workflow** trên nhánh `main`.
5. Khi thành công, GitHub Releases sẽ có Setup.exe, `latest.yml` và `.blockmap`.

## Lưu ý
- Repository cần Public để ứng dụng tải update không cần token.
- Build installer chạy trên GitHub Actions Windows runner.
- Chưa có code-signing certificate; Windows SmartScreen có thể cảnh báo nhà phát hành chưa xác minh.
- Sân khấu Overlay là bản xem trước bên trong LIVE Studio, không phải đầu ra video đưa trực tiếp lên TikTok.
- Không tích hợp OBS/Browser Source.
- Không đưa `.env`, API key, token, cookie hoặc log LIVE riêng lên repository công khai.
- Đây là công cụ cộng đồng độc lập; không phải ứng dụng chính thức của TikTok hay DT-STUDIO.
