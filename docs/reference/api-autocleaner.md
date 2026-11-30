# AutoCleaner API

Trang này mô tả chính xác lớp `AutoCleaner` trong module `pydataclean`.

```python
from pydataclean import AutoCleaner
```

## Lớp `AutoCleaner`

```python
AutoCleaner(
    numeric_strategy="median",
    categorical_fill_value="unknown",
    null_values=None,
    copy=True,
)
```

Bộ làm sạch Pandas DataFrame, tuân theo giao diện `fit` / `transform`.

### Tham số khởi tạo

| Tham số | Kiểu | Mặc định | Mô tả |
|---|---|---|---|
| `numeric_strategy` | `str` | `"median"` | Cách điền cho cột số. Giá trị hợp lệ: `"median"`, `"mean"`, `"zero"`. |
| `categorical_fill_value` | `str` | `"unknown"` | Giá trị dùng để điền cho cột dạng chữ. |
| `null_values` | `list` hoặc `dict` hoặc `None` | `None` | Các giá trị được coi là Null ngoài `None` và `NaN`. Dạng `list` áp dụng cho mọi cột. Dạng `dict` có khóa là tên cột và giá trị là `list`. |
| `copy` | `bool` | `True` | Nếu `True`, trả về DataFrame mới và không sửa dữ liệu đầu vào. |

## Phương thức

### `fit(df)`

Học các giá trị điền (trung vị, trung bình...) từ dữ liệu.

| Thuộc tính | Chi tiết |
|---|---|
| Tham số | `df` (`pandas.DataFrame`): dữ liệu dùng để học. |
| Trả về | `self` (`AutoCleaner`). |
| Ngoại lệ | `TypeError`, `ValueError` (xem mục Ngoại lệ). |

### `transform(df)`

Áp dụng các giá trị đã học để điền vào chỗ thiếu.

| Thuộc tính | Chi tiết |
|---|---|
| Tham số | `df` (`pandas.DataFrame`): dữ liệu cần làm sạch. |
| Trả về | `pandas.DataFrame` đã làm sạch. |
| Ngoại lệ | `RuntimeError` nếu chưa gọi `fit`; `ValueError` nếu `df` thiếu cột đã học khi `fit`. |

### `fit_transform(df)`

Tương đương gọi `fit(df)` rồi `transform(df)` trên cùng dữ liệu.

| Thuộc tính | Chi tiết |
|---|---|
| Tham số | `df` (`pandas.DataFrame`). |
| Trả về | `pandas.DataFrame` đã làm sạch. |
| Ngoại lệ | Như `fit` và `transform`. |

## Thuộc tính sau khi `fit`

| Thuộc tính | Kiểu | Mô tả |
|---|---|---|
| `fill_values_` | `dict[str, Any]` | Giá trị điền đã học cho từng cột. |
| `columns_` | `list[str]` | Danh sách cột nhìn thấy lúc `fit`. |

## Ngoại lệ

| Ngoại lệ | Điều kiện phát sinh |
|---|---|
| `TypeError` | Đầu vào không phải `pandas.DataFrame`. |
| `ValueError` | `numeric_strategy` không nằm trong các giá trị hợp lệ. |
| `ValueError` | `null_values` là `dict` có tên cột không tồn tại trong dữ liệu. |
| `ValueError` | DataFrame truyền vào `transform` thiếu cột đã học khi `fit`. |
| `RuntimeError` | Gọi `transform` trước khi gọi `fit`. |

## Quy tắc xử lý

| Loại cột | Hành vi |
|---|---|
| Số (`int`, `float`) | Điền theo `numeric_strategy`. Giá trị điền được tính chỉ từ các ô không thiếu. |
| Chữ (`object`, `string`) | Điền bằng `categorical_fill_value`. |
| Cột toàn Null | Cột số điền bằng `0`; cột chữ điền bằng `categorical_fill_value`. |

## Ví dụ

```python
import pandas as pd
from pydataclean import AutoCleaner

df = pd.DataFrame({"name": ["Alice", "Bob", None], "age": [25, None, 30]})

cleaner = AutoCleaner(numeric_strategy="mean")
clean_df = cleaner.fit_transform(df)

print(cleaner.fill_values_)
```
