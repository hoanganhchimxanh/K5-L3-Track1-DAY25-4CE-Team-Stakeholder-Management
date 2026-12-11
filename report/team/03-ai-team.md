# Bài 3 · Thiết kế AI team

> **Dự án:** Trợ lý AI sàng lọc CV kỹ thuật cho SME phần mềm (Nhóm 4CE · Mức 0 → Mức 1).  
> **Phạm vi nộp:** 1 trang gồm kiến trúc đội ngũ, Team Topologies, sơ đồ vai trò và thứ tự bổ sung 3 vị trí.

- **Giai đoạn dự án:** Chuẩn bị **Thử nghiệm nhỏ (Pilot 90 ngày)** trên 5 SME phần mềm (~250 CV/tháng/SME), triển khai Mức 0 (HR duyệt 100%) → Mức 1 (HR duyệt 40%).
- **Kiến trúc:** **Tập trung** (một đội AI sản phẩm chung phụ trách toàn bộ pilot cho 5 SME) — **lý do:**
  - *Nhu cầu phối hợp:* Đội lõi nhỏ cần phối hợp hằng ngày giữa Trưởng dự án – PM – Kỹ sư AI để thống nhất bộ đề 200 CV chuẩn, pipeline ẩn danh PII và kiểm thử thiên vị dùng chung cho cả 5 SME.
  - *Lợi ích:* Giữ nhất quán tiêu chuẩn đánh giá và kiểm soát rủi ro PII/thiên vị tại một đầu mối, dễ thực thi tạm dừng hệ thống tức thì và giữ chi phí vận hành gọn (tránh đội chi phí 180 triệu/tháng khi doanh thu mục tiêu ≥ 4,32 triệu/SME chưa được kiểm chứng theo mô hình CS9 Day 24).
  - *Hạn chế cần quản lý:* Đội tập trung dễ xa quy trình tuyển dụng thực tế của từng SME và quá tải khi hỗ trợ song song 5 SME; cách xử lý là bổ sung ngay vị trí Kỹ sư triển khai & dữ liệu (ưu tiên 1) bám sát hiện trường và duy trì phản hồi hằng tuần với HR/Tech Lead.
- **Loại team theo Team Topologies:** **Stream-aligned team** (Đội sở hữu dòng giá trị) — **lý do phù hợp:** Ở giai đoạn pilot, một đội sở hữu trọn vẹn dòng giá trị sàng lọc CV kỹ thuật giúp lặp nhanh hằng tuần theo phản hồi HR & Tech Lead mà không bị nghẽn bàn giao giữa nhiều team chuyên biệt (nhu cầu pháp chế/bảo mật được hỗ trợ bán thời gian như vai trò tư vấn *Enabling*, chưa cần tách *Platform team*).
- **Mục tiêu team sở hữu:**
  - *Đầu ra:* Trợ lý AI vận hành ổn định từ Mức 0 → Mức 1 cho 5 SME đạt các ngưỡng kiểm chứng pilot (giả định/mục tiêu): ẩn danh PII ≥ 99% với 0 lỗi rò rỉ/200 CV, thiên vị < 3/100đ trên 100 cặp CV, khớp Tech Lead ≥ 90% trên 200 CV, thời gian lọc ≤ 6 phút/CV, tỷ lệ HR sửa > ±10đ < 15% trên ≥ 500 CV, kèm báo cáo ROI ngày 60/90.
  - *Phạm vi trách nhiệm:* Sở hữu toàn bộ kỹ thuật AI, pipeline ẩn danh PII, bộ kiểm thử chuẩn, theo dõi chỉ số chất lượng và thực thi tạm dừng hệ thống khi có sự cố; không thay thế quyết định chọn/loại ứng viên (thuộc HR & Tech Lead SME) và không thay thế quyết định mua/dùng chính thức (thuộc Founder SME).

## Sơ đồ và vai trò

