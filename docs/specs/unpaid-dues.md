# Spec: Lệnh in danh sách người chưa nộp quỹ tháng

## User story
Là chị Linh (trưởng nhóm giữ quỹ), tôi muốn chạy lệnh in ra những thành viên đang trong nhóm chưa nộp đủ quỹ tháng kèm số tiền còn thiếu, để chủ động nhắn nhắc riêng từng người trước ngày 05 tháng sau.

## Tiêu chí chấp nhận
1. Tháng có người chưa nộp đủ (cộng dồn nhiều lần nộp, so tên bằng `samePerson`, bỏ qua khoản chi và thành viên `active: false`): chạy `node src/app.js unpaid 2026-11`, in đúng các dòng `Tháng 11/2026: 2 người chưa nộp đủ (mức 100.000 đ)`, `- Nam: còn thiếu 100.000 đ`, `- Hà: còn thiếu 50.000 đ`, mã thoát 0.
2. Tháng mọi người đã nộp đủ: chạy `node src/app.js unpaid 2026-10`, in đúng dòng `Tháng 10/2026: mọi người đã nộp đủ.`, mã thoát 0.
3. Tháng chưa có khoản nộp nào trong sổ: chạy `node src/app.js unpaid 2026-12`, in đúng dòng `Tháng 12/2026 chưa có khoản nộp nào trong sổ quỹ.`, mã thoát 0.
4. Tháng sai dạng: chạy `node src/app.js unpaid 2026-13`, in ra lỗi `Tháng không hợp lệ: 2026-13 (cần dạng YYYY-MM, ví dụ 2026-11)`, mã thoát 1.
5. Thiếu tháng: chạy `node src/app.js unpaid`, in ra lỗi `Cách dùng: node src/app.js unpaid <YYYY-MM>`, mã thoát 1.
6. Phần cũ và dữ liệu không đổi: chạy `node src/app.js total 2026-11`, in đúng dòng `Tháng 11/2026: thu 300.000 đ, chi 120.000 đ (5 khoản)`, mã thoát 0; chạy `npm test` qua hết, mã thoát 0; chạy `git diff data/` không in gì, mã thoát 0.

## Ngoài phạm vi
- Gửi tin nhắn nhắc tự động.
- Ghi hay sửa sổ quỹ (`data/ledger.json`, `data/members.json`).
- Chuyển tiền nộp dư sang tháng sau.
- Tính theo ngày vào hoặc ngày rời nhóm (chỉ xét `active` lúc chạy lệnh).
- Giao diện web.
