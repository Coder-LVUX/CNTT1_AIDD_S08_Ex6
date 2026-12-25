# Chưa nộp quỹ Implementation Plan

> Plan lập từ spec đã duyệt. Mỗi bước có ô đánh dấu (`- [ ]`); làm xong mỗi task thì dừng để Nam đọc diff, không tự commit.

**Goal:** Thêm lệnh `node src/app.js unpaid <YYYY-MM>` in người đang trong nhóm chưa nộp đủ quỹ của một tháng để chị Linh nhắn nhắc.

**Architecture:** Thêm `src/dues.js` có hàm `unpaidLines(entries, members, month)` trả mảng dòng cần in. `src/app.js` chỉ đọc đối số, gọi hàm, in kết quả và đặt mã thoát. Dữ liệu trong `data/` chỉ đọc.

**Tech Stack:** Node 22, CommonJS (không thêm gói npm).

**Spec:** `docs/specs/unpaid-dues.md`

## Global Constraints

- CommonJS (`require`, `module.exports`); dùng `parseMonth`, `monthLabel`, `vnd`, `samePerson`, `entriesOfMonth`, `MONTHLY_DUES` có sẵn.
- Không sửa `data/`; không cài thêm gói npm.
- Lỗi in bằng `console.error`, mã thoát 1.
- Không tự commit; dừng sau mỗi task để Nam đọc diff.

---

### Task 1: Tạo `src/dues.js` tính các dòng báo chưa nộp quỹ

**Files:**
- Create: `src/dues.js`

**Interfaces:**
- Consumes: `MONTHLY_DUES`, `entriesOfMonth` từ `src/ledger.js`; `monthLabel` từ `src/month.js`; `vnd` từ `src/format.js`; `samePerson` từ `src/people.js`.
- Produces: `unpaidLines(entries, members, month) -> string[]`.

- [ ] **Step 1: Tạo `src/dues.js`**

Viết hàm `unpaidLines(entries, members, month)` (xuất CommonJS):
1. Gọi `entriesOfMonth(entries, month)` và chỉ giữ khoản nộp dương (`e.amount > 0`), bỏ qua khoản chi.
2. Nếu không có khoản nộp dương nào, trả `[\`Tháng ${monthLabel(month)} chưa có khoản nộp nào trong sổ quỹ.\`]`.
3. Với từng thành viên `m` có `m.active === true` (giữ thứ tự trong `members`): cộng dồn `amount` của các khoản dương khớp `samePerson(e.name, m.name)`. Nếu tổng `< MONTHLY_DUES`, thêm `{ name: m.name, missing: MONTHLY_DUES - total }` vào mảng `owing`.
4. Nếu `owing.length === 0`, trả `[\`Tháng ${monthLabel(month)}: mọi người đã nộp đủ.\`]`.
5. Ngược lại trả dòng đầu `Tháng ${monthLabel(month)}: ${owing.length} người chưa nộp đủ (mức ${vnd(MONTHLY_DUES)})` và với mỗi người trong `owing` một dòng `- ${name}: còn thiếu ${vnd(missing)}`.

- [ ] **Step 2: Kiểm hàm `unpaidLines` trên sổ thật**

Run: `node -e "const { unpaidLines } = require('./src/dues'); const { loadEntries, loadMembers } = require('./src/ledger'); const { parseMonth } = require('./src/month'); console.log(unpaidLines(loadEntries(), loadMembers(), parseMonth('2026-11')).join('\n'));"`
Expected:
```text
Tháng 11/2026: 2 người chưa nộp đủ (mức 100.000 đ)
- Nam: còn thiếu 100.000 đ
- Hà: còn thiếu 50.000 đ
```
Mã thoát 0.

---

### Task 2: Nối lệnh `unpaid` vào `src/app.js` và xử lý lỗi tháng

**Files:**
- Modify: `src/app.js`

**Interfaces:**
- Consumes: `unpaidLines` từ `src/dues.js` (Task 1); `parseMonth` từ `src/month.js`; `loadEntries`, `loadMembers` từ `src/ledger.js`.
- Produces: lệnh `node src/app.js unpaid <YYYY-MM>` in kết quả ra stdout (mã thoát 0) hoặc in lỗi ra stderr (mã thoát 1).

