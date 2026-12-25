# Jarai Bible v1.5 (Android 11 – 16+ Universal)

## 📥 Tải file APK cài đặt ngay (1 chạm):
👉 **[TẢI NGAY Jarai_Bible_1.5_Android11Plus_Universal.apk](https://github.com/ksorungw-cell/jaraibible-android/raw/android-11-universal/Jarai_Bible_1.5_Android11Plus_Universal.apk)**

---

### Các nâng cấp tương thích đã xử lý:
1. **Hỗ trợ cài đặt trên Android 11 → Android 16+ (`targetSdkVersion = 34`, `minSdkVersion = 14`)**: Xử lý triệt để lỗi chặn cài đặt ứng dụng cũ (`INSTALL_FAILED_DEPRECATED_SDK_VERSION`) trên Android 14/15/16 và tắt hộp thoại cảnh báo ứng dụng đời cũ trên Android 11–16.
2. **Tương thích mọi dòng chip 64-bit & 32-bit (kể cả máy trang nhớ 16KB đời mới)**: Đầy đủ thư viện giải mã `libfntmangr.so` cho `arm64-v8a` (căn chỉnh ELF 64KB, tương thích kernel 16KB trên Android 15/16), `armeabi-v7a`, `x86_64`, `x86`; chặn lỗi nạp `libskia.so` trên thiết bị 32-bit Android 11+.
3. **Sửa lỗi Scoped Storage & BroadcastReceiver (Android 10–16)**:
   - Chuyển thư mục lưu âm thanh sang `Context.getExternalFilesDir(null)` để tải và phát Kinh Thánh âm thanh không cần cấp quyền bộ nhớ cũ.
   - Bổ sung cờ `Context.RECEIVER_EXPORTED` cho `DownloadManager` trên Android 13/14+.
   - Thêm `ApkShareProvider` (`content://`) giúp tính năng **Chia sẻ ứng dụng (APK)** trong menu hoạt động mượt qua Zalo, Bluetooth, Quick Share mà không bị văng app (`FileUriExposedException`).
4. **Chuẩn đóng gói & chữ ký số mới**: `resources.arsc` không nén căn chỉnh 4-byte (`zipalign`) và ký khóa **RSA 2048-bit SHA-256 (APK Signature Scheme v1 + v2 + v3)**.

> **Lưu ý khi cài đặt:** Nếu máy đang cài sẵn bản Jarai Bible cũ, hãy **gỡ bản cũ** trước khi cài bản mới này (do bản mới được ký lại bằng chữ ký số RSA-2048 chuẩn mới).
