# MediPath v5 · Bắt đầu trong 4 ngày

Mỗi thành viên mở cùng phiên bản repo trên một bản sao hoặc worktree riêng. Nếu khởi đầu bằng ZIP, giải nén trước. Chỉ một người đưa bản gốc vào Git rồi nhóm lấy chung lịch sử. Không tạo ba lịch sử Git độc lập.

## 1. Chọn vai trò

Mở [bộ chọn prompt](prompts/index.html) bằng trình duyệt cục bộ hoặc sao chép toàn bộ tệp Markdown tương ứng. Mỗi người dùng một prompt duy nhất.

| Thành viên | Công cụ và nhánh | Prompt |
|---|---|---|
| P1 · AI | Antigravity 1 · feat/ai-agent | [AI và an toàn](prompts/P1-Antigravity-AI.md) |
| P2 · FE | Antigravity 2 · feat/frontend-ui | [Frontend và trải nghiệm](prompts/P2-Antigravity-Frontend.md) |
| P3 · BE | Codex · feat/backend-data | [Backend và tích hợp](prompts/P3-Codex-Backend.md) |

Nếu chưa biết vai trò, đọc repo và kiểm tra baseline trước. Không tự gán tên hoặc nhận việc của vai trò khác. Đọc AGENTS.md, TASKS.md, HANDOFF.md và các đặc tả liên quan. Kế hoạch thực thi duy nhất là ngày 1–4 trong TASKS.md. Sau ngày 3 chỉ xử lý lỗi ảnh hưởng đến bài nộp.

## 2. Kiểm tra từ gốc repo

Dùng Python 3.12, uv, Node 24 và pnpm 11.25.0. Kiểm tra DATABASE_URL và TEST_DATABASE_URL không trỏ vào dữ liệu thật. Cấu hình mặc định không cần API key.

```sh
uv run --project backend --frozen python -m pytest -q backend/tests ai/tests scripts/test_tasks.py
uv run --project backend --frozen python -m scripts.check
pnpm --dir frontend install --frozen-lockfile
pnpm --dir frontend build
```

Mở [README](README.md) để chạy ứng dụng. Xem [kịch bản nộp bài](docs/submission.md). Giữ nguyên các chỉnh sửa chưa commit của nhóm.

## 3. Tự cập nhật TASKS.md

Chạy từ gốc repo với Python 3.11 trở lên. Agent lựa chọn công việc theo kết quả kiểm tra thực tế. Đổi mã và nội dung trong ví dụ thành công việc cụ thể. Không chạy ví dụ để tạo tiến độ giả.

```sh
python scripts/tasks.py set D1-AI-001 TODO --title "Tên việc thực tế" --priority P0
python scripts/tasks.py set D1-AI-001 IN_PROGRESS
python scripts/tasks.py set D1-AI-001 REVIEW --evidence "Tên file, lệnh và kết quả đã chạy"
```

- Tên mã gồm D1 đến D4, AI hoặc FE hoặc BE, và ba chữ số. Khi có phụ thuộc dùng --depends. Với BLOCKED cần --evidence ghi lý do.
- Nhóm nghiệm thu riêng bằng lệnh set với DONE và --approval ghi xác nhận thật. Script kiểm tra điều kiện REVIEW và trường xác nhận, không xác minh danh tính. Agent không tự xác nhận.
- Mỗi lần set ghi vào progress/AI.json, FE.json hoặc BE.json rồi sinh lại phần sau dòng 20 của TASKS.md. Không sửa tay phần sinh tự động. Không chạy đồng thời hai lệnh trong cùng thư mục.
- Khi ghép nhánh, giữ thay đổi của cả ba file JSON, giữ phần đầu TASKS.md cùng các ghi chú HANDOFF.md của mọi người. Nếu xung đột chỉ ở phần tổng hợp, giữ một bản TASKS.md có tiêu đề hợp lệ, sau đó chạy `python scripts/tasks.py sync`. Kiểm tra lại số lượng việc sau khi đồng bộ. Công cụ không tự đẩy Git hoặc đồng bộ Drive.
- Sau mỗi lần làm việc, thêm bằng chứng vào HANDOFF.md. Chỉ báo cáo việc đã chạy. Được push nhánh làm việc theo quy trình GitHub, không tự merge hoặc triển khai công khai.


### GitHub · Cập nhật ngay sau từng nhiệm vụ

Repo chính là https://github.com/nguyen3kk/medipath-ai. Trong phiên, mỗi agent kiểm tra GitHub Issues và PR trước khi làm việc, trước task mới và sau khi push. Xem prompts/ theo vai trò. Chủ động báo IN_PROGRESS, BLOCKED và REVIEW trên Issue theo mã task. Sau từng task có thay đổi, cập nhật progress, TASKS.md và HANDOFF.md, kiểm thử, stage đúng file, commit riêng và push ngay lên nhánh được giao. Tạo hoặc cập nhật PR vào main và đăng link commit, PR, kết quả test cùng yêu cầu bàn giao trên Issue. Không tự merge, force push, push main hoặc đăng dữ liệu riêng. Khi không có quyền push, dùng fork đã được phép hoặc ghi rõ chưa đồng bộ. Chỉ ghi DONE sau nghiệm thu. Không tự chạy khi phiên đã kết thúc.
