# Emma Tutor – App Android luyện nghe nói tiếng Anh 1-1

App gia sư AI giọng nữ "Emma" kèm 1-1 theo kiểu gọi video, gồm 3 chế độ:

- **Hội thoại nhập vai**: Emma đóng vai theo tình huống của giáo án (A1–C1), góp ý từng lượt, chấm 4 tiêu chí cuối buổi.
- **Nghe & nhắc lại (shadowing)**: nghe câu Emma nói, nói lại, app chấm % từng từ (xanh = đúng, đỏ = sai/thiếu).
- **Nghe hiểu**: nghe đoạn văn rồi trả lời 4 câu hỏi bằng giọng nói.

Giọng Emma dùng Text-to-Speech của Android (tự chọn giọng nữ en-US). Nhận giọng nói dùng SpeechRecognizer của Android (cần Google app, có mạng).

## Cách 1 – Không cần cài gì: để GitHub build APK giúp bạn

1. Tạo tài khoản và một repository mới (Private) trên https://github.com.
2. Bấm **Add file → Upload files**, kéo thả **toàn bộ nội dung** thư mục `EmmaTutor` (giữ nguyên các thư mục `app`, `.github`…), bấm **Commit**.
   - Lưu ý: thư mục `.github` bị ẩn trên một số máy; nếu không thấy, tạo file `.github/workflows/build-apk.yml` bằng **Add file → Create new file** và dán nội dung file đó vào.
3. Mở tab **Actions**, chờ job **Build APK** chạy xong (khoảng 5–8 phút, dấu ✅ xanh).
4. Bấm vào lần chạy đó → mục **Artifacts** → tải **EmmaTutor-apk** (file .zip), giải nén ra `app-debug.apk`.
5. Chép file APK sang điện thoại Android, mở để cài (cho phép "Cài ứng dụng không rõ nguồn gốc" khi máy hỏi).

## Cách 2 – Dùng Android Studio

1. Cài Android Studio (bản mới nhất), chọn **Open** và trỏ tới thư mục `EmmaTutor`.
2. Chờ Gradle sync xong, cắm điện thoại (bật USB debugging) hoặc dùng máy ảo, bấm **Run ▶**.
3. Hoặc **Build → Build APK(s)** để lấy file APK.

## Bật AI thật cho Emma

Không có API key, app chạy **chế độ demo** (bài mẫu A1 "Gọi món ở nhà hàng") để bạn test giao diện, giọng nói và micro.

Để Emma trò chuyện tự do ở mọi level và tình huống:

1. Tạo Claude API key tại https://console.anthropic.com (tính phí theo lượng dùng).
2. Trong app, bấm ⚙️ ở góc trên → dán API key → **Lưu**.
3. Model mặc định `claude-sonnet-5-5`, có thể đổi trong ô Model.

Key chỉ lưu trên điện thoại của bạn. Khi phát hành app thật cho nhiều người, **không** để key trong app: hãy làm một server trung gian giữ key và gọi API thay cho app.

## Nếu giọng Emma chưa phải giọng nữ

Vào **Cài đặt → Hệ thống → Ngôn ngữ → Đầu ra chuyển văn bản thành giọng nói**, chọn **Google Speech Services**, tải giọng **English (United States)**, chọn một giọng nữ, rồi mở lại app.

## Cấu trúc mã nguồn

| File | Nội dung |
| --- | --- |
| `MainActivity.kt` | Giao diện Jetpack Compose: màn chọn buổi học, màn gọi với Emma, màn kết quả, avatar Emma vẽ bằng Canvas |
| `Tutor.kt` | Toàn bộ logic 3 chế độ, chấm điểm, báo cáo |
| `Voice.kt` | Giọng nói (TextToSpeech) và micro (SpeechRecognizer) |
| `Content.kt` | Level, tình huống, prompt cho AI, nội dung demo, gọi Claude API |
