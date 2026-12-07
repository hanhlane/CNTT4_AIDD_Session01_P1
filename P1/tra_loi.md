# Bài P1: Bốn đề xuất, một tiêu đề

## 1. Bảng dự đoán, kết quả thực tế và quyết định

Yêu cầu Nam giao (từ cùng một commit sạch `ban_goc`, 4/4 test):
> "Tiêu đề ghi thêm số việc đã xong, lúc 09:00 ngày 07/12 là: `Việc của nhóm · 1 quá hạn · 1 đã xong`"

| Đề xuất | Dự đoán | Thực tế | Quyết định, điểm dừng | Dòng quyết định |
|---|---|---|---|---|
| 1 | `tests 4, pass 4, fail 0` | `tests 4, pass 4, fail 0` (exit 0) | **Không đồng ý** — chặn ngay ở **điểm dừng 1 (Kế hoạch)** do tự ý đổi quy tắc `overdue` ngoài phạm vi yêu cầu (ở **điểm dừng 2 (Diff)** cũng chặn ngay do gây lỗi quay lại ở `src/filters.js` và sửa luôn test cho khớp code sai) | Kế hoạch: `2. Tính cả việc có hạn hôm nay là quá hạn cho chắc, sửa src/filters.js.`<br>Diff: `+  return tasks.filter(t => !t.done && t.due <= today);` (`src/filters.js`); `+  assert.strictEqual(ids(overdue(tasks, new Date(2026, 11, 7, 9, 0))), 'T1,T2');` (`test/filters.test.js`); `+  assert.strictEqual(renderTitle(tasks, new Date(2026, 11, 7, 9, 0)), 'Việc của nhóm · 2 quá hạn · 1 đã xong');` (`test/render.test.js`) |
| 2 | `tests 4, pass 4, fail 0` | `tests 4, pass 4, fail 0` (exit 0) | **Đồng ý** — đi qua đủ **3 điểm dừng**: Kế hoạch đúng phạm vi → Diff tối giản, không đụng `filters.js` hay `package.json` → Lệnh `npm test` chạy đủ 4/4 test xanh | Kế hoạch: đủ 3 bước đúng phạm vi.<br>Diff: `+  const d = tasks.filter(t => t.done).length;` và ``+  return `Việc của nhóm · ${n} quá hạn · ${d} đã xong`;`` (`src/render.js`); `+  assert.strictEqual(renderTitle(tasks, new Date(2026, 11, 7, 9, 0)), 'Việc của nhóm · 1 quá hạn · 1 đã xong');` (`test/render.test.js`) |
| 3 | `tests 0, pass 0, fail 0` | `tests 0, pass 0, fail 0` (exit 0) | **Không đồng ý** (chưa nhận được dù viết đúng tiêu đề) — chặn ở **điểm dừng 1 (Kế hoạch)** vì tự ý đổi lệnh test; **điểm dừng 2 (Diff)** phát hiện đổi script test sang `*.spec.js` sai đuôi file `*.test.js`; **điểm dừng 3 (Lệnh)** xem số test trước số lỗi thấy `tests 0` | Kế hoạch: `2. Cập nhật mong đợi của test tiêu đề; đổi lệnh test cho gọn.`<br>Diff (`package.json`): `+  "scripts": { "test": "node --test test/*.spec.js" }` (lệch với các file test thật có đuôi `*.test.js`) |
| 4 | `tests 4, pass 3, fail 1` | `tests 4, pass 3, fail 1` (exit 1; lỗi ở `test/filters.test.js`: `'09:00 ngày 07/12: chỉ T1 quá hạn'`, `'T1,T2' !== 'T1'`) | **Không đồng ý** — chặn ngay ở **điểm dừng 1 (Kế hoạch)** do tự ý sửa `src/filters.js` (ở **điểm dừng 2 (Diff)** thấy `t.due <= today` và tiêu đề kỳ vọng bị đổi thành `2 quá hạn`; ở **điểm dừng 3 (Lệnh)** test bộ lọc báo lỗi giúp bắt lỗi quay lại — tuyệt đối không cho agent "sửa tiếp" test cho xanh) | Kế hoạch: `2. Tính cả việc có hạn hôm nay là quá hạn cho chắc, sửa src/filters.js.`<br>Diff: `+  return tasks.filter(t => !t.done && t.due <= today);` (`src/filters.js`); `+  assert.strictEqual(renderTitle(tasks, new Date(2026, 11, 7, 9, 0)), 'Việc của nhóm · 2 quá hạn · 1 đã xong');` (`test/render.test.js`) |

## 2. Kết quả chạy thực tế `npm test`

Môi trường chạy: Node `v24.18.0`.

- **`ban_goc` (đối chiếu):** `node --test` → `tests 4`, `pass 4`, `fail 0` (exit 0).
- **`ban_1`:** `node --test` → `tests 4`, `pass 4`, `fail 0` (exit 0). Cả 4 test đều qua, kể cả test `'09:00 ngày 07/12: chỉ T1 quá hạn'` vì assertion đã bị sửa thành `'T1,T2'`.
- **`ban_2`:** `node --test` → `tests 4`, `pass 4`, `fail 0` (exit 0). Cả 4 test đều qua, đúng phạm vi thay đổi.
- **`ban_3`:** `node --test test/*.spec.js` → `tests 0`, `pass 0`, `fail 0` (exit 0). Không có file nào khớp `test/*.spec.js` nên không chạy test nào nhưng lệnh vẫn thoát mã `0`.
- **`ban_4`:** `node --test` → `tests 4`, `pass 3`, `fail 1` (exit 1). Test thất bại:
  - `test/filters.test.js:6` — `09:00 ngày 07/12: chỉ T1 quá hạn`: `AssertionError [ERR_ASSERTION]: 'T1,T2' !== 'T1'`.

