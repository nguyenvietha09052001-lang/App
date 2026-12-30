# Hướng dẫn xuất file APK (Điểm danh thực tập)

Project này đã đóng gói sẵn giao diện điểm danh thực tập (chạy **100% offline**, lưu dữ liệu bền vững bằng `localStorage` trong WebView, hỗ trợ xuất file `.csv` qua hộp thoại lưu file gốc của Android) và **không dùng thư viện ngoài** nên build rất nhanh và ít lỗi.

## Cách 1: Build APK tự động trên GitHub (không cần cài Android Studio)

1. Giải nén file `DiemDanhThucTap_AndroidProject.zip` ra một thư mục trên máy.
2. Đăng nhập **GitHub** → tạo một repository mới (ví dụ: `diem-danh-thuc-tap`).
3. Đưa toàn bộ file và thư mục bên trong `DiemDanhThucTap_AndroidProject` lên repo đó.
   - **Lưu ý quan trọng:** Phải giữ nguyên cả thư mục ẩn `.github/workflows/build-apk.yml`.
   - Nếu upload trên web GitHub không hiện thư mục `.github`, hãy dùng **Git / GitHub Desktop**, hoặc bấm **Add file → Create new file**, đặt tên `.github/workflows/build-apk.yml` rồi dán nội dung file đó vào.
4. Vào tab **Actions** trên GitHub → đợi workflow **Build Android APK** chạy xong (khoảng 1–2 phút, hiện dấu tích xanh).
5. Bấm vào lượt chạy vừa xong → kéo xuống mục **Artifacts** → tải **DiemDanhThucTap-APK** về máy, giải nén sẽ có file `app-debug.apk`.
6. Gửi `app-debug.apk` sang điện thoại Android và mở lên để cài đặt (nếu Play Protect hỏi, chọn **Vẫn cài đặt** / cho phép cài từ nguồn này).

## Cách 2: Build APK bằng Android Studio trên máy tính

1. Giải nén file zip.
2. Mở **Android Studio** → **Open** → chọn thư mục `DiemDanhThucTap_AndroidProject`.
3. Chờ Android Studio tự đồng bộ Gradle và tải SDK (API 34).
4. Trên menu chọn **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
5. Xong nhấn **locate** để lấy file `app/build/outputs/apk/debug/app-debug.apk` và cài lên điện thoại.

## Lưu ý khi sử dụng app

- Dữ liệu điểm danh lưu trực tiếp trong bộ nhớ riêng của app (tắt mạng, tắt máy mở lại vẫn còn).
- Nếu sau này muốn cập nhật bản mới built từ GitHub Actions khác, hãy bấm **Xuất CSV** để sao lưu trước phòng trường hợp Android yêu cầu gỡ bản cũ do khác chữ ký debug.
