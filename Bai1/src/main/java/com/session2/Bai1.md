Phần 1
Các ứng dụng client không thể phân tích cú pháp dữ liệu nhận được từ Web Service 
'getHotProducts' của bạn, mặc dù bạn đã thêm các sản phẩm vào danh sách vì
-products là một List<Product>.
-Khi gọi toString(), Java sẽ chuyển danh sách thành chuỗi văn bản thông thường.
-Chuỗi này không phải JSON hợp lệ.

