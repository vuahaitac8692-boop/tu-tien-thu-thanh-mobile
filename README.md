# Tu Tiên Thủ Thành – Mobile Prototype V1.1

## Chạy trên iPhone/iPad
Không mở `index.html` bằng Quick Look trong ứng dụng Files. Quick Look không phải môi trường trình duyệt web đầy đủ và có thể không chạy JavaScript.

### Cách khuyên dùng: GitHub Pages (HTTPS)
1. Trên GitHub, tạo repository mới, ví dụ `tu-tien-thu-thanh-mobile`.
2. Upload `index.html` lên thư mục gốc (file `concept.png` chỉ là ảnh tham khảo, không bắt buộc).
3. Mở **Settings → Pages**.
4. Ở **Build and deployment**, chọn **Deploy from a branch**.
5. Chọn branch `main`, folder `/ (root)`, rồi Save.
6. Chờ GitHub Pages publish; mở URL HTTPS được GitHub hiển thị bằng Safari.
7. Trong Safari có thể chọn Share → Add to Home Screen để tạo biểu tượng mở game.

### Cách thử nhanh trên máy tính
Mở `index.html` bằng Chrome, Edge hoặc Firefox. Có thể dùng điện thoại truy cập cùng mạng Wi-Fi nếu chạy web server tĩnh trên máy tính, nhưng GitHub Pages dễ hơn vì có HTTPS.

## Điều khiển mobile
- Chạm Q/W/E/R để dùng 4 kỹ năng.
- Chạm các nút dưới màn hình để mở môn phái, kỹ năng, trang bị, cảnh giới và trận pháp.
- Có thể chơi dọc hoặc xoay ngang; ngang được khuyến nghị để có tầm nhìn rộng hơn.
- Tự lưu khi chuyển ứng dụng hoặc đóng trang (nếu trình duyệt cho phép lưu localStorage).

## Giới hạn
- Prototype Canvas 2D giả lập góc nhìn isometric, chưa phải mô hình 3D thật.
- Lưu bằng localStorage của trình duyệt trên thiết bị hiện tại; không đồng bộ giữa các thiết bị và không có tài khoản máy chủ.
- Khi xóa dữ liệu Safari/website, dữ liệu lưu cục bộ có thể mất.
