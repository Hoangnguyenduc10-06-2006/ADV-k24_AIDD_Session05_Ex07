# Quy ước dự án

- Màn "Lịch theo phòng" nằm trên thanh điều hướng chính, tải danh sách phòng từ `GET /api/rooms` và lịch từ `GET /api/bookings`.
- Chỉ hiển thị lịch chưa hủy của phòng đang chọn, giữ thứ tự theo ngày rồi giờ tăng dần (`date`, `startTime`).
- Mỗi lịch hiển thị dạng thẻ `.booking-card`, ngày giờ theo mẫu `Thứ Hai, 14/12 · 09:00–10:00` và có tên người đặt (`owner`).
- Màn "Lịch theo phòng" chỉ để xem: không hiển thị nút sửa, đổi giờ hay hủy lịch trên thẻ.
- Phòng chưa có lịch nào thì hiển thị lời nhắn trong `.empty-state` ("Phòng này chưa có lịch đặt nào.").
- Ba màn có sẵn (`Phòng họp`, `Đặt phòng`, `Lịch của tôi`) giữ nguyên hành vi.
- Hủy lịch dùng `PATCH /api/bookings/:id/cancel`, cập nhật `cancelled_at` và không xóa dòng dữ liệu.
- Giao diện dùng màu chính `#b3121b` (`--primary`) và nút bo góc `8px`.
