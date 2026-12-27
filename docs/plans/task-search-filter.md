docs/specs/task-search-filter.md

# Plan: tìm kiếm và lọc GET /tasks

**Mục tiêu:** `GET /tasks` nhận thêm `q`, `assignee_id`, `due_from`, `due_to` (cùng `done` có sẵn) như spec, phản hồi vẫn là mảng việc.

**Cách làm:** hai tệp mới trong `src/utils/` (chuẩn hóa chữ; đọc tham số và lọc), `handleListTasks` trong `src/routes/tasks.js` chỉ gọi các hàm đó, lỗi trả bằng `sendError(res, 400, 'INVALID_QUERY', ...)`.

**Ràng buộc (AGENTS.md):** dùng lại `cleanTitle`, `parseId`, `parseFlag`, `isValidDate`; không sửa `data/`, `scripts/`, `tools/`, `package.json`, test có sẵn; không cài gói npm; không dùng `new Date()` trong `src/routes`. Agent không chạy lệnh đưa thay đổi vào lịch sử git: hết mỗi task, agent dừng, người giao việc đọc diff rồi tự lưu.

Mọi lệnh chạy ở thư mục repo, trong Git Bash. "việc #a, #b" nghĩa là mảng JSON in ra chỉ gồm các việc có `id` đó, theo thứ tự.

---

### Task 1: Hàm chuẩn hóa chữ để tìm

**Files:**
- Create: `src/utils/text.js`

**Interfaces:**
- Consumes: `cleanTitle` (`src/utils/input.js`, đang có).
- Produces: `foldText(text) -> string`: bỏ khoảng trắng thừa, chữ thường, bỏ dấu, đ/Đ thành d; không phải chuỗi thì `""`.

- [ ] Step 1: Viết `foldText` (gọi `cleanTitle`, `toLowerCase`, `normalize('NFD')` rồi xóa dấu, thay `đ` bằng `d`), export.
- [ ] Step 2: Kiểm.

Run: `node -e "const { foldText } = require('./src/utils/text'); console.log(JSON.stringify([foldText('  ĐĂNG   Nhập '), foldText('Đặt phòng họp'), foldText('   '), foldText(undefined)]))"`
Expected: `["dang nhap","dat phong hop","",""]`

### Task 2: Đọc tham số q và assignee_id, báo tham số lạ

**Files:**
- Create: `src/utils/task-filter.js`

**Interfaces:**
- Consumes: `foldText` (Task 1); `parseId`, `parseFlag` (`src/utils/input.js`, đang có).
- Produces: `parseTaskFilter(query: URLSearchParams) -> { filter } | { error: string }`; lúc này `filter` có `q` (đã fold, `""` là không tìm), `done`, `assigneeId`.

- [ ] Step 1: Chỉ nhận tên `q`, `done`, `assignee_id`, `due_from`, `due_to`; tên khác trả `{ error }`. `done` đọc bằng `parseFlag` như hiện nay; `assignee_id` rỗng hoặc sai dạng trả `{ error }`.
- [ ] Step 2: Kiểm.

Run: `node -e "const { parseTaskFilter } = require('./src/utils/task-filter'); for (const s of ['q=%20%C4%90%C4%83ng%20%20nh%E1%BA%ADp', 'assignee_id=3', 'assignee_id=abc', 'assignee_id=', 'assignee=3', 'q=']) { const r = parseTaskFilter(new URLSearchParams(s)); console.log(s, '->', r.error ? 'lỗi' : JSON.stringify([r.filter.q, r.filter.assigneeId])) }"`
Expected:
```
q=%20%C4%90%C4%83ng%20%20nh%E1%BA%ADp -> ["dang nhap",null]
assignee_id=3 -> ["",3]
assignee_id=abc -> lỗi
assignee_id= -> lỗi
assignee=3 -> lỗi
q= -> ["",null]
```

### Task 3: Đọc tham số khoảng hạn

**Files:**
- Modify: `src/utils/task-filter.js`

**Interfaces:**
- Consumes: `parseTaskFilter` (Task 2); `isValidDate` (`src/utils/date.js`, đang có).
- Produces: `filter.dueFrom`, `filter.dueTo` (chuỗi `YYYY-MM-DD` hoặc `null`).

- [ ] Step 1: `due_from`, `due_to` có mặt thì phải hợp lệ theo `isValidDate` (rỗng là lỗi); cả hai có mặt mà `due_from > due_to` thì lỗi.
- [ ] Step 2: Kiểm.

Run: `node -e "const { parseTaskFilter } = require('./src/utils/task-filter'); for (const s of ['due_from=2026-12-10&due_to=2026-12-14', 'due_to=2026-12-31', 'due_from=2026-02-30', 'due_from=', 'due_from=2026-12-14&due_to=2026-12-10']) { const r = parseTaskFilter(new URLSearchParams(s)); console.log(s, '->', r.error ? 'lỗi' : JSON.stringify([r.filter.dueFrom, r.filter.dueTo])) }"`
Expected:
```
due_from=2026-12-10&due_to=2026-12-14 -> ["2026-12-10","2026-12-14"]
due_to=2026-12-31 -> [null,"2026-12-31"]
due_from=2026-02-30 -> lỗi
due_from= -> lỗi
due_from=2026-12-14&due_to=2026-12-10 -> lỗi
```

### Task 4: Hàm lọc danh sách việc

**Files:**
- Modify: `src/utils/task-filter.js`

**Interfaces:**
- Consumes: `foldText` (Task 1), `parseTaskFilter` (Task 2, Task 3).
- Produces: `filterTasks(tasks, filter) -> task[]`: giữ thứ tự, việc phải thỏa mọi bộ lọc đang bật; lọc hạn bỏ việc chưa có hạn.

