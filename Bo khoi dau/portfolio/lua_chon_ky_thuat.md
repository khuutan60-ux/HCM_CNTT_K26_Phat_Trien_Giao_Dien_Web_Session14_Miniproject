# Lựa chọn kỹ thuật và lý do

Mức AI: AI-0 (tự viết, không nhờ AI viết hộ). Viết ít nhất 3 mục, mỗi mục một tiêu đề cấp hai `##`, từ 25 từ trở lên, có phần "Lý do".
Mỗi mục trả lời: bạn chọn cách nào, có cách nào khác, vì sao chọn cách này, kiểm bằng gì (số đo ở một bề rộng cụ thể).
Xóa các dòng hướng dẫn trong dấu chú thích khi viết xong.

## 1. Cách dựng lưới dự án (1, 2, 4 thẻ mỗi dòng)

Lựa chọn: Mình dùng Flexbox với `flex: 1 1` và kích thước cơ sở tính theo phần trăm trừ khoảng trống `gap`. Ở điện thoại thẻ có cơ sở `100%`, từ 768 px là `(100% - 24px) / 2`, còn từ 1024 px là `(100% - 72px) / 4`. Hệ số giãn bằng 1 giúp các thẻ cùng hàng rộng bằng nhau và lấp kín hàng.

Lý do: Cách này giữ đúng số thẻ ở từng điểm ngắt và tự chia lại theo `.container` thay vì đặt `width` cố định. Mình đã cân nhắc dùng `width: 25%`, nhưng cách đó không trừ `gap` nên dễ làm thẻ dư hàng. Khi kiểm ở 390, 768, 1024 và 1280 px, script cho thấy kết quả dự án lần lượt là 1, 2, 4 và 4 thẻ mỗi dòng.

## 2. Cách đặt điểm ngắt và thứ tự viết

Lựa chọn: Mình viết quy tắc gốc cho bố cục điện thoại, sau đó đặt đúng hai `@media (min-width: 768px)` và `@media (min-width: 1024px)`. Khối 768 px thay container, Hero, số cột kỹ năng/dự án và chân trang; khối 1024 px thay ảnh Hero, số cột lưới, hành trình và Liên hệ.

Lý do: Viết ưu tiên điện thoại trước giúp trang hoạt động từ khung nhỏ và chỉ thêm thay đổi khi không gian rộng hơn. Hai điểm ngắt đúng với yêu cầu bản vẽ, không phụ thuộc tên thiết bị cụ thể. Mình đã kiểm toàn trang ở 390, 768, 1024 và 1280 px bằng script của bài.

## 3. Cách căn giữa vùng nội dung và giữ trang không cuộn ngang

Lựa chọn: Mình dùng `.container` với `max-width: 1152px`, `margin: 0 auto`, đệm 16 px ở điện thoại và 32 px từ 768 px. Quy tắc `* { box-sizing: border-box }` áp dụng đệm vào tổng bề rộng; `img { max-width: 100%; height: auto }` không để ảnh tràn khung.

Lý do: Container vừa giới hạn nội dung ở màn hình lớn, vừa giữ lề an toàn ở màn hình nhỏ. Khi kéo thử từ 320 px tới 1400 px, không nên xuất hiện thanh cuộn ngang vì phần tử được đo theo phần trăm hoặc chiều rộng 100%, còn vùng nội dung ở 1280 px không vượt tối đa 1152 px.
