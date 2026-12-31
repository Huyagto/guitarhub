# Hướng dẫn đóng góp

## Quy ước commit

Dùng Conventional Commits, mô tả ngắn gọn thay đổi bằng tiếng Anh và chia commit theo mục đích:

```text
<type>(<scope>): <summary>
```

Ví dụ: `feat(customer): add wishlist filter`, `fix(server): validate payment callback`, `docs: update setup instructions`, `refactor(manager): extract report card`, `chore: update dependencies`.

Các type thường dùng: `feat`, `fix`, `docs`, `refactor`, `test`, `chore`, `style`, `perf`, `build`, `ci`. Scope có thể bỏ nếu không cần. Dùng động từ chủ động; tránh message chung chung như `update`, `fix bug` hoặc `final`.

## Nhánh và pull request

- Tạo nhánh từ `main`: `feat/<ten-ngan>`, `fix/<ten-ngan>`, `docs/<ten-ngan>` hoặc `chore/<ten-ngan>`.
- Chỉ thay đổi các ứng dụng cần thiết (`server/`, `client/customer/`, `client/staff/`, `client/manager/`); ghi rõ ứng dụng và luồng nghiệp vụ bị ảnh hưởng.
- Mỗi pull request cần nêu mục tiêu, cách kiểm tra và ảnh chụp nếu có thay đổi giao diện.
- Không commit `.env`, API keys, thông tin thanh toán, dữ liệu người dùng hoặc artefact build. Cập nhật README khi thay đổi cấu hình hay thao tác phát triển.

## Kiểm tra

Chạy lint, test, build hoặc kiểm tra migration phù hợp trong từng ứng dụng bị ảnh hưởng. Ghi rõ kết quả và các bước chưa chạy.