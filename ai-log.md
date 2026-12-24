# Nhật ký giao việc

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | Hãy đọc `docs/specs/booking-window.md` và đối chiếu với `docs/team-answers.md`. Liệt kê các chỗ bỏ ngỏ, tự thêm hoặc đổi điều đã chốt. Chưa sửa tệp, chưa viết code. | Liệt kê các chỗ lệch (1 tháng vs 14 ngày, màn quản trị, hủy hay giữ lịch cũ, có tính ngày cuối không, thiếu chặn ở server) | Đối chiếu với bảng tự lập ở mục 1 của `answers.md` |
| 2 | Sửa `docs/specs/booking-window.md` theo đúng `docs/team-answers.md` và các quyết định đã chốt (kể cả trường hợp đổi giờ lịch cũ). Chưa viết code. | Cập nhật `docs/specs/booking-window.md` đủ 5 phần, tiêu chí kiểm thử cụ thể | Đọc lại `git diff docs/specs/booking-window.md`, đối chiếu từng dòng với `team-answers.md` |

## 2. Quyết định đã chốt

| Tình huống | Bạn chọn | Lý do |
|---|---|---|
| Đổi giờ (`reschedule`) trên lịch cũ xa hơn 14 ngày | Cho phép đổi giờ nếu `date >= today`; từ chối nếu `date < today` | Ngày không đổi nên không vi phạm giữ chỗ mới quá xa, nhưng không nên cho sửa lịch trong quá khứ |

## 3. Một chỗ agent làm lệch, làm thiếu hoặc tự đoán

- Lệch gì: Agent ở lượt đầu chưa xét trường hợp đổi giờ trên lịch có ngày đã qua (`date < today`).
- Phát hiện bằng cách nào: Đối chiếu lại với bảng tự đọc và các trường hợp biên của `reschedule`.
- Đã xử lý và kiểm lại ra sao: Yêu cầu agent bổ sung rõ quy tắc này vào mục `Trường hợp biên` của `docs/specs/booking-window.md` và kiểm tra lại toàn bộ 5 phần spec.
