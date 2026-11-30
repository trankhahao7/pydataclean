# Xử lý giá trị Null tùy chỉnh

Hướng dẫn này chỉ cách để `AutoCleaner` coi các giá trị riêng của dữ liệu của bạn (ví dụ `"N/A"`, `"-"`, `-999`) là giá trị khuyết thiếu.

Hướng dẫn giả định bạn đã biết dùng `AutoCleaner` cơ bản. Nếu chưa, hãy làm [bài học đầu tiên](../tutorials/first-clean.md) trước.

## Khi nào cần dùng

Dữ liệu thực tế thường mã hóa giá trị thiếu bằng ký hiệu riêng thay vì `None` hoặc `NaN`. Theo mặc định, `AutoCleaner` không nhận ra các ký hiệu này và xem chúng là dữ liệu hợp lệ.

## Cách làm

### 1. Khai báo danh sách giá trị Null bằng `null_values`

```python
import pandas as pd
from pydataclean import AutoCleaner

df = pd.DataFrame({
    "city": ["Hanoi", "N/A", "Hue"],
    "score": [8.5, -999, 7.0],
})

cleaner = AutoCleaner(null_values=["N/A", "-", -999])
clean_df = cleaner.fit_transform(df)
```

Các giá trị trong `null_values` được chuyển thành `NaN` trước khi quá trình điền giá trị diễn ra.

### 2. Áp dụng riêng cho từng cột (tùy chọn)

Khi một ký hiệu chỉ là Null ở một số cột, truyền vào một dict theo tên cột:

```python
cleaner = AutoCleaner(null_values={"city": ["N/A", "-"], "score": [-999]})
```

### 3. Kiểm tra kết quả

```python
print(clean_df.isna().sum())
```

Mọi cột đều phải có giá trị `0`.

## Xử lý các tình huống thường gặp

**Chuỗi rỗng hoặc toàn khoảng trắng**: thêm `""` vào danh sách. Nếu có khoảng trắng thừa, hãy cắt khoảng trắng trước khi làm sạch:

```python
df["city"] = df["city"].str.strip()
```

**Giá trị Null không phân biệt chữ hoa, chữ thường** (`"NA"`, `"na"`, `"Na"`): liệt kê từng dạng trong `null_values`.

**Cột được đọc từ CSV**: có thể truyền thẳng khi đọc tệp để Pandas nhận diện sớm:

```python
df = pd.read_csv("data.csv", na_values=["N/A", "-", "-999"])
```

## Xem thêm

- [AutoCleaner API](../reference/api-autocleaner.md): đặc tả đầy đủ tham số `null_values`.
