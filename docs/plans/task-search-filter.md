docs/specs/task-search-filter.md

# Tìm kiếm và lọc danh sách việc Implementation Plan

**Goal:** Mở rộng `GET /tasks` nhận thêm tham số `q`, `assignee_id`, `due_from`, `due_to` (cùng `done` đã có) để app di động tìm kiếm và lọc danh sách việc theo đúng 19 tiêu chí của spec.

**Architecture:** Tách phần chuẩn hóa chuỗi tìm kiếm sang `src/utils/text.js` (`foldText`), phần phân tích/kiểm tra tham số và lọc sang `src/utils/task-filter.js` (`parseTaskFilter`, `filterTasks`), sau đó nối vào `handleListTasks` trong `src/routes/tasks.js` và cập nhật `docs/api.md`. Không thêm mã lỗi mới, dùng lại `INVALID_QUERY`.

**Tech Stack:** Node 22, CommonJS, `node:http`, `node:test`, không gói npm ngoài.

---

### Task 1: Chuẩn hóa chữ để tìm (`foldText`)

**Files:**
- Create: `src/utils/text.js`

**Interfaces:**
- Consumes: `cleanTitle` (`src/utils/input.js`, đang có).
- Produces: `foldText(text) -> string` (bỏ khoảng trắng thừa đầu/cuối/giữa, đổi chữ thường, bỏ dấu tiếng Việt, đổi `đ`/`Đ` thành `d`; rỗng hoặc không phải chuỗi trả `""`).

- [ ] **Step 1: Viết hàm `foldText(text)` trong `src/utils/text.js`**
  Gọi `cleanTitle(text)` trước; nếu không phải chuỗi hoặc rỗng thì trả `""`; chuẩn hóa `normalize('NFD')` để xóa dấu tổ hợp, đổi `đ`/`Đ` thành `d`, rồi `.toLowerCase()`.
- [ ] **Step 2: Kiểm bằng lệnh**
  Run: `node -e "const { foldText } = require('./src/utils/text'); console.log(JSON.stringify([foldText('  ĐĂNG   Nhập '), foldText('Đặt phòng họp'), foldText('   ')]))"`
  Expected: `["dang nhap","dat phong hop",""]`

### Task 2: Đọc và kiểm tham số tìm, lọc (`parseTaskFilter`)

**Files:**
- Create: `src/utils/task-filter.js`

**Interfaces:**
- Consumes: `parseId`, `parseFlag` (`src/utils/input.js`), `isValidDate` (`src/utils/date.js`), `foldText` (Task 1).
- Produces: `parseTaskFilter(query: URLSearchParams) -> { filter } | { error: string }` (kiểm tham số lạ, `q` rỗng là không tìm, `done`, `assignee_id` rỗng hoặc sai dạng là lỗi, `due_from`/`due_to` ngày hợp lệ và `due_from <= due_to`).

- [ ] **Step 1: Viết `parseTaskFilter(query)` trong `src/utils/task-filter.js`**
  Chỉ chấp nhận 5 khóa `q`, `done`, `assignee_id`, `due_from`, `due_to`; gặp khóa khác trả `{ error }`. Kiểm tra `done` qua `parseFlag`, `assignee_id` (rỗng là lỗi) qua `parseId`, `due_from`/`due_to` (rỗng là lỗi) qua `isValidDate`, và kiểm `due_from <= due_to`.
- [ ] **Step 2: Kiểm bằng lệnh**
  Run: `node -e "const { parseTaskFilter } = require('./src/utils/task-filter'); console.log(JSON.stringify(['q=','q=  ĐĂNG ','assignee_id=3','assignee_id=abc','assignee_id=','due_from=2026-02-30','due_from=2026-12-14&due_to=2026-12-10','assignee=3','done=maybe'].map(s => Boolean(parseTaskFilter(new URLSearchParams(s)).error))))"`
  Expected: `[false,false,false,true,true,true,true,true,true]`

### Task 3: Lọc danh sách việc (`filterTasks`)

**Files:**
- Modify: `src/utils/task-filter.js`

**Interfaces:**
- Consumes: `foldText` (Task 1), `parseTaskFilter` (Task 2).
- Produces: `filterTasks(tasks, filter) -> Task[]` (khớp mọi bộ lọc đang bật; lọc theo hạn bỏ việc chưa đặt `due_date`; giữ thứ tự theo số việc).

- [ ] **Step 1: Viết `filterTasks(tasks, filter)` trong `src/utils/task-filter.js`**
  Lọc `q` bằng `foldText(task.title).includes(filter.q)`; lọc `assignee_id`, `done`, và khoảng `due_from`/`due_to` (bỏ việc có `due_date` rỗng/null khi có lọc hạn).
