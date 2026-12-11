# Phân công công việc · Day 25: Team & Stakeholder Management

Tài liệu này tóm tắt yêu cầu đề bài và phân công công việc theo **thứ tự nối tiếp (1 → 2 → 3 → 4)** cho 4 thành viên để đảm bảo 4 bài có tính liên kết, đồng nhất dữ liệu và bám sát thang điểm [RUBRIC.md](RUBRIC.md).

---

## 1. Tóm tắt yêu cầu đề bài

- **Hình thức:** Bài nhóm, dùng chung 1 repo fork trên GitHub (tên repo mẫu: `K5-L3-Track1-DAY25-4CE-Team-Stakeholder-Management`). Không yêu cầu thuyết trình.
- **Sản phẩm bắt buộc trong repo:**
  1. [README.md](README.md): Điền bảng *Chuẩn bị dự án của nhóm*.
  2. [TEAM.md](TEAM.md): Điền thông tin nhóm, bảng thành viên, khai báo sử dụng AI, và phần *INDIVIDUAL · Đóng góp cá nhân* của từng người.
  3. [report/team/01-stakeholder.md](report/team/01-stakeholder.md) (20 điểm): Ma trận 4 ô + chiến lược stakeholder (**1 ảnh hoặc 1 trang**).
  4. [report/team/02-pitch-raci.md](report/team/02-pitch-raci.md) (25 điểm): Mối lo, pitch kết luận trước (**tối đa nửa trang**), phản biện & trả lời, bảng RACI 5–6 dòng.
  5. [report/team/03-ai-team.md](report/team/03-ai-team.md) (25 điểm): Sơ đồ AI team, vai trò hiện tại/6 tháng, Team Topologies, thứ tự bổ sung 3 vị trí (**1 trang hoặc 1 slide**).
  6. [report/team/04-team-health-growth.md](report/team/04-team-health-growth.md) (20 điểm): Điểm Team Health 4 khía cạnh + Kế hoạch cải thiện 30 ngày (**1 trang**).
  7. **Tham gia & đóng góp** (10 điểm): Thể hiện qua hoạt động trong buổi, phiếu nháp cá nhân (`report/working/`) và bằng chứng đóng góp trong [TEAM.md](TEAM.md).
- **Quy tắc quan trọng:**
  - Dùng chính dự án của nhóm, không bịa số liệu (chưa đo được thì ghi rõ là *giả định* và *cách xác minh*).
  - Nếu dùng AI hỗ trợ, phải khai báo trong [TEAM.md](TEAM.md).
  - Nếu làm ảnh/slide thì lưu trong `report/team/` (ví dụ `01-stakeholder.png`, `03-ai-team.png`) và chèn link vào file `.md` tương ứng.
  - **Nộp bài:** Sau khi đẩy commit cuối, **mỗi cá nhân tự dán cùng 1 link repo fork của nhóm lên LMS** trước **23:59 ngày làm lab (UTC+7)**.

---

## 2. Danh sách thành viên & Thứ tự thực hiện

| Thứ tự | Họ và tên | MSSV | Phần việc chính | File phụ trách chính |
| :---: | --- | --- | --- | --- |
| **1 (Đầu tiên)** | Nguyễn Hoàng Anh | `2A202603385` | Chốt bối cảnh dự án + **Bài 1 (CP1 · Stakeholder)** | `README.md`, `TEAM.md` (khung chung), `report/team/01-stakeholder.md` |
| **2 (Thứ 2)** | Nguyễn Thị Hồng Hạnh | `2A202603537` | **Bài 2 (CP2 · Pitch + RACI)** | `report/team/02-pitch-raci.md` |
| **3 (Thứ 3)** | Nguyễn Minh Quân | `2A202603794` | **Bài 3 (CP3 · Thiết kế AI Team)** | `report/team/03-ai-team.md` |
| **4 (Cuối cùng)** | Nguyễn Ngọc Quang | `2A202603773` | **Bài 4 (CP4 · Team Health & Growth Plan)** + Rà soát tổng thể & chốt nộp | `report/team/04-team-health-growth.md`, soát `TEAM.md` & toàn bộ repo |

