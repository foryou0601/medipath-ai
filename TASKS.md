# MediPath v5 · Sprint 4 ngày

## 1. Kế hoạch thực hiện

P1 dùng Antigravity cho AI. P2 dùng Antigravity cho giao diện. P3 dùng Codex cho backend và tích hợp.
P0 là luồng bắt buộc, P1 bổ sung khi còn thời gian, P2 hoãn sau khi nộp. Cột người phụ trách dùng mã AI, FE hoặc BE.

| Ngày | AI · P1 | Frontend · P2 | Backend · P3 | Kết quả cần kiểm tra |
|---|---|---|---|---|
| 1 · Kết nối | Rà dữ liệu, kiểm tra phủ định, thống nhất JSON | Chạy UI, dựng luồng chat mẫu | Kiểm tra DB, API, Docker, chốt hợp đồng | Cả nhóm mở được demo, UI gọi API và ghi DB |
| 2 · Hội thoại | Hỏi bổ sung, kiểm tra cảnh báo, đầu ra có cấu trúc | Chat, bốn thẻ kết quả, cảnh báo, xử lý lỗi | API tin nhắn, lưu phiên và triệu chứng | Thử ba ca, đủ bốn mức, không hạ cảnh báo khi lỗi |
| 3 · Bàn giao | Tái đánh giá và SBAR | Lịch sử, diễn tiến, chia sẻ | Quyền truy cập, theo dõi, thu hồi link | Ba luồng chính chạy xuyên suốt. Khóa tính năng cuối ngày |
| 4 · Nộp bài | Chạy 15–20 tình huống, ghi giới hạn | Kiểm tra mobile, slide, video dự phòng 3 phút | Test tích hợp, build sạch, README, bản dự phòng | Tổng duyệt ba ca, kiểm tra tệp nộp và đường dẫn |

Chỉ dùng dữ liệu mô phỏng. Ngày 4 tập trung sửa lỗi chặn demo và chuẩn bị nộp bài.
Ngày là mốc của sprint, không tự đổi ngày theo thời gian máy. Xem START_HERE.md để chọn vai trò.

## 2. Việc kỹ thuật trong repo

Agent ghi theo từng vai trò sau khi kiểm tra code. Phần bên dưới do scripts/tasks.py tổng hợp.
