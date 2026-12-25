# LIVE Studio — v0.10.5 Gift Effects Test & LITE Fix

Bản nâng cấp hệ thống hiệu ứng quà cho LIVE Studio Gaming Pro đỏ–đen.

## Thay đổi v0.10.5
- Thêm nút **Thử hiệu ứng đang chọn** và **Chạy thử cả 8 hiệu ứng**, không cần kết nối TikTok LIVE.
- Hiệu ứng chính nhận luật theo Gift ID hoặc tên quà; ưu tiên Gift ID, tên khớp chính xác/chi tiết hơn được ưu tiên.
- Chế độ LITE vẫn hiển thị thẻ quà tĩnh để streamer nhìn thấy quà, đồng thời tắt iframe URL, âm thanh và TTS.
- Soundboard theo Gift ID/tên quà; lưu thư viện cục bộ.
- Top 3 quà dựa trên bộ đếm tích lũy toàn phiên (số lượng + kim cương), không bị giới hạn bởi 35 sự kiện gần nhất.
- LITE giữ tối đa một thẻ quà tĩnh; chế độ thường giới hạn tối đa 5 hiệu ứng đang chạy đồng thời.
- URL effect chỉ nhận HTTPS; HTTP chỉ chấp nhận localhost; iframe dùng sandbox.
- Thêm module Gift Engine thuần không phụ thuộc, có unit tests.

## Kết quả kiểm thử
- 8/8 kiểu hiệu ứng đã được kích hoạt trong Chromium mô phỏng và xác nhận animation riêng.
- Luật Gift ID, URL HTTPS sandbox, chặn URL không an toàn, Soundboard theo Gift ID, Top 3 tích lũy toàn phiên: đạt.
- Chế độ LITE giữ preview tĩnh và không phát âm thanh: đạt.
- 10 bài test Node.js: đạt.
- 207 ID HTML duy nhất; 183 tham chiếu DOM trong app.js không thiếu.
- Kiểm tra cú pháp JavaScript server, client, desktop và gift engine: đạt.

## Upload source và build Setup.exe
Upload source ZIP chính xác tại:
`source_bundle/live-studio-windows-gaming-pro-v0.10.5.zip`

1. Mở tab **Actions**.
2. Chọn **Build and publish LIVE Studio for Windows**.
3. Chọn **Run workflow** trên nhánh `main`.
4. Workflow kiểm tra SHA-256 và version 0.10.5, cài dependencies, kiểm tra JavaScript, xác nhận `resources/app-update.yml`, build Setup.exe và upload lần lượt Setup.exe, blockmap, `latest.yml`.
5. Bước cuối xác minh đủ cả ba asset trước khi báo thành công.

## Giữ nguyên
TikTok LIVE connector, Gaming Pro, Creator Toolkit, preview, Subathon, bảng xếp hạng, lệnh chat, milestones, TTS, dịch bình luận (nếu provider đã cấu hình), giveaway, poll và lucky wheel.
Không tích hợp OBS/Browser Source.

## Giới hạn kiểm thử
Browser test dùng sự kiện mô phỏng, không kết nối tài khoản TikTok LIVE thật. Cần thử một phiên LIVE thật để xác nhận dữ liệu event và Gift ID do connector đang nhận ở tài khoản của bạn.
Thư viện âm thanh được kiểm tra bằng mock IndexedDB ở môi trường test; cần xác nhận lưu/đọc sau khi cài trên Windows Electron.

## Cập nhật tự động
Trong app, GitHub owner: `mainca21`, Repository: `Live-studio-releases`.
Bản cài cần public GitHub Release để tải cập nhật mà không nhúng token.

## An toàn
- Không commit `.env`, API key, token, cookie, thông tin đăng nhập TikTok hoặc dữ liệu LIVE riêng.
- Chưa có code-signing certificate nên Windows SmartScreen có thể hiển thị cảnh báo.
- Đây là công cụ cộng đồng độc lập, không phải ứng dụng chính thức của TikTok hay DT-STUDIO.
