# Bé Học Vui – App học hình, số, đồ vật có phát âm

App Android cho bé học qua hình ảnh và giọng đọc. Có 3 chủ đề và 1 trò chơi:

| Chủ đề | Nội dung |
|---|---|
| 🐶 Con vật | 45 con vật: chó, mèo, gà, voi, hổ, cá heo, bướm… |
| 🔢 Con số | Số 0 → 20, kèm hình đồ vật để bé tập đếm (3 = 🍎🍎🍎) |
| 🏠 Đồ dùng gia đình | 44 đồ vật: giường, ghế, ti vi, bát, đũa, bàn chải… |
| 🎯 Đố vui | App đọc "Đâu là con mèo?", bé chạm vào hình đúng để được ⭐ |

## Tính năng
- **Phát âm Tiếng Việt và Tiếng Anh**: đổi bằng nút 🇻🇳/🇬🇧 ở màn hình chính, app nhớ lựa chọn.
- **Chạm vào hình là nghe đọc ngay**, hình nảy lên vui mắt. Giữ lâu một hình để mở thẻ lớn.
- **Thẻ lớn**: vuốt trái/phải để đổi hình, chạm vào thẻ hoặc nút 🔊 để nghe lại, nút **▶ Tự chạy** tự chuyển thẻ (màn hình không tắt).
- **Đố vui**: chọn sai thì app đọc tên hình vừa chọn ("Đây là con chó"), để bé vẫn học được.
- Chạy **không cần mạng**, không quảng cáo, không xin quyền gì. File APK rất nhẹ.
- Hình dùng emoji có sẵn trong máy nên rõ nét trên mọi màn hình. Hình nào máy đời cũ không hiển thị được sẽ tự ẩn.
- Chạy được trên Android 8.0 trở lên, xoay dọc và xoay ngang đều được.

## Cách lấy file APK để cài

### Cách 1: Để GitHub build giúp (không cần cài gì trên máy tính)
1. Tạo tài khoản và một repository mới trên https://github.com.
2. Tải toàn bộ thư mục này lên repository (Add file → Upload files, kéo cả thư mục vào, **nhớ có thư mục `.github`**).
3. Vào tab **Actions**, đợi khoảng 3–5 phút cho mục "Build APK" có dấu ✅.
4. Bấm vào lần chạy đó, kéo xuống mục **Artifacts**, tải **BeHocVui-apk** (file .zip, giải nén ra `BeHocVui.apk`).

### Cách 2: Dùng Android Studio
1. Cài Android Studio (bản mới nhất), chọn **Open** và mở thư mục `BeHocVui`.
2. Đợi Android Studio tải xong các thành phần (lần đầu hơi lâu).
3. Cắm điện thoại và bấm ▶ Run, hoặc vào **Build → Build App Bundle(s) / APK(s) → Build APK(s)**.

## Cài lên điện thoại
1. Chép `BeHocVui.apk` vào điện thoại (Zalo, Google Drive, cáp USB…).
2. Mở file, cho phép "Cài ứng dụng không rõ nguồn gốc" khi máy hỏi, rồi bấm **Cài đặt**.
3. Nếu Play Protect cảnh báo, chọn **Vẫn cài đặt** (vì app tự build, chưa đưa lên CH Play).

## Nếu app không phát âm Tiếng Việt
App dùng bộ đọc giọng nói có sẵn của điện thoại. Nếu máy chưa có giọng Tiếng Việt, app sẽ hiện hướng dẫn và nút **Tải giọng đọc**. Cách làm tay:
- Cài/cập nhật **"Dịch vụ lời nói của Google"** (Speech Services by Google) trên CH Play.
- Vào **Cài đặt → Hệ thống/Quản lý chung → Ngôn ngữ → Chuyển văn bản thành giọng nói**, chọn công cụ của Google, bấm ⚙️ → **Cài đặt dữ liệu giọng nói** → tải **Tiếng Việt**.
- Một số máy Samsung dùng bộ đọc riêng của Samsung: hãy đổi sang công cụ của Google.

## Sửa hoặc thêm từ
Mọi nội dung nằm trong file `app/src/main/java/com/behocvui/app/Data.java`. Mỗi dòng có dạng:
```java
l.add(new Item("🐶", "Con chó", "Dog"));
```
Thêm dòng mới hoặc đổi tên (ví dụ đổi "Cái thìa" thành "Cái muỗng", "Con lợn" thành "Con heo") rồi build lại.

## Cấu trúc mã nguồn
- `App.java`: khởi tạo bộ đọc giọng nói một lần cho cả app
- `Speaker.java`: phát âm, chọn và lưu ngôn ngữ
- `Data.java`, `Item.java`, `Category.java`: nội dung học
- `MainActivity.java`: màn hình chính
- `GridActivity.java`: lưới hình của từng chủ đề
- `CardActivity.java`: thẻ lớn, vuốt và tự chạy
- `QuizActivity.java`: trò chơi đố
- `Ui.java`: màu sắc, nút bấm, hiệu ứng

Không dùng thư viện ngoài, chỉ cần Android SDK.
