# Bài tập 1: Đọc hiện trạng của GET /tasks và lời người yêu cầu

Họ tên: Đỗ Hồng Kỳ
Lớp: CNTT5

Mức AI: AI-0 (không dùng agent hay công cụ AI). Điền vào chỗ `...`, giữ nguyên các bảng và nhãn.

## Phần A. GET /tasks hôm nay làm gì

Mở terminal trong thư mục `todo-api` của bài này (Git Bash hoặc terminal trong Antigravity), chạy từng lệnh. Cột 2 ghi mã HTTP. Cột 3 ghi các việc trả về theo dạng `#1, #2, #3` (đủ số, theo thứ tự in ra), hoặc mã lỗi (ví dụ `INVALID_JSON`) nếu HTTP là 4xx.

| Lệnh | Mã HTTP | Các việc trả về hoặc mã lỗi |
|---|---|---|
| `node scripts/try-request.js GET /tasks` | 200 | #1, #2, #3, #4, #5, #6 |
| `node scripts/try-request.js GET "/tasks?done=false"` | 200 | #2, #3, #4, #5, #6 |
| `node scripts/try-request.js GET "/tasks?done=maybe"` | 400 | INVALID_QUERY |
| `node scripts/try-request.js GET "/tasks?q=dang nhap"` | 200 | #1, #2, #3, #4, #5, #6 |
| `node scripts/try-request.js GET "/tasks?assignee=3"` | 200 | #1, #2, #3, #4, #5, #6 |

- A6. Hai lệnh cuối cho thấy server hôm nay làm gì với tham số nó không biết (một câu): Server bỏ qua tham số không biết `q` và `assignee`, vẫn trả HTTP 200 với toàn bộ danh sách.

## Phần B. Dữ liệu thật

Mở `todo-api/data/tasks.json`. Ghi số việc theo dạng `#1, #2`.

- B1. Việc có tên chứa "đăng nhập": #1, #5
- B2. Việc chưa có hạn (`due_date` là `null`): #4
- B3. Việc của người phụ trách số 3 (`assignee_id` là 3): #1, #5

## Phần C. Lời người yêu cầu thuộc phần nào

Đọc `requester-notes.md`. Mỗi dòng dưới là một lời đã rút gọn. Cột "Thuộc phần" ghi đúng **một** trong bảy chữ: Ô tìm, Bộ lọc, Lỗi, Dạng phản hồi, Ngoài phạm vi, Cách làm, Không liên quan. Cột cuối viết một câu: lời này sẽ thành gì trong spec (một tiêu chí kiểm điều gì, một dòng Ngoài phạm vi, hay bỏ qua vì sao).

| Số | Lời (rút gọn) | Ai nói | Thuộc phần | Thành gì trong spec |
|---|---|---|---|---|
| 1 | Gõ một phần tên việc là phải ra | Hà | Ô tìm | Thêm tiêu chí kiểm thử tìm chuỗi con trong tên việc. |
| 2 | Hay gõ không dấu, có lúc để Caps Lock, có lúc thừa dấu cách | Hà | Ô tìm | Thêm tiêu chí kiểm thử tìm không phân biệt hoa thường, dấu và khoảng trắng thừa. |
| 3 | Ô tìm chỉ tìm trong tên việc; tìm theo tên người phụ trách để lần sau | Chị Linh | Ngoài phạm vi | Ghi rõ ô tìm không tìm trong tên người phụ trách và để tính năng này ngoài phạm vi. |
| 4 | Lọc theo người phụ trách, xong hay chưa, hạn từ ngày đến ngày; bật nhiều nút thì phải thỏa hết | Hà | Bộ lọc | Thêm tiêu chí kiểm thử các bộ lọc assignee, done và khoảng ngày phải kết hợp bằng điều kiện thỏa hết. |
| 5 | Việc chưa đặt hạn thì không tính là việc có hạn trong tuần | Chị Linh | Bộ lọc | Thêm tiêu chí kiểm thử loại việc có `due_date: null` khỏi kết quả lọc theo khoảng hạn. |
| 6 | Xóa hết chữ trong ô tìm, app vẫn gửi tham số rỗng: hiện cả danh sách | Hà | Ô tìm | Thêm tiêu chí kiểm thử tham số tìm rỗng được coi như không tìm. |
| 7 | Không tìm thấy gì thì trả mảng rỗng | Hà | Dạng phản hồi | Thêm tiêu chí kiểm thử phản hồi 200 là `[]` khi không có kết quả. |
| 8 | Gửi tham số mà server không hiểu thì báo lỗi | Hà | Lỗi | Thêm tiêu chí kiểm thử tham số không thuộc hợp đồng trả 400 `INVALID_QUERY`. |
| 9 | Phản hồi giữ nguyên dạng như `GET /tasks` hiện nay | Hà | Dạng phản hồi | Ghi rõ phản hồi vẫn là mảng việc và giữ đủ các trường hiện tại. |
| 10 | Lần này chưa cần sắp xếp hay chia trang | Chị Linh | Ngoài phạm vi | Thêm dòng ngoài phạm vi: không thay đổi thứ tự, không thêm phân trang. |
| 11 | Chiều nay ai đi lấy bánh sinh nhật cho Bình | An | Không liên quan | Bỏ qua vì là nhắn chuyện sinh nhật, không liên quan tới yêu cầu API. |

## Phần D. Điều chưa ai nói

Ghi ít nhất 3 điều mà `requester-notes.md` **không** nói nhưng spec phải chốt (agent sẽ hỏi bạn, hoặc bạn tự quyết). Mỗi điều một gạch đầu dòng, viết thành câu hỏi.

- Tên tham số, định dạng giá trị và tên khoảng ngày cho tìm kiếm/lọc là gì?
- Hai đầu mút khoảng hạn `from` và `to` có được tính là bao gồm hay loại trừ không?
- Khi tìm kiếm kết hợp nhiều bộ lọc, lỗi tham số không hợp lệ có ưu tiên xử lý ra sao?
- Giá trị `assignee_id` không tồn tại hoặc không phải số thì phản hồi nào và mã lỗi nào?
- Khi ô tìm chứa nhiều khoảng trắng liên tiếp ở giữa chữ, server có bỏ hoặc chuẩn hóa các khoảng trắng đó thế nào?
- Khi cả `from` và `to` gửi kèm nhau mà `from` lớn hơn `to`, server phải làm gì?

## Phần E. Preset quyền (không bắt buộc, chỉ khi đã cài Antigravity)

Mở Settings > General > Global Permissions > Permission preset, ghi preset đang chọn (Request Review, Auto hoặc Turbo): Không cài Antigravity

## Tự kiểm trước khi nộp

- [ ] Chạy `node check-sheet.js` (đứng ở thư mục bài, nơi có tệp này): mọi dòng phải là `Đạt`.
- [ ] Phần A khớp đúng điều bạn thấy khi tự chạy lệnh (công cụ cũng chạy lại các lệnh đó để so).
- [ ] Phần C mỗi dòng chỉ một chữ trong bảy chữ đã cho.
- [ ] Phần D là câu hỏi mà `requester-notes.md` thật sự không trả lời.
