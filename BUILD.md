# Lingua Android – cách build APK
## Cách A: Android Studio
1. Cài Android Studio (Ladybug trở lên). File → Open → chọn thư mục này, chờ Gradle Sync.
   (Nếu báo thiếu gradle-wrapper.jar: dùng Gradle 8.9 trong Settings → Build Tools → Gradle, hoặc chạy `gradle wrapper`.)
2. Build → Build Bundle(s)/APK(s) → Build APK(s).
3. File nằm ở app/build/outputs/apk/debug/app-debug.apk (đổi tên thành Lingua.apk nếu muốn).
4. Chép sang điện thoại, bật "Cài ứng dụng không rõ nguồn gốc", mở file để cài. Hoặc cắm USB bật USB debugging rồi bấm Run.
## Cách B: không cần cài gì (GitHub Actions)
Đẩy thư mục này lên repo GitHub, vào tab Actions, chạy "Build APK", tải artifact Lingua-APK.
## Sửa giao diện/nội dung
Chỉnh app/src/main/assets/index.html (toàn bộ HTML/CSS/JS nằm trong file này).
## Ghi chú
- Nhận diện giọng nói dùng SpeechRecognizer của Android (cần dịch vụ Google, thường cần Internet). TTS dùng giọng đọc của máy: cần cài giọng cho ngôn ngữ muốn nghe.
- Dữ liệu học lưu bằng localStorage của WebView, giữ nguyên khi đóng app.
- APK debug đã tự ký, cài được ngay. Để phát hành lên Google Play cần keystore và build release.
