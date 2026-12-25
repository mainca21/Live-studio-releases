# LIVE Studio — v0.10.8 · DT-inspired Creator Menu

Bản nâng cấp menu và kiến trúc trang theo danh mục DT-STUDIO, viết riêng cho LIVE STUDIO Gaming Pro. Tham khảo các ảnh menu do người dùng cung cấp; không sao chép mã nguồn hoặc hệ thống gói khóa.

## 15 khu vực điều hướng
1. **Bảng tin Home** — phòng hiện tại, thống kê và feed sự kiện.
2. **Kết Nối Live** — kết nối TikTok LIVE theo username và xem trạng thái.
3. **Hiệu ứng 3D** — thư viện hiệu ứng, preview trung tâm, thiết lập theo Gift ID.
4. **Chị Google** — TTS, giọng tiếng Việt, chào và cảm ơn tự động.
5. **Công Cụ Live** — mục tiêu, Subathon, mini game, PK và Creator Toolkit.
6. **Sound Board** — quản lý âm thanh theo Gift ID/tên quà bằng IndexedDB.
7. **Nâng Cấp Gói** — trang thông tin Community và tính năng cần backend; chưa có thanh toán/license.
8. **Cửa Hàng** — lựa chọn theme cục bộ, chưa có marketplace trực tuyến.
9. **Kho Hiệu Ứng** — tổng hợp tài nguyên cục bộ, luật hiệu ứng và URL.
10. **Test Quà** — giả lập Gift ID/tên/người tặng/số lượng/kim cương; không phát vào socket hay sửa thống kê LIVE.
11. **Thống kê Stream** — bảng xếp hạng, KPI phiên và lịch sử xuất CSV/JSON.
12. **Giới thiệu bạn bè** — sao chép lời mời và mở trang dự án; chưa có mã giới thiệu/thưởng.
13. **Hướng Dẫn** — hướng dẫn kết nối, hiệu ứng, TTS, Sound Board, LITE và cập nhật.
14. **Cài Đặt** — thông tin phòng, dữ liệu và cấu hình GitHub updater.
15. **FAQ** — hướng xử lý lỗi thường gặp.

## Kiến trúc giao diện
- Một sidebar toàn ứng dụng, một topbar và một vùng nội dung chính.
- Mỗi mục menu có một trang ứng dụng riêng; không lồng dashboard vào dashboard.
- Trang Hiệu ứng 3D có thư viện / sân khấu / thiết lập theo ngữ cảnh.
- Liên kết chuyển trang được định tuyến qua app pages, kể cả từ các nút nội bộ.
- Chế độ Gaming Lite và TikTok LIVE connector được giữ lại.
- Không tích hợp OBS hoặc Browser Source.

## Tính minh bạch
- Nâng cấp gói, marketplace trực tuyến và giới thiệu có thưởng chưa có backend. Các trang hiện chỉ hiển thị thông tin hoặc thao tác cục bộ.
- Test Quà dùng dữ liệu mô phỏng, không giả làm sự kiện TikTok thật.
- Preview hiệu ứng hiển thị bên trong LIVE STUDIO; chưa phải video output tới người xem TikTok.
- Các dịch vụ AI cloud, dịch giọng nói, SePay webhook cần API/tài khoản/máy chủ riêng.

## Build Windows Setup.exe và cập nhật tự động
Upload source ZIP chính xác tại:
`source_bundle/live-studio-windows-gaming-pro-v0.10.8.zip`

1. Mở tab **Actions**.
2. Chọn **Build and publish LIVE Studio for Windows**.
3. Chọn **Run workflow** trên nhánh `main`.
4. Workflow xác minh SHA-256 và version 0.10.8, cài dependencies, kiểm tra JavaScript, xác nhận `resources/app-update.yml`, build Setup.exe, blockmap và `latest.yml`.
5. Workflow xác minh đủ ba asset trong GitHub Release trước khi báo thành công.

Ứng dụng dùng:
- GitHub owner: `mainca21`
- Repository: `Live-studio-releases`

## Kiểm thử source v0.10.8
- 14/14 bài kiểm thử Node.js: đạt.
- JavaScript server, client, desktop main/preload: `node --check` đạt.
- 15 mục menu ↔ 15 trang: khớp.
- Một sidebar, một main workspace.
- 306 ID HTML duy nhất, không trùng.
- 256 tham chiếu ID tĩnh trong app.js, không thiếu.
- 4 file CSS được phân tích, 0 lỗi cú pháp.
- ZIP source không chứa `.env`, `node_modules`, dữ liệu LIVE hoặc build output.

## An toàn
- Không commit `.env`, API key, token, cookie hoặc thông tin đăng nhập TikTok.
- Chưa có code-signing certificate; Windows SmartScreen có thể hiển thị cảnh báo.
- Đây là dự án cộng đồng độc lập, không phải ứng dụng chính thức của TikTok hay DT-STUDIO.
