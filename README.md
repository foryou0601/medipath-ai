# MediPath v5 · 3 người, 4 ngày

[Kho GitHub](https://github.com/nguyen3kk/medipath-ai) · [Kiến trúc và SQL](docs/architecture.md) · [Sơ đồ 14 bảng](docs/erd.svg)

**Bắt đầu tại [START_HERE.md](START_HERE.md)** hoặc mở [bộ chọn prompt](prompts/index.html) bằng trình duyệt sau khi giải nén. P1 và P2 dùng Antigravity, P3 dùng Codex.

- [Kế hoạch 4 ngày](TASKS.md) · [Nhật ký bàn giao](HANDOFF.md) · [Kịch bản demo và nộp bài](docs/submission.md)
- 14 bảng, 10 đường dẫn API, 3 bộ dữ liệu mẫu. Phiên bản này chạy demo cố định. Các tính năng cần triển khai thêm được ghi tại HANDOFF.md.
- Nếu đã dùng v2.4, giữ tên DB và volume cũ để không vô tình chuyển nguồn dữ liệu. Không ghi đè thay đổi đang làm của nhóm.

![Sơ đồ](docs/architecture.svg)

## Chạy thử bằng Docker Compose

Từ thư mục này chạy `docker compose up --build`. Mở [giao diện](http://localhost:3000) và [Swagger](http://localhost:8000/docs). Dừng bằng `docker compose down`. PostgreSQL giữ dữ liệu demo trong volume. Cấu hình chỉ dùng trên máy cá nhân.

## Chạy nhanh không cần Docker

Cài công cụ và chạy kiểm tra theo [START_HERE](START_HERE.md). Mở hai terminal tại gốc.

```sh
uv run --project backend --frozen python -m uvicorn backend.app.main:app --no-access-log
```

```sh
pnpm --dir frontend dev
```

Mặc định API tạo SQLite cục bộ. Để dùng PostgreSQL riêng, đặt DATABASE_URL theo định dạng postgresql+psycopg:// trong môi trường shell trước khi chạy API. Chỉ dùng DB demo trống. Không tự nạp .env gốc. Bảng được tạo khi khởi động, seed.sql được nạp tự động. Không kết nối DB phiên bản cũ hoặc DB dùng chung.

## Kịch bản kiểm tra
Chọn Tự chăm sóc → Chưa đỡ → Mô phỏng bác sĩ tiếp nhận → Tạo link → Xem JSON → Thu hồi → mở lại URL cũ, mong đợi HTTP 410. Tải lại trang sẽ mất nút thu hồi của phiên vừa mở, link còn hiệu lực đến hạn. Không dùng thông tin cá nhân. Không công khai dịch vụ.

Xem [kiến trúc và ERD](docs/architecture.md), [danh sách công việc](TASKS.md) và [nguồn tham khảo](docs/references.md).

