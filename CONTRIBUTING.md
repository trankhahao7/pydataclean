# Hướng dẫn đóng góp cho PyDataClean

Cảm ơn bạn đã quan tâm đóng góp cho PyDataClean! Tài liệu này hướng dẫn cách thiết lập môi trường, quy chuẩn viết commit và quy trình gửi Pull Request (PR).

## 1. Thiết lập môi trường local

Yêu cầu: Python 3.10 trở lên, Git.

```bash
# 1. Fork repository trên GitHub, sau đó clone bản fork về máy
git clone https://github.com/<ten-github-cua-ban>/pydataclean.git
cd pydataclean

# 2. Thêm repository gốc làm remote "upstream" để đồng bộ về sau
git remote add upstream https://github.com/trankhahao7/pydataclean.git

# 3. Tạo và kích hoạt môi trường ảo (virtualenv)
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate

# 4. Cài đặt thư viện ở chế độ phát triển cùng các công cụ kiểm thử
pip install -e ".[dev]"

# 5. Cài đặt công cụ xem trước tài liệu (nếu bạn sửa docs/)
pip install mkdocs-material
```

## 2. Quy chuẩn viết commit (Conventional Commits)

Mỗi commit phải theo định dạng:

```text
<loại>: <mô tả ngắn gọn, viết ở thể mệnh lệnh>
```

Các loại thường dùng:

| Loại | Ý nghĩa | Ví dụ |
|---|---|---|
| `feat:` | Thêm tính năng mới | `feat: add IQR outlier detection` |
| `fix:` | Sửa lỗi | `fix: resolve memory leak on large CSV files` |
| `docs:` | Thay đổi tài liệu | `docs: update QuickStart example for Python 3.12` |
| `test:` | Thêm hoặc sửa test | `test: add cases for missing values` |
| `refactor:` | Tái cấu trúc code, không đổi hành vi | `refactor: simplify AutoCleaner pipeline` |
| `chore:` | Việc vặt (cấu hình, phụ thuộc) | `chore: bump numpy to 1.26.4` |
| `ci:` | Thay đổi cấu hình CI/CD | `ci: add docs workflow` |

Nếu thay đổi gây phá vỡ tương thích (breaking change), thêm dấu `!` sau loại, ví dụ `feat!: rename df_input to data_frame`, và mô tả cách chuyển đổi trong phần thân commit.

## 3. Kiểm thử trước khi gửi PR

Chạy toàn bộ test và đảm bảo tất cả đều pass:

```bash
pytest
```

Nếu bạn sửa tài liệu, hãy xem trước và kiểm tra build không có cảnh báo:

```bash
mkdocs serve            # xem trước tại http://127.0.0.1:8000
mkdocs build --strict   # cảnh báo (ví dụ link nội bộ hỏng) sẽ thành lỗi
```

## 4. Quy trình gửi Pull Request

1. Đồng bộ nhánh `main` với upstream, rồi tạo nhánh mới: `git checkout -b feat/ten-tinh-nang`.
2. Thực hiện thay đổi và commit theo quy chuẩn ở mục 2.
3. Push nhánh lên bản fork và mở Pull Request vào nhánh `main`.
4. Điền đầy đủ checklist trong mô tả PR (Definition of Done):
   - [ ] Code đã được test (`pytest` pass)
   - [ ] Đã cập nhật README và tài liệu trong `docs/` nếu có thay đổi liên quan
   - [ ] Ví dụ mã trong tài liệu chạy được với code mới
   - [ ] Đã ghi thay đổi vào mục `[Unreleased]` của `CHANGELOG.md`
   - [ ] Nếu là breaking change: đã ghi rõ và hướng dẫn cách chuyển đổi
5. Chờ CI (markdownlint, kiểm tra link, build tài liệu) chạy xong. PR chỉ được merge khi tất cả kiểm tra đều xanh.

## 5. Báo cáo lỗi và đề xuất

- Báo lỗi hoặc đề xuất tính năng: mở Issue và mô tả rõ các bước tái hiện, kết quả mong đợi và môi trường (phiên bản Python, hệ điều hành).
- Báo cáo lỗ hổng bảo mật: **không** mở Issue công khai, vui lòng xem [SECURITY.md](SECURITY.md).
