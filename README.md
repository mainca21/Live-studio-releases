# LIVE Studio — Windows Auto Updates

Repository phát hành ứng dụng LIVE Studio cho TikTok LIVE.

## Bản mới: v0.9.9 — Creator Toolkit
Upload source ZIP chính xác tại:
`source_bundle/live-studio-windows-creator-toolkit-v0.9.9.zip`

Workflow kiểm tra SHA-256 và version trong `package.json` trước khi build. ZIP không chứa `.env`, API key, dữ liệu người dùng hay `node_modules`.

## Tính năng v0.9.9
- Creator Cockpit dark UI và thư viện công cụ Creator.
- URL effect theo Gift ID hoặc tên quà, kiểm tra URL, hiển thị trong iframe sandbox.
- Soundboard nhiều file theo Gift ID/tên quà, lưu cục bộ bằng IndexedDB, giới hạn 12 file / 80 MB.
- Top 3 món quà và Top 3 người tặng.
- Combo quà, mục tiêu quà riêng, mục tiêu kim cương, Subathon, PK/Kill, ticker và dải bình luận trong sân khấu xem trước của ứng dụng.
- Đếm ngược sự kiện.
- Preset Cân bằng / Chơi game nhẹ / Tương tác nhiều; nhập và xuất JSON để chia sẻ.
- Nhập comment được chuẩn bị trong Google Docs vào bảng ghi chú cục bộ.
- Hiệu ứng Hũ quà, Cây quà, Pháo hoa, Côn trùng, Troll và Cầu trượt quà.
- Giữ giveaway, poll, lucky wheel, TTS, dịch comment (nếu đã cấu hình provider), mục tiêu và lịch sử phiên LIVE.
- TikTok LIVE Only; không tích hợp điều khiển OBS hoặc Browser Source.

## Build Windows Setup.exe và tạo Release
1. Mở tab **Actions**.
2. Chọn **Build and publish LIVE Studio for Windows**.
3. Chọn **Run workflow** trên nhánh `main`.
4. Workflow xác minh ZIP, giải nén, tạo tag `v0.9.9`, cài dependencies, kiểm tra JavaScript và build NSIS.
5. Khi thành công, GitHub Releases sẽ có Setup.exe, `latest.yml` và `.blockmap`.

## Cấu hình cập nhật trong ứng dụng
Trong LIVE Studio Desktop, mở **Thiết lập cập nhật tự động** và nhập:
- GitHub owner: `mainca21`
- Repository: `Live-studio-releases`

Ứng dụng dùng public GitHub Releases để kiểm tra và tải cập nhật, không cần nhúng GitHub token vào ứng dụng.

## Các mục cần tích hợp riêng
Google Docs API đồng bộ trực tiếp, Google AI/giọng Premium, dịch Speech, donate SePay webhook và chuyển video thành âm thanh cần dịch vụ/credentials hoặc hạ tầng riêng. Giao diện không hiển thị các mục này như đã kết nối.
Các lớp Overlay hiện là bản xem trước trong ứng dụng, không phải video output đưa lên TikTok. Chế độ LITE tắt hiệu ứng, âm thanh, TTS, URL effect và tác vụ phụ để ưu tiên tài nguyên cho game.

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
- Dữ liệu LIVE và cấu hình riêng nằm trong AppData của máy, không thuộc repository phát hành.
- Đây là công cụ cộng đồng độc lập; không phải ứng dụng chính thức của TikTok hay DT-STUDIO.
