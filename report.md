# AgriAcademy — BTL-31 Process Report

**Môn:** Nông nghiệp · **Đề tài:** BTL-31 AgriAcademy  
**Nhóm 3667:** Lưu Hồng Đức (2551271135, trưởng nhóm) · Nguyễn Đình Sang (2551271210) · Trần Huy Đức An (2551271113)  
**Ngày hoàn thành:** 20/12/2026

---

## 1. Bộ deliverables

| Deliverable | Liên kết công khai |
|---|---|
| Web tương tác hoàn chỉnh (single-file HTML) | https://htmlpreview.github.io/?https://github.com/ducanhtranhuyducanh47-cyber/agriacademy-btl31-apple/blob/main/index.html |
| Figma design (đã chia sẻ chế độ xem, 8 màn hình) | https://www.figma.com/design/iy58APTcRqCZAYM72DKILL/AgriAcademy-BTL-31-%C2%B7-Apple-inspired-UI?node-id=0-1 |
| Video quá trình làm việc (54 giây, VI subtitles) | https://files.catbox.moe/dmkukb.mp4 (backup: https://raw.githubusercontent.com/ducanhtranhuyducanh47-cyber/agriacademy-btl31-apple/main/video.mp4) |
| Phụ đề tiếng Việt (.srt) | https://files.catbox.moe/dq0vyk.srt |
| Phụ đề tiếng Anh (.srt) | https://files.catbox.moe/thgm6f.srt |
| Báo cáo trực quan (HTML, nhúng ảnh quá trình) | https://htmlpreview.github.io/?https://github.com/ducanhtranhuyducanh47-cyber/agriacademy-btl31-apple/blob/main/report.html |

Mở file web bằng trình duyệt; dùng thanh **“Trải nghiệm theo vai trò”** ở thanh bên để chuyển Khách → Sinh viên → Giảng viên → Quản trị viên. Dữ liệu mẫu được lưu bằng LocalStorage, có thể đặt lại bằng nút **“Đặt lại dữ liệu mẫu”**.

---

## 2. Quá trình thực hiện

1. **Phân tích yêu cầu BTL-31:** trích xuất danh sách màn hình bắt buộc, 4 vai trò và 8 thực thể dữ liệu từ trang đề tài.
2. **Ánh xạ chức năng:** chuyển các file HTML yêu cầu thành các route trong một SPA duy nhất, giữ nguyên tên luồng nghiệp vụ nhưng gộp shell điều hướng để trình diễn mượt.
3. **Thiết kế Figma:** dựng 8 khung màn hình chính (Trang chủ, Thư viện, Lịch mùa vụ, Nhật ký, Chẩn đoán, Bài tập, Giảng viên, Quản trị), đặt tên file `AgriAcademy BTL-31 · Apple-inspired UI`, chia sẻ chế độ xem.
4. **Xây prototype tương tác:** HTML/CSS/JS thuần, mock API trên LocalStorage, đầy đủ CRUD và luồng vai trò. Dữ liệu mẫu dùng cây trồng, vùng và sâu bệnh của Việt Nam.
5. **Định hướng Apple-style:** typography hệ thống, glass topbar/sidebar, khoảng trắng lớn, bo góc, thẻ nổi nhẹ, nút dạng pill, màu xanh lá tinh tế và hình ảnh nông nghiệp lớn.
6. **Kiểm thử:** duyệt 17 route/4 vai trò; kiểm tra thêm giai đoạn lịch vụ, thêm nhật ký, chẩn đoán triệu chứng, nộp bài có lời giải, chấm bài của giảng viên. Không còn lỗi console.
7. **Đóng gói & công bố:** nhúng CSS/JS vào một file HTML duy nhất, upload công khai; render video 54s 1280×720 H.264/AAC với phụ đề tiếng Việt được đốt vào khung hình.

---

## 3. Ánh xạ màn hình theo BTL-31

