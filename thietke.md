# Thiết kế trang tin rao — Bài N2

## 1. Cấu trúc nội dung theo luồng đọc (390 px và 1280 px)
1. **Tiêu đề chính (`<h1>`):** `Bán xe đạp cũ` — tiêu đề lớn nhất của trang, mỗi trang chỉ có một `<h1>`.
2. **Hình ảnh sản phẩm (`<img>`):** Đặt ngay dưới tên tin, `width="320"`, `height="240"`, có `alt` mô tả xe, hiển thị ở giữa/đầu luồng mà không gây tràn ngang ở `390 px`.
3. **Thông tin mã tin (`<p>`):** Hiển thị nhãn và mã `<b>XD-07</b>` nổi bật vừa đủ.
4. **Mô tả xe (`<p>`):** Đoạn mô tả tình trạng xe giữ nguyên câu chữ theo yêu cầu.
5. **Giá bán & lưu ý thanh toán (`<p>`):** Thông tin giá kèm `<strong>Chỉ nhận tiền mặt</strong>` để người xem dễ nhận biết.
6. **Lời nhận xét (`<p>` + `<blockquote>`):** Đoạn dẫn giới thiệu người mua trước, ngay bên dưới là `<blockquote>` chứa nguyên văn câu nhận xét.
7. **Điểm hẹn & liên kết (`<p>`):** Đoạn thông tin điểm hẹn kết thúc bằng liên kết `Xem bản đồ điểm hẹn` mở tab mới (`target="_blank" rel="noopener"`).
8. **Liên kết điều hướng tiếp theo (`<p>`):** Đoạn riêng chứa liên kết `Xem các tin khác của góc đồ cũ` mở ngay tab hiện tại.

## 2. Nguyên tắc trình bày
- Dựa hoàn toàn vào luồng khối mặc định (block/inline) của HTML thuần, không dùng CSS hay bảng bố cục để các vùng tự xếp dọc gọn gàng trên cả màn hình hẹp `390 px` và màn hình rộng `1280 px`.