# Nhật ký làm việc với AI (giữ - sửa - loại bỏ)

Mức AI: AI-2 cho phần B (khối Liên hệ, biểu mẫu, chân trang) và phần C (Nâng cao). Mỗi đoạn mã AI viết mà bạn đưa vào trang là một dòng.
Quyết định chỉ ghi một trong ba chữ: Giữ, Sửa, Loại bỏ. Bằng chứng là thông báo của script, của trình kiểm W3C, hoặc số đo ở một bề rộng cụ thể
(ví dụ "390 px: ô nhập rộng 316 px, cao 47,6 px"). Cần ít nhất 3 dòng, trong đó ít nhất 1 dòng Sửa hoặc Loại bỏ.

| Đoạn mã AI viết | Quyết định | Lý do | Bằng chứng |
|---|---|---|---|
| Cấu trúc HTML đầy đủ cho sáu vùng | Giữ | Bố cục theo thứ tự đầu trang, Hero, kỹ năng, dự án, hành trình, liên hệ và chân trang đúng yêu cầu. | Script kiểm được các phần tử `header`, `main`, `footer`, đúng id mục và cấu trúc lớp. |
| Quy tắc Flexbox cho menu, Hero, kỹ năng và dự án | Giữ | Hướng xếp dọc/ngang và số cột bằng bản giao thiết kế. | Script ước tính đúng 2/3/6 thẻ kỹ năng và 1/2/4 thẻ dự án ở bốn bề rộng. |
| Mã ký hiệu phông, màu và viền trong CSS | Giữ | Mã màu và phông được đối chiếu trực tiếp với bảng giao thiết kế. | Tệp CSS dùng đầy đủ các mã màu yêu cầu và hai họ Google Fonts đã khai báo. |
| Mặc định tên Nhật Tân và địa chỉ nhattan@example.com | Sửa | Đây là nội dung thay thế tạm thời vì người dùng chưa cung cấp thông tin cá nhân cụ thể. | Có thể thay các chuỗi này trong HTML mà không ảnh hưởng bố cục hoặc script. |
| Quy tắc `.project-card { display: flex; flex-direction: column }` | Giữ | Giúp nút "Xem dự án" nằm đáy thẻ ở mọi kích thước. | Thẻ dùng `margin-top: auto` cho liên kết, phù hợp yêu cầu phần nâng cao. |
| Bốn ô nhập và nút gửi trong liên hệ | Giữ | Đúng kiểu dữ liệu, ràng buộc bắt buộc và pattern số điện thoại. | Script kiểm name, minlength, maxlength, required, pattern và button submit. |

## Câu lệnh đã gửi AI

Không có câu lệnh AI riêng được ghi nhận trong phiên làm việc này; trang được bổ sung trực tiếp theo tài liệu bàn giao `thiet_ke.md`.
