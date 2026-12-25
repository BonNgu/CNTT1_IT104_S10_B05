# Phiếu kết quả kiểm

Họ tên: Dương Ngọc Hoàn
Lớp: CNTT1
Trình duyệt và phiên bản (chrome://version hoặc edge://version): Chrome 159.0.8154.113

| Việc kiểm | Kết quả bạn thấy |
|---|---|
| `python kiem_tra.py 5` (số mục đạt) | Chưa chạy được (máy chưa cài Python); đã đối chiếu thủ công các quy tắc HTML/CSS theo `kiem_tra.py` và `thiet_ke.md` |
| Trình kiểm W3C, tệp `index.html` (số lỗi, số cảnh báo) | Chưa kiểm trực tuyến được (`validator.w3.org` trả về 403 CloudFront khi kiểm) |
| Trình kiểm CSS của W3C, tệp `css/style.css` (số lỗi) | Chưa kiểm trực tuyến được (`jigsaw.w3.org` đang chuyển hướng về trang thông báo sự cố `W3C Status`) |
| 390 px: số thẻ sản phẩm mỗi dòng; số cột chân trang mỗi dòng; có phải cuộn ngang không | 1 thẻ sản phẩm mỗi dòng (8 dòng, mỗi thẻ rộng 342 px); 2 cột chân trang mỗi dòng (2 dòng); không có thanh cuộn ngang (`scrollWidth: 390`, `clientWidth: 390`, đo bằng Chrome headless ẩn thanh cuộn giống chế độ thiết bị) |
| 390 px: bề rộng một cột chân trang (ngăn Computed, mục width) | 159px |
| Độ ưu tiên (a): `.footer-col h2` viết ở đầu tệp thì tiêu đề cột màu gì, vì sao | Màu trắng (`#ffffff`, `rgb(255, 255, 255)`). Bộ chọn `.footer-col h2` có 1 lớp, 1 thẻ (độ ưu tiên `(0, 1, 1)`), cao hơn bộ chọn `h2` trong quy tắc `h1, h2, h3` có 0 lớp, 1 thẻ (`(0, 0, 1)`), nên luôn thắng dù nằm trước trong tệp CSS |
| Độ ưu tiên (b): thay bằng `h2` viết ở đầu tệp thì tiêu đề cột màu gì, vì sao | Màu xanh mưa (`#1f5f8b`, `rgb(31, 95, 139)`). Bộ chọn `h2` có 0 lớp, 1 thẻ (`(0, 0, 1)`), bằng độ ưu tiên với `h2` trong quy tắc `h1, h2, h3` (`(0, 0, 1)`). Khi bằng nhau, quy tắc viết sau thắng nên `h1, h2, h3` ở phía dưới đè lên |
