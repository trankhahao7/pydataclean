# 🚀 PyDataClean: Thư viện làm sạch dữ liệu tự động cho Python

[![CI](https://github.com/trankhahao7/pydataclean/actions/workflows/docs-ci.yml/badge.svg)](https://github.com/trankhahao7/pydataclean/actions/workflows/docs-ci.yml)
![Coverage](https://img.shields.io/badge/coverage-95%25-brightgreen)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue)](LICENSE)
![PyPI Version](https://img.shields.io/badge/pypi-v1.2.0-orange)
![Python](https://img.shields.io/badge/python-3.10%2B-blue)

PyDataClean là thư viện Python siêu nhẹ giúp tự động hóa quá trình xử lý giá trị khuyết thiếu (Missing Values) và chuẩn hóa kiểu dữ liệu cho Pandas DataFrame chỉ với 1 dòng lệnh.

## ⚡ QuickStart (Minimal Working Example - MWE)

```python
from pydataclean import AutoCleaner
import pandas as pd

# 1. Khởi tạo dữ liệu mẫu
df = pd.DataFrame({"name": ["Alice", "Bob", None], "age": [25, None, 30]})

# 2. Xử lý làm sạch tự động trong 1 dòng lệnh
clean_df = AutoCleaner().fit_transform(df)

print(clean_df)
```

## 📦 Cài đặt

Yêu cầu Python 3.10 trở lên.

```bash
pip install pydataclean
```

## 📚 Tài liệu chi tiết

Đọc tài liệu đầy đủ (Tutorials, How-To Guides, Reference, Explanation) tại: <https://trankhahao7.github.io/pydataclean/>

## 🤝 Đóng góp

Mọi đóng góp đều được hoan nghênh. Vui lòng đọc [CONTRIBUTING.md](CONTRIBUTING.md) trước khi gửi Pull Request. Để báo cáo lỗ hổng bảo mật, xem [SECURITY.md](SECURITY.md).

## 📜 Giấy phép

Dự án được phát hành theo giấy phép [MIT License](LICENSE).
