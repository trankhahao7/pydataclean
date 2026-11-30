# Bài học đầu tiên: làm sạch DataFrame đầu tiên của bạn

Trong bài này, chúng ta sẽ cùng làm sạch một bảng dữ liệu nhỏ có giá trị bị thiếu bằng PyDataClean. Bài học mất khoảng 10 phút và không cần kiến thức trước về thư viện. Bạn chỉ cần biết cơ bản về Python.

Sau bài học này, bạn sẽ chạy được `AutoCleaner` và hiểu kết quả mà nó trả về.

## Bước 1: Chuẩn bị môi trường

Mở terminal và tạo một thư mục làm việc cùng môi trường ảo:

```bash
mkdir pydataclean-demo
cd pydataclean-demo
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
```

Khi môi trường ảo đã kích hoạt, dòng lệnh của bạn sẽ có tiền tố `(.venv)`.

## Bước 2: Cài đặt thư viện

Chúng ta cài PyDataClean và Pandas:

```bash
pip install pydataclean pandas
```

Kiểm tra cài đặt thành công:

```bash
python -c "import pydataclean; print('OK')"
```

Bạn sẽ thấy dòng chữ `OK` được in ra.

## Bước 3: Tạo dữ liệu có giá trị khuyết thiếu

Tạo tệp `demo.py` với nội dung sau:

```python
import pandas as pd

df = pd.DataFrame({
    "name": ["Alice", "Bob", None],
    "age": [25, None, 30],
})

print(df)
```

Chạy tệp:

```bash
python demo.py
```

Kết quả:

```text
    name   age
0  Alice  25.0
1    Bob   NaN
2   None  30.0
```

Hãy chú ý: bảng này có hai ô bị thiếu, tên ở dòng 2 và tuổi ở dòng 1.

## Bước 4: Làm sạch bằng AutoCleaner

Thay toàn bộ nội dung `demo.py` bằng đoạn sau:

```python
import pandas as pd
from pydataclean import AutoCleaner

df = pd.DataFrame({
    "name": ["Alice", "Bob", None],
    "age": [25, None, 30],
})

clean_df = AutoCleaner().fit_transform(df)

print(clean_df)
```

Chạy lại:

```bash
python demo.py
```

Kết quả:

```text
      name   age
0    Alice  25.0
1      Bob  27.5
2  unknown  30.0
```

Chúng ta vừa làm sạch cả bảng chỉ với một dòng `AutoCleaner().fit_transform(df)`.

## Bước 5: Đọc hiểu kết quả

Hãy so sánh với dữ liệu ban đầu:

- Cột `age` (dạng số): ô thiếu được điền bằng **trung vị** của các giá trị còn lại. Trung vị của 25 và 30 là 27.5.
- Cột `name` (dạng chữ): ô thiếu được điền bằng chuỗi `unknown`.
- Dữ liệu gốc `df` **không bị thay đổi**. Kết quả nằm trong một DataFrame mới là `clean_df`.

Để chắc chắn không còn giá trị thiếu, thêm dòng sau vào cuối `demo.py` và chạy lại:

```python
print(clean_df.isna().sum())
```

Bạn sẽ thấy cả hai cột có giá trị `0`.

## Bạn đã làm được gì

Bạn đã cài đặt PyDataClean, tạo dữ liệu có ô thiếu, làm sạch nó bằng một dòng lệnh và kiểm tra kết quả.

## Bước tiếp theo

- Muốn xử lý các giá trị như `"N/A"` hoặc `-999`? Xem [Xử lý Null tùy chỉnh](../how-to/handle-custom-null.md).
- Muốn biết mọi tham số của `AutoCleaner`? Xem [AutoCleaner API](../reference/api-autocleaner.md).
- Muốn hiểu vì sao thư viện điền bằng trung vị? Xem [Kiến trúc và thuật toán](../explanation/architecture-design.md).