- [ ] **Step 2: Kiểm bằng lệnh cho các tiêu chí dữ liệu mẫu #1–#6**
  Run: `node -e "const { readTasks } = require('./src/store'); const { parseTaskFilter, filterTasks } = require('./src/utils/task-filter'); const t = readTasks(); const run = q => filterTasks(t, parseTaskFilter(new URLSearchParams(q)).filter).map(x => x.id); console.log(JSON.stringify([run('q=đăng nhập'), run('q=ĐĂNG Nhập'), run('q=dang nhap'), run('q=dat phong'), run('q=  đăng   nhập '), run('q='), run('q=thanh toán'), run('assignee_id=3'), run('assignee_id=3&done=false'), run('q=bao cao&assignee_id=2&done=false'), run('due_from=2026-12-10&due_to=2026-12-14'), run('due_to=2026-12-31'), run('assignee_id=9')]))"`
  Expected: `[[1,5],[1,5],[1,5],[4],[1,5],[1,2,3,4,5,6],[],[1,5],[5],[3],[2,3,5],[1,2,3,5,6],[]]`

### Task 4: Nối vào `GET /tasks` và cập nhật `docs/api.md`

**Files:**
- Modify: `src/routes/tasks.js`
- Modify: `docs/api.md`

**Interfaces:**
- Consumes: `parseTaskFilter` (Task 2), `filterTasks` (Task 3), `sendJson`, `sendError` (`src/utils/http.js`), `readTasks` (`src/store.js`).
- Produces: `handleListTasks` trả HTTP 200 mảng việc hoặc HTTP 400 `INVALID_QUERY`; `docs/api.md` mô tả đủ `q`, `done`, `assignee_id`, `due_from`, `due_to`.

- [ ] **Step 1: Sửa `handleListTasks` trong `src/routes/tasks.js` và cập nhật dòng `GET /tasks` trong `docs/api.md`**
  Gọi `parseTaskFilter(url.searchParams)`; nếu có `error` gọi `sendError(res, 400, 'INVALID_QUERY', error)`; ngược lại gọi `sendJson(res, 200, filterTasks(readTasks(), filter))`.
- [ ] **Step 2: Kiểm tra qua `scripts/try-request.js` trên cả trường hợp đúng và lỗi**
  Run: `node scripts/try-request.js GET "/tasks?q=bao cao&assignee_id=2&done=false"`
  Expected: HTTP 200, JSON chỉ có việc #3 (`id: 3`).
  Run: `node scripts/try-request.js GET "/tasks?assignee_id=abc"`
  Expected: HTTP 400, JSON có `"code": "INVALID_QUERY"`.
  Run: `node scripts/try-request.js GET "/tasks?due_from=2026-02-30"`
  Expected: HTTP 400, JSON có `"code": "INVALID_QUERY"`.
  Run: `node scripts/try-request.js GET "/tasks?due_from=2026-12-14&due_to=2026-12-10"`
  Expected: HTTP 400, JSON có `"code": "INVALID_QUERY"`.
  Run: `node scripts/try-request.js GET "/tasks?assignee_id="`
  Expected: HTTP 400, JSON có `"code": "INVALID_QUERY"`.
  Run: `node scripts/try-request.js GET "/tasks?assignee=3"`
  Expected: HTTP 400, JSON có `"code": "INVALID_QUERY"`.
  Run: `node scripts/try-request.js GET "/tasks?done=maybe"`
  Expected: HTTP 400, JSON có `"code": "INVALID_QUERY"`.

### Task 5: Thêm test tự động, kiểm toàn repo và dừng để Nam đọc diff

**Files:**
- Create: `test/task_filter.test.js`

**Interfaces:**
- Consumes: `startApp` (`test/test-helpers.js`), `GET /tasks` (Task 4).
- Produces: Bộ test tự động phủ đủ 19 tiêu chí spec; dừng để người giao việc đọc diff và tự commit (không tự chạy lệnh commit).

- [ ] **Step 1: Viết `test/task_filter.test.js` kiểm tra 19 tiêu chí của `docs/specs/task-search-filter.md`**
- [ ] **Step 2: Chạy kiểm tên, test toàn repo và kiểm `data/` không đổi**
  Run: `npm run check`
  Expected: `Kiểm tên: 0 lỗi.` và toàn bộ test qua hết (0 fail).
  Run: `node scripts/try-request.js GET /tasks`
  Expected: HTTP 200, đủ 6 việc #1, #2, #3, #4, #5, #6.
  Run: `git status --short data/`
  Expected: không in dòng nào.
