# Phân tích đơn hàng thương mại điện tử

Notebook dùng SQL Server để kiểm tra chất lượng dữ liệu, phân tích đơn hàng và phân khúc khách hàng. Database không nằm trong repository; cần có quyền truy cập trước khi chạy.

## Cấu hình kết nối

Notebook đọc các biến môi trường `DB_USER`, `DB_PASSWORD`, `DB_HOST` và `DB_NAME`. Nếu chưa đặt, notebook sẽ hỏi khi chạy; mật khẩu được nhập ẩn. `DB_PORT` mặc định là `1433`.

`.env.example` liệt kê các biến cần thiết. Notebook không tự đọc file `.env`; hãy đặt các biến trong môi trường chạy hoặc nhập khi được hỏi. Không lưu thông tin đăng nhập trong notebook.

## Chạy

1. Cài Python, SQL Server ODBC Driver 17 và `pyodbc`, `sqlalchemy`, `pandas`, `matplotlib`.
2. Mở `Ecommerce_Orders_2026_SQL.ipynb` trong Jupyter.
3. Chạy cell theo thứ tự và kiểm tra kết nối tới database trước khi chạy các truy vấn.

Các kết quả trong notebook phụ thuộc vào dữ liệu hiện có trên SQL Server, nên cần chạy lại để cập nhật.
