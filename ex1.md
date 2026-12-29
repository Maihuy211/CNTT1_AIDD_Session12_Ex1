# Bài 1: Đỏ đúng lý do hay sai lý do

Họ tên: Mai Huy
Lớp: CNTT1

Hà viết năm bản nháp test cho Task 1 của plan "tìm kiếm và lọc" (hàm `foldText(text)` trong `src/utils/text.js`, chưa có code). Các bản nháp nằm ở `todo-api/draft-tests/`. Đề và tiêu chí: `todo-api/docs/specs/search-and-filter.md` (tiêu chí 2 đến 6), Task 1 trong `todo-api/docs/plans/search-and-filter.md`.

**Chạy từng tệp** (đứng trong thư mục `todo-api`, Git Bash hoặc PowerShell):

```
node --test draft-tests/a-lowercase.test.js
node ../check.mjs red draft-tests/a-lowercase.test.js
```

Làm tương tự với `b-letter-d`, `c-real-titles`, `d-spaces`, `e-no-diacritics`.

## Phần A. Ghi kết quả trước khi sửa, rồi sửa

Cột "Trước khi sửa" ghi đúng một trong ba cụm: `Đỏ đúng lý do`, `Đỏ sai lý do`, `Xanh khi chưa có code`.
Cột "Dòng lỗi hoặc dấu hiệu" chép dòng lỗi thật (ví dụ `Cannot find module ...`) hoặc điều bạn thấy (ví dụ `pass 2` khi chưa có code).
Cột cuối trả lời câu của buổi 11: sau khi sửa, code `foldText` sai chỗ nào thì test này đỏ?

| Tệp | Trước khi sửa | Dòng lỗi hoặc dấu hiệu | Đã sửa gì | Code sai chỗ nào thì test này đỏ |
|---|---|---|---|---|
| a-lowercase | Đỏ đúng lý do | `Cannot find module '../src/utils/text'` | giữ nguyên | Không chuyển chữ hoa thành thường, không bỏ dấu/đổi đ thành d, hoặc không trả về `''` khi đầu vào rỗng |
| b-letter-d | Đỏ sai lý do | `SyntaxError: missing ) after argument list` | Thêm dấu `)` đóng lời gọi `assert.equal(...)` ở test đầu tiên | Không đổi chữ `Đ` (hoa) hoặc `đ` (thường) ở đầu/giữa câu thành `d` |
| c-real-titles | Đỏ sai lý do | `Cannot find module '../data/task.json'` | Sửa đường dẫn `../data/task.json` thành `../data/tasks.json` | Xử lý sai dấu tiếng Việt, chữ hoa, hoặc chữ `Đ` trên tên việc thật trong `data/tasks.json` |
| d-spaces | Xanh khi chưa có code | `pass 2` (do gọi `cleanTitle` thay vì `foldText`) | Đổi import sang `foldText` từ `../src/utils/text`, cập nhật assertion sang `'dang nhap'` và `''` | Không trim/gộp khoảng trắng thừa ở đầu, cuối, giữa câu, hoặc chuỗi toàn khoảng trắng không trả về `''` |
| e-no-diacritics | Đỏ đúng lý do | `Cannot find module '../src/utils/text'` | Thay `console.log` và `assert.ok(...)` bằng `assert.equal(...)` so với giá trị viết tay `'sua loi dang nhap'` và `'viet huong dan'` | Không bỏ hết dấu tiếng Việt hoặc không chuyển chữ hoa có dấu về chữ thường không dấu |

Tệp nào đã đúng thì cột "Đã sửa gì" ghi `giữ nguyên`.

## Phần B. Một câu

Tệp `e-no-diacritics` đỏ đúng lý do. Vì sao vẫn phải sửa? Vì trước khi sửa test thứ nhất chỉ `console.log` mà không có `assert`, còn test thứ hai chỉ dùng `assert.ok` kiểm tra chuỗi không rỗng nên dù `foldText` trả về kết quả sai (chỉ cần khác rỗng) cả hai test vẫn sẽ xanh giả khi có code.

## Tự kiểm trước khi nộp

- [ ] Không tạo `src/utils/text.js` (bài này chỉ sửa test, code là việc của agent ở buổi sau).
- [ ] Không xóa test nào trong năm tệp; không dùng `skip`, `todo`, `only`.
- [ ] Đứng trong thư mục `ex1`, chạy `node check-ex1.mjs`: mọi dòng là `Đạt`.