```mermaid
flowchart LR
    Lead["Trưởng dự án · Có"] --> Pilot["Vận hành Pilot 90 ngày (5 SME)"]
    PM["PM · Có"] --> Pilot
    AI["Kỹ sư AI · Có"] --> Core["Pipeline ẩn danh PII & chấm CV có trích dẫn"]
    FDE["Kỹ sư triển khai & dữ liệu · Thiếu hiện tại"] --> Eval["Bộ 200 CV chuẩn & phản hồi HR/Tech Lead"]
    Legal["Cố vấn Pháp chế & Bảo mật AI · Thiếu hiện tại"] -.->|"Thẩm định PII & thiên vị"| Core
    ATS["Kỹ sư Backend & Tích hợp ATS · Cần sau 6 tháng"] -.->|"Mở rộng API sau ngày 90"| Pilot
    Core --> Pilot
    Eval --> Pilot
    Pilot --> SME["Hàng chờ duyệt HR / Tech Lead SME"]
    PM -->|"Báo cáo ROI ngày 60/90"| Founder["Founder SME (Quyết định chính thức)"]
```

| Vai trò | Hiện tại: có / thiếu | Sau 6 tháng: cần có / còn thiếu | Trách nhiệm |
| --- | --- | --- | --- |
| **Trưởng dự án** | Có | Cần có (đã có) | Chịu trách nhiệm cuối (A) phạm vi pilot, an toàn PII và tạm dừng hệ thống; điều phối cổng ngày 30/60/90 với BLĐ. |
| **PM** | Có | Cần có (đã có) | Chốt phạm vi & tiêu chí (R), chịu trách nhiệm cuối (A) bộ 200 CV & đo chất lượng, lập báo cáo ROI ngày 60 và hồ sơ xin dùng chính thức (R). |
| **Kỹ sư AI** | Có | Cần có (đã có) | Xây pipeline ẩn danh PII & chấm CV kèm trích dẫn (R), chạy test 200 CV & 100 cặp chống thiên vị, thực thi tạm dừng hệ thống (R). |
| **Kỹ sư triển khai & dữ liệu** | **Thiếu** | Cần có (tuyển ngay trong pilot) | Làm việc cùng HR & Tech Lead 5 SME chuẩn hóa file xuất, gom nhãn 200 CV chuẩn và chuyển ca HR sửa > ±10đ thành cải tiến hằng tuần. |
| **Cố vấn Pháp chế & Bảo mật AI** | **Thiếu** | Cần duy trì (hợp tác định kỳ) | Thẩm định độc lập luồng ẩn danh PII (trước ngày 30), đánh giá thiên vị (trước ngày 45) và tuân thủ Luật AI Điều 9, 11 để gỡ Blocker Legal/DPO SME. |
| **Kỹ sư Backend & Tích hợp ATS** | Chưa bắt buộc ở pilot (dùng batch/file) | **Cần bổ sung** (tháng 4–6) | Tích hợp API an toàn vào ATS của SME, phân quyền đa khách hàng, giám sát SLA khi mở rộng thương mại sau cổng ngày 90. |

## Thứ tự bổ sung 3 vị trí

| Thứ tự | Vị trí | Tự tuyển / thuê ngoài / hợp tác | Vì sao cần lúc này |
| ---: | --- | --- | --- |
| 1 | **Kỹ sư triển khai & dữ liệu** *(Forward-Deployed / AI Eval Engineer)* | **Tự tuyển** | Giải quyết nút thắt cấp bách nhất trước ngày 30–60: trực tiếp bám 5 SME gom nhãn 200 CV chuẩn và rút ngắn vòng sửa điểm với HR/Tech Lead, tránh để Kỹ sư AI kiêm nhiệm gây chậm pilot; cần tự tuyển để giữ tri thức lõi về dữ liệu đánh giá. |
| 2 | **Cố vấn Pháp chế & Bảo mật AI** *(Legal / DPO Advisor)* | **Hợp tác** *(bán thời gian / theo mốc thẩm định)* | Gỡ sớm Blocker tiềm năng lớn nhất (Legal/DPO SME) trước mốc ngày 30 (PII) và ngày 45 (100 cặp chống thiên vị) cho sản phẩm rủi ro cao (Luật AI Điều 9, 11); hợp tác theo mốc giúp tránh đội chi phí cố định khi dòng tiền CS9 còn âm. |
| 3 | **Kỹ sư Backend & Tích hợp ATS** | **Thuê ngoài** *(theo gói bàn giao sau cổng ngày 90)* | Giai đoạn pilot đã thống nhất dùng xuất file độc lập nên chưa cần ngay; sau tháng 3 cần tích hợp API ATS & hạ tầng đa khách hàng để mở rộng quy mô và giữ biên gộp 74,8%; thuê ngoài theo gói giúp chỉ chi tiền khi pilot đã đạt điều kiện thương mại. |
