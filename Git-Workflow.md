# Quy trình Git, Branch Protection & Pull Request

Nhánh `main` đã bật **Branch Protection Rule**:
- Bắt buộc qua **Pull Request** (`Require a pull request before merging`).
- Bắt buộc xanh **CI Summary Gate** (`6/6 checks`).

## Các bước cho thành viên
```bash
git checkout main
git pull origin main
git checkout -b fix/issue-10-bgh-vietqr
# ... viết code + chú thích tiếng Việt theo AGENTS.md ...
git add .
git commit -m "feat: mô tả thay đổi"
git push -u origin fix/issue-10-bgh-vietqr
```
Sau đó mở Pull Request vào `main`, ghi `Closes #<số_issue>` trong phần mô tả và chờ CI xanh để Merge.
