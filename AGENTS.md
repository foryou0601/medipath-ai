# AGENTS.md — Quy tắc Vibe Coding cho MediPath

> Tài liệu này là **nguồn chân lý duy nhất (Single Source of Truth)** cho mọi AI Coding Agent (Antigravity, Cursor, Copilot, Claude Code) làm việc trên repository `medipath`. Đọc kỹ trước khi tạo hoặc sửa bất kỳ file code nào.

---

## 1. Tổng quan Dự án
- **Tên dự án:** MediPath — Hệ thống AI Agent hỗ trợ sàng lọc sơ bộ và phân luồng y tế địa phương.
- **Mục tiêu MVP:** Giải quyết 4 luồng cốt lõi:
  1. Hội thoại sàng lọc & phân biệt bệnh trùng triệu chứng / biến thể (VD: cảm lạnh vs cúm mùa vs sốt xuất huyết).
  2. Phân luồng 4 mức độ chăm sóc (`self_care`, `pharmacist`, `doctor`, `emergency`).
  3. Theo dõi diễn tiến & tái đánh giá sau dùng thuốc OTC (tự động nâng mức ưu tiên chuyển bác sĩ nếu không đỡ).
  4. Lưu trữ hồ sơ sức khỏe theo đợt bệnh (`episodes`) và chia sẻ an toàn qua link/QR tạm thời (`record_shares`).

> **Hiện trạng v5:** Đã có demo cục bộ với 4 ca giả lập (`home`, `pharmacy`, `handoff`, `alert`), tái đánh giá, SBAR, phản hồi bác sĩ giả lập và link chia sẻ có thể thu hồi. Chưa bật hội thoại với LLM thật, tư vấn OTC, QR hay xác thực nhiều người dùng. Bốn luồng trên là mục tiêu MVP.
>
> **Khi tiếp nhận repo:** Đọc `START_HERE.md`, `HANDOFF.md` và `TASKS.md`. Ưu tiên yêu cầu cụ thể của người dùng. Khi bắt đầu một nhiệm vụ, đối chiếu kế hoạch 4 ngày với mã nguồn, kiểm thử và nhật ký bàn giao. Tự tạo hoặc cập nhật mục việc tương ứng dưới phần 2 của `TASKS.md`, giữ nguyên 20 dòng đầu. Nếu chưa có danh sách, bắt đầu từ việc thực tế cần làm. Không tự gán tên thành viên hoặc trạng thái hoàn thành. Nếu được giao làm tiếp mà chưa nêu nhiệm vụ, chọn việc còn thiếu phù hợp với vai trò và thứ tự phụ thuộc. Tài liệu trong `docs/reference/` là bản MediPath lưu để đối chiếu, không dùng để đổi stack.

---

## 2. Tech Stack Đã Khóa (KHÔNG tự ý đổi stack)
- **Frontend:** Next.js 16 (App Router) + TypeScript (strict mode).
- **Styling & UI:** Tailwind CSS 4.
- **Backend:** Python 3.12 + FastAPI + Pydantic. Không tự ý chuyển API sang Next.js API Routes.
- **Database:** PostgreSQL 17 + SQLAlchemy. SQLite chỉ dùng để chạy nhanh và kiểm thử cục bộ.
- **AI Agent:** Module Python trong `ai/`, được FastAPI gọi trực tiếp. Dùng dữ liệu giả lập, không tự ý kết nối LLM thật.
- **Kiểm thử:** pytest + FastAPI TestClient cho API và logic AI, kiểm tra TypeScript khi build frontend.
- **Quản lý môi trường:** pnpm cho frontend, uv cho Python, Docker Compose cho toàn bộ hệ thống. Giữ đồng bộ các file lock.

*(Lưu ý: Nếu nhóm thống nhất đổi stack, cập nhật mục này cùng cấu hình, cây thư mục và lệnh kiểm thử trước khi giao việc cho agent.)*

---

