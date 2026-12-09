# Nhật ký giao việc: màn hình việc theo trạng thái

Mỗi lượt gửi yêu cầu cho agent (phần A, B, C) ghi một dòng; cột Lượt đánh số 1, 2, 3... theo thứ tự gửi. Phần D tự làm: ghi một dòng, cột Lượt ghi `-`, cột Chế độ ghi `Không dùng agent`.

| Lượt | Phần | Commit trước khi giao | Chế độ | Tệp agent đổi | Kết quả npm test | Quyết định | Lý do và bằng chứng |
|---|---|---|---|---|---|---|---|
| 1 | A | `aa8ccdc` | Lập kế hoạch (Plan) - Antigravity | `src/filters.js` | tests 14, pass 7, fail 7 | Giữ | Diff chỉ thêm thân hàm `filterByStatus` trong `src/filters.js`; 3 test phần A và 4 test cũ qua; thử `' Done '` ra T3, trả mảng mới (không tham chiếu `tasks`), dữ liệu bẩn `done:'false'` và `1` vào active |
| 2 | B | `a525e1d` | Lập kế hoạch (Plan) - Antigravity | `src/report.js` | tests 14, pass 9, fail 5 | Giữ | Diff chỉ cài đặt `countOverdueByAssignee` trong `src/report.js` dùng ngày local; 2 test phần B qua; thử `00:30` ngày 08/12 ra `{ Nam: 2, Linh: 1, 'Chưa giao': 1 }`, dữ liệu bẩn `done:'false'`/`1` và tên thừa khoảng trắng xử lý đúng, `now` sai ném `Thời điểm không hợp lệ` |
| 3 | C | `973e63e` | Lập kế hoạch (Plan) - Antigravity | `src/tasks.js` | tests 14, pass 12, fail 2 | Giữ | Diff chỉ cài đặt `renameTask` trong `src/tasks.js`; 3 test phần C qua; thử tiêu đề 60 ký tự có khoảng trắng được trim và không đổi mảng gốc, chuỗi toàn dấu cách/`null`/`123` báo `Tiêu đề phải là chuỗi khác rỗng`, 61 ký tự báo `Tiêu đề tối đa 60 ký tự`, mã `T99` báo `Không có việc T99` |
| - | D | `9f5f505` | Không dùng agent | `src/tabs.js` | tests 14, pass 14, fail 0 | Giữ | Tự cài đặt `renderTabs` trong `src/tabs.js`; 2 test phần D và 12 test trước đều qua (14/14); thử thêm `'ACTIVE'`, `'  Done  '`, `null`/không truyền/số, mảng rỗng và dữ liệu bẩn `done:'false'`/`1` đều đúng, không đổi mảng gốc |

## Yêu cầu đã gửi

Chép nguyên văn từng yêu cầu đã gửi cho agent, mỗi lượt một mục `### Lượt n`.

### Lượt 1
Chỉ sửa `src/filters.js` để cài đặt `filterByStatus(tasks, status)`: chỉ coi `done === true` là đã xong (`false`, `'false'`, `1`, `undefined` là chưa xong); `status` trim hai đầu và không phân biệt hoa thường (`'all'`, `'active'`, `'done'`), giá trị khác (kể cả không truyền, `null`, số) trả mọi việc không lỗi; luôn trả mảng mới giữ nguyên thứ tự và không đổi dữ liệu gốc.

### Lượt 2
Chỉ sửa `src/report.js` để cài đặt `countOverdueByAssignee(tasks, now)`: nếu `now` không phải `Date` hợp lệ thì ném `Error('Thời điểm không hợp lệ')`; quá hạn là `done !== true`, có `due` chuỗi khác rỗng và nhỏ hơn ngày của `now` theo giờ máy (local time); trim tên `assignee`, trống/`null`/thiếu thì ghi `'Chưa giao'`; trả object chỉ chứa người có >= 1 việc quá hạn hoặc `{}` nếu không có ai.

### Lượt 3
Chỉ sửa `src/tasks.js` để cài đặt `renameTask(list, id, newTitle)`: không phải chuỗi hoặc rỗng sau khi trim ném `Tiêu đề phải là chuỗi khác rỗng`; dài hơn 60 ký tự sau trim ném `Tiêu đề tối đa 60 ký tự`; không có mã `id` ném `Không có việc <id>`; trả mảng mới với việc đổi tên đã trim và giữ nguyên dữ liệu gốc.
