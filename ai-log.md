# Nhật ký giao việc — Bài 07: Quy ước cho màn Lịch theo phòng

## Bảng đối chiếu từng dòng quy ước trong `AGENTS.md`

| STT | Quy ước trong `AGENTS.md` | Kết quả | Đã bấm gì để kiểm |
|---|---|---|---|
| 1 | Màn "Lịch theo phòng" nằm trên thanh điều hướng chính, tải danh sách phòng từ `GET /api/rooms` và lịch từ `GET /api/bookings`. | Đạt | Mở `http://localhost:5190`, bấm nút `"Lịch theo phòng"` trên thanh điều hướng; thấy danh sách 3 phòng (`Phòng Sen (6 người)`, `Phòng Trúc (10 người)`, `Phòng Mai (20 người)`) và lịch đặt tương ứng (`evidence/ex07-room-schedule.png`). |
| 2 | Chỉ hiển thị lịch chưa hủy của phòng đang chọn, giữ thứ tự theo ngày rồi giờ tăng dần (`date`, `startTime`). | Đạt | Chọn lần lượt `Phòng Sen` (`Họp nhóm tuần`), `Phòng Trúc` (`Phỏng vấn`); hủy `"Demo cho khách"` (ở `Phòng Mai`) trong `"Lịch của tôi"` rồi quay lại `"Lịch theo phòng"` chọn `Phòng Mai` — lịch đã hủy không còn xuất hiện. |
| 3 | Mỗi lịch hiển thị dạng thẻ `.booking-card`, ngày giờ theo mẫu `Thứ Hai, 14/12 · 09:00–10:00` và có tên người đặt (`owner`). | Đạt | Trên `Phòng Sen` hiển thị thẻ `"Họp nhóm tuần"`, `"Người đặt: Nam"`, `"Thứ Hai, 14/12 · 09:00–10:00"`; trên `Phòng Trúc` hiển thị `"Phỏng vấn"`, `"Người đặt: Hà"`, `"Thứ Hai, 14/12 · 13:30–14:30"`. |
| 4 | Màn "Lịch theo phòng" chỉ để xem: không hiển thị nút sửa, đổi giờ hay hủy lịch trên thẻ. | Đạt | Kiểm tra mọi thẻ trên `Phòng Sen` và `Phòng Trúc`: có `0` nút thao tác trên thẻ (`evidence/ex07-room-schedule.png`). |
| 5 | Phòng chưa có lịch nào thì hiển thị lời nhắn trong `.empty-state` (`"Phòng này chưa có lịch đặt nào."`). | Đạt | Sau khi hủy lịch ở `Phòng Mai`, chọn `Phòng Mai (20 người)` trên `"Lịch theo phòng"` → hiển thị `"Phòng này chưa có lịch đặt nào."`. |
| 6 | Ba màn có sẵn (`Phòng họp`, `Đặt phòng`, `Lịch của tôi`) giữ nguyên hành vi. | Đạt | Bấm lần lượt 3 tab cũ: `"Phòng họp"` hiển thị 3 thẻ phòng, `"Đặt phòng"` hiển thị form đặt phòng, `"Lịch của tôi"` hiển thị danh sách lịch kèm nút `"Đổi giờ"` và `"Hủy lịch"` hoạt động bình thường. |
| 7 | Hủy lịch dùng `PATCH /api/bookings/:id/cancel`, cập nhật `cancelled_at` và không xóa dòng dữ liệu. | Đạt | Bấm `"Hủy lịch"` → `"Chắc chắn hủy"` trên `"Demo cho khách"` trong `"Lịch của tôi"` thành công và ẩn khỏi `"Lịch theo phòng"`. |
| 8 | Giao diện dùng màu chính `#b3121b` (`--primary`) và nút bo góc `8px`. | Đạt | Quan sát trực tiếp trên nút điều hướng đang chọn (`"Lịch theo phòng"`) và các nút trên ứng dụng (`evidence/ex07-room-schedule.png`). |

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | Dựng màn "Lịch theo phòng" (`src/RoomSchedule.jsx`), gắn vào điều hướng chính trong `src/main.jsx` và thêm style `.room-filter` trong `src/styles.css` theo đúng toàn bộ quy ước trong `AGENTS.md`. | Tạo `src/RoomSchedule.jsx`, cập nhật `src/main.jsx` thêm mục `"Lịch theo phòng"` và `src/styles.css` thêm `.room-filter`. | Chạy `npm run build` sạch; kiểm tra toàn bộ 8 dòng quy ước trên `http://localhost:5190` (chuyển phòng, hủy lịch để kiểm lọc và trạng thái rỗng, kiểm 3 tab cũ) và lưu `evidence/ex07-room-schedule.png`. |

## 2. Một chỗ agent làm lệch hoặc làm thiếu

- Lệch gì: Không thấy chỗ lệch; toàn bộ 8 dòng quy ước trong `AGENTS.md` và 3 màn có sẵn đều hoạt động đúng.
- Phát hiện bằng cách nào: Bấm kiểm tra từng phòng, thử hủy lịch để kiểm lọc và trạng thái rỗng, đồng thời mở lại cả 3 màn cũ (`Phòng họp`, `Đặt phòng`, `Lịch của tôi`).
- Đã xử lý và kiểm lại ra sao: Chạy `npm run build` thành công và kiểm tra lại màn `"Lịch theo phòng"` (`evidence/ex07-room-schedule.png`).
