# Phân tích logic

Khi truy cập `/products`, người dùng vẫn xem được danh sách sản phẩm mà không cần đăng nhập vì dự án hiện tại chưa tích
hợp Spring Security. Do không có dependency `spring-boot-starter-security`, mọi request từ client sẽ được Spring Boot
chuyển trực tiếp đến Controller để xử lý mà không trải qua bước xác thực hoặc phân quyền.

Nguyên nhân gốc rễ là ứng dụng chưa có cơ chế bảo mật nào được cấu hình. Vì vậy tất cả endpoint như `/products` hay `/`
đều được truy cập công khai, dẫn đến nguy cơ lộ thông tin sản phẩm và dữ liệu hệ thống cho người dùng không được phép.
