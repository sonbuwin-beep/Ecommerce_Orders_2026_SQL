# E-commerce Orders Analysis

Phân tích dữ liệu đơn hàng thương mại điện tử bằng SQL Server và Python. Notebook làm việc với bảng có 30.000 đơn hàng, 8.683 khách hàng và 2.500 sản phẩm.

## Phạm vi

- Dùng T-SQL để xem cấu trúc dữ liệu và kiểm tra NULL, mã đơn trùng, cùng một số điều kiện logic.
- Phân tích doanh thu, lợi nhuận, xu hướng theo thời gian, nhóm khách hàng và CLV.
- So sánh các chỉ số theo mức giảm giá, phương thức thanh toán và vận chuyển để tìm mối liên hệ với kết quả kinh doanh; đây là phân tích mô tả, không khẳng định quan hệ nhân quả.
- Kết nối SQL Server với Python qua SQLAlchemy; dùng Pandas nhận kết quả và Matplotlib trình bày biểu đồ.

Notebook hiện ghi nhận không có NULL ở 10 trường được kiểm tra và không có mã đơn hàng trùng. Một số quy tắc dữ liệu, như thang điểm đánh giá, cần xác nhận với định nghĩa nguồn trước khi coi là lỗi. Quy trình chủ yếu kiểm tra và phân tích; không tự động sửa dữ liệu trong database.

## Chạy

1. Cài SQL Server ODBC Driver 17 cùng `pyodbc`, `sqlalchemy`, `pandas` và `matplotlib`.
2. Cấu hình `DB_USER`, `DB_PASSWORD`, `DB_HOST`, `DB_NAME` (và tùy chọn `DB_PORT`) trong môi trường chạy. Nếu chưa cấu hình, notebook sẽ hỏi; mật khẩu được nhập ẩn.
3. Mở `Ecommerce_Orders_2026_SQL.ipynb` trong Jupyter và chạy cell theo thứ tự.

Database không nằm trong repository. Kết quả phụ thuộc vào dữ liệu trên SQL Server và cần chạy lại để cập nhật, đặc biệt với các phân tích phương thức vận chuyển chưa lưu kết quả trong notebook.
