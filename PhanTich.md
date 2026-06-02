Phần 1 - Phân tích logic

Khi truy cập /products, người dùng thấy danh sách sản phẩm mà không cần đăng nhập vì project ban đầu chưa có dependency spring-boot-starter-security.

Khi chưa tích hợp Spring Security, request đi thẳng vào controller. Endpoint /products được ánh xạ bởi:

@GetMapping("/products")

Vì không có Security Filter Chain đứng trước controller, hệ thống không kiểm tra đăng nhập, không kiểm tra quyền truy cập và không có trang login. Do đó, bất kỳ ai có URL đều có thể gọi /products và xem danh sách sản phẩm.

Nguyên nhân gốc rễ là ứng dụng chưa có lớp bảo mật. Để khắc phục, cần thêm Spring Security và cấu hình rule:

/ được truy cập công khai.
Mọi endpoint khác, bao gồm /products, phải đăng nhập.
Tạo tài khoản admin/password123 trong application.properties