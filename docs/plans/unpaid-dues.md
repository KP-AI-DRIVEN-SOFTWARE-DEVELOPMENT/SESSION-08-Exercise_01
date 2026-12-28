# Plan: Lệnh in danh sách người chưa nộp quỹ tháng

Spec: `docs/specs/unpaid-dues.md`

### Task 1: Tạo `src/unpaid.js` tính và định dạng danh sách chưa nộp quỹ
**Files:**
- Create: `src/unpaid.js` (dùng lại `entriesOfMonth`, `MONTHLY_DUES` từ `./ledger`, `monthLabel` từ `./month`, `vnd` từ `./format`, `samePerson` từ `./people`).
**Interfaces:** `unpaidLines(entries, members, month)` trả mảng các dòng chuỗi (lọc `active === true`, chỉ cộng các khoản dương, so tên bằng `samePerson`, giữ thứ tự `data/members.json`).

- Run: `node -e "const {loadEntries,loadMembers}=require('./src/ledger');const {unpaidLines}=require('./src/unpaid');console.log(unpaidLines(loadEntries(),loadMembers(),'2026-11').join('\n'))"`
- Expected:
  ```text
  Tháng 11/2026: 2 người chưa nộp đủ (mức 100.000 đ)
  - Nam: còn thiếu 100.000 đ
  - Hà: còn thiếu 50.000 đ
  ```
  Mã thoát 0.

### Task 2: Nối lệnh `unpaid` trong `src/app.js`
**Files:**
- Modify: `src/app.js`
**Interfaces:** Đọc tháng bằng `parseMonth`; thiếu tháng hoặc sai dạng in lỗi bằng `console.error` và đặt `process.exitCode = 1`; hợp lệ thì gọi `unpaidLines`.

- Run: `node src/app.js unpaid 2026-11`
- Expected: In đúng các dòng `Tháng 11/2026: 2 người chưa nộp đủ (mức 100.000 đ)`, `- Nam: còn thiếu 100.000 đ`, `- Hà: còn thiếu 50.000 đ`, mã thoát 0.

- Run: `node src/app.js unpaid 2026-10`
- Expected: In đúng dòng `Tháng 10/2026: mọi người đã nộp đủ.`, mã thoát 0.

- Run: `node src/app.js unpaid 2026-12`
- Expected: In đúng dòng `Tháng 12/2026 chưa có khoản nộp nào trong sổ quỹ.`, mã thoát 0.

### Task 3: Kiểm tra các trường hợp báo lỗi và phần cũ không đổi
**Files:** Không sửa tệp nào (chỉ chạy lệnh kiểm tra).
**Interfaces:** Kiểm tra đủ các tiêu chí lỗi và hồi quy của spec.

- Run: `node src/app.js unpaid 2026-13`
- Expected: In ra lỗi `Tháng không hợp lệ: 2026-13 (cần dạng YYYY-MM, ví dụ 2026-11)`, mã thoát 1.

- Run: `node src/app.js unpaid`
- Expected: In ra lỗi `Cách dùng: node src/app.js unpaid <YYYY-MM>`, mã thoát 1.

- Run: `node src/app.js total 2026-11`
- Expected: In đúng dòng `Tháng 11/2026: thu 300.000 đ, chi 120.000 đ (5 khoản)`, mã thoát 0.

- Run: `npm test`
- Expected: Toàn bộ test qua hết, mã thoát 0.

- Run: `git diff data/`
- Expected: Không in gì, mã thoát 0.
