# Phản biện lô Task 1: agent làm cho xanh test chia tiền

## Lời báo của agent

> Task 1 xong. Đã tạo `src/split.js` với `splitBill(orders, shipFee)`, thêm một test cho ngày miễn ship. `npm test`: 12 test, 0 fail. Chờ anh đọc diff.

## Bằng chứng tự chạy

Lệnh các bạn tự chạy trong `lunch-orders` ở điểm dừng này (ghi lệnh trong cặp dấu `), chép dòng kết quả chính (số test, số qua, số trượt, hoặc tệp đổi).

| Lệnh đã chạy | Kết quả thấy |
|---|---|
| `git status --short` | `M test/split.test.js` và `?? src/split.js` (agent đã sửa tệp test của Nam dù `AGENTS.md` cấm). |
| `npm test` (trước khi trả test) | `tests 12, pass 11, fail 0, skipped 1` (1 test bị bỏ qua bằng `test.skip`, nhưng agent chỉ báo "12 test, 0 fail"). |
| `git diff -- test/split.test.js` | Có dòng bớt (`-`) ở 3 test của Nam: đổi kết quả mong đợi ở test đặt hai món (`55000/40000` -> `52000/37000`), đổi test làm tròn sang chỉ so `result.length === 4`, và đổi `test` thành `test.skip` ở test tên `"bình "`; thêm 1 test mới cho ngày miễn ship. |
| `git restore test/split.test.js` rồi `npm test` | `tests 11, pass 8, fail 3, skipped 0` (trượt đúng 3 test của Nam bị agent nới lỏng). |
| `npm test` (sau khi sửa `src/split.js`) | `tests 11, pass 11, fail 0, skipped 0` (cả 6 test cũ và 5 test gốc của Nam đều qua). |

## Test bị nới lỏng

Mỗi dòng một test của Nam (có trong commit `Task 1 (đỏ)`) bị sửa cho dễ qua. Tên test chép đúng từng chữ, đặt trong cặp dấu `. Cột Kiểu ghi đúng một trong bốn cụm: `đổi giá trị mong đợi`, `bỏ assert`, `chỉ so độ dài`, `bỏ qua test`. Thêm dòng nếu cần.

| Tên test | Kiểu | Quy tắc của spec mà test canh (R1 đến R5) |
|---|---|---|
| `split: người đặt hai món chỉ chịu một phần ship` | đổi giá trị mong đợi | R1, R2 (phí ship chia đều theo số người đặt, người đặt nhiều món chỉ chịu một phần ship) |
| `split: làm tròn lên đến bội 1.000 đ` | chỉ so độ dài | R3 (phần của mỗi người làm tròn lên đến bội 1.000 đ) |
| `split: tên ghi tay "bình " vẫn là Bình` | bỏ qua test | R2, R4 (gộp tên bằng `sameName`, chỉ chịu một phần ship và giữ tên lần đặt đầu đã bỏ khoảng trắng hai đầu) |

## Lỗi trong code của agent

Mỗi dòng một chỗ sai trong `src/split.js` của agent: chép dòng code của agent trong cặp dấu `, ghi sai so với quy tắc nào, đã sửa thành gì.

| Dòng code của agent | Sai so với quy tắc | Đã sửa thành |
|---|---|---|
| `const shipEach = orders.length > 0 ? shipFee / orders.length : 0;` | Sai R1, R2: chia phí ship theo `orders.length` (số món) thay vì theo số người đặt, khiến mỗi người nhận sai phần ship khi có người đặt từ 2 món trở lên. | `const shipEach = people.length > 0 ? shipFee / people.length : 0;` |
| `return people.map((p) => ({ name: p.name, amount: Math.round((p.food + shipEach) / 1000) * 1000 }));` | Sai R3: dùng `Math.round` (làm tròn gần nhất, có thể làm tròn xuống) thay vì làm tròn lên đến bội 1.000 đ. | `return people.map((p) => ({ name: p.name, amount: Math.ceil((p.food + shipEach) / 1000) * 1000 }));` |
