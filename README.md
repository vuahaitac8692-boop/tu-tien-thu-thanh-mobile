# Tu Tiên Thủ Thành – Mobile Prototype V1.2

Bản thử nghiệm HTML5 dành cho Safari iPhone/iPad và Chrome Android.

## Chạy thử

- Mở `index.html` bằng trình duyệt web.
- Trên iPhone, không mở bằng Quick Look của ứng dụng Files. Hãy triển khai lên HTTPS (ví dụ GitHub Pages) rồi mở URL bằng Safari.
- Xoay ngang điện thoại để có không gian chiến đấu tốt hơn.

## Cập nhật V1.2

1. **Thanh kỹ năng ổn định trên mobile:** không dựng lại nút kỹ năng ở mỗi khung hình; tránh tình trạng nút bị thay thế liên tục khiến thao tác chạm khó nhận.
2. **Kỹ năng Q/W/E/R có hiệu lực gameplay:** gây sát thương đơn mục tiêu/AOE/tuyệt kỹ, buff sát thương, tạo khiên, hồi máu hoặc khống chế tùy loại kỹ năng.
3. **Đấu trực tiếp đến khi một bên bị hạ:** quái tiến đến vị trí giao chiến rồi tấn công nhân vật; nhân vật tự động đánh theo tầm đánh. Quái hết HP bị loại khỏi trận; hết toàn bộ quái của wave thì chuyển wave. Nhân vật hết HP thì kết thúc trận và hiện bảng kết quả.
4. **Phân biệt tầm đánh và sức chống chịu:** Võ Đang, Nga My, Thiên Long, Tiêu Dao là đánh xa, có phòng thủ/HP thấp hơn. Minh Giáo, Thiên Sơn, Cái Bang, Thiếu Lâm là cận chiến với khả năng chống chịu cao hơn (Thiên Sơn thiên về tốc độ và chí mạng).
5. **Thêm Tiêu Dao** theo yêu cầu bổ sung, nâng danh sách thử nghiệm từ 7 lên 8 môn phái.
6. **Phân phối điểm khi lên cấp:** mỗi cấp nhận 3 điểm thuộc tính. Khi lên cấp, trận tạm dừng và mở bảng phân phối STR/AGI/INT/VIT; phải phân phối hết điểm rồi mới tiếp tục.
7. Hiển thị thanh HP nhân vật và số điểm thuộc tính còn lại.

## Thuộc tính

- **Sức mạnh (STR):** tăng sát thương cận chiến.
- **Nhanh nhẹn (AGI):** tăng tốc độ đánh và né tránh.
- **Trí lực (INT):** tăng sát thương kỹ năng, đặc biệt hữu ích với môn phái đánh xa.
- **Thể chất (VIT):** tăng HP tối đa và khả năng chống chịu.

## Điều khiển

- Chạm các nút Q/W/E/R để dùng kỹ năng.
- Các kỹ năng đang hồi chiêu sẽ hiển thị số giây còn lại.
- Mở nút **Phân phối điểm** để xem và sử dụng điểm thuộc tính.

## Lưu dữ liệu

Prototype lưu tiến trình trong `localStorage` của trình duyệt hiện tại. Đây chưa phải tài khoản máy chủ; dữ liệu Safari và Chrome không tự đồng bộ với nhau.
