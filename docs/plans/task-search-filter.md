docs/specs/task-search-filter.md

# Tìm kiếm và lọc danh sách việc Implementation Plan

**Goal:** `GET /tasks` nhận thêm tham số `q`, `assignee_id`, `due_from`, `due_to` (cùng `done` đã có) để app di động tìm và lọc danh sách việc.

**Architecture:** Thêm `src/utils/text.js` (chuẩn hóa chữ để tìm) và `src/utils/task-filter.js` (đọc, kiểm tham số; lọc danh sách). `handleListTasks` trong `src/routes/tasks.js` chỉ gọi hai hàm đó, trả lỗi bằng `sendError`, và cập nhật bảng endpoint trong `docs/api.md`.

**Tech Stack:** Node 22, CommonJS, `node:http`, không gói npm.

---

### Task 1: Chuẩn hóa chữ để tìm

**Files:**
- Create: `src/utils/text.js`

**Interfaces:**
- Consumes: `cleanTitle` (`src/utils/input.js`), đang có.
- Produces: `foldText(text) -> string`: bỏ khoảng trắng thừa, chữ thường, bỏ dấu, `đ`/`Đ` thành `d`; rỗng hay không phải chuỗi thì `""`.

- [ ] **Step 1: Viết `foldText(text)` trong `src/utils/text.js`**

Gọi `cleanTitle` trước; bỏ dấu bằng `normalize('NFD')` rồi xóa dấu; đổi riêng `đ`, `Đ`.

- [ ] **Step 2: Kiểm bằng lệnh**

Run: `node -e "const { foldText } = require('./src/utils/text'); console.log(JSON.stringify([foldText('  ĐĂNG   Nhập '), foldText('Đặt phòng họp'), foldText('   ')]))"`
Expected: `["dang nhap","dat phong hop",""]`

- [ ] **Step 3: Dừng để Nam đọc diff (không commit)**

### Task 2: Đọc và kiểm tham số tìm, lọc

**Files:**
- Create: `src/utils/task-filter.js`

**Interfaces:**
- Consumes: `parseId`, `parseFlag` (`src/utils/input.js`), `isValidDate` (`src/utils/date.js`), đang có.
- Produces: `parseTaskFilter(query: URLSearchParams) -> { filter } | { error: string }`.

- [ ] **Step 1: Viết `parseTaskFilter(query)` trong `src/utils/task-filter.js`**

Kiểm tên tham số lạ, `done`, `assignee_id` (rỗng là lỗi), `due_from`, `due_to`, khoảng hạn ngược (`due_from > due_to`).

- [ ] **Step 2: Kiểm bằng lệnh**

Run: `node -e "const { parseTaskFilter } = require('./src/utils/task-filter'); for (const s of ['assignee_id=abc', 'assignee_id=', 'due_from=2026-02-30', 'due_from=2026-12-20&due_to=2026-12-10', 'q=x&assignee=3']) console.log(s, '->', parseTaskFilter(new URLSearchParams(s)).error ? 'lỗi' : 'ok')"`
Expected:
```
assignee_id=abc -> lỗi
assignee_id= -> lỗi
due_from=2026-02-30 -> lỗi
due_from=2026-12-20&due_to=2026-12-10 -> lỗi
q=x&assignee=3 -> lỗi
```

- [ ] **Step 3: Dừng để Nam đọc diff (không commit)**

### Task 3: Lọc danh sách việc theo bộ lọc

**Files:**
- Modify: `src/utils/task-filter.js`

**Interfaces:**
- Consumes: `foldText` (Task 1), `parseTaskFilter` (Task 2).
- Produces: `filterTasks(tasks, filter) -> Array`: lọc theo `q`, `done`, `assignee_id`, `due_from`, `due_to` (bỏ việc `due_date` rỗng/`null` khi lọc theo hạn), giữ nguyên thứ tự gốc.

- [ ] **Step 1: Viết `filterTasks(tasks, filter)` trong `src/utils/task-filter.js`**
- [ ] **Step 2: Kiểm bằng lệnh**

Run: `node -e "const tasks = require('./data/tasks.json'); const { parseTaskFilter, filterTasks } = require('./src/utils/task-filter'); console.log(filterTasks(tasks, parseTaskFilter(new URLSearchParams('q=dang nhap')).filter).map(t => t.id)); console.log(filterTasks(tasks, parseTaskFilter(new URLSearchParams('due_from=2026-12-14&due_to=2026-12-20')).filter).map(t => t.id));"`
Expected: `[ 1, 5 ]` và `[ 1, 2, 3, 5 ]` (không có `#4` chưa có hạn)

- [ ] **Step 3: Dừng để Nam đọc diff (không commit)**

### Task 4: Nối vào `GET /tasks` và cập nhật `docs/api.md`

**Files:**
- Modify: `src/routes/tasks.js`
- Modify: `docs/api.md`

**Interfaces:**
- Consumes: `parseTaskFilter`, `filterTasks` (Task 2, Task 3), `sendError` (`src/utils/http.js`).
- Produces: `GET /tasks` nhận `q`, `done`, `assignee_id`, `due_from`, `due_to` như spec; `docs/api.md` ghi đủ 5 tham số.

- [ ] **Step 1: Sửa `handleListTasks` trong `src/routes/tasks.js` và bảng `GET /tasks` trong `docs/api.md`**
- [ ] **Step 2: Kiểm bằng lệnh**

Run: `node scripts/try-request.js GET "/tasks?q=dang%20nhap" && npm run check && npm test`
Expected: `GET "/tasks?q=dang%20nhap"` trả status `200` gồm 2 việc `#1, #5`; `npm run check` 0 lỗi; `npm test` 6/6 qua.

- [ ] **Step 3: Dừng để Nam đọc diff (không commit)**
