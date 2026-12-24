# Spec: Giới hạn đặt phòng trước

## Vấn đề
Có người giữ chỗ trước cả quý rồi không dùng, làm các thành viên khác không đặt được phòng cho nhu cầu gần.

## Phạm vi
- Làm: chỉ cho phép đặt phòng trong vòng **14 ngày** kể từ hôm nay (tính cả ngày thứ 14); từ chối ở cả máy chủ (`POST /api/bookings`) và màn hình Đặt phòng khi ngày đã qua hoặc quá ngày thứ 14, kèm thông báo lỗi ghi rõ ngày xa nhất còn đặt được.
- Không làm: hạn mức theo người; duyệt ngoại lệ; màn quản trị để cấu hình số ngày.

## Hành vi
- Khi đặt phòng mới (`POST /api/bookings`):
  - Nếu `date` là hôm nay đến hết `today + 14 ngày` (theo ngày máy chủ/local): cho phép đặt bình thường.
  - Nếu `date < today`: máy chủ trả về mã `400` với thông báo `"Không thể đặt phòng cho ngày đã qua."`, không lưu vào cơ sở dữ liệu.
  - Nếu `date > today + 14 ngày`: máy chủ trả về mã `400` với thông báo `"Chỉ được đặt trước tối đa 14 ngày (đến hết ngày <DD/MM/YYYY>)."` (ghi rõ ngày xa nhất còn đặt được), không lưu vào cơ sở dữ liệu.
- Giao diện màn `Đặt phòng` hiển thị thông báo lỗi từ máy chủ khi bị từ chối.
- Các lịch đã đặt từ trước vẫn được giữ nguyên hoàn toàn, kể cả khi ngày của lịch đó xa hơn 14 ngày.

## Trường hợp biên
- **Ngày cuối cùng (ngày thứ 14):** được tính là hợp lệ (`date <= today + 14 ngày`).
- **Ngày hôm nay:** hợp lệ (`date === today`).
- **Lịch đã đặt từ trước xa hơn 14 ngày:** không bị hủy, vẫn hiển thị bình thường trong `Lịch của tôi`.
- **Đổi giờ một lịch đã có (`reschedule`):** nếu ngày của lịch >= hôm nay (kể cả lịch cũ xa hơn 14 ngày) thì cho phép đổi giờ vì ngày không đổi; nếu ngày đã qua (`date < today`) thì từ chối với mã `400`.
- **Chặn ở máy chủ:** gọi thẳng API `POST /api/bookings` với ngày quá 14 ngày vẫn bị từ chối `400`, không phụ thuộc vào kiểm tra trên giao diện.

## Tiêu chí nghiệm thu
1. Giả sử hôm nay là `14/12/2026`: đặt phòng cho ngày `14/12/2026` (hôm nay) và ngày `28/12/2026` (ngày thứ 14) đều thành công (`201`).
2. Đặt phòng cho ngày `29/12/2026` (ngày thứ 15) qua giao diện hoặc gọi `POST /api/bookings`: máy chủ trả `400`, giao diện hiện thông báo chứa `28/12/2026`, không có bản ghi mới trong `bookings`.
3. Đặt phòng cho ngày `13/12/2026` (ngày đã qua): máy chủ trả `400`, giao diện hiện thông báo từ chối, không có bản ghi mới.
4. Lịch đã tồn tại trước đó ở ngày `15/01/2027` vẫn còn nguyên trong cơ sở dữ liệu và hiển thị ở `Lịch của tôi`.
5. Không tồn tại màn hình hoặc API quản trị nào để thay đổi số ngày giới hạn.
