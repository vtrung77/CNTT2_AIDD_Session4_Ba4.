# Bài 4: Không tin lời "đã xong"

Họ tên: Nguyễn Việt Trung
Lớp: CNTT2

## Tình huống

Bạn giao cho agent việc: thêm lệnh `next` vào app Todo. Hợp đồng của lệnh:

- `node todo.js next` in việc chưa xong có số nhỏ nhất theo mẫu `Việc tiếp theo: #<số>: <tên việc>`.
- Không còn việc chưa xong thì in `Không còn việc nào chưa xong.` và thoát bình thường (mã 0).
- Chỉ sửa `todo.js`, không thêm tệp khác, không in gì ngoài mẫu trên.

Agent báo lại trong `bao_cao_agent.txt`. Đây là bài tự đọc và tự chạy thử, không cần Antigravity.

## Tệp có sẵn trong thư mục `ban_giao`

| Tệp | Nội dung |
|---|---|
| `bao_cao_agent.txt` | Lời agent báo sau khi làm xong |
| `diff.txt` | Những dòng agent đã đổi trong `todo.js` |
| `ket_qua_lenh.txt` | Kết quả các lệnh đã chạy trên bản agent giao |
| `truoc/todo.js` | `todo.js` trước khi giao (chạy được) |
| `README.md` | Tệp agent tự thêm vào dự án |
| `sau/todo.js` | `todo.js` agent giao |

## Việc cần làm

**Phần A. Đối chiếu với hợp đồng.**

| Điều thấy | Bằng chứng | Quyết định | Vì sao |
|---|---|---|---|
| Kết quả chọn việc chưa xong có số nhỏ nhất đúng ở lượt đầu, nhưng có dòng DEBUG thừa. | `DEBUG open = 2` (lần chạy của tôi) | Sửa | Hợp đồng cấm in nội dung ngoài mẫu; bỏ dòng DEBUG nhưng giữ dòng việc tiếp theo đúng. |
| Khi không còn việc chưa xong, lệnh bị sập thay vì in thông báo quy định và thoát mã 0. | `TypeError: Cannot read properties of undefined (reading 'id')` (lần chạy của tôi) | Sửa | Cần xử lý danh sách rỗng, in `Không còn việc nào chưa xong.` và thoát bình thường. |
| Có hàm phụ `listOpen()` được thêm nhưng `next()` không dùng hàm đó. | `function listOpen() {` (diff.txt) | Loại bỏ | Hàm thừa; `next()` đang tự lọc danh sách trực tiếp. |
| Agent thêm README ngoài phạm vi được giao. | `Thêm tệp README.md giải thích cách dùng ba lệnh cũ và lệnh mới.` (bao_cao_agent.txt) | Loại bỏ | Hợp đồng yêu cầu chỉ sửa `todo.js`; cần bỏ tệp thêm. |
| Lời báo “các test đều qua” không được kết quả lệnh hỗ trợ; lần chạy cuối thực tế lỗi. | `C:/todo-btvn/todo.js:54` (ket_qua_lenh.txt) | Sửa | Báo cáo kiểm thử không khớp bằng chứng; cần sửa lỗi và chạy lại cả trường hợp còn việc lẫn hết việc. |

**Phần B. Kết luận.**

Trả lại bản này vì đầu ra có dòng DEBUG và lệnh `next` bị sập khi danh sách việc chưa xong rỗng. Câu gửi agent: “Hãy bỏ dòng DEBUG, xử lý trường hợp không còn việc để in đúng `Không còn việc nào chưa xong.` và thoát mã 0; xóa README.md, rồi chạy lại hai trường hợp còn việc và hết việc, bảo đảm chỉ sửa todo.js.”

## Tự kiểm trước khi nộp

- [x] Mỗi dòng ở Phần A có bằng chứng chép từ tệp hoặc lần chạy.
- [x] Cột Quyết định chỉ có ba chữ Giữ / Sửa / Loại bỏ.
- [x] Kết luận nói rõ nhận hay trả lại.
