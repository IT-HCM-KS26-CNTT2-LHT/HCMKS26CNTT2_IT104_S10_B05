# Phiếu kết quả kiểm

Họ tên: Lê Hoàng Thái
Lớp: KS26CNTT2
Trình duyệt và phiên bản (chrome://version hoặc edge://version): ...

| Việc kiểm | Kết quả bạn thấy |
|---|---|
| `python kiem_tra.py 5` (số mục đạt) | 81/81 mục đạt (Phần cấu trúc đã đạt) |
| Trình kiểm W3C, tệp `index.html` (số lỗi, số cảnh báo) | [Chưa chạy — tải `starter/index.html` lên validator.w3.org/nu và điền số thực tế] |
| Trình kiểm CSS của W3C, tệp `css/style.css` (số lỗi) | [Chưa chạy — tải `starter/css/style.css` lên jigsaw.w3.org/css-validator và điền số thực tế] |
| 390 px: số thẻ sản phẩm mỗi dòng; số cột chân trang mỗi dòng; có phải cuộn ngang không | 1 thẻ sản phẩm mỗi dòng (8 dòng); 2 cột chân trang mỗi dòng (2 dòng); không phải cuộn ngang (tính từ CSS, cần mở DevTools xác nhận) |
| 390 px: bề rộng một cột chân trang (ngăn Computed, mục width) | 159 px (tính từ CSS: `(390 - 24×2 - 24) / 2 = 159 px`, cần đối chiếu ngăn Computed trong DevTools) |
| Độ ưu tiên (a): `.footer-col h2` viết ở đầu tệp thì tiêu đề cột màu gì, vì sao | Vẫn màu trắng (`#ffffff`). Vì độ ưu tiên được xét trước thứ tự viết trong tệp: bộ chọn `.footer-col h2` có 1 lớp, 1 thẻ (`0, 1, 1`), thắng bộ chọn `h2` trong quy tắc `h1, h2, h3` chỉ có 0 lớp, 1 thẻ (`0, 0, 1`). |
| Độ ưu tiên (b): thay bằng `h2` viết ở đầu tệp thì tiêu đề cột màu gì, vì sao | Đổi sang màu xanh mưa (`#1f5f8b`). Vì lúc này cả hai bộ chọn đều là `h2` nên cùng độ ưu tiên 0 lớp, 1 thẻ (`0, 0, 1`) (hòa nhau); khi hòa, quy tắc đứng sau trong tệp CSS thắng nên quy tắc `h1, h2, h3` phía sau ghi đè lại. |
