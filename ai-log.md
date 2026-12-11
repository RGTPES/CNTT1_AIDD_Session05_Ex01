# Nhật ký giao việc — Session 05 Bài 01

- Họ tên: Mai Duy Anh
- Lớp: CNTT1

## 0. Bảng đối chiếu 5 quyết định thiết kế (`docs/design-decisions.md`)

| STT | Điều cần kiểm | Đang thấy (trước khi sửa) | Phải là | Bằng chứng |
|---|---|---|---|---|
| 1 | Kiểu danh sách | Bảng (`<table className="booking-table">`) | Thẻ (`.booking-list` / `.booking-card`) | `src/MyBookings.jsx` dòng 55–72 |
| 2 | Dạng ngày và giờ | Ngày `2026-12-14`, giờ `09:00 - 10:00` (dấu `-` có khoảng trắng) | Ngày `"Thứ Hai, 14/12"`, giờ `"09:00–10:00"` (en-dash `–`) | `src/MyBookings.jsx` dòng 64–65 |
| 3 | Màu chính và bo góc nút | Nút hủy `.btn-cancel` dùng nền xanh `#1d4ed8`, bo góc `2px` | Màu chính `#b3121b`, nút bo góc `8px` | `src/styles.css` dòng 277–281 |
| 4 | Xác nhận hủy lịch | Bấm nút `Hủy` là gửi `PATCH /cancel` hủy ngay lập tức, không xác nhận | Xác nhận ngay trên thẻ bằng nút `"Chắc chắn hủy"`, không dùng `confirm()` | `src/MyBookings.jsx` dòng 67 |
| 5 | Trạng thái không có lịch nào | Chỉ hiện `<p>Không có dữ liệu.</p>`, không có nút đặt phòng | Hiện lời nhắn (`.empty-state`) kèm nút `"Đặt phòng"` chuyển sang màn Đặt phòng | `src/MyBookings.jsx` dòng 52–53 |

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | `Sửa màn "Lịch của tôi" trong src/MyBookings.jsx và src/styles.css của ex01/app để tuân thủ đủ 5 quyết định trong docs/design-decisions.md: (1) ngày dạng "Thứ Hai, 14/12" và giờ dạng "09:00–10:00"; (2) hiển thị danh sách dạng thẻ (.booking-list/.booking-card), bỏ bảng; (3) bỏ màu xanh #1d4ed8 và border-radius 2px của .btn-cancel, dùng màu chính #b3121b và bo góc 8px; (4) xác nhận hủy ngay trên thẻ bằng nút "Chắc chắn hủy" và "Giữ lại", không dùng confirm(); (5) khi trống hiện .empty-state kèm lời nhắn và nút "Đặt phòng" gọi onBookRoom. Không sửa API hay tệp ngoài phạm vi.` | Sửa `src/MyBookings.jsx` (chuyển sang thẻ, thêm `formatDate`, trạng thái `confirmingId` với nút `"Chắc chắn hủy"` / `"Giữ lại"`, trạng thái trống với nút `"Đặt phòng"`) và xóa `.booking-table`, `.btn-cancel` trong `src/styles.css`. | Chạy `npm run build` (build sạch 0 lỗi), đối chiếu từng mục với `docs/design-decisions.md`, kiểm tra trực tiếp luồng mở màn hình, bấm `Hủy lịch` -> hiện `Chắc chắn hủy` / `Giữ lại`, hủy hết lịch -> hiện lời nhắn và nút `Đặt phòng`. |

## 2. Một chỗ agent làm lệch hoặc làm thiếu

- **Không thấy chỗ lệch** sau khi sửa theo đúng 5 quyết định trong `docs/design-decisions.md`.
- **Đã kiểm những gì và thấy gì:**
  - `npm run build`: build thành công không lỗi.
  - So mã `src/MyBookings.jsx` và `src/styles.css`: không còn thẻ `<table>`, không còn `confirm()`, không còn `#1d4ed8` hay `border-radius: 2px`; ngày hiển thị `Thứ Hai, 14/12`, giờ hiển thị `09:00–10:00`, hủy lịch có bước xác nhận `"Chắc chắn hủy"` trên thẻ, danh sách rỗng có lời nhắn và nút `"Đặt phòng"` điều hướng sang màn Đặt phòng.
  - Bằng chứng chi tiết lưu trong `evidence/verify-ex01.txt`.
