# Nhật ký làm bài — Bài N2

- **Giải nén & kiểm tra tệp đầu vào:** Mở thư mục bài `N2` và `starter`, kiểm tra `index.html` cùng thư mục `images/xe-dap.png` (ảnh gốc `400 x 300` px).
- **Soạn cấu trúc HTML:** Viết khung tài liệu chuẩn (`<!DOCTYPE html>`, `<html lang="vi">`, `<meta charset="UTF-8">`, `viewport`, `<title>...</title>`) chỉ dùng kiểu hiển thị mặc định của trình duyệt.
- **Khắc phục lỗi gặp phải:**
  - Sửa `lang="en"` sang `lang="vi"`, bỏ ký tự `<` `>` dư ở `width=device-width`, và chỉnh lại `<title>` cho đúng với tên trên tab của ảnh mẫu.
  - Sửa lỗi đường dẫn ảnh khi mở nhầm file `index.html` ở thư mục khác; đảm bảo trỏ đúng `images/xe-dap.png` kèm `alt`, `width="320"`, `height="240"`.
  - Phân tách thẻ `<b>` cho `XD-07` và `<strong>` cho `Chỉ nhận tiền mặt`, đồng thời căn chỉnh thụt lề 2 khoảng trắng.
- **Tự kiểm:**
  - Chạy `python kiem_tra.py` trong thư mục `N2` -> [ghi kết quả Đạt/Chưa đạt].
  - Kiểm tra file `index.html` trên trình kiểm W3C (`https://validator.w3.org/nu/`) -> [ghi kết quả không lỗi/không cảnh báo].
  - Kiểm tra giao diện trên trình duyệt (F12) ở bề rộng `390 px` và bấm thử hai liên kết -> [ghi nhận xét hiển thị, không cuộn ngang].