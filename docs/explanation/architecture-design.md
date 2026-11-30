# Kiến trúc và lựa chọn thuật toán

Trang này giải thích *vì sao* PyDataClean được thiết kế như hiện tại: những lựa chọn đã được cân nhắc, các đánh đổi và giới hạn. Đây không phải hướng dẫn thao tác. Nếu bạn cần các bước thực hiện, hãy xem [Tutorials](../tutorials/first-clean.md) và [How-To Guides](../how-to/handle-custom-null.md).

## Bài toán thư viện giải quyết

Việc làm sạch giá trị thiếu thường được viết lại thủ công trong từng dự án: kiểm tra từng cột, chọn cách điền, xử lý ngoại lệ. Mã này hay lặp lại, dễ sai và thiếu nhất quán giữa các thành viên trong nhóm. PyDataClean gom các quyết định thường gặp vào một giao diện duy nhất với mặc định hợp lý.

## Vì sao điền bằng trung vị thay vì trung bình

Mặc định cho cột số là trung vị (median). Lý do chính là tính bền vững trước giá trị ngoại lai (outliers).

Hãy xét cột thu nhập `[10, 12, 11, 13, 500]`. Trung bình là 109,2, bị kéo lệch mạnh bởi giá trị 500. Trung vị là 12, vẫn phản ánh phần lớn dữ liệu. Nếu điền ô thiếu bằng 109,2, ta tạo ra giá trị không giống bất kỳ quan sát thật nào.

Đánh đổi: trung vị bỏ qua thông tin về độ lớn của các giá trị cực đoan. Với dữ liệu phân phối chuẩn, sạch và không có ngoại lai, trung bình và trung vị cho kết quả gần như tương đương, nên thư viện vẫn cho phép chọn `"mean"` khi người dùng muốn.

## Vì sao dùng giao diện `fit` / `transform`

`AutoCleaner` tách việc *học* giá trị điền khỏi việc *áp dụng* chúng, theo quy ước quen thuộc của hệ sinh thái Python khoa học dữ liệu.

Lợi ích quan trọng nhất là tránh **rò rỉ dữ liệu (data leakage)**. Khi xây mô hình học máy, giá trị điền phải được học chỉ từ tập huấn luyện, rồi áp dụng nguyên xi lên tập kiểm thử. Nếu tính trung vị trên toàn bộ dữ liệu, thông tin từ tập kiểm thử rò rỉ vào quá trình huấn luyện và làm kết quả đánh giá lạc quan giả tạo.

Đánh đổi: giao diện hai bước phức tạp hơn một hàm đơn lẻ. Phương thức `fit_transform` ra đời để giữ trải nghiệm một dòng lệnh cho trường hợp đơn giản.

## Vì sao không sửa dữ liệu đầu vào

Mặc định `copy=True` nghĩa là `AutoCleaner` luôn trả về DataFrame mới. Điều này tránh tác dụng phụ bất ngờ: người dùng giữ nguyên bản gốc để đối chiếu hoặc chạy lại với cấu hình khác. Cái giá là chi phí bộ nhớ gấp đôi tạm thời, nên với tệp rất lớn người dùng có thể đặt `copy=False`.

## Vì sao điền chuỗi `unknown` cho cột chữ

Với dữ liệu phân loại, không tồn tại khái niệm "trung vị" hợp lý. Có hai phương án phổ biến:

- **Điền giá trị phổ biến nhất (mode)**: giữ phân phối quen thuộc nhưng có thể che giấu việc dữ liệu bị thiếu, và không xác định được khi có nhiều giá trị đồng hạng.
- **Điền nhãn riêng như `unknown`**: giữ nguyên thông tin rằng ô này từng thiếu, để mô hình hoặc người phân tích xử lý tiếp.

Thư viện chọn phương án thứ hai làm mặc định vì nó minh bạch hơn và không đưa ra giả định thống kê khó kiểm chứng. Người dùng vẫn đổi được qua `categorical_fill_value`.

## Giới hạn đã biết

- Điền một giá trị cố định (trung vị, chuỗi) làm giảm phương sai thực của dữ liệu. Các phương pháp như điền nhiều lần (multiple imputation) cho kết quả thống kê tốt hơn nhưng nặng và khó dùng hơn, nằm ngoài mục tiêu "siêu nhẹ" của thư viện.
- Mỗi cột được xử lý độc lập, nên thư viện không khai thác mối tương quan giữa các cột.
- Việc phát hiện ngoại lai bằng thuật toán IQR đang được phát triển và được ghi nhận trong mục `[Unreleased]` của `CHANGELOG.md`.

## Đọc thêm

- [AutoCleaner API](../reference/api-autocleaner.md): đặc tả chính xác của các tham số được nhắc đến ở trên.
