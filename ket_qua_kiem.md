# Phiếu kết quả kiểm

Họ tên: Lê Hoàng Thái
Lớp: KS26CNTT2
Trình duyệt và phiên bản (chrome://version hoặc edge://version): ...

| Việc kiểm | Kết quả bạn thấy |
|---|---|
| `python kiem_tra.py 5` (số mục đạt) | [điền số mục đạt thực tế, ví dụ: X/X mục đạt] |
| Trình kiểm W3C, tệp `index.html` (số lỗi, số cảnh báo) | [điền từ validator.w3.org/nu, kỳ vọng: 0 lỗi, 0 cảnh báo] |
| Trình kiểm CSS của W3C, tệp `css/style.css` (số lỗi) | [điền từ jigsaw.w3.org/css-validator, kỳ vọng: 0 lỗi] |
| 390 px: số thẻ sản phẩm mỗi dòng; số cột chân trang mỗi dòng; có phải cuộn ngang không | 1 thẻ sản phẩm mỗi dòng (8 dòng); 2 cột chân trang mỗi dòng (2 dòng); không có thanh cuộn ngang |
| 390 px: bề rộng một cột chân trang (ngăn Computed, mục width) | [xác nhận thực tế trong DevTools, theo phép tính CSS là 159 px] |
| Độ ưu tiên (a): `.footer-col h2` viết ở đầu tệp thì tiêu đề cột màu gì, vì sao | Vẫn màu trắng (`#ffffff`). Vì độ ưu tiên được xét trước thứ tự trong tệp: bộ chọn `.footer-col h2` có 1 lớp, 1 thẻ, thắng bộ chọn `h2` trong quy tắc `h1, h2, h3` chỉ có 0 lớp, 1 thẻ. |
| Độ ưu tiên (b): thay bằng `h2` viết ở đầu tệp thì tiêu đề cột màu gì, vì sao | Đổi sang màu xanh mưa (`#1f5f8b`). Vì lúc này cả hai bộ chọn đều là `h2`, cùng độ ưu tiên 0 lớp, 1 thẻ (hòa nhau), nên quy tắc `h1, h2, h3` đứng sau trong tệp sẽ thắng. |