## 3. Cấu trúc Thư mục & Phân quyền Thành viên
```text
medipath/
├── AGENTS.md                     # File quy tắc này
├── START_HERE.md                 # Hướng dẫn bắt đầu và chạy thử
├── TASKS.md                      # Phân công và tiến độ
├── prompts/                      # 3 prompt theo vai trò và bộ chọn offline
├── progress/                     # Nhật ký máy đọc theo vai trò
├── HANDOFF.md                    # Bàn giao giữa các agent
├── db/                           # [Người 3 - Backend & Data Lead]
│   ├── schema.sql                # Schema PostgreSQL chuẩn duy nhất, 14 bảng
│   └── seed.sql                  # Dữ liệu mẫu giả lập
├── data/knowledge/               # [Người 1 - AI & Safety Lead]
│   ├── conditions.json           # Cụm bệnh và câu hỏi phân biệt
│   ├── red_flags.json            # Luật cảnh báo mẫu
│   └── otc_groups.json           # Nhóm OTC tham khảo, chưa dùng để tư vấn
├── ai/                           # [Người 1 - AI & Safety Lead]
│   ├── triage/                   # catalog.py đọc JSON, demo.py phân luồng giả lập
│   ├── safety/                   # Nơi bổ sung bộ kiểm tra an toàn
│   ├── prompts/                  # Nơi quản lý prompt
│   └── tests/                    # Kiểm thử logic AI
├── frontend/src/                 # [Người 2 - Frontend & UX Lead]
│   ├── app/                      # Màn hình Next.js
│   └── components/               # UI dùng lại
├── backend/                      # [Người 3 - Backend & Data Lead]
│   ├── app/main.py               # FastAPI và các endpoint demo
│   ├── app/models/tables.py      # Đọc schema và nạp dữ liệu mẫu
│   └── tests/                    # Kiểm thử API và DB
├── docs/
│   ├── architecture.md           # Kiến trúc và ERD
│   ├── ai-triage-spec.md         # Đặc tả AI dự kiến
│   ├── api-contract.md           # Hợp đồng API hiện tại
│   ├── openapi.json              # Sinh tự động từ FastAPI
│   ├── ui-screens.md             # Đặc tả màn hình MVP
│   └── test-cases.md             # Kịch bản kiểm thử dự kiến
├── scripts/                      # Xuất và đối chiếu OpenAPI
├── docker-compose.yml
└── .env.example
```

### Quy tắc chia nhánh Git
- Không push trực tiếp vào `main`.
- Nhánh mặc định theo vai trò: `feat/ai-agent` (Người 1), `feat/frontend-ui` (Người 2), `feat/backend-data` (Người 3).
- Chỉ sửa code trong thư mục thuộc vai trò của mình; nếu cần đổi kiểu dữ liệu chung, thống nhất với thành viên liên quan, cập nhật `docs/api-contract.md` và sửa `db/schema.sql` nếu cấu trúc lưu trữ thay đổi.
- Mỗi nhánh tạo Pull Request, có ít nhất 1 thành viên khác review trước khi merge. Không tự deploy hay xóa dữ liệu.

---

## 4. Nguyên tắc An toàn Y khoa Bắt buộc (KHÔNG ĐƯỢC VI PHẠM)

> **Lưu ý:** Các quy tắc dưới đây áp dụng khi phát triển MVP. Hàm `fixture_flags()` hiện chỉ dùng cho câu mẫu cố định, chỉ xử lý một số phủ định mẫu. Không mở ô nhập triệu chứng thật, không tư vấn thuốc và không dùng dữ liệu mẫu để ra quyết định lâm sàng.

1. **Không chẩn đoán khẳng định & không kê đơn:** Mọi câu trả lời cho bệnh nhân phải dùng ngôn ngữ định hướng ("có thể liên quan đến...", "gợi ý nhóm thuốc không kê đơn..."), tuyệt đối **cấm gợi ý kháng sinh hoặc thuốc kê đơn**.
2. **Luôn kiểm tra Red Flag bằng luật cứng trước LLM:** Mọi tin nhắn bệnh nhân gửi lên bắt buộc đi qua bộ kiểm tra theo luật trong `ai/safety/` (đọc từ `data/knowledge/red_flags.json`) **trước** khi gọi LLM. Nếu khớp cờ đỏ -> cắt ngang hội thoại, trả về `care_level: "emergency"` ngay lập tức. Trong demo, trường trả về là `level`, tương ứng với `assessments.care_level`. Không hạ mức cấp cứu khi tái đánh giá.
3. **Chặn thuốc OTC nguy hiểm theo bệnh cảnh & hồ sơ nền:**
   - Phải đối chiếu `health_profiles` (`allergies`, `is_pregnant`, `chronic_conditions`) trước khi trả về `otc_suggestions`.
   - Nếu đang nghi ngờ **sốt xuất huyết**, **cấm tuyệt đối** gợi ý nhóm NSAID (Ibuprofen, Aspirin) do nguy cơ xuất huyết.
