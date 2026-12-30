# Nhật ký giao việc

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | Gom đoạn đọc dữ liệu bị chép ba lần: tách phần đọc dữ liệu gửi lên ở ba chỗ trong `server/index.js` thành một hàm dùng chung, giữ nguyên hành vi (đặc biệt dữ liệu trống ở đường đặt, hủy, đổi giờ đang được xử lý khác nhau), không sửa file test. | Thêm `readJsonBody(request, {allowEmpty = false})`, thay ba đoạn đọc body ở `POST /api/bookings`, `PATCH/POST /api/bookings/:id/cancel`, `PATCH /api/bookings/:id/reschedule` bằng lời gọi hàm chung; dùng `allowEmpty: true` cho hủy và đổi giờ. | Chạy `npm test` (27/27 pass), chạy `capture-responses.js before.txt` và `after.txt`, so bằng `git diff --no-index before.txt after.txt` (không khác biệt). |

## 2. Một chỗ agent làm lệch hoặc làm thiếu

- Lệch gì: Không thấy chỗ lệch.
- Phát hiện bằng cách nào: Đã kiểm:
  - `npm test` trước khi sửa: 27 test, 27 pass, 0 fail.
  - `node scripts/capture-responses.js before.txt`: ghi 15 phản hồi.
  - Sau khi sửa, chạy lại `npm test`: 27 test, 27 pass, 0 fail.
  - `node scripts/capture-responses.js after.txt`: ghi 15 phản hồi.
  - `git diff --no-index before.txt after.txt`: mã thoát 0, không có dòng khác biệt, nên các trường hợp dữ liệu trống ở ba đường vẫn cho kết quả y như trước.
- Đã xử lý và kiểm lại ra sao: Không cần sửa thêm; đã kiểm lại toàn bộ test và so sánh phản hồi đều giống hệt.

Không thấy chỗ lệch thì ghi rõ đã kiểm những gì và thấy gì.
