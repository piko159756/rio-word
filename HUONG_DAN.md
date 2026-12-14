# Bộ Cài Đặt & Đưa Game RIO WORD Lên CH Play

Gói này đã chuẩn bị sẵn các file nền tảng cho game `RIO WORD v2.6.4`:
- `index.html`: Đã gắn liên kết `manifest.json`, đăng ký `service-worker.js` và tự động lưu/khôi phục tiến trình người chơi qua `localStorage` (cấp độ, RIO, trang bị, thú cưỡi, phụ bản, chiến trường...).
- `manifest.json`: Cấu hình PWA chế độ toàn màn hình (`fullscreen`) và khóa ngang (`landscape`).
- `service-worker.js`: Hỗ trợ cache tài nguyên khi tải lần đầu.
- `icon-192.png` & `icon-512.png`: Icon ứng dụng mẫu.
- `.well-known/assetlinks.json`: Mẫu xác minh tên miền cho Android TWA (thay SHA-256 fingerprint của keystore khi đóng gói).

## Các bước tiếp theo để đưa lên CH Play

1. **Tải bộ file lên hosting HTTPS:**
   - Upload `index.html`, `manifest.json`, `service-worker.js`, `icon-192.png`, `icon-512.png` và thư mục `.well-known/assetlinks.json` lên hosting HTTPS (ví dụ GitHub Pages, Vercel, Netlify hoặc máy chủ HTTPS của bạn).
   - Mở địa chỉ `https://...` trên điện thoại để kiểm tra game chạy mượt và lưu tiến trình khi thoát mở lại.

2. **Đóng gói thành file `.aab`:**
   - Vào **PWABuilder** (pwabuilder.com), dán URL HTTPS của bạn và chọn xuất gói **Android (`.aab`)**, hoặc dùng **Bubblewrap CLI** (`bubblewrap init` -> `bubblewrap build`).
   - Lưu giữ kỹ file keystore và mật khẩu ký ứng dụng để cập nhật phiên bản sau.
   - Cập nhật SHA-256 fingerprint thật của keystore vào `.well-known/assetlinks.json` trên hosting.

3. **Đăng lên Google Play Console:**
   - Tạo tài khoản Google Play Developer, hoàn tất xác minh và tạo ứng dụng mới.
   - Điền thông tin cửa hàng (icon `512x512`, feature graphic `1024x500`, ảnh chụp màn hình ngang, mô tả, bảng câu hỏi phân loại nội dung & quyền riêng tư).
   - Thực hiện kiểm thử **Closed testing** theo quy định của Google Play Console (với tài khoản cá nhân mới cần tối thiểu 12 tester trong ít nhất 14 ngày trước khi nộp mở **Production**), tải file `.aab` và gửi xét duyệt.
