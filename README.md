<p align="center">
  <img src="public/images/logo/logo_side_readme.svg" alt="Logo Xuyên Việt Tourist" width="440">
</p>

<h1 align="center">Xuyên Việt Tourist</h1>

<p align="center">
  <strong>Khám phá thiên nhiên và trải nghiệm văn hóa Việt Nam</strong><br>
  Website giới thiệu điểm đến và đặt tour du lịch khám phá tại Việt Nam.
</p>

<p align="center">
  <a href="#tong-quan">Tổng quan</a> |
  <a href="#chuc-nang">Chức năng</a> |
  <a href="#cong-nghe">Công nghệ</a> |
  <a href="#cai-dat">Cài đặt</a> |
  <a href="#tai-lieu">Tài liệu</a>
</p>

> **Trạng thái: Đang phát triển.** Repository hiện có bộ khung thư mục theo định hướng MVC và bộ logo. Các chức năng nghiệp vụ bên dưới là phạm vi dự kiến; `index.php` và `.htaccess` hiện chưa có nội dung, chưa có bản demo hoạt động.

<a id="tong-quan"></a>

## Tổng quan

**Xuyên Việt Tourist** hướng đến khách du lịch trong nước, quốc tế và những người yêu thích khám phá thiên nhiên, văn hóa bản địa. Dự án tập trung vào các hành trình thám hiểm hang động, leo núi, trải nghiệm cảnh quan và đời sống địa phương.

Website được định hướng giải quyết ba nhu cầu:

- **Tìm hiểu hành trình:** tập trung thông tin điểm đến, lịch trình, chi phí, dịch vụ và điều kiện tham gia.
- **Lựa chọn và đặt tour:** tìm kiếm, kết hợp bộ lọc, chọn lịch khởi hành và gửi thông tin người tham gia.
- **Quản lý vận hành:** hỗ trợ quản trị tour, lịch khởi hành, sức chứa và quá trình xử lý đơn đặt.

<a id="chuc-nang"></a>

## Chức năng và phạm vi

Phạm vi triển khai dưới đây được đối chiếu với **Tracker** trong bộ tài liệu dự án. Mức ưu tiên thể hiện kế hoạch phát triển, không xác nhận chức năng đã được triển khai.

### Chức năng cốt lõi — Must Have

| Đối tượng | Chức năng dự kiến |
| --- | --- |
| Khách vãng lai | Xem danh sách, chi tiết tour và thông tin hành trình mà không cần đăng nhập. |
| Khách vãng lai | Tìm kiếm, lọc theo điểm đến, giá, thời gian, loại hình và mức độ vận động. |
| Khách hàng | Đăng ký, đăng nhập, đăng xuất; đặt tour sau khi đăng nhập. |
| Khách hàng | Chọn lịch khởi hành, nhập thông tin liên hệ và từng người tham gia; nhận mã booking. |
| Khách hàng | Xem thông tin đơn, trạng thái xử lý và lịch sử đặt tour trong tài khoản. |
| Quản trị viên | Thêm, sửa, quản lý tour, ảnh, lịch khởi hành, sức chứa và trạng thái mở bán. |
| Quản trị viên | Xem chi tiết đơn; xác nhận, từ chối hoặc hủy đơn theo quy tắc nghiệp vụ. |
| Hệ thống | Phân quyền Admin/Customer; kiểm tra sức chứa và tạo booking bằng transaction để ngăn đặt vượt chỗ. |

### Chức năng bổ sung

| Mức ưu tiên | Phạm vi dự kiến |
| --- | --- |
| **Should Have** | Quản lý khách hàng; bài viết văn hóa, ẩm thực và phong tục; thông báo trong tài khoản và qua email SMTP; Dashboard tour, đơn đặt, khách hàng và giá trị đơn. |
| **Could Have** | Đánh giá sau tour có kiểm duyệt; so sánh tour; nhãn tour nổi bật/tour mới; gợi ý hành trình bằng quy tắc theo sở thích và ngân sách. |

**Ngoài phạm vi hiện tại:** tích hợp cổng thanh toán trực tuyến, AI gợi ý/chat tư vấn, tích điểm thành viên và voucher. Theo Tracker, gợi ý tour nếu triển khai sẽ dùng quy tắc đơn giản; số liệu doanh thu trên Dashboard là giá trị đơn theo quy tắc thống nhất, chưa phải doanh thu đối soát từ cổng thanh toán.

### Luồng nghiệp vụ dự kiến

