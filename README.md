# LIVE Studio — Windows Auto Updates

Repository phát hành ứng dụng LIVE Studio cho TikTok LIVE.

## Bản mới: v0.10.0 — Creator Toolkit
Upload source ZIP chính xác tại:
`source_bundle/live-studio-windows-creator-toolkit-v0.10.0.zip`

Workflow kiểm tra SHA-256 và version trong `package.json` trước khi build. ZIP không chứa `.env`, API key, dữ liệu người dùng hoặc `node_modules`.

## Tính năng v0.10.0
- Lệnh chat tùy chỉnh tối đa 30 lệnh, định dạng `!lenh | phản hồi | all/allowlist`.
- Biến cá nhân hóa trong phản hồi: `{user}`, `{room}`, `{viewers}`, `{diamonds}`, `{goal}`.
- Allowlist username thủ công cho lệnh riêng tư, cooldown 8 giây theo người dùng/lệnh.
- Tùy chọn TTS đọc phản hồi lệnh; TTS tự tắt trong Chế độ chơi game LITE.
- Cột mốc lượt thích, follow mới và chia sẻ theo từng phòng; thông báo một lần/mốc/chu kỳ và lưu trạng thái cục bộ.
- Giữ tính năng v0.9.9: Creator Cockpit, URL effect theo Gift ID, Soundboard Gift ID, Top 3 quà, Top người tặng, hiệu ứng quà, preset, Subathon, mục tiêu, PK/Kill, mini game, TTS, dịch bình luận (nếu đã cấu hình).

## Giới hạn minh bạch
- Lệnh tùy chỉnh chỉ tạo phản hồi nội bộ trong LIVE Studio và tùy chọn đọc bằng TTS trên máy streamer. Không gửi tin nhắn ngược lên chat TikTok.
- Allowlist là danh sách username do streamer tự quản lý. Connector không cung cấp vai trò moderator đáng tin cậy ở mọi phiên nên ứng dụng không tự nhận diện moderator.
- Mốc tương tác dựa trên counter mà TikTok connector cung cấp. Nếu connector không gửi loại event/số liệu tương ứng, mốc đó sẽ không tăng.
- Chế độ LITE vẫn nhận sự kiện và cập nhật số liệu; tắt hiệu ứng, âm thanh và TTS để giảm tải khi chơi game.
- Overlay là preview trong ứng dụng, không phải video output đưa lên TikTok. Không tích hợp OBS/Browser Source.

## Build Windows Setup.exe và tạo Release
1. Mở tab **Actions**.
2. Chọn **Build and publish LIVE Studio for Windows**.
3. Chọn **Run workflow** trên nhánh `main`.
4. Workflow xác minh ZIP, giải nén, tạo tag `v0.10.0`, cài dependencies, kiểm tra JavaScript và build NSIS.
5. Khi thành công, GitHub Releases sẽ có Setup.exe, `latest.yml` và `.blockmap`.

## Cấu hình cập nhật trong ứng dụng
Trong LIVE Studio Desktop, mở **Thiết lập cập nhật tự động** và nhập:
- GitHub owner: `mainca21`
- Repository: `Live-studio-releases`

Ứng dụng dùng public GitHub Releases để kiểm tra và tải cập nhật, không cần nhúng GitHub token vào ứng dụng.

## Phát hành phiên bản sau
1. Tăng `version` trong `package.json`.
2. Tạo ZIP source mới, cập nhật đường dẫn và SHA-256 trong workflow.
3. Upload ZIP mới vào `source_bundle/`.
4. Chạy workflow thủ công trong tab Actions.
5. GitHub Actions tạo tag, Setup.exe và update feed.

## Lưu ý
- Repository cần Public để ứng dụng người dùng tải bản cập nhật mà không cần token.
- Build installer chạy trên GitHub Actions Windows runner.
- Chưa có code-signing certificate; Windows SmartScreen có thể cảnh báo nhà phát hành chưa xác minh.
- Không đưa `.env`, API key, token, cookie hoặc dữ liệu LIVE riêng lên repository công khai.
- Đây là công cụ cộng đồng độc lập; không phải ứng dụng chính thức của TikTok hay DT-STUDIO.
