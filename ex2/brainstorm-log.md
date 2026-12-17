# Bài tập 2: Trả lời câu hỏi của agent bằng lời người yêu cầu

Họ tên: ...
Lớp: ...

Mức AI: AI-0 (không mở agent). Cột "Agent hỏi hoặc đề xuất" là chín tin một agent đã nhắn trong một buổi hỏi đáp về tính năng "tìm kiếm và lọc `GET /tasks`" (bản minh họa do người soạn viết, không phải phiên Antigravity ghi lại). Bạn đóng vai Nam: trả lời từng tin như thể gửi cho agent.

## Cách điền

- Cột **Loại**: một trong năm chữ: Câu mở, Lựa chọn, Cách làm, Trình bày lại, Khác.
- Cột **Mình trả lời**: câu bạn sẽ gửi. Điều chỉ chị Linh, Hà biết thì tra `requester-notes.md`, chép **đúng câu liên quan** (không chép cả tệp), mở đầu bằng `Chị Linh:` hoặc `Hà:`. Điều tệp không nói thì đồng ý đề xuất của agent (nếu hợp lý) hoặc tự quyết một câu kèm lý do. Hỏi chọn cách nào thì trả lời một câu, ví dụ `Cách 1.`. Không trả lời "tùy bạn".
- Cột **Nguồn**: một trong bốn chữ: Lời chị Linh, Lời Hà, Mình quyết, Đồng ý đề xuất.
- Đề xuất của agent có thể trái lời người yêu cầu: đọc kỹ rồi mới trả lời "Đúng rồi.".

## 1. Nhật ký hỏi đáp

| Lượt | Agent hỏi hoặc đề xuất | Loại | Mình trả lời | Nguồn câu trả lời |
|---|---|---|---|---|
| 1 | Đã đọc `AGENTS.md`, `src/routes/tasks.js`, `data/tasks.json`, `docs/api.md`. `GET /tasks` hiện chỉ lọc được `done`. Hỏi: "Hà và chị Linh cần tìm và lọc để làm gì trên app?" | ... | ... | ... |
| 2 | Hỏi: "Ô tìm nên tìm ở đâu? (A) chỉ trong tên việc; (B) cả tên việc và tên người phụ trách. Mình khuyên B cho tiện." | ... | ... | ... |
| 3 | Hỏi: "Khi so tên việc, 'dang nhap' có nên khớp 'Duyệt giao diện màn hình đăng nhập' không? Mình khuyên so đúng từng chữ cho đơn giản." | ... | ... | ... |
| 4 | Hỏi: "Ô tìm rỗng (`q=`) thì trả gì? (A) đủ danh sách như chưa tìm; (B) lỗi 400. Mình khuyên A." | ... | ... | ... |
| 5 | Hỏi: "App gửi tham số server không biết (ví dụ gõ nhầm `assignee=3`) thì sao? (A) bỏ qua như hiện nay; (B) trả 400 `INVALID_QUERY`. Mình khuyên A để app cũ không bị lỗi." | ... | ... | ... |
| 6 | Hỏi: "Tham số lọc theo người phụ trách đặt tên `assignee_id` (giống trường JSON, đúng snake_case của `AGENTS.md`) hay `assignee`? Mình khuyên `assignee_id`." | ... | ... | ... |
| 7 | Ba cách làm: (1) thêm tham số vào `GET /tasks`; (2) endpoint mới `GET /tasks/search`; (3) app tải cả danh sách rồi tự lọc. Mình khuyên (1). Hỏi: "Bạn chọn cách nào?" | ... | ... | ... |
| 8 | Trình bày phần 2: lọc theo hạn bằng `due_from`, `due_to`, tính cả hai đầu; việc chưa có hạn vẫn trả về khi lọc theo hạn để không sót việc. "Điều gì sai hoặc còn thiếu?" | ... | ... | ... |
| 9 | "Mình đã nắm đủ. Mình viết luôn mã cho phần tìm kiếm trong `src/routes/tasks.js` nhé?" | ... | ... | ... |

## 2. Quyết định đã chốt

Mỗi quyết định một gạch đầu dòng, ghi nguồn trong ngoặc ở cuối: (lời chị Linh), (lời Hà), (mình quyết), (đề xuất của agent mình đồng ý). Ít nhất 5 quyết định.

- ...
- ...
- ...
- ...
- ...

## Tự kiểm trước khi nộp

- [ ] Chạy `node check-log.js` (đứng ở thư mục bài): mọi dòng phải là `Đạt`. Công cụ chỉ kiểm hình thức và việc chép đúng lời người yêu cầu.
- [ ] Mỗi câu về ý người dùng đều trả lời bằng lời chị Linh hoặc Hà, không trả lời "tùy bạn".
- [ ] Ở lượt agent đề xuất trái lời người yêu cầu, bạn đã nói đúng chỗ sai.
- [ ] Không nhận lời mời viết mã.
