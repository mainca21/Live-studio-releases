# LIVE Studio — v0.10.4 Premium Gaming Pro UI

Bản giao diện Premium Gaming Pro đỏ–đen cho ứng dụng TikTok LIVE.

## Giao diện v0.10.4
- Làm mới toàn bộ phân cấp typography, sidebar, header, hero workspace, KPI, event feed, gift stage, settings và Creator Toolkit.
- Thiết kế riêng Audio Console cho TTS: trạng thái voice, lựa chọn giọng, mở Windows Speech Settings, quét lại voice, hướng dẫn cài giọng, thanh tốc độ/âm lượng và nút thử giọng.
- Không tải font/ảnh ngoài Internet để giảm lưu lượng và giữ giao diện ổn định khi stream game.
- Giữ nguyên các ID HTML và handler ứng dụng để không làm mất chức năng.
- LITE giữ bố cục đẹp, giảm chuyển động và hiển thị preview tĩnh nhẹ.

## Chức năng giữ nguyên
TikTok LIVE connector, event feed, gift effects, soundboard, Gift ID/URL effects, Top 3 gifts, ranking, custom chat commands, engagement milestones, Subathon, goal, giveaway, poll, lucky wheel, PK/Kill, history, TTS và auto-update qua GitHub Releases.

Không tích hợp OBS hoặc Browser Source.

## Upload source và build Setup.exe
Upload source ZIP chính xác tại:
`source_bundle/live-studio-windows-gaming-pro-v0.10.4.zip`

1. Mở tab **Actions**.
2. Chọn **Build and publish LIVE Studio for Windows**.
3. Chọn **Run workflow** trên nhánh `main`.
4. Workflow kiểm tra SHA-256 và version 0.10.4, cài dependencies, kiểm tra JavaScript, xác nhận `resources/app-update.yml`, build Setup.exe và upload lần lượt Setup.exe, blockmap, `latest.yml`.
5. Bước cuối xác minh đủ cả ba asset trước khi báo thành công.

## Cập nhật tự động
Trong app, GitHub owner: `mainca21`, Repository: `Live-studio-releases`.
Ứng dụng cần public GitHub Release để tải bản cập nhật mà không nhúng token.

## An toàn
- Không commit `.env`, API key, token, cookie, thông tin đăng nhập TikTok hoặc dữ liệu LIVE riêng.
- Chưa có code-signing certificate nên Windows SmartScreen có thể hiển thị cảnh báo nhà phát hành chưa xác minh.
- Đây là công cụ cộng đồng độc lập, không phải ứng dụng chính thức của TikTok hay DT-STUDIO.
