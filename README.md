# Đặc Tả Mục Tiêu, Checklist 3 Trụ Cột & Phân Loại MoSCoW (v1.0)

> Tài liệu này được tổng hợp và chuẩn hóa từ **Đề cương dự án Website Thương mại điện tử sản phẩm công nghệ** (Flutter Web + PHP + MySQL/phpMyAdmin), nhằm định hình rõ phạm vi sản phẩm phiên bản **v1.0** trước khi triển khai lập trình.

---

## 1. Mục Tiêu Cốt Lõi (Core Objectives)

Dự án hướng tới việc xây dựng một **nền tảng thương mại điện tử (Web) chuyên cung cấp các sản phẩm công nghệ** (điện thoại thông minh, máy tính, thiết bị gia dụng thông minh và phụ kiện đi kèm) với 4 mục tiêu trọng tâm trích xuất từ đề cương:

1. **Giao diện chuyên nghiệp & đa nền tảng (Responsive Web):**
   - Thiết kế trực quan, hiện đại, thân thiện với người dùng, hiển thị tốt trên nhiều kích thước màn hình (Desktop/Tablet/Mobile) và các trình duyệt phổ biến.
2. **Trải nghiệm mua sắm trọn vẹn & an toàn:**
   - Cho phép người dùng tìm kiếm, duyệt danh mục, xem chi tiết (hình ảnh, mô tả, thông số kỹ thuật, đánh giá), quản lý giỏ hàng, thanh toán và quản lý tài khoản/đơn hàng cá nhân.
3. **Hệ thống quản trị sản phẩm & đơn hàng hiệu quả:**
   - Quản lý toàn diện thông tin sản phẩm, danh mục, giá cả, số lượng tồn kho và vòng đời đơn hàng trên nền tảng cơ sở dữ liệu tập trung.
4. **Kênh tương tác & hỗ trợ khách hàng:**
   - Tích hợp các kênh liên hệ/hỗ trợ (chat trực tuyến, email, điện thoại) và đánh giá sản phẩm để tăng độ tin cậy và tương tác.

---

## 2. Checklist 3 Trụ Cột Kỹ Thuật (Tech – API – UI)

### Trụ cột 1: Công Nghệ & Cơ Sở Dữ Liệu (Technology & Database)
- [ ] **Frontend Framework:** Flutter Web (ngôn ngữ Dart), cấu hình build web (`flutter build web`) và routing (ví dụ: `go_router` hoặc Navigator 2.0).
- [ ] **Quản lý trạng thái (State Management):** Chọn giải pháp thống nhất cho giỏ hàng, phiên đăng nhập và dữ liệu sản phẩm (Provider / Riverpod / Bloc).
- [ ] **Backend Runtime:** PHP (khuyến nghị PHP 8.x, tổ chức theo cấu trúc RESTful API rõ ràng, hỗ trợ JSON & CORS cho Flutter Web).
- [ ] **Cơ sở dữ liệu (MySQL / phpMyAdmin):** Thiết kế lược đồ chuẩn hóa gồm các bảng cốt lõi:
  - `users` (tài khoản, vai trò `customer`/`admin`, thông tin liên hệ)
  - `categories` (danh mục thiết bị công nghệ)
  - `products` (tên, giá, tồn kho, mô tả, thông số kỹ thuật JSON/text, ảnh)
  - `reviews` (đánh giá & số sao theo sản phẩm/người dùng)
  - `orders` & `order_items` (đơn hàng, trạng thái, chi tiết sản phẩm mua)
  - `carts` / `cart_items` (nếu đồng bộ giỏ hàng phía server)
- [ ] **Bảo mật & Triển khai (Security & Deployment):**
  - Mã hóa mật khẩu (`password_hash` / `password_verify`), xác thực phiên/token (JWT hoặc PHP Session Token).
  - Chống SQL Injection bằng Prepared Statements (PDO / MySQLi).
  - Triển khai website hoàn chỉnh lên hosting/server có thể truy cập công khai.

### Trụ cột 2: Hạ Tầng API (Backend REST API Infrastructure)
- [ ] **Cấu hình chung:** Chuẩn hóa JSON response (`status`, `message`, `data`), cấu hình CORS headers (`Access-Control-Allow-Origin`, `Methods`, `Headers`) cho Flutter Web.
- [ ] **Nhóm Auth & User:**
  - `POST /api/auth/register` — Đăng ký tài khoản mới
  - `POST /api/auth/login` — Đăng nhập & cấp token/session
  - `GET /api/user/profile` & `PUT /api/user/profile` — Xem & cập nhật thông tin người dùng
- [ ] **Nhóm Sản phẩm & Danh mục (Catalog):**
  - `GET /api/categories` — Lấy danh sách danh mục
  - `GET /api/products` — Lấy danh sách sản phẩm (hỗ trợ phân trang, lọc theo danh mục, tìm kiếm từ khóa)
  - `GET /api/products/{id}` — Lấy chi tiết sản phẩm (ảnh, mô tả, thông số kỹ thuật, tồn kho)
  - `POST /api/products` | `PUT /api/products/{id}` | `DELETE /api/products/{id}` — CRUD sản phẩm (Admin)
- [ ] **Nhóm Đánh giá (Reviews):**
  - `GET /api/products/{id}/reviews` — Lấy danh sách đánh giá sản phẩm
  - `POST /api/products/{id}/reviews` — Gửi đánh giá mới (yêu cầu đăng nhập)
- [ ] **Nhóm Giỏ hàng & Đơn hàng (Cart & Orders):**
  - `GET /api/cart` | `POST /api/cart` | `PUT /api/cart/{itemId}` | `DELETE /api/cart/{itemId}` — Quản lý giỏ hàng (hoặc đồng bộ với local storage)
  - `POST /api/orders` — Tạo đơn hàng (kiểm tra & trừ tồn kho an toàn)
  - `GET /api/orders` — Lịch sử đơn hàng của người dùng / danh sách đơn hàng (Admin)
  - `PUT /api/orders/{id}/status` — Cập nhật trạng thái đơn hàng (Admin)
- [ ] **Nhóm Hỗ trợ khách hàng:**
  - `POST /api/support/contact` — Gửi yêu cầu hỗ trợ / liên hệ (hoặc endpoint cho chat trực tuyến)

### Trụ cột 3: Giao Diện Người Dùng (UI/UX - Flutter Web)
- [ ] **Hệ thống thiết kế & Responsive:**
  - Bộ màu, typography, button/input thống nhất; layout tự co giãn cho Desktop, Tablet, Mobile.
- [ ] **Trang chủ & Khám phá (Home & Catalog):**
  - Header/Navbar (Logo, thanh tìm kiếm, danh mục, giỏ hàng với badge số lượng, nút Đăng nhập/Tài khoản).
  - Banner nổi bật, danh mục sản phẩm công nghệ, lưới sản phẩm nổi bật/mới nhất.
  - Trang tìm kiếm & lọc sản phẩm theo danh mục/từ khóa.
- [ ] **Trang Chi tiết sản phẩm (Product Detail):**
  - Gallery hình ảnh, giá, tình trạng tồn kho, mô tả, bảng thông số kỹ thuật, nút "Thêm vào giỏ hàng", khu vực xem & gửi đánh giá.
- [ ] **Luồng Giỏ hàng & Thanh toán (Cart & Checkout):**
  - Xem danh sách sản phẩm trong giỏ, tăng/giảm số lượng, xóa sản phẩm, tính tổng tiền.
  - Form thông tin giao hàng, phương thức thanh toán và xác nhận đặt hàng.
- [ ] **Tài khoản & Lịch sử đơn hàng (Account):**
  - Màn hình Đăng nhập / Đăng ký, chỉnh sửa hồ sơ, xem danh sách và trạng thái đơn hàng đã đặt.
- [ ] **Kênh hỗ trợ & Quản trị (Support & Admin UI):**
  - Nút/widget hỗ trợ nhanh (Email, Hotline, hoặc hộp thoại Chat trực tuyến) và Footer thông tin liên hệ.
  - Giao diện Admin cơ bản để thêm/sửa/xóa sản phẩm, quản lý tồn kho và duyệt đơn hàng.

---

## 3. Chốt Phạm Vi MoSCoW Cho Phiên Bản v1.0

| Nhóm MoSCoW | Ý nghĩa | Các hạng mục thuộc phiên bản v1.0 |
| :--- | :--- | :--- |
| **M — Must Have** *(Bắt buộc phải có để chạy v1.0)* | Không có tính năng này thì hệ thống chưa thể vận hành như một trang TMĐT hoàn chỉnh. | • Đăng ký, đăng nhập & quản lý thông tin tài khoản người dùng.<br>• Hiển thị danh sách sản phẩm, phân loại theo danh mục & tìm kiếm sản phẩm.<br>• Trang chi tiết sản phẩm (hình ảnh, mô tả, thông số kỹ thuật, giá, tồn kho).<br>• Giỏ hàng (thêm, sửa số lượng, xóa) & luồng đặt hàng/thanh toán cơ bản.<br>• Quản lý đơn hàng (khách xem lịch sử; Admin cập nhật trạng thái).<br>• Hệ thống quản trị (CRUD sản phẩm, danh mục, tồn kho) kết nối PHP + MySQL (phpMyAdmin).<br>• Giao diện Responsive chạy ổn định trên trình duyệt & triển khai truy cập được. |
| **S — Should Have** *(Nên có để đạt đủ chất lượng đề cương)* | Rất quan trọng với trải nghiệm & đề cương, thực hiện ngay sau nhóm Must Have. | • Tính năng **đánh giá sản phẩm** (xem & gửi bình luận/số sao).<br>• Kênh hỗ trợ khách hàng qua **form liên hệ / email & hiển thị hotline** rõ ràng.<br>• Lọc & sắp xếp sản phẩm nâng cao (theo khoảng giá, danh mục, mới nhất).<br>• Kiểm tra tồn kho tự động khi đặt hàng & thông báo trạng thái rõ ràng trên UI. |
| **C — Could Have** *(Có thể có nếu dư thời gian)* | Tăng điểm cộng UX nhưng không làm chậm tiến độ chốt v1.0. | • **Chat trực tuyến (Live Chat)** real-time trong ứng dụng (hoặc tích hợp widget chat ngoài như Tawk.to/Messenger để tiết kiệm công sức cho v1.0).<br>• Danh sách sản phẩm yêu thích (Wishlist).<br>• Tích hợp cổng thanh toán trực tuyến thực tế (VNPay/MoMo sandbox) thay vì chỉ COD/chuyển khoản mô phỏng. |
| **W — Won't Have (this time)** *(Chưa làm trong v1.0)* | Để dành cho các phiên bản v1.1+ nhằm giữ v1.0 gọn, chắc chắn hoàn thành đúng hạn. | • Ứng dụng di động native (Android/iOS build riêng) ngoài Flutter Web.<br>• Hệ thống gợi ý sản phẩm bằng AI/Machine Learning.<br>• Đa ngôn ngữ, đa tiền tệ hoặc mô hình sàn đa nhà bán (Multi-vendor Marketplace). |

---

## 4. Lộ Trình Trình Bày & Triển Khai v1.0 Đề Xuất

1. **Giai đoạn 1 — Nền tảng & Dữ liệu:** Thiết kế CSDL MySQL trên phpMyAdmin, dựng khung PHP REST API (CORS + Auth + Catalog).
2. **Giai đoạn 2 — Luồng mua sắm cốt lõi (Must Have):** Hoàn thiện UI Flutter Web (Trang chủ, Tìm kiếm, Chi tiết, Giỏ hàng, Đặt hàng) và trang Admin quản lý sản phẩm/đơn hàng.
3. **Giai đoạn 3 — Hoàn thiện trải nghiệm (Should/Could Have):** Tích hợp đánh giá sản phẩm, kênh hỗ trợ khách hàng (Email/Hotline/Chat widget), kiểm thử đa trình duyệt và deploy.