> **Luồng bàn giao (Pipeline):** `Hoàng Anh (Bài 1)` ➔ `Hồng Hạnh (Bài 2)` ➔ `Minh Quân (Bài 3)` ➔ `Ngọc Quang (Bài 4 & Rà soát cuối)`.

---

## 3. Chi tiết công việc từng thành viên

### Người 1 · Nguyễn Hoàng Anh (`2A202603385`) — Làm đầu tiên

**Mục tiêu:** Thiết lập nền tảng chung cho cả nhóm và hoàn thành trọn vẹn **Bài 1 (20 điểm)**.

1. **Khởi tạo bối cảnh chung:**
   - Điền bảng *Chuẩn bị dự án của nhóm* trong [README.md](README.md) (tên nhóm, dự án & việc AI hỗ trợ, người dùng trực tiếp & người quyết định, giai đoạn hiện tại, vấn đề cần xử lý tiếp).
   - Điền phần thông tin chung và bảng thành viên trong [TEAM.md](TEAM.md).
2. **Hoàn thành [report/team/01-stakeholder.md](report/team/01-stakeholder.md) (bám sát Rubric CP1):**
   - Liệt kê **ít nhất 6 stakeholder**, phủ đủ 5 nhóm vai trò: *người quyết định, người dùng, nguồn dữ liệu, người bị ảnh hưởng, người phụ trách kỹ thuật/bảo mật*.
   - Xếp vào **Ma trận 4 ô** đúng 2 trục (Ảnh hưởng cao/thấp × Quan tâm cao/thấp) một cách nhất quán.
   - Ghi rõ **thái độ**, **được / mất** cho các stakeholder.
   - Chọn rõ **Top 2 Champion** và **Top 2 người thận trọng hoặc Blocker** (nếu chưa đủ 2 thì giải thích rõ theo bối cảnh dự án).
   - Viết chiến lược cho người quan trọng gồm đủ: **Mối lo + Hành động cụ thể + Thời điểm**.
   - Đảm bảo định dạng gọn trong **1 trang hoặc 1 ảnh**.
3. **Bàn giao cho Người 2 (Hồng Hạnh):**
   - Commit & push lên repo, nhắn lại cho Hồng Hạnh biết đã chốt xong bối cảnh dự án và gợi ý 1–2 stakeholder quan trọng nhất kèm mối lo để làm Bài 2.

---

### Người 2 · Nguyễn Thị Hồng Hạnh (`2A202603537`) — Làm thứ 2

**Đầu vào cần đọc:** Bảng dự án ở `README.md` và danh sách stakeholder + mối lo từ Bài 1 của Hoàng Anh.

**Mục tiêu:** Hoàn thành trọn vẹn **Bài 2 (25 điểm)** trong [report/team/02-pitch-raci.md](report/team/02-pitch-raci.md).

1. **Stakeholder chính & Mối lo (3 điểm):**
   - Chọn 1 stakeholder chính từ Bài 1 (ưu tiên người có quyền quyết định hoặc Blocker/người thận trọng quan trọng).
   - Nêu mối lo **cụ thể** và gắn trực tiếp với **tác động lên họ**.
2. **Pitch kết luận trước — tối đa nửa trang (8 điểm):**
   - Viết đúng thứ tự: **Kết luận / đề xuất** (ở ngay đầu) ➔ **Lý do** ➔ **Bằng chứng** (có nguồn/bối cảnh đo; nếu chưa có số thì ghi giả định + kế hoạch đo) ➔ **Việc cần quyết định** (rõ việc gì & ai có quyền quyết định).
3. **Phản biện & Câu trả lời (4 điểm):**
   - Đặt 1 câu phản biện sát mối lo của stakeholder chính.
   - Viết câu trả lời cụ thể có **hành động hoặc bằng chứng** (tránh trả lời chung chung).
