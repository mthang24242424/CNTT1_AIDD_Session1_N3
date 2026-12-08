# N3. Giữ phần đúng phạm vi, bỏ phần thừa

## Kiểm tra trước khi xử lý

Repo được dựng bằng `node tao_repo.js` trong `starter`. Kết quả ban đầu của `git status --short --ignored`:

```text
 M package.json
 M src/app.js
 M src/filters.js
 M src/tasks.js
?? src/tasks.backup.js
!! data/
```

`git diff` cho thấy `src/tasks.js` và `src/filters.js` đổi `due` thành `dueDate`; `package.json` thêm version `1.0.1`, còn `src/app.js` thêm dòng in phiên bản. `src/tasks.backup.js` là tệp mới.

Lệnh `git check-ignore -v data/tasks.json` cho kết quả:

```text
.gitignore:1:data/	data/tasks.json
```

Đã đọc `data/tasks.json`; nội dung ba việc T1–T3 được giữ nguyên. Chạy `npm test` trước khi xử lý cũng cho `tests 4`, `pass 4`, `fail 0`, nhưng không thay đổi nào ngoài phạm vi được chấp nhận chỉ vì test qua.

## Quyết định từng tệp

| Tệp | Giữ hay bỏ | Lý do | Lệnh đã dùng |
|---|---|---|---|
| `src/tasks.js` | Giữ | Đổi trường `due` thành `dueDate`, đúng yêu cầu. | `git add src/filters.js src/tasks.js` |
| `src/filters.js` | Giữ | Cập nhật bộ lọc để đọc `t.dueDate`, cần thiết để việc đổi tên hoạt động. | `git add src/filters.js src/tasks.js` |
| `src/app.js` | Bỏ | Dòng in phiên bản không thuộc yêu cầu. | `git restore -- package.json src/app.js` |
| `package.json` | Bỏ | Thêm version không thuộc yêu cầu. | `git restore -- package.json src/app.js` |
| `src/tasks.backup.js` | Bỏ | Tệp backup mới do agent tạo, không được yêu cầu và không cần trong dự án. | `Remove-Item -LiteralPath 'C:\Users\PC\OneDrive\Desktop\Study\Rikkei\AI Driven\ss1\N3\N3\todo-n3\src\tasks.backup.js'` |
| `data/tasks.json` | Giữ nguyên, không đưa vào Git | Đây là dữ liệu thật, nằm trong thư mục bị ignore; không sửa, xóa hay stage. `git check-ignore -v` xác nhận `data/` bị ignore. | `git check-ignore -v data/tasks.json`; kiểm tra cuối bằng `node kiem_tra.js` |

Sau khi bỏ phần thừa, `git status --short --ignored` chỉ còn hai tệp cần giữ và `!! data/`. Đã tạo commit bằng:

```text
git add src/filters.js src/tasks.js
git commit -m "Đổi tên trường ngày hạn thành dueDate"
```

## Kết quả cuối

`git show --stat HEAD` xác nhận commit `Đổi tên trường ngày hạn thành dueDate` chỉ có:

```text
src/filters.js | 2 +-
src/tasks.js   | 6 +++---
2 files changed, 4 insertions(+), 4 deletions(-)
```

`git status --short --ignored`:

```text
!! data/
```

Lịch sử có đúng một commit mới sau hai commit gốc. Chạy `npm test` sau commit cho:

```text
ℹ tests 4
ℹ pass 4
ℹ fail 0
```
