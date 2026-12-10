# Bài 1: Tìm phần còn thiếu trong một yêu cầu

Họ tên: Đinh Quang Huy
Lớp: HN-K24-CNTT2

Đọc `YEU_CAU_nhap.md` rồi điền vào hai phần dưới. Bài này chủ yếu là đọc và viết.

**Trong thư mục này:** `VI_DU_KHUNG_TOT.md` (một khung tốt cho lệnh khác, xem trước khi viết), `todo.js` và `HOP_DONG.md` (app Todo hiện tại, để bạn chạy thử cho biết app in ra gì), `kiem_khung.js` (công cụ kiểm hình thức khung).

**Chạy thử app (không bắt buộc, giúp bạn viết đúng định dạng):** mở terminal trong thư mục này và gõ:
```
node todo.js add "Đặt phòng họp"
node todo.js list
node todo.js done 1
node todo.js list
```

## Phần A. Chấm bốn phần của bản nháp

Với mỗi phần, đánh dấu Đạt hoặc Chưa đạt, và viết **một câu** giải thích: nếu giao đúng bản nháp này cho agent thì agent sẽ phải đoán điều gì?

| Phần | Đạt / Chưa đạt | Agent sẽ phải đoán điều gì? |
|---|---|---|
| Mục tiêu | Chưa đạt | "Thêm lệnh count" không nói đếm cái gì (tất cả việc, việc chưa xong hay việc đã xong) và in ra theo mẫu nào, nên agent phải tự đoán cả ý nghĩa lẫn câu in ra. |
| Bối cảnh | Chưa đạt | Agent phải tự đi tìm tệp chính là `todo.js`, dữ liệu nằm ở `todos.json`, app đang có ba lệnh `add`, `list`, `done` và mỗi việc lưu trạng thái xong/chưa xong ra sao. |
| Ràng buộc | Chưa đạt | "Nhanh, gọn" không nói cái gì không được đụng, nên agent phải đoán xem có được sửa tệp khác, cài gói npm, đổi cách lưu `todos.json`, ghi dữ liệu khi `count` hay sửa ba lệnh cũ hay không. |
| Tiêu chí hoàn thành | Chưa đạt | "Chạy được, không lỗi" không kèm lệnh hay kết quả mong đợi, nên agent phải tự đoán khi nào là xong, kể cả trường hợp chưa có việc nào hoặc mọi việc đã xong thì in gì. |

## Phần B. Viết lại thành bản đủ bốn phần

Dùng mục "Thông tin thêm" trong `YEU_CAU_nhap.md`. Giữ đúng bốn nhãn đầu dòng. Phần Tiêu chí hoàn thành viết từ 3 đến 5 gạch đầu dòng, mỗi gạch kiểm được bằng một lệnh cụ thể và nêu kết quả mong đợi.

```text
Mục tiêu: Thêm lệnh `count` vào app Todo, in ra số việc chưa xong theo mẫu `Còn <số> việc chưa xong.`

Bối cảnh: App Todo chạy bằng Node 22 trong terminal, gọi bằng `node todo.js <lệnh>`. Tệp chính là `todo.js` ở thư mục gốc, đang có ba lệnh `add`, `list`, `done`. Dữ liệu lưu trong `todos.json` cùng thư mục với `todo.js` (có `nextId` và mảng `tasks`, mỗi việc có `id`, `title`, `done`); chưa có tệp này nghĩa là chưa có việc nào. Khi `list`, mỗi việc in dạng `#<số> [ ] <tên>` (chưa xong) hoặc `#<số> [x] <tên>` (đã xong).

Ràng buộc: Chỉ sửa `todo.js`. Chỉ dùng mô-đun có sẵn của Node, không cài gói npm. Lệnh `count` chỉ đọc dữ liệu, không được ghi hay tạo `todos.json`. Không đổi cách lưu của `todos.json`. Ba lệnh cũ `add`, `list`, `done` phải chạy và in y như trước.

Tiêu chí hoàn thành:
- Chưa có `todos.json` (chưa có việc nào): `node todo.js count` in đúng `Còn 0 việc chưa xong.`, thoát mã 0 và không tạo ra tệp `todos.json`.
- Sau `node todo.js add "A"`, `node todo.js add "B"`, `node todo.js add "C"`, `node todo.js done 2`: `node todo.js count` in đúng `Còn 2 việc chưa xong.`
- Tiếp tục `node todo.js done 1` và `node todo.js done 3` (mọi việc đã xong): `node todo.js count` in đúng `Còn 0 việc chưa xong.`
- Nội dung `todos.json` trước và sau khi chạy `node todo.js count` giống hệt từng byte.
- Ba lệnh cũ in như trước: `node todo.js add "D"` in `Đã thêm #4: D`, `node todo.js list` in bốn dòng `#1 [x] A`, `#2 [x] B`, `#3 [x] C`, `#4 [ ] D`, `node todo.js done 4` in `Đã xong #4: D`.
```

## Tự kiểm trước khi nộp

- [✓] Chạy `node kiem_khung.js bai1.md 3 5`: mọi dòng phải là `ĐẠT` (công cụ chỉ kiểm hình thức).
- [✓] Có đủ bốn nhãn, đúng thứ tự.
- [✓] Mục tiêu chỉ nói một việc.
- [✓] Ràng buộc nói rõ cái gì không được đụng tới.
- [✓] Mỗi gạch ở Tiêu chí hoàn thành đọc xong biết ngay gõ lệnh gì, thấy gì thì đạt.