4. **Bảng RACI 5–6 dòng (10 điểm):**
   - Có **5–6 dòng** công việc/quyết định chính của dự án.
   - **BẮT BUỘC** có 2 dòng: `Tạm dừng hệ thống` và `Xin quyết định dùng chính thức`.
   - **Kiểm tra luật RACI thật kỹ:**
     - Mỗi dòng có **đúng 1 A** và A phải là **người** (AI **không bao giờ** là A).
     - Mỗi dòng có **ít nhất 1 R**.
     - Việc nội bộ của dự án: R và A thuộc team; stakeholder chỉ làm A ở quyết định thuộc quyền của họ (và cần xác nhận).
     - Phân biệt rõ **C** (tham vấn/hỏi trước) và **I** (thông báo sau).
5. **Bàn giao cho Người 3 (Minh Quân):**
   - Commit & push, báo Minh Quân danh sách các vai trò/trách nhiệm đã xuất hiện trong bảng RACI để làm cơ sở thiết kế AI Team ở Bài 3.

---

### Người 3 · Nguyễn Minh Quân (`2A202603794`) — Làm thứ 3

**Đầu vào cần đọc:** Giai đoạn dự án ở `README.md`, stakeholder ở Bài 1, và các đầu việc/trách nhiệm trong bảng RACI ở Bài 2 của Hồng Hạnh.

**Mục tiêu:** Hoàn thành trọn vẹn **Bài 3 (25 điểm)** trong [report/team/03-ai-team.md](report/team/03-ai-team.md).

1. **Kiến trúc đội ngũ phù hợp (5 điểm):**
   - Ghi rõ **giai đoạn dự án** (khớp với `README.md`).
   - Chọn 1 kiến trúc: **Tập trung / Nhúng / Kết hợp**.
   - Lập luận đầy đủ 3 ý: *(1) nhu cầu phối hợp*, *(2) lợi ích của mô hình*, *(3) hạn chế nhóm cần quản lý*.
2. **Team Topologies (4 điểm):**
   - Gọi đúng loại team theo Team Topologies (ví dụ: *Stream-aligned, Platform, Enabling, Complicated-subsystem*).
   - Giải thích **vì sao loại đó phù hợp**.
   - Nêu rõ **mục tiêu team sở hữu**: gồm **đầu ra** cụ thể và **phạm vi trách nhiệm**.
3. **Sơ đồ và khoảng trống vai trò (7 điểm):**
   - Vẽ sơ đồ thể hiện **các vai trò và mối quan hệ** (có thể vẽ Mermaid/text diagram trực tiếp trong `.md` hoặc vẽ ảnh lưu thành `report/team/03-ai-team.png` rồi chèn link).
   - Điền bảng vai trò rõ: **hiện có / còn thiếu hiện tại**, **nhu cầu sau 6 tháng**, và **trách nhiệm** (khớp với các vai trò trong RACI ở Bài 2).
4. **Thứ tự bổ sung 3 vị trí ưu tiên (9 điểm):**
   - Liệt kê đúng thứ tự `1 → 2 → 3`.
   - Mỗi vị trí ghi rõ: **tên vị trí**, **cách có** (*tự tuyển / thuê ngoài / hợp tác*), và **lý do vì sao cần ở đúng thứ tự đó**.
   - Đảm bảo toàn bài gọn trong **1 trang hoặc 1 slide**.
5. **Bàn giao cho Người 4 (Ngọc Quang):**
   - Commit & push, báo Ngọc Quang các khoảng trống vai trò & 3 vị trí ưu tiên tuyển để liên kết vào Bài 4.

---

### Người 4 · Nguyễn Ngọc Quang (`2A202603773`) — Làm cuối cùng

**Đầu vào cần đọc:** Bài 1, 2, 3 và điểm chấm cá nhân của cả 4 thành viên trong [report/working/04-diem-ca-nhan.md](report/working/04-diem-ca-nhan.md).

**Mục tiêu:** Hoàn thành trọn vẹn **Bài 4 (20 điểm)** và **rà soát tổng thể để cả nhóm chốt nộp**.

