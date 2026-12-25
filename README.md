# LIVE Studio — v0.10.9 · Effects Output Fix

Bản sửa lỗi “không có hiệu ứng” cho LIVE STUDIO Gaming Pro, TikTok LIVE Only.

## Vì sao trước đây không thấy hiệu ứng?
- Các hiệu ứng trước đây chỉ xuất hiện trong trang Hiệu ứng 3D bên trong ứng dụng; trang khác không hiển thị preview.
- Chế độ Gaming Lite có các CSS cũ tắt toàn bộ chuyển động trang, khiến hiệu ứng thử cũng bị dừng.
- Preview bên trong ứng dụng không tự được ghép vào hình ảnh phát TikTok.

## Thay đổi v0.10.9
- Thêm **cửa sổ Effects Output** riêng, trong suốt, không khung, có thể capture như một cửa sổ Windows.
- Cửa sổ output tự kết nối cùng backend Socket.IO và join đúng room LIVE; nhận gift event thật độc lập với trang đang mở.
- Nút **Mở cửa sổ hiệu ứng** trong trang Hiệu ứng 3D.
- Nút test từng hiệu ứng / test cả 8 / Test Quà được gửi qua BroadcastChannel tới output window.
- Gaming Lite không còn CSS wildcard khóa mọi animation; quà thật hiện dưới dạng thẻ nhẹ, không âm thanh/TTS/URL effect.
- Nút thử thủ công có thể chạy animation trong preview kể cả khi Gaming Lite bật.
- Output giới hạn 1 thẻ trong Lite, tối đa 5 hiệu ứng đồng thời ở chế độ đầy đủ (cấu hình có thể điều chỉnh).
- Giữ nguyên Gift ID rules, Troll rules, URL validation HTTPS, Soundboard, Top 3 và các menu 15 trang.
- Không tích hợp OBS hoặc Browser Source.

## Cách đưa hiệu ứng vào livestream TikTok
1. Mở LIVE Studio Desktop v0.10.9.
2. Vào **Hiệu ứng 3D**.
3. Nhấn **Mở cửa sổ hiệu ứng**.
4. Trong TikTok LIVE Studio, thêm nguồn **Window Capture / Capture Window** (tên có thể khác theo phiên bản).
5. Chọn cửa sổ **LIVE Studio Effects Output**.
6. Chạy thử 8 hiệu ứng; sau đó test một quà thật khi TikTok LIVE đang kết nối.

Cửa sổ output là một bề mặt hiển thị riêng của LIVE STUDIO; không cần OBS/Browser Source. Cần thử trên Windows/TikTok LIVE Studio thực tế để xác nhận cách capture và alpha trong bản TikTok bạn đang dùng. Nếu nguồn capture hiển thị nền đen hoặc không nhận cửa sổ trong suốt, gửi ảnh phần chọn nguồn để điều chỉnh theo phiên bản của bạn.

## Chế độ Gaming Lite
- Quà thật vẫn được hiển thị ở dạng thẻ chuyển động nhẹ.
- Tắt âm thanh quà, TTS, URL effect và các hoạt ảnh nặng.
- Preview thủ công vẫn chạy được để kiểm tra hiệu ứng.
- Full mode giới hạn số hiệu ứng đang chạy đồng thời.

## Kết quả kiểm thử source
- 22/22 bài test Node.js: đạt.
- 6 file JavaScript qua `node --check`: đạt.
- Chromium smoke test cho cửa sổ output: 8/8 kiểu hiệu ứng sinh DOM và animation.
- Gift event socket join đúng room; output nhận event qua handler mô phỏng.
- Gaming Lite: 0 particle, chạy animation nhẹ `liteOutGift`.
- Không có JavaScript runtime error trong smoke test.
- Đây là test giả lập, chưa phải kiểm thử bằng tài khoản TikTok LIVE thật.

## Upload source và build Windows Setup.exe
Upload source ZIP chính xác tại:
`source_bundle/live-studio-windows-gaming-pro-v0.10.9.zip`

1. Mở GitHub Actions.
2. Chọn **Build and publish LIVE Studio for Windows**.
3. Chọn **Run workflow** trên nhánh `main`.
4. Workflow kiểm tra SHA-256 và version 0.10.9, cài dependencies, kiểm tra JavaScript, xác nhận `resources/app-update.yml`, build Setup.exe và upload tuần tự Setup.exe, blockmap, `latest.yml`.
5. Workflow xác minh đủ cả ba asset trước khi báo thành công.

## Cập nhật tự động
GitHub owner: `mainca21`
Repository: `Live-studio-releases`

## An toàn và giới hạn
- Không commit `.env`, API key, token, cookie hoặc thông tin đăng nhập TikTok.
- Chưa có code-signing certificate; Windows có thể hiển thị SmartScreen.
- Hũ/cây/pháo hoa/côn trùng/Troll/cầu trượt hiện là DOM/CSS animation, không phải mô phỏng vật lý 3D.
- Soundboard/URL effect cần được thử lại trên máy Windows cài đặt thực tế.
- Đây là công cụ cộng đồng độc lập, không phải ứng dụng chính thức của TikTok hoặc DT-STUDIO.