- [ ] Step 1: Viết `filterTasks`, export.
- [ ] Step 2: Kiểm trên `data/tasks.json` (chỉ đọc).

Run: `node -e "const { parseTaskFilter, filterTasks } = require('./src/utils/task-filter'); const tasks = require('./data/tasks.json'); for (const s of ['q=dat%20phong', 'assignee_id=3&done=false', 'due_to=2026-12-31', 'q=thanh%20to%C3%A1n']) console.log(s, '->', JSON.stringify(filterTasks(tasks, parseTaskFilter(new URLSearchParams(s)).filter).map(t => t.id)))"`
Expected:
```
q=dat%20phong -> [4]
assignee_id=3&done=false -> [5]
due_to=2026-12-31 -> [1,2,3,5,6]
q=thanh%20to%C3%A1n -> []
```

### Task 5: Nối vào GET /tasks — tìm theo tên (tiêu chí 1–7)

**Files:**
- Modify: `src/routes/tasks.js`

**Interfaces:**
- Consumes: `parseTaskFilter`, `filterTasks` (Task 4); `sendError`, `sendJson` (`src/utils/http.js`, đang có).
- Produces: `handleListTasks` nhận các tham số mới; lỗi trả 400 `INVALID_QUERY`.

- [ ] Step 1: Trong `handleListTasks`, thay phần đọc `done` bằng `parseTaskFilter`; có `error` thì `sendError(res, 400, 'INVALID_QUERY', error)`; không thì `sendJson(res, 200, filterTasks(tasks, filter))`.
- [ ] Step 2: Kiểm tiêu chí 1–7.

Run: `bash -c 'for q in "đăng nhập" "ĐĂNG Nhập" "dang nhap" "dat phong" "  đăng   nhập " "" "thanh toán"; do node scripts/try-request.js GET "/tasks?q=$q"; done'`
Expected: lần lượt bảy kết quả, đều HTTP 200: việc #1, #5; việc #1, #5; việc #1, #5; việc #4; việc #1, #5; việc #1, #2, #3, #4, #5, #6; `[]`.

### Task 6: Kiểm GET /tasks — lọc và kết hợp (tiêu chí 8–13)

**Files:**
- Modify: không tệp nào (chỉ kiểm, sửa `src/utils/task-filter.js` nếu lệch)

**Interfaces:**
- Consumes: `handleListTasks` (Task 5).
- Produces: xác nhận tiêu chí 8–13.

- [ ] Step 1: Chạy lệnh dưới, so với Expected.

Run: `bash -c 'for p in "assignee_id=3" "assignee_id=3&done=false" "q=bao cao&assignee_id=2&done=false" "due_from=2026-12-10&due_to=2026-12-14" "due_to=2026-12-31" "assignee_id=9"; do node scripts/try-request.js GET "/tasks?$p"; done'`
Expected: lần lượt sáu kết quả, đều HTTP 200: việc #1, #5; việc #5; việc #3; việc #2, #3, #5; việc #1, #2, #3, #5, #6; `[]`.

### Task 7: Kiểm GET /tasks — tham số lỗi (tiêu chí 14–18)

**Files:**
- Modify: không tệp nào (chỉ kiểm, sửa `src/utils/task-filter.js` nếu lệch)

**Interfaces:**
- Consumes: `handleListTasks` (Task 5).
- Produces: xác nhận tiêu chí 14–18.

- [ ] Step 1: Chạy lệnh dưới, so với Expected.

Run: `bash -c 'for p in "assignee_id=abc" "due_from=2026-02-30" "due_from=2026-12-14&due_to=2026-12-10" "assignee_id=" "assignee=3"; do node scripts/try-request.js GET "/tasks?$p"; done'`
Expected: năm kết quả, mỗi kết quả HTTP 400, mã `INVALID_QUERY`.

### Task 8: Test mới cho tìm và lọc

**Files:**
- Create: `test/task-search-filter.test.js`

**Interfaces:**
- Consumes: `startApp` (`test/test-helpers.js`, đang có); `GET /tasks` (Task 5).
- Produces: test tự động cho tiêu chí 1–18 trên dữ liệu riêng của test.

- [ ] Step 1: Viết test bằng `node:test`, mỗi tiêu chí một ca, so mã HTTP và danh sách `id` (hoặc mã lỗi `INVALID_QUERY`).
- [ ] Step 2: Kiểm.

Run: `node --test test/task-search-filter.test.js`
Expected: dòng `# fail 0`, `# pass` ít nhất 18.

### Task 9: Cập nhật docs/api.md và kiểm phần cũ (tiêu chí 19)

**Files:**
- Modify: `docs/api.md`

**Interfaces:**
- Consumes: `GET /tasks` (Task 5), test (Task 8).
- Produces: dòng `GET /tasks` ghi đủ `q`, `done`, `assignee_id`, `due_from`, `due_to` và lỗi 400 `INVALID_QUERY`.

- [ ] Step 1: Sửa dòng `GET /tasks` trong `docs/api.md`.
- [ ] Step 2: Kiểm tiêu chí 19 và cả repo.

Run: `node scripts/try-request.js GET /tasks; node scripts/try-request.js GET "/tasks?done=maybe"; npm run check; git status --short data/ scripts/ tools/ package.json test/tasks.test.js test/reports.test.js`
Expected: `GET /tasks` HTTP 200, việc #1, #2, #3, #4, #5, #6; `done=maybe` HTTP 400, mã `INVALID_QUERY`; `npm run check` in `Kiểm tên: 0 lỗi.` và test qua hết (`# fail 0`); `git status --short ...` không in gì.

Dừng ở đây; người giao việc đọc diff rồi tự lưu vào git.