1. **Hoàn thành [report/team/04-team-health-growth.md](report/team/04-team-health-growth.md) (bám sát Rubric CP4):**
   - **Đánh giá 4 khía cạnh (6 điểm):** Tổng hợp từ phiếu cá nhân của 4 người cho 4 mục (*Chất lượng AI, Tiến độ, Tinh thần team, Tốc độ ra sản phẩm*). Ghi đủ: **điểm trung bình**, **khoảng thấp–cao**, và **ghi chú dựa trên quan sát thực tế**.
   - **Chênh lệch và ưu tiên (4 điểm):** Chỉ ra **chỗ điểm lệch lớn nhất**, **điều nhóm rút ra** sau khi trao đổi, và chọn **2–3 điều cần cải thiện** cụ thể gắn với hiện trạng.
   - **Kế hoạch 30 ngày (5 điểm):** Đủ các cột: *việc làm cụ thể trong 30 ngày*, *người phụ trách*, *dấu hiệu hoàn thành*. Toàn bài gói gọn trong **1 trang**.
   - **Năng lực & Hỗ trợ (5 điểm):**
     - Chọn **1 năng lực cần nâng cho 1 vai trò**: ghi rõ vai trò, chọn đúng trục (**Technical / Business / Governance**), mức hiện tại ➔ mục tiêu & hoạt động phát triển cụ thể.
     - Chọn **1 vị trí cần tuyển hoặc hỗ trợ** (khớp với ưu tiên ở Bài 3) và giải thích lý do gắn với nhu cầu của team.
2. **Rà soát tổng thể & Chốt nộp (Checklist cuối):**
   - Kiểm tra tính nhất quán giữa 4 bài: tên dự án, giai đoạn, tên stakeholder (Bài 1–2), vai trò/vị trí (Bài 2–3–4) không bị mâu thuẫn.
   - Rà lại [TEAM.md](TEAM.md): đã có đủ thông tin nhóm, bảng thành viên, bảng *Sử dụng AI*, và đủ 4 mục *INDIVIDUAL · Đóng góp cá nhân*.
   - Kiểm tra không có file nhạy cảm (`.env`, API key, token).
   - Commit & push bản cuối cùng lên GitHub, kiểm tra repo mở công khai/TA xem được, rồi nhắn link repo chung để cả 4 người tự nộp lên LMS.

---

## 4. Việc BẮT BUỘC cho CẢ 4 THÀNH VIÊN

Để tránh mất **10 điểm Tham gia & đóng góp** và giúp người làm sau có dữ liệu thật:

- [ ] **Chấm điểm Team Health cá nhân** (1–5 cho 4 khía cạnh + ghi chú) vào [report/working/04-diem-ca-nhan.md](report/working/04-diem-ca-nhan.md) *(làm sớm để Ngọc Quang tổng hợp Bài 4)*.
- [ ] **Viết Pitch cá nhân 3 câu** (cho 1 stakeholder khác stakeholder chính của Bài 2) vào [report/working/02-pitch-ca-nhan.md](report/working/02-pitch-ca-nhan.md).
- [ ] **Điền mục `INDIVIDUAL · Đóng góp cá nhân`** trong [TEAM.md](TEAM.md) theo đúng định dạng:
  - `### NguyenHoangAnh-2A202603385`
  - `### NguyenThiHongHanh-2A202603537`
  - `### NguyenMinhQuan-2A202603794`
  - `### NguyenNgocQuang-2A202603773`
  - Mỗi mục ghi đủ 3 ý: *Công việc đã làm & phần phụ trách*, *Bằng chứng đóng góp (tên file / link commit)*, *Điều đã học hoặc cách áp dụng vào dự án*.
- [ ] **Khai báo công cụ AI đã dùng** (nếu có) vào bảng *Sử dụng AI* trong [TEAM.md](TEAM.md).
- [ ] **Tự nộp link repo fork của nhóm lên LMS** (mục Lab Submission Day 25) trước **23:59 ngày làm lab (UTC+7)**.
