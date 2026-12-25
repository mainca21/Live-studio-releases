# LIVE Studio — v0.10.7 DT Creator Workspace · Gaming Pro Red

Bản thiết kế lại nhóm hiệu ứng quà tặng theo bố cục thư viện / sân khấu / bảng thiết lập, dựa trên 12 ảnh DT-STUDIO do người dùng cung cấp. Giao diện và code được viết riêng cho LIVE STUDIO; không sao chép thương hiệu, nội dung khóa gói hoặc mã nguồn DT-STUDIO.

## Giao diện v0.10.7
- Thư viện hiệu ứng bên trái với tìm kiếm, phân nhóm và chọn công cụ.
- Sân khấu preview trung tâm, chuyển đổi 1080×1920 / 1920×1080.
- Bảng thiết lập bên phải với 4 tab: Cấu hình, Hiển thị, Âm thanh và Nâng cao.
- Preview safe-zone để tránh khu vực mặt streamer.
- Thiết lập pháo hoa theo ngưỡng kim cương, cấp tối đa, số rocket và kích thước nổ.
- Thiết lập hũ quà, cây quà, côn trùng, cầu trượt, Troll, Top 3, Top 1 và lời chào.
- Luật Gift ID ưu tiên tên quà; Troll hỗ trợ kịch bản theo Gift ID/tên quà.
- Nút thử từng hiệu ứng, nút chạy thử đủ 8 kiểu và nút thử URL.
- URL effect được kiểm tra HTTPS (HTTP chỉ cho localhost), iframe sandbox.
- Soundboard cục bộ theo Gift ID/tên quà.
- Các thiết lập lưu cục bộ theo từng phòng.
- Không tích hợp OBS hoặc Browser Source.

## Hành vi hiệu ứng và chế độ LITE
- Khi có quà thật, LIVE STUDIO chạy kiểu hiệu ứng được chọn theo luật Gift ID/tên.
- LITE vẫn hiển thị một thẻ quà tĩnh cho sự kiện thật, nhưng tắt TTS/âm thanh/URL effect và các hoạt ảnh nặng.
- Các nút thử thủ công có thể chạy animation trong preview kể cả khi LITE bật.
- Chế độ thường giới hạn số hiệu ứng quà đang chạy đồng thời (mặc định 5).
- Preview có vùng an toàn và vị trí hiệu ứng; đây là preview nội bộ, chưa phải video output ghép trực tiếp vào TikTok.

## Kết quả kiểm thử
- 10 bài test Node.js: đạt.
- JavaScript server, client, desktop main/preload: node --check đạt.
- Chromium smoke test không có lỗi runtime.
- 8/8 kiểu animation: đạt.
- Luật Gift ID và kịch bản Troll theo Gift ID: đạt.
- URL HTTPS sandbox và chặn URL không an toàn: đạt.
- Soundboard tra cứu theo Gift ID trong môi trường mô phỏng: đạt.
- LITE giữ preview tĩnh, không phát âm thanh khi có quà thật; nút demo vẫn phát animation: đạt.
- Top 3 lấy tổng quà toàn phiên: đạt.
- 267 ID HTML, không trùng; 234 tham chiếu DOM trong app.js đều có phần tử tương ứng.
- CSS parse: đạt.

## Giới hạn cần thử nghiệm bằng LIVE thật
- Chromium test dùng sự kiện mô phỏng. Cần kiểm tra Gift ID, combo và loại event từ connector trong phiên TikTok LIVE thật.
- Soundboard đã thử trong browser mock; cần xác nhận IndexedDB lưu và nạp lại sau khi đóng/mở Windows app.
- Hũ, cây, pháo hoa, côn trùng, Troll và cầu trượt đang là hiệu ứng DOM/CSS, chưa phải engine mô phỏng vật lý 3D.
- Sân khấu hiện là preview nội bộ trong LIVE STUDIO, không phải nguồn hình được phát tới người xem TikTok.
- Các công cụ AI/dịch/giọng Premium và Donate vẫn cần dịch vụ hoặc thông tin xác thực riêng.

## Upload source và build Windows Setup.exe
Upload source ZIP chính xác tại:
source_bundle/live-studio-windows-gaming-pro-v0.10.7.zip

1. Mở tab Actions.
2. Chọn Build and publish LIVE Studio for Windows.
3. Chọn Run workflow trên nhánh main.
4. Workflow kiểm tra SHA-256 và version 0.10.7, cài dependencies, kiểm tra JavaScript, xác nhận resources/app-update.yml, tạo Setup.exe, .blockmap, latest.yml.
5. Workflow xác minh đủ cả ba asset trong Release trước khi báo thành công.

## Cập nhật tự động
Trong ứng dụng, GitHub owner: mainca21, Repository: Live-studio-releases.
Ứng dụng sử dụng public GitHub Releases để tải cập nhật, không nhúng token vào ứng dụng.

## An toàn
- Không đưa .env, API key, token, cookie, thông tin đăng nhập TikTok hoặc dữ liệu LIVE riêng lên repository.
- Chưa có code-signing certificate nên Windows SmartScreen có thể cảnh báo nhà phát hành chưa xác minh.
- Đây là công cụ cộng đồng độc lập, không phải ứng dụng chính thức của TikTok hay DT-STUDIO.

## v0.10.7 — Sửa giao diện bị lồng
- Trang Hiệu ứng quà tặng chuyển thành workspace độc lập trong vùng nội dung chính.
- Giữ một sidebar điều hướng toàn ứng dụng; thư viện hiệu ứng là thanh công cụ theo ngữ cảnh của trang Hiệu ứng.
- Khi mở Hiệu ứng quà, ẩn các phần Tổng quan không liên quan; chỉ giữ header gọn và workspace ba cột Thư viện / Sân khấu / Thiết lập.
- Khi chuyển sang Tổng quan hoặc các mục khác, bố cục trang thường được khôi phục.
- Giữ nguyên ID, handler, connector LIVE, preset, TTS, Soundboard và các luật Gift ID.
- Đã kiểm tra 267 ID HTML không trùng, 234 tham chiếu DOM không thiếu, CSS parse và 10 test Node.js.
