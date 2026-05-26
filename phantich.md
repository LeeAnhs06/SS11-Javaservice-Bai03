Phân tích tình huống giỏ hàng

Người A thêm sản phẩm X số lượng 5 vào giỏ. Sau đó người B mua 3 sản phẩm X, làm tồn kho giảm. Khi A cập nhật số lượng X lên 7, các lỗi có thể xảy ra nếu `ShoppingCartService` xử lý không chặt:

- Không kiểm tra lại tồn kho tại thời điểm cập nhật nên cho phép vượt stock.
- Giỏ hàng giữ giá cũ, dẫn đến tính tiền sai khi giá sản phẩm đã thay đổi.
- Sản phẩm đã bị xóa nhưng vẫn còn trong giỏ, thao tác update/remove có thể lỗi hoặc trả kết quả không rõ ràng.
- Số lượng không được kiểm tra dương (> 0) có thể gây dữ liệu giỏ không hợp lệ.
- Dữ liệu giỏ và sản phẩm đồng thời bị thay đổi bởi nhiều người dùng có thể tạo race condition.

Kết luận: mỗi lần thêm, cập nhật, xóa đều phải kiểm tra lại sản phẩm, tồn kho, số lượng hợp lệ và tính lại tổng tiền theo giá hiện hành.

