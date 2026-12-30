# Bài 2 Session 13 – Cấp JWT cho tài khoản đã đăng ký

[JwtUtil](src/main/java/com/example/identity/util/JwtUtil.java) dùng JJWT 0.11.5 để ký token bằng HS256. [AuthService](src/main/java/com/example/identity/service/AuthService.java) lấy tên đăng nhập và vai trò từ bảng `users` trong `identity_db` của bài 1. Không cần thêm bảng để lưu token.

## Chạy trong IntelliJ

1. Mở PowerShell trong thư mục bài, chạy `.\start-local.ps1`. Script khởi động PostgreSQL đã thiết lập ở bài 1 và tạo khóa ngẫu nhiên 32 byte khi chưa có khóa. Khóa được lưu dạng Base64 trong `%LOCALAPPDATA%\MicroservicesExercises\session13-identity\jwt.properties`, bên ngoài project.
2. Mở project Gradle với JDK 21 rồi chạy `IdentityApplication`. [application.yml](src/main/resources/application.yml) đặt cổng 8081 và thời hạn token 3.600.000 ms.
3. Trên máy khác, tạo database `identity_db` và thiết lập `DB_URL`, `DB_USER`, `DB_PASSWORD`, `JWT_SECRET` trong Run Configuration. `JWT_SECRET` là chuỗi Base64 của khóa ngẫu nhiên 256 bit. [schema.sql](src/main/resources/schema.sql) tự tạo bảng nếu chưa tồn tại.

## Thử bằng Postman

Dùng tài khoản đã đăng ký ở bài 1. Nếu cần tài khoản mẫu, gửi `POST http://127.0.0.1:8081/api/auth/register` với Body dạng JSON.

```json
{
  "username": "minhanh",
  "password": "ViDuDangKy123!"
}
```

Gọi `GET http://127.0.0.1:8081/api/auth/test-token?username=minhanh`. API trả về chuỗi JWT thuần gồm ba phần, ngăn cách bằng dấu chấm. Nếu tên đăng nhập không tồn tại, API trả HTTP 404.

| Phần | Nội dung |
| --- | --- |
| Header | `typ=JWT`, `alg=HS256` |
| Payload | `sub=minhanh`, `role=USER`, thời điểm cấp `iat` và hết hạn `exp` cách nhau 3.600 giây |
| Signature | Chữ ký tạo bằng khóa bí mật của Identity Service |

Để đối chiếu dữ liệu trước khi cấp token, dùng `SELECT username, role FROM users;`.

**Lưu ý** — Endpoint thử nghiệm chỉ yêu cầu username nên ứng dụng được giới hạn ở `127.0.0.1`. Khi triển khai thực tế, cần xác thực người dùng trước khi cấp token.
