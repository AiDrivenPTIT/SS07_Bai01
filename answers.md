# Bài 4: Spec còn bỏ ngỏ quyết định

## 1. Bảng chỗ hở tự đọc (trước khi hỏi agent)

| STT | Câu trong spec | Loại | Chốt lại thế nào |
|---|---|---|---|
| 1 | `chỉ cho đặt trong khoảng một tháng tới` | Đổi điều đã chốt | Sửa thành **14 ngày** kể từ hôm nay, tính cả ngày thứ 14 (`team-answers.md`). |
| 2 | `Nếu muốn, thêm màn quản trị để đổi số ngày.` | Tự thêm & Đổi điều đã chốt | Bỏ hẳn khỏi phạm vi làm, ghi rõ **không làm màn quản trị**. |
| 3 | `web từ chối và báo lỗi phù hợp` | Bỏ ngỏ & Thiếu | Ghi rõ máy chủ trả `400`, lời báo phải ghi rõ **ngày xa nhất còn đặt được** (`DD/MM/YYYY`), và nêu rõ **hôm nay đặt được, ngày đã qua thì không**. |
| 4 | `Lịch đã đặt từ trước mà vượt giới hạn sẽ bị hủy hoặc giữ nguyên.` | Bỏ ngỏ (nói hai đường) | Chốt **giữ nguyên**, kể cả khi xa hơn 14 ngày. |
| 5 | `Ngày cuối cùng của khoảng cho phép có thể được tính hoặc không.` | Bỏ ngỏ (nói hai đường) | Chốt **tính cả ngày thứ 14** (`date <= today + 14 ngày`). |
| 6 | `Đổi giờ một lịch không cần kiểm giới hạn vì ngày không đổi.` | Thiếu (chưa có trong `team-answers.md`) | Tự chốt: lịch từ trước xa hơn 14 ngày vẫn cho đổi giờ nếu `date >= today`; lịch có `date < today` thì từ chối đổi giờ. |
| 7 | `Giới hạn được kiểm ở màn Đặt phòng.` | Thiếu / Đổi điều đã chốt | Phải kiểm ở **cả máy chủ (`POST /api/bookings`)** lẫn giao diện. |
| 8 | `Đặt một ngày quá xa thì hệ thống xử lý hợp lý.` | Bỏ ngỏ | Viết lại thành tiêu chí đo được: ngày thứ 15 trả `400`, thông báo có ngày thứ 14, DB không đổi. |

## 2. Kết quả nhờ agent duyệt ở hội thoại mới

- **Chỗ agent tìm thêm được:** Agent chỉ rõ thêm việc thiếu quy tắc cụ thể cho `date === today` ở mục Hành vi và việc tiêu chí nghiệm thu số 1 chưa nêu ví dụ ngày cụ thể (`14/12/2026` -> `28/12/2026`).
- **Chỗ agent bỏ sót hoặc báo nhầm:** Ở lượt đầu agent bỏ sót quy tắc *đổi giờ trên lịch có ngày đã qua* (vì `team-answers.md` chưa nhắc tới), nên đã tự chốt bổ sung vào mục Trường hợp biên.
