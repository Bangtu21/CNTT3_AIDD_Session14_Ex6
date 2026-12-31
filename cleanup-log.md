# Bài 6: Nhật ký giao agent dọn src/pricing.js từng bước

- Họ tên: Bàng Trọng Tú
- Lớp: CNTT3
- Mô hình agent hiển thị trong ô trò chuyện của Antigravity (ghi "không thấy" nếu không có, ghi "tự dọn tay" nếu hết lượt): Gemini (Medium)
- Mô hình quyền đang chọn (Request Review, Auto hay Turbo): Request Review

Mức AI: AI-2 (agent viết mã dọn; em đọc diff, chạy điểm dừng, tự commit).

Mỗi lần giao một bước là một dòng, kể cả bước đỏ phải `git restore`. Cột "Điểm dừng" ghi lệnh em tự chạy (trong dấu backtick) và điều thấy. Cột "Quyết định" ghi Commit hoặc Restore.

| Bước | Việc giao agent | `npm test` sau bước (tests, pass, fail) | Điểm dừng | Quyết định | Mã commit hoặc lệnh restore |
|---|---|---|---|---|---|
| 1 | Đổi tên biến `k`, `t`, `m`, `s` rõ nghĩa và đổi `==` thành `===` trong `src/pricing.js`, giữ nguyên hành vi | 15 tests, 15 pass, 0 fail | `npm test`, `git status --short`, `git diff --stat -- test/`, `git log --oneline -3`, `git diff src/pricing.js` — chỉ đổi `src/pricing.js`, `test/` không đổi, chưa có commit mới | Commit | `7675557` |
| 2 | Gom ba khối tính tiền theo kg (`wash_dry`, `wash_iron`, `iron`) của `calculatePrice` vào bảng giá `KG_PRICING`, giữ nguyên hành vi | 15 tests, 15 pass, 0 fail | `npm test`, `git status --short`, `git diff --stat -- test/`, `git log --oneline -3`, `git diff src/pricing.js` — chỉ đổi `src/pricing.js`, `test/` không đổi, chưa có commit mới | Commit | `104af68` |
| 3 | Cho `invoiceLine` dùng chung bảng giá `KG_PRICING`, giữ nguyên hành vi | 15 tests, 15 pass, 0 fail | `npm test`, `git status --short`, `git diff --stat -- test/`, `git log --oneline -3`, `git diff src/pricing.js` — chỉ đổi `src/pricing.js`, `test/` không đổi, chưa có commit mới | Commit | `54a75d2` |

- Hộp hỏi xin quyền nào đã hiện ra, em chọn gì: Cho phép chạy lệnh kiểm tra / chỉnh sửa `src/pricing.js` theo từng bước (Request Review).
- Agent có sửa `test/`, sửa tệp khác, hay tự commit không? Em kiểm bằng lệnh nào: Không. Em kiểm bằng `git status --short`, `git diff --stat -- test/`, `git log --oneline -3`.
