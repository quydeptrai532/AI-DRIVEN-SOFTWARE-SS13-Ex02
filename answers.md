# Bài 06 - Gom đoạn đọc dữ liệu bị chép ba lần

## 1. Ba chỗ đọc dữ liệu gửi lên trong `server/index.js` (trước khi sửa)

| Đường | Cách đọc ban đầu | Dữ liệu trống xử lý thế nào |
|---|---|---|
| `POST /api/bookings` | `raw += chunk`; `JSON.parse(raw) \|\| {}`; lỗi parse trả `400 {"error":"Dữ liệu không hợp lệ"}` | Chuỗi rỗng làm `JSON.parse('')` ném lỗi nên trả `400 Dữ liệu không hợp lệ` |
| `PATCH/POST /api/bookings/:id/cancel` | Chỉ gọi `JSON.parse` khi `raw.trim()` khác rỗng; lỗi parse trả `400`; mặc định `scope = 'single'` | Bỏ qua bước parse, `scope` giữ mặc định `'single'` |
| `PATCH /api/bookings/:id/reschedule` | `(raw.trim() && JSON.parse(raw)) \|\| {}`; lỗi parse trả `400` | `payload = {}` rồi bị từ chối bởi kiểm tra giờ, trả `400 Giờ kết thúc phải sau giờ bắt đầu` |

## 2. Thay đổi

- Thêm hàm dùng chung `readJsonBody(request, {allowEmpty = false})` trong `server/index.js`.
  - Đọc toàn bộ body một lần.
  - Body rỗng/toàn khoảng trắng: trả `{error: 'Dữ liệu không hợp lệ'}` nếu `allowEmpty = false`, hoặc `{body: {}}` nếu `allowEmpty = true`.
  - JSON hỏng: trả `{error: 'Dữ liệu không hợp lệ'}`.
  - JSON hợp lệ: trả `{body: JSON.parse(raw) || {}}` (giữ đúng cách chuẩn hóa `null`/giá trị falsy như cũ).
- Ba đường gọi lại hàm chung:
  - `POST /api/bookings`: `readJsonBody(request)` (không cho phép rỗng).
  - `PATCH/POST /api/bookings/:id/cancel`: `readJsonBody(request, {allowEmpty: true})`, sau đó lấy `scope` mặc định `'single'`.
  - `PATCH /api/bookings/:id/reschedule`: `readJsonBody(request, {allowEmpty: true})`.

## 3. Kiểm chứng hành vi trước/sau

| Kiểm tra | Lệnh | Kết quả |
|---|---|---|
| Test trước khi sửa | `npm test` | 27 test, 27 pass, 0 fail |
| Ghi phản hồi trước khi sửa | `node scripts/capture-responses.js before.txt` | Ghi 15 phản hồi vào `before.txt` |
| Test sau khi sửa | `npm test` | 27 test, 27 pass, 0 fail |
| Ghi phản hồi sau khi sửa | `node scripts/capture-responses.js after.txt` | Ghi 15 phản hồi vào `after.txt` |
| So sánh trước/sau | `git diff --no-index before.txt after.txt` | Mã thoát 0, không có khác biệt |

Bằng chứng chạy lệnh nằm trong thư mục `evidence/`:

- `01-test-before.txt`
- `02-capture-before.txt`
- `03-test-after.txt`
- `04-capture-after.txt`
- `05-diff-before-after.txt`
- `06-git-log.txt`

## 4. Phạm vi thay đổi

- Chỉ sửa `server/index.js` để gom phần đọc dữ liệu.
- Không sửa tệp test, không thêm tính năng, không sửa lỗi khác.
