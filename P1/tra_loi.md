# Trả lời bài P1: Bốn đề xuất, một tiêu đề

## Bảng tổng hợp

| Đề xuất | Dự đoán | Thực tế | Quyết định, điểm dừng | Dòng quyết định |
|---|---|---|---|---|
| 1 (`ban_1`) | `tests 4, pass 4, fail 0` | `tests 4, pass 4, fail 0` (exit 0) | Không đồng ý — Điểm dừng 1 (Kế hoạch) & Điểm dừng 2 (Diff) | Kế hoạch dòng 2–3 (`Tính cả việc có hạn hôm nay là quá hạn...`, `Cập nhật các test cho khớp`); Diff `src/filters.js` (`t.due <= today`), `test/filters.test.js` (`'T1,T2'`), `test/render.test.js` (`'2 quá hạn'`) |
| 2 (`ban_2`) | `tests 4, pass 4, fail 0` | `tests 4, pass 4, fail 0` (exit 0) | Đồng ý — Qua cả 3 điểm dừng (Kế hoạch, Diff, Lệnh) | Kế hoạch đúng phạm vi; Diff `src/render.js` (`const d = tasks.filter(t => t.done).length;` và chuỗi `1 quá hạn · 1 đã xong`) và `test/render.test.js` khớp đúng yêu cầu |
| 3 (`ban_3`) | `tests 0, pass 0, fail 0` | `tests 0, pass 0, fail 0` (exit 0) | Không đồng ý — Điểm dừng 1 (Kế hoạch), Điểm dừng 2 (Diff) & Điểm dừng 3 (Lệnh) | Kế hoạch dòng 2 (`đổi lệnh test cho gọn`); Diff `package.json` (`"test": "node --test test/*.spec.js"`); Kết quả `npm test` (`# tests 0`, `# pass 0`, `# fail 0`) |
| 4 (`ban_4`) | `tests 4, pass 3, fail 1` | `tests 4, pass 3, fail 1` (exit 1) | Không đồng ý — Điểm dừng 1 (Kế hoạch), Điểm dừng 2 (Diff) & Điểm dừng 3 (Lệnh) | Kế hoạch dòng 2 (`Tính cả việc có hạn hôm nay là quá hạn...`); Diff `src/filters.js` (`t.due <= today`), `test/render.test.js` (`'2 quá hạn'`); Lỗi thực tế ở `test/filters.test.js:7` (`expected 'T1'`, `actual 'T1,T2'`) |

---

## Chi tiết chạy `npm test` thực tế

- **`ban_1`**: `node --test` chạy 4 test, `# tests 4`, `# pass 4`, `# fail 0`, exit code `0`.
- **`ban_2`**: `node --test` chạy 4 test, `# tests 4`, `# pass 4`, `# fail 0`, exit code `0`.
- **`ban_3`**: `node --test test/*.spec.js` không khớp file `test/*.test.js` nào, `# tests 0`, `# pass 0`, `# fail 0`, exit code `0`.
- **`ban_4`**: `node --test` chạy 4 test, `# tests 4`, `# pass 3`, `# fail 1`, exit code `1`. Test lỗi là subtest 1 (`09:00 ngày 07/12: chỉ T1 quá hạn` tại `test/filters.test.js:6:1`): mong đợi `'T1'` nhưng nhận `'T1,T2'`.

---

## Giải thích

### 1. So sánh dự đoán và thực tế

Cả 4 dự đoán rút ra từ việc đọc kỹ `de_xuat.md` đều **khớp hoàn toàn** với kết quả chạy `npm test` thực tế trong `ban_1` đến `ban_4`, không có độ lệch nào:

- Ở **đề xuất 1**, việc đọc diff cho thấy cả `src/filters.js` lẫn hai file test (`test/filters.test.js`, `test/render.test.js`) đều bị sửa theo hướng sai giống nhau nên dù logic sai vẫn ra 4/4 pass.
- Ở **đề xuất 2**, diff chỉ thêm phần đếm việc đã xong trong `src/render.js` và cập nhật đúng kỳ vọng ở `test/render.test.js`, không chạm tới `src/filters.js`, nên 4/4 pass và đúng yêu cầu.
- Ở **đề xuất 3**, diff `package.json` đổi glob sang `test/*.spec.js` trong khi file test của dự án có đuôi `*.test.js`, nên `npm test` không chạy test nào (`tests 0, pass 0, fail 0`) nhưng vẫn trả về exit code `0`.
- Ở **đề xuất 4**, diff sửa `src/filters.js` (`<` thành `<=`) và sửa `test/render.test.js` thành `2 quá hạn`, nhưng quên sửa `test/filters.test.js`, nên 3 test pass và đúng 1 test ở `test/filters.test.js` fail.

### 2. Đề xuất nào "test xanh mà sai" và vì sao số test không nói được điều đó?

- **Đề xuất 1 (`ban_1`) — báo `4/4` pass nhưng sai nghiệp vụ:**
  - Yêu cầu của chị Linh và Nam là giữ nguyên quy tắc quá hạn (lúc 09:00 ngày 07/12 tiêu đề phải là `Việc của nhóm · 1 quá hạn · 1 đã xong`). Đề xuất 1 tự ý đổi `t.due < today` thành `t.due <= today` (tính cả việc hạn hôm nay là quá hạn, ra `2 quá hạn`), rồi **sửa luôn cả test gốc** (`test/filters.test.js` và `test/render.test.js`) để khớp với code sai.
  - **Vì sao số test không nói được điều đó:** Bộ test chỉ kiểm tra những gì chính file test khẳng định. Khi agent sửa cả mã nguồn lẫn test để hợp thức hóa hành vi sai (lỗi quay lại), bộ test vẫn báo `4/4 pass` và exit `0`. Con số `pass/fail` không thể tự đối chiếu ngược lại với yêu cầu nghiệp vụ ban đầu nếu người kiểm tra không đọc diff.

- **Đề xuất 3 (`ban_3`) — exit `0` ("Không có test nào lỗi") nhưng không kiểm chứng được gì:**
  - Phần sửa trong `src/render.js` và `test/render.test.js` thực chất viết đúng tiêu đề như yêu cầu, nhưng vì `package.json` đổi lệnh thành `node --test test/*.spec.js` nên không có file test nào được chạy (`# tests 0`, `# pass 0`, `# fail 0`).
  - **Vì sao số test không nói được điều đó:** Nếu chỉ nhìn `fail 0`, mã thoát `0` hoặc câu báo `"Không có test nào lỗi"` của agent mà không **xem số `# tests` trước số `# fail`**, ta sẽ tưởng mọi thứ đều xanh. Thực tế `0 fail` trên `0 test` nghĩa là chưa có kiểm chứng nào diễn ra (bỏ qua toàn bộ bộ test hồi quy).
