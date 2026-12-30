# Phòng Thi — web luyện thi trắc nghiệm

Bộ 3 file:
- `index.html` — trang giáo viên (đăng nhập, tạo đề, công bố, xem điểm)
- `student.html` — trang học sinh (nhập mã đề, làm bài, nộp bài)
- `firebase-config.js` — nơi dán khóa kết nối tới Firebase của bạn
- `firestore.rules` — quy tắc bảo mật, dán vào Firebase khi thiết lập

## Bước 1 — Tạo dự án Firebase (miễn phí)
1. Vào https://console.firebase.google.com, đăng nhập bằng Google, bấm **Add project** (Thêm dự án), đặt tên tùy ý.
2. Trong dự án, vào **Build → Authentication → Get started**, bật **Email/Password**.
3. Vào **Build → Firestore Database → Create database**, chọn **Start in production mode**, chọn khu vực gần Việt Nam (ví dụ `asia-southeast1`).
4. Vào tab **Rules** của Firestore, xóa hết nội dung, dán nguyên nội dung file `firestore.rules`, bấm **Publish**.

## Bước 2 — Lấy khóa kết nối
1. Vào **Project settings** (biểu tượng bánh răng) → mục **Your apps** → bấm biểu tượng **</>** (Web) → đặt tên app → **Register app**.
2. Firebase hiện ra một đoạn mã có object `firebaseConfig = {...}`. Copy các giá trị đó.
3. Mở file `firebase-config.js`, dán từng giá trị vào đúng chỗ (`apiKey`, `authDomain`, `projectId`...). Lưu lại.

## Bước 3 — Đưa 4 file lên mạng (có link thật)
Dùng **Firebase Hosting** (miễn phí, cùng hệ thống):
1. Cài Node.js nếu máy chưa có: https://nodejs.org
2. Mở terminal/cmd tại thư mục chứa 4 file này, chạy lần lượt:
   ```
   npm install -g firebase-tools
   firebase login
   firebase init hosting
   ```
   Khi được hỏi: chọn dự án vừa tạo ở Bước 1; thư mục public gõ `.` (dấu chấm, nghĩa là thư mục hiện tại); "Configure as single-page app" chọn **No**; không ghi đè `index.html` nếu được hỏi.
3. Chạy:
   ```
   firebase deploy
   ```
4. Terminal sẽ in ra một link dạng `https://ten-du-an.web.app` — đó là trang của bạn.
   - Trang giáo viên: `https://ten-du-an.web.app/index.html`
   - Trang học sinh: `https://ten-du-an.web.app/student.html`

## Cách dùng
- **Giáo viên:** mở trang giáo viên, tạo tài khoản (email + mật khẩu), dán hoặc tải đề lên, kiểm tra đáp án, bấm **Lưu đề**, rồi bấm **Công bố** để có mã 6 ký tự.
- Gửi cho học sinh link dạng: `https://ten-du-an.web.app/student.html?code=MÃĐỀ`
- **Học sinh:** mở link, nhập tên, làm bài, bấm **Nộp bài** — điểm được gửi về cho giáo viên ngay.
- Giáo viên bấm **Xem điểm** trên đề đã công bố để xem danh sách học sinh đã nộp.

## Giới hạn hiện tại (so với Azota thật)
- Chưa có lớp học, thời gian làm bài đếm ngược, trộn câu hỏi — có thể bổ sung sau.
- Quy tắc bảo mật cho phép giáo viên đã đăng nhập xem được điểm của *mọi* đề (không riêng từng giáo viên) — phù hợp dùng cá nhân hoặc nhóm nhỏ tin cậy nhau; nếu cần chặt chẽ hơn cho nhiều giáo viên không quen biết, cần thêm Cloud Functions.
- Gói miễn phí của Firebase đủ dùng cho một lớp/trường nhỏ; nếu rất nhiều người dùng cùng lúc có thể cần nâng cấp gói trả phí (Blaze, vẫn có hạn mức miễn phí).
