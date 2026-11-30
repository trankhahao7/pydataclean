# PyDataClean

PyDataClean là thư viện Python siêu nhẹ giúp tự động hóa việc xử lý giá trị khuyết thiếu (Missing Values) và chuẩn hóa kiểu dữ liệu cho Pandas DataFrame chỉ với 1 dòng lệnh.

```python
from pydataclean import AutoCleaner

clean_df = AutoCleaner().fit_transform(df)
```

## Bắt đầu từ đâu?

Tài liệu được tổ chức theo bốn nhóm của [Diátaxis Framework](https://diataxis.fr/). Hãy chọn nhóm phù hợp với nhu cầu của bạn:

| Bạn muốn... | Hãy đọc | Nội dung |
|---|---|---|
| Học cách dùng thư viện từ đầu | [Tutorials](tutorials/first-clean.md) | Bài hướng dẫn từng bước dành cho người mới |
| Giải quyết một vấn đề cụ thể | [How-To Guides](how-to/handle-custom-null.md) | Các công thức ngắn gọn cho tác vụ thực tế |
| Tra cứu tham số, hàm, ngoại lệ | [Technical Reference](reference/api-autocleaner.md) | Mô tả chính xác và đầy đủ về API |
| Hiểu lý do thiết kế | [Explanation](explanation/architecture-design.md) | Giải thích bối cảnh và các lựa chọn thuật toán |

## Cài đặt

Yêu cầu Python 3.10 trở lên.

```bash
pip install pydataclean
```

## Đóng góp

Dự án là mã nguồn mở theo giấy phép MIT. Nếu bạn muốn đóng góp, hãy đọc `CONTRIBUTING.md` trong repository trước khi gửi Pull Request.
