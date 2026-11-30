# Changelog

Tất cả các thay đổi đáng chú ý của dự án này sẽ được ghi nhận tại đây.

Định dạng dựa trên [Keep a Changelog](https://keepachangelog.com/vi/1.0.0/),
và dự án tuân theo [Semantic Versioning](https://semver.org/lang/vi/).

## [Unreleased]

### Added

- Thêm tính năng tự động phát hiện Outliers bằng thuật toán IQR (#42).

## [1.2.0] - 2026-11-28

### Added

- Bổ sung module AutoCleaner hỗ trợ Pandas 2.0.

### Fixed

- Sửa lỗi Memory Leak khi xử lý tệp CSV > 1GB (#38).

### Security

- Cập nhật thư viện phụ thuộc numpy lên 1.26.4 phòng tránh lỗi tràn bộ nhớ đệm.

[Unreleased]: https://github.com/trankhahao7/pydataclean/compare/v1.2.0...HEAD
[1.2.0]: https://github.com/trankhahao7/pydataclean/releases/tag/v1.2.0