4. **Bắt buộc lưu Snapshot:** Mỗi bản ghi `assessments` phải sao chép nguyên trạng `health_profiles` tại thời điểm đánh giá vào cột `health_profile_snapshot`.
5. **Miễn trừ trách nhiệm (Disclaimer):** Mọi màn hình chat và thẻ kết quả phải hiển thị rõ thông báo: *"MediPath chỉ hỗ trợ sàng lọc sơ bộ, không thay thế chẩn đoán hay đơn thuốc của bác sĩ."*

---

## 5. Biến môi trường cần thiết (`.env.example`)
```env
APP_ENV=development
DATABASE_URL=sqlite:///medipath-v2.db
NEXT_PUBLIC_API_URL=http://localhost:8000
```

- Chạy nhanh dùng SQLite. Docker Compose tự cấp `DATABASE_URL` cho PostgreSQL. Khi chạy trực tiếp, khai báo biến trong shell vì API không tự nạp file `.env` ở gốc.
- Không commit `.env`, không đặt khóa bí mật trong biến `NEXT_PUBLIC_*`. Bản demo không cần API key.

---

## 6. Quy ước Coding & Kiểm thử cho Agent
- Mọi API route phải validate đầu vào bằng Pydantic và tuân thủ `docs/api-contract.md`. Không sửa tay `docs/openapi.json`.
- Không hardcode danh sách bệnh, cờ đỏ hay nhà thuốc trong code. Đọc từ `data/knowledge/*.json` hoặc bảng DB. Không tự ý bổ sung quy tắc y khoa chưa được duyệt.
- Không nhập dữ liệu thật của bệnh nhân (CCCD, SĐT thật) vào seed/test. Chỉ dùng dữ liệu giả lập (synthetic data).
- **Quy ước đặt tên:** React component dùng `PascalCase`, hàm TypeScript dùng `camelCase`, hàm Python và bảng/cột SQL dùng `snake_case`, biến môi trường dùng `UPPER_SNAKE_CASE`, đường dẫn API nhiều từ dùng `kebab-case`.
- **Kiểm thử:** Chạy lệnh tương ứng từ gốc repo. Sau mỗi thay đổi ở `ai/` hoặc `backend/`, chạy bộ test Python. Đối chiếu thêm TC01–TC06 trong `docs/reference/test-cases.md` khi triển khai các luồng MVP. Các kịch bản này chưa được tự động hóa đầy đủ.

```bash
# Người 1 & 3 — Kiểm thử AI và Backend
uv run --project backend --frozen python -m pytest -q backend/tests ai/tests scripts/test_tasks.py

# Người 2 — Cài đặt và kiểm tra Frontend
pnpm --dir frontend install --frozen-lockfile
pnpm --dir frontend build

# Khi thay đổi API — Xuất lại và kiểm tra OpenAPI
uv run --project backend --frozen python -m scripts.export
uv run --project backend --frozen python -m scripts.check
```

- **Bàn giao:** Dùng `python scripts/tasks.py set` theo START_HERE.md để cập nhật TASKS.md, không ghi tay vào phần sinh tự động. Cập nhật HANDOFF.md, nêu file đã sửa, lệnh đã chạy, kết quả, phần chưa kiểm chứng và công việc tiếp theo. Ghi `REVIEW` khi bàn giao. Chỉ ghi `DONE` sau khi có đủ minh chứng và nhóm xác nhận nghiệm thu.


### GitHub · Cập nhật ngay sau từng nhiệm vụ

Repo chính là https://github.com/nguyen3kk/medipath-ai. Trong phiên, mỗi agent kiểm tra GitHub Issues và PR trước khi làm việc, trước task mới và sau khi push. Xem prompts/ theo vai trò. Chủ động báo IN_PROGRESS, BLOCKED và REVIEW trên Issue theo mã task. Sau từng task có thay đổi, cập nhật progress, TASKS.md và HANDOFF.md, kiểm thử, stage đúng file, commit riêng và push ngay lên nhánh được giao. Tạo hoặc cập nhật PR vào main và đăng link commit, PR, kết quả test cùng yêu cầu bàn giao trên Issue. Không tự merge, force push, push main hoặc đăng dữ liệu riêng. Khi không có quyền push, dùng fork đã được phép hoặc ghi rõ chưa đồng bộ. Chỉ ghi DONE sau nghiệm thu. Không tự chạy khi phiên đã kết thúc.
