# LIVE Studio — v0.10.3 Gaming Pro Red · Vietnamese TTS Fix

Bản cập nhật TTS cho LIVE Studio Gaming Pro đỏ–đen.

## Sửa TTS tiếng Việt trong v0.10.3
- Quét lại danh sách giọng khi Chromium phát sự kiện `voiceschanged` và thử lại trong vài giây đầu mở ứng dụng.
- Hiển thị giọng tiếng Việt và nhóm riêng các giọng hệ thống khác.
- Khi để tự động, không dùng nhầm giọng tiếng Anh để đọc comment tiếng Việt nếu máy chưa cài voice Việt.
- Thêm nút mở Windows Speech Settings và nút quét lại giọng đọc.
- Thêm hướng dẫn cài giọng TTS Vietnamese (Microsoft An) ngay trong giao diện.
- TTS tiếp tục chạy cục bộ qua Windows/Chromium; không gửi nội dung chat lên dịch vụ TTS bên ngoài.

## Cài giọng tiếng Việt
Nhấn `Windows + Ctrl + N` → `Thêm giọng nói cũ` → `Quản lý giọng nói` → `Thêm giọng nói` → chọn Vietnamese. Khi tải xong, đóng và mở lại LIVE Studio rồi bấm `Quét lại giọng đọc`.
Windows có giọng TTS tiếng Việt tên `An`; tính năng có thể khác tùy bản Windows và gói ngôn ngữ được hỗ trợ.

## Upload source và build Setup.exe
Upload source ZIP chính xác:
`source_bundle/live-studio-windows-gaming-pro-v0.10.3.zip`

1. Mở tab **Actions**.
2. Chọn **Build and publish LIVE Studio for Windows**.
3. Chọn **Run workflow** trên nhánh `main`.
4. Workflow kiểm tra SHA-256 và version 0.10.3, cài dependency, kiểm tra JavaScript, xác nhận `resources/app-update.yml`, tạo Setup.exe và upload lần lượt Setup.exe, blockmap và `latest.yml`.

## Giữ nguyên
- Gaming Pro đỏ–đen, TikTok LIVE connector, Creator Toolkit, preview, LITE mode.
- Gift effects, Soundboard, custom chat commands, engagement milestones, Subathon, giveaway, poll, lucky wheel và các công cụ hiện có.
- Tự cập nhật qua GitHub Releases.
- Không tích hợp OBS/Browser Source.

## Lưu ý
- Repository Public là cần thiết để ứng dụng tải update mà không cần token.
- Chưa có code-signing certificate nên Windows có thể hiển thị SmartScreen.
- Không đưa `.env`, API key, token, cookie hoặc dữ liệu LIVE riêng lên GitHub.
- Đây là công cụ cộng đồng độc lập, không phải ứng dụng chính thức của TikTok hay DT-STUDIO.
