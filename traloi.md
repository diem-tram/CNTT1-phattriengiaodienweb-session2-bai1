# Trả lời câu hỏi — Bài N2

## 1. Phân biệt cách đánh dấu mã tin `XD-07` và cụm `Chỉ nhận tiền mặt`
- **Mã tin (`XD-07`):** Chỉ làm nổi bật mã định danh để dễ nhìn, không mang ý nghĩa cảnh báo hay quan trọng hơn nội dung xung quanh nên dùng thẻ `<b>XD-07</b>` (không bao cả chữ `Mã tin`).
- **Cụm `Chỉ nhận tiền mặt`:** Là điều kiện/lưu ý quan trọng người mua cần chú ý để không bỏ lỡ nên dùng thẻ `<strong>Chỉ nhận tiền mặt</strong>`.

## 2. Xử lý hình ảnh xe đạp
- Đặt ngay dưới tiêu đề `<h1>Bán xe đạp cũ</h1>` theo đúng thứ tự trên trang.
- Kích thước gốc là `400 x 300` px (tỉ lệ `4:3`), đặt `width="320"` và `height="240"` giữ nguyên tỉ lệ `4:3` nên ảnh hiển thị sắc nét, không bị méo hình và vừa khung màn hình `390 px`.
- Có thuộc tính `alt` mô tả nội dung ảnh để hỗ trợ truy cập và khi ảnh không tải được.

## 3. Cách mở hai liên kết ở cuối trang
- **"Xem bản đồ điểm hẹn"** (`https://example.com/ban-do/ky-tuc-xa-khu-b`): mở ở tab mới bằng `target="_blank"` kèm `rel="noopener"` theo quy ước bảo mật của môn.
- **"Xem các tin khác của góc đồ cũ"** (`https://example.com/goc-do-cu`): không dùng `target="_blank"` để mở trực tiếp ngay trong tab hiện tại, nằm riêng một đoạn `<p>`.

## 4. Tuân thủ quy định Session 01
- Không dùng CSS (kể cả thuộc tính `style`), không JavaScript, không thẻ bố cục ngữ nghĩa hay thẻ trình bày lỗi thời.
- Thụt lề 2 khoảng trắng, tên thẻ và thuộc tính viết thường, giá trị thuộc tính trong ngoặc kép, lưu UTF-8, và đối chiếu câu chữ/tiêu đề tab theo mẫu.