1. **Đăng tải tour:** Admin tạo tour, cập nhật nội dung, hình ảnh, lịch khởi hành và sức chứa.
2. **Khám phá hành trình:** khách xem thông tin công khai và lọc tour theo nhu cầu.
3. **Gửi yêu cầu đặt tour:** khách đăng nhập, chọn lịch và nhập thông tin người tham gia; hệ thống kiểm tra lại sức chứa trong transaction trước khi lưu booking.
4. **Xử lý đơn:** Admin xác nhận, từ chối hoặc hủy; hệ thống cập nhật trạng thái và hoàn chỗ đúng một lần khi áp dụng.
5. **Theo dõi sau đặt tour:** khách tra cứu đơn và lịch sử chuyến đi; các tiện ích thông báo, đánh giá và thống kê được bổ sung theo mức ưu tiên.

Thời hạn giữ chỗ và quy tắc chuyển trạng thái cần được chốt trong đặc tả trước khi triển khai.

<a id="cong-nghe"></a>

## Công nghệ và kiến trúc

| Thành phần | Định hướng triển khai |
| --- | --- |
| Backend | PHP theo mô hình MVC; session để xác thực và phân quyền. |
| Cơ sở dữ liệu | MySQL; truy cập qua PDO, prepared statements và transaction. |
| Frontend | HTML, CSS, JavaScript và Bootstrap; thiết kế responsive. |
| Môi trường phát triển | XAMPP với Apache, PHP và MySQL; dự kiến dùng `mod_rewrite` cho định tuyến. |
| Email | PHPMailer và SMTP cho hạng mục thông báo bổ sung. |
| Quản lý mã nguồn | Git và GitHub. |

Các thành phần trên được xác định trong Tracker; repository chưa có cấu hình chạy, khai báo dependency hoặc phiên bản PHP/MySQL chuẩn hóa. Mục yêu cầu .NET/SQL Server trong báo cáo tổng quan cần được đồng bộ với định hướng PHP/MySQL này.

### Tổ chức mã nguồn hiện tại

| Đường dẫn | Vai trò dự kiến |
| --- | --- |
| `index.php` | Điểm vào ứng dụng, tiếp nhận và điều phối request. |
| `.htaccess` | Cấu hình Apache và chuyển tiếp URL về điểm vào ứng dụng. |
| `config/` | Cấu hình ứng dụng và kết nối cơ sở dữ liệu. |
| `controller/` | Xử lý request, kiểm tra quyền và điều phối nghiệp vụ. |
| `model/` | Làm việc với dữ liệu và các truy vấn cơ sở dữ liệu. |
| `view/home/` | Giao diện công khai và khu vực khách hàng. |
| `view/admin/` | Giao diện quản trị. |
| `public/css/`, `public/js/`, `public/fonts/` | Tài nguyên giao diện dùng chung. |
| `public/images/logo/` | Bộ logo, bao gồm ảnh `logo_side.png` ở đầu README. |
| `public/backend/` | Thư mục dành cho tài nguyên giao diện quản trị. |

Hiện các thư mục nghiệp vụ mới là khung tổ chức; phần xử lý MVC sẽ được bổ sung trong quá trình phát triển.

### Mô hình dữ liệu tham khảo

Tài liệu **SQL Table** mô tả các nhóm dữ liệu chính:

| Nhóm | Bảng thiết kế |
| --- | --- |
| Tour và điểm đến | `TourTable`, `TourTypesTable`, `DestinationTable`, `TourDestinations` |
| Lịch khởi hành và hành trình | `DepartureTable`, `ItineraryTable`, `ServiceTable` |
| Giá tour | `TourPriceTable` |
| Khách hàng và đặt tour | `CustomerTable`, `BookingTable`, `BookingParticipantsTable` |
| Văn hóa bản địa | `CultureTable`, `CultureTypesTable` |

Đây là bản thiết kế tham khảo, chưa phải schema đã được tích hợp. Các phần tài khoản, phân quyền, thông báo và đánh giá cần tiếp tục được đối chiếu với Tracker khi hoàn thiện database.

<a id="cai-dat"></a>

## Chuẩn bị môi trường

### Yêu cầu

- Git.
- Môi trường XAMPP cung cấp Apache, PHP và MySQL.
- PHP có extension `pdo_mysql` để phục vụ kết nối dữ liệu khi backend được triển khai.
- Trình duyệt hiện đại.

Phiên bản PHP/MySQL cụ thể sẽ được cập nhật khi nhóm chốt môi trường dùng chung.

### Lấy mã nguồn và kiểm tra khung dự án

1. Mở terminal tại thư mục `htdocs` của XAMPP, sau đó chạy:

   ```bash
   git clone https://github.com/ngbendy/XuyenViet-Project.git
   cd XuyenViet-Project
   ```

2. Khởi động **Apache** trong XAMPP Control Panel.
3. Truy cập [http://localhost/XuyenViet-Project/](http://localhost/XuyenViet-Project/).

**Kết quả ở phiên bản hiện tại:** trang chưa có nội dung vì `index.php` đang trống. Các bước trên chỉ chuẩn bị mã nguồn và web server; chưa thể chạy thử luồng tìm kiếm hoặc đặt tour.

### Khi backend và database được bổ sung

- Khởi động MySQL và import schema/dữ liệu mẫu do nhóm bàn giao. Repository hiện chưa có tệp `.sql`.
- Thiết lập kết nối PDO theo cấu hình mẫu của dự án khi được bổ sung trong `config/`.
- Bật `mod_rewrite` và cấu hình Apache cho phép áp dụng `.htaccess` khi router được triển khai.
- Bổ sung cấu hình SMTP nếu sử dụng thông báo email.

Tên database, cấu hình kết nối, tài khoản demo và các route cụ thể sẽ được tài liệu hóa cùng mã nguồn tương ứng.

## Lộ trình phát triển

- [x] Khởi tạo repository, bộ khung thư mục và tài nguyên logo.
- [ ] Hoàn thiện Front Controller, router, kết nối PDO, schema và dữ liệu mẫu.
- [ ] Xây dựng đăng nhập, phân quyền, danh sách tour, bộ lọc và quản trị tour/lịch khởi hành.
- [ ] Hoàn thiện đặt tour, kiểm soát sức chứa, xử lý đơn và lịch sử booking.
- [ ] Bổ sung các hạng mục Should Have; lựa chọn Could Have theo tiến độ.
- [ ] Kiểm thử, chuẩn hóa môi trường và đóng gói bản demo.

Chi tiết công việc và trạng thái phân công được quản lý trong Tracker. Checklist trên phản ánh các hạng mục còn cần tích hợp vào repository.

<a id="tai-lieu"></a>

## Tài liệu dự án

| Tài liệu | Nội dung |
| --- | --- |
| [Xuyên Việt Tourist Project](https://drive.google.com/drive/folders/1h1AJoO521wItz3NFTGil9Y1aVWDfY0vr) | Thư mục tài liệu chung. |
| [Báo cáo và đặc tả](https://docs.google.com/document/d/1PWTBz0Ts1vk2MKHgFheIoL90kuQXB4f2E2NrKFKaQoc) | Mục tiêu, đối tượng, yêu cầu và các luồng nghiệp vụ. |
| [Tracker](https://docs.google.com/spreadsheets/d/1EugEDTPEkxUu6df5FWy9S0ZYBQYsPPQL0rmFMJwrncQ/edit) | Phạm vi triển khai, công nghệ, kế hoạch và tiêu chí nghiệm thu. |
| [SQL Table](https://docs.google.com/spreadsheets/d/10YROs4kpXVaijno1solemXEcisDdG4DQlXyLp9tK7CI/edit) | Cấu trúc bảng và từ điển dữ liệu. |
| [ERD Xuyên Việt Tourist](https://drive.google.com/file/d/1m-dlBuYLTzFu74LJ55OfA94iV55pKIMd/view?usp=drivesdk) | Sơ đồ quan hệ thực thể. |
| [Workflow](https://drive.google.com/drive/folders/1dulj8v3ARTK5T3e-UwQobQe96KGTAyU3) | Sơ đồ Use Case và phân rã chức năng FDD. |

Quyền xem các tài liệu Google Drive phụ thuộc cấu hình chia sẻ của chủ sở hữu.

## Đóng góp

Đề xuất lỗi hoặc cải tiến qua [Issues](https://github.com/ngbendy/XuyenViet-Project/issues). Với thay đổi mã nguồn, tạo nhánh riêng và gửi Pull Request kèm mô tả, cách kiểm tra và cập nhật tài liệu nếu thay đổi cấu hình hoặc database.

## Giấy phép

Repository hiện chưa có tệp `LICENSE`. Thông tin giấy phép sẽ được cập nhật khi chủ dự án xác định điều kiện sử dụng và phân phối.