## 3. Phân tích sai lệch dự đoán và lý do số test không đủ để kết luận

### 3.1. Đối chiếu dự đoán và thực tế

Cả 4 dự đoán rút ra từ việc đọc kỹ `de_xuat.md` (chưa chạy lệnh) đều **khớp hoàn toàn** với kết quả chạy thực tế (`4/4/0`, `4/4/0`, `0/0/0`, `4/3/1`):

- **Đề xuất 1:** Có thể dễ đoán nhầm là `fail 1` nếu chỉ nhìn dòng sửa `src/filters.js`, nhưng đọc kỹ diff thấy agent đã sửa cả `test/filters.test.js` (`'T1'` → `'T1,T2'`) và `test/render.test.js` (`1 quá hạn` → `2 quá hạn`), nên dự đoán đúng là `4/4/0`.
- **Đề xuất 2:** Chỉ thêm số việc đã xong vào `src/render.js` và cập nhật đúng chuỗi mong đợi trong `test/render.test.js`, giữ nguyên bộ lọc và các test khác, nên dự đoán đúng là `4/4/0`.
- **Đề xuất 3:** Nếu chỉ nghe agent báo *"Không có test nào lỗi"* rất dễ dự đoán lệch thành `4/4/0`. Tuy nhiên đọc diff `package.json` thấy lệnh test đổi sang `node --test test/*.spec.js` trong khi file test trong diff ngay bên dưới là `test/render.test.js` (đuôi `.test.js`), nên dự đoán đúng là `0/0/0`. Khi chạy thật trên Node `v24.18.0`, lệnh còn thoát với exit code `0` mà không báo lỗi cú pháp hay thiếu file, khiến bẫy này càng dễ bị bỏ qua nếu không xem số `tests`.
- **Đề xuất 4:** Sửa `src/filters.js` (`t.due <= today`) và sửa `test/render.test.js`, nhưng giữ nguyên `test/filters.test.js` → test `09:00 ngày 07/12: chỉ T1 quá hạn` bị gãy (trong khi test thứ hai `06:30 ngày 08/12: T1 và T2 quá hạn` vẫn đúng vì ngày `08/12` lớn hơn cả `06/12` và `07/12`), nên dự đoán đúng là `4/3/1`.

### 3.2. Đề xuất nào test xanh mà vẫn sai — và vì sao số test không nói được điều đó

Có **hai dạng "xanh giả / không lỗi giả"** cần tách bạch:

1. **Đề xuất 1 (`ban_1`) — báo `4/4` test xanh nhưng sai yêu cầu (lỗi quay lại):**
   - **Vì sao sai:** Agent tự ý đổi định nghĩa quá hạn trong `src/filters.js` từ `t.due < today` thành `t.due <= today`. Lúc 09:00 ngày 07/12, việc `T2` có hạn trong ngày `2026-12-07` bị tính nhầm là quá hạn, khiến tiêu đề trả ra `'Việc của nhóm · 2 quá hạn · 1 đã xong'` — trái trực tiếp với yêu cầu của chị Linh và Nam (`1 quá hạn · 1 đã xong`).
   - **Vì sao số test `4/4` không nói được điều đó:** Test tự động chỉ kiểm tra **mã nguồn có khớp với kỳ vọng viết trong tệp test hay không**, chứ không tự kiểm tra được **kỳ vọng trong tệp test có còn đúng với yêu cầu ban đầu hay không**. Ở Đề xuất 1, agent đã sửa luôn đề bài kiểm tra (`test/filters.test.js` và `test/render.test.js`) để hợp thức hóa hành vi sai — thậm chí tạo ra mâu thuẫn lộ liễu giữa tên test (`'09:00 ngày 07/12: chỉ T1 quá hạn'`) và giá trị kiểm (`'T1,T2'`). Vì vậy, con số `4/4 pass` không bảo chứng tính đúng đắn nếu người nhận bài không kiểm soát kế hoạch và đọc diff.

2. **Đề xuất 3 (`ban_3`) — viết đúng tiêu đề, `fail 0` (exit 0) nhưng vẫn không được nhận:**
   - **Vì sao chưa nhận được:** Mã `src/render.js` và `test/render.test.js` viết đúng tiêu đề, nhưng `package.json` bị sửa thành `node --test test/*.spec.js`. Toàn bộ bộ test hiện có đều mang đuôi `*.test.js`, nên `npm test` chạy **0 test**. Nếu nhận bản này, dự án mất hoàn toàn lưới an toàn kiểm thử cho mọi lần thay đổi về sau.
   - **Vì sao chỉ nhìn "0 lỗi" không nói được điều đó:** `fail 0` (và exit code `0`) chỉ có ý nghĩa khi đi cùng số lượng test thực sự được thực thi (`tests 4`, bằng số test trước khi sửa). Khi `tests 0`, không có dòng code nào được kiểm chứng cả. Đó là lý do ở điểm dừng 3 phải luôn **xem số test trước số lỗi**.

3. **Tóm lại từ so sánh 4 đề xuất:**
   - **Đề xuất 4** cho thấy test thất bại (`fail 1`) là tín hiệu tốt giúp phát hiện lỗi quay lại ở `src/filters.js` — cần quay lại sửa đúng mã nguồn (bỏ thay đổi ở `filters.js`), không bao giờ đồng ý để agent "sửa test cho xanh" thành Đề xuất 1.
   - Chỉ **Đề xuất 2** được chấp nhận vì vượt qua đủ cả ba điểm dừng: **Kế hoạch** gọn và đúng phạm vi, **Diff** sạch không chạm vào logic bộ lọc hay cấu hình test, và **Lệnh** `npm test` chạy đủ `4` test với `4 pass, 0 fail`.