- [ ] **Step 1: Sửa `src/app.js`**

Thêm nhánh `if (command === 'unpaid')`:
1. Nếu `monthText === undefined`, gọi `console.error('Cách dùng: node src/app.js unpaid <YYYY-MM>')` và trả `1`.
2. Gọi `parseMonth(monthText)`; nếu `null`, gọi `console.error(\`Tháng không hợp lệ: ${monthText} (cần dạng YYYY-MM, ví dụ 2026-11)\`)` và trả `1`.
3. Gọi `unpaidLines(loadEntries(), loadMembers(), month)` và in từng dòng bằng `console.log`, trả `0`.
4. Cập nhật dòng báo lệnh không có thành `Các lệnh: total, unpaid`.

- [ ] **Step 2: Kiểm lỗi tháng sai dạng**

Run: `node src/app.js unpaid 2026-13`
Expected:
```text
Tháng không hợp lệ: 2026-13 (cần dạng YYYY-MM, ví dụ 2026-11)
```
Mã thoát 1.

- [ ] **Step 3: Kiểm lỗi thiếu đối số tháng**

Run: `node src/app.js unpaid`
Expected:
```text
Cách dùng: node src/app.js unpaid <YYYY-MM>
```
Mã thoát 1.

---

### Task 3: Thêm test tự động và kiểm lệnh `unpaid` trên dữ liệu thật

**Files:**
- Create: `test/unpaid.test.js`

**Interfaces:**
- Consumes: `unpaidLines` từ `src/dues.js` (Task 1) và lệnh `node src/app.js unpaid` (Task 2).
- Produces: bộ test `node:test` kiểm tháng thiếu (`2026-11`), tháng đủ (`2026-10`) và tháng chưa có khoản nộp (`2026-12`).

- [ ] **Step 1: Tạo `test/unpaid.test.js`**

Dùng `node:test` và `node:assert/strict` để kiểm `unpaidLines` với: cộng dồn tên khác hoa thường/khoảng trắng, bỏ qua khoản chi, bỏ qua thành viên `active: false`, tháng đủ, tháng chưa có khoản nộp. Không sửa tệp test có sẵn và không ghi vào `data/`.

- [ ] **Step 2: Kiểm tháng có người chưa nộp đủ**

Run: `node src/app.js unpaid 2026-11`
Expected:
```text
Tháng 11/2026: 2 người chưa nộp đủ (mức 100.000 đ)
- Nam: còn thiếu 100.000 đ
- Hà: còn thiếu 50.000 đ
```
Mã thoát 0.

- [ ] **Step 3: Kiểm tháng mọi người đã nộp đủ**

Run: `node src/app.js unpaid 2026-10`
Expected:
```text
Tháng 10/2026: mọi người đã nộp đủ.
```
Mã thoát 0.

- [ ] **Step 4: Kiểm tháng chưa có khoản nộp nào**

Run: `node src/app.js unpaid 2026-12`
Expected:
```text
Tháng 12/2026 chưa có khoản nộp nào trong sổ quỹ.
```
Mã thoát 0.

---

### Task 4: Kiểm hồi quy phần cũ và dừng để Nam đọc diff

**Files:**
- Test: `test/unpaid.test.js`

**Interfaces:**
- Consumes: kết quả của Task 1, Task 2 và Task 3.
- Produces: xác nhận phần cũ và `data/` không đổi, sẵn sàng để Nam duyệt diff.

- [ ] **Step 1: Chạy toàn bộ test**

Run: `npm test`
Expected: toàn bộ test qua hết (0 fail), mã thoát 0.

- [ ] **Step 2: Kiểm lệnh `total` không đổi**

Run: `node src/app.js total 2026-11`
Expected:
```text
Tháng 11/2026: thu 300.000 đ, chi 120.000 đ (5 khoản)
```
Mã thoát 0.

- [ ] **Step 3: Kiểm `data/` không bị thay đổi rồi dừng để Nam đọc diff**

Run: `git status --short data/`
Expected: không in dòng nào, mã thoát 0. Dừng để Nam đọc diff, không tự commit.