| Màn hình yêu cầu | Route trong web | Nội dung chính |
|---|---|---|
| `index.html` | `#/home` | Trang chủ Apple-style, KPI, 4 luồng vai trò, điểm nhấn ứng dụng thực tế |
| `visitor-crop-library.html` | `#/library` | Tìm kiếm/lọc cây trồng theo vùng & vụ; mở modal hồ sơ kỹ thuật |
| `student-season-calendar.html` | `#/s-calendar` | Lịch tháng, giai đoạn màu, tiến độ %, thêm/sửa/xóa giai đoạn, xem theo ngày |
| `student-crop-journal.html` | `#/s-journal` | Nhật ký hằng ngày: ngày, giai đoạn, công việc, vấn đề, ảnh; CRUD + xuất CSV |
| `student-pest-diagnose.html` | `#/s-diagnose` | Nhập triệu chứng → khớp thư viện sâu bệnh → gợi ý mức hại, dấu hiệu, cách xử lý; lưu báo cáo |
| `student-exercise-do.html` | `#/s-exercises` | Bài tập tình huống, nộp bài, điểm tự động, lời giải từng câu, lịch sử bài nộp |
| `teacher-crop-manage.html` | `#/t-crops` | Tạo/sửa/xóa hồ sơ cây trồng, vùng, quy trình chăm sóc |
| `teacher-lesson-manage.html` | `#/t-lessons` | Quản lý bài giảng/video/slide trạng thái xuất bản |
| `teacher-grading.html` | `#/t-grading` | Chấm điểm 0–10, phản hồi, cập nhật trạng thái bài nộp |
| `admin-dashboard.html` | `#/a-dashboard` | Tổng quan người dùng, nội dung, báo cáo sâu bệnh |
| `admin-user-management.html` | `#/a-users` | Tạo/sửa/xóa tài khoản, phân quyền 4 vai trò |
| `admin-pest-management.html` | `#/a-pests` | Quản lý hồ sơ sâu bệnh: triệu chứng, mức hại, phòng trị |
| Shared / bổ sung | `#/guide`, `#/s-dashboard`, `#/t-dashboard`, `#/t-reports`, `#/a-config` | Hướng dẫn lịch vụ, dashboard vai trò, báo cáo lớp học, cấu hình hệ thống |

**Thực thể dữ liệu:** `users`, `crops`, `seasons`, `cropJournals`, `pests`, `lessons`, `exercises`, `exerciseQuestions`, `submissions`, `pestReports`, `notifications`, `settings`. Tất cả được mô phỏng qua LocalStorage và thao tác CRUD trực tiếp trên giao diện.

---

## 4. Phương thức truyền tải kiến thức (≥ 3)

1. **Lịch mùa vụ tương tác** — chia vụ lúa/cà chua thành các giai đoạn có ngày bắt đầu/kết thúc, mã màu và thanh tiến độ; sinh viên cập nhật từng giai đoạn và xem công việc theo ngày.
2. **Nhật ký canh tác hằng ngày** — ghi chép thực địa có ảnh, vấn đề phát sinh và xuất CSV để nộp bài/tổng hợp.
3. **Chẩn đoán theo triệu chứng** — nhập dấu hiệu ngoài ruộng, hệ thống khớp với thư viện sâu bệnh, trả về tên đối tượng, mức hại, dấu hiệu nhận biết, biện pháp xử lý và phòng ngừa (có cảnh báo an toàn).
4. **Bài tập tình huống từng bước** — mỗi câu có tình huống thực tế, đáp án và giải thích IPM/ngưỡng xử lý sau khi nộp.
5. **Thư viện trực quan + phản hồi giảng viên** — hồ sơ cây trồng kèm quy trình chăm sóc; giảng viên chấm điểm/nhận xét để hoàn thiện vòng học tập.

---

## 5. Tính ứng dụng thực tế cao

- Dữ liệu Việt hóa: lúa Đồng bằng sông Hồng, cà chua Lâm Đồng, ngô Tây Nguyên, sầu riêng, cà phê Robusta; sâu bệnh gắn với triệu chứng và ngưỡng xử lý thực tế.
- Quy trình dùng được ngay trong lớp: sinh viên lập lịch → ghi nhật ký → tra cứu/chẩn đoán → làm bài có giải thích; giảng viên chấm và phản hồi; quản trị viên duy trì dữ liệu.
- Giảm giấy tờ: nhật ký có cấu trúc, xuất CSV, dashboard tiến độ và báo cáo lớp học.
- Dễ trình diễn: chuyển vai trò một cú chạm, LocalStorage lưu thay đổi, nút đặt lại dữ liệu mẫu cho bài thuyết trình.
- Giao diện Apple-inspired giúp nội dung nông nghiệp trở nên gọn gàng, dễ đọc, tập trung vào hình ảnh và thao tác — phù hợp cả trình chiếu lẫn sử dụng trên thiết bị di động.

---

## 6. Kỹ thuật & kiểm thử

- **Stack:** HTML5, CSS3 (system font, backdrop-filter, CSS grid/flex), JavaScript ES6, LocalStorage mock API.
- **Bundle public:** `AgriAcademy-BTL31-public.html` — nhúng toàn bộ CSS/JS, chỉ dùng ảnh Unsplash từ xa, không cần server.
- **Kiểm thử đã thực hiện:** 17 route/4 vai trò hiển thị đúng, không lỗi console; thêm giai đoạn lịch vụ; thêm nhật ký & nút xuất CSV; chẩn đoán cho kết quả “Sâu cuốn lá lúa” từ triệu chứng mẫu; nộp bài đạt 10/10 và hiện 5 lời giải; giảng viên chấm `sub2` = 9 và lưu phản hồi.
- **Video:** 54 giây, 1280×720, 30 fps, H.264/AAC; phụ đề tiếng Việt được đốt vào video, kèm file `.srt` VI/EN công khai.
