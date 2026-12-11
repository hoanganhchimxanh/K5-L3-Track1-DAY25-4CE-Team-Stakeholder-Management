# Bài 4 · Team Health & Growth Plan

> **Dự án:** Trợ lý AI sàng lọc CV kỹ thuật cho SME phần mềm (Nhóm 4CE · Chuẩn bị thử nghiệm 90 ngày trên 5 SME, Mức 0 → Mức 1).  
> **Nguồn:** [Phiếu chấm cá nhân của 4 thành viên](../working/04-diem-ca-nhan.md) (thang 1–5).

## Hiện trạng Team Health

| Khía cạnh | Điểm từng người | Trung bình | Thấp – cao | Ghi chú quan sát |
| --- | --- | ---: | :---: | --- |
| **Chất lượng AI** | 3, 3, 2, 2 | **2,5** | 2 – 3 | Chưa có bộ 200 CV gán nhãn và chưa kiểm thử PII hay 100 cặp CV chống thiên vị; mọi ngưỡng mới là giả định. |
| **Tiến độ** | 3, 4, 3, 2 | **3,0** | 2 – 4 | Tài liệu nội bộ đã xong nhưng chưa ký mở dữ liệu với 5 SME và chưa chốt cố vấn Pháp chế/Bảo mật. |
| **Tinh thần team** | 4, 4, 4, 4 | **4,0** | 4 – 4 | Cả 4 thành viên phối hợp nhịp nhàng, phân công rõ và trao đổi thẳng thắn về rủi ro. |
| **Tốc độ ra sản phẩm** | 3, 3, 2, 2 | **2,5** | 2 – 3 | Thiếu Kỹ sư triển khai & dữ liệu bám 5 SME nên vòng đưa phản hồi HR/Tech Lead vào bản sửa còn chậm. |

**Chỗ lệch lớn nhất và điều nhóm rút ra:** **Tiến độ** lệch nhiều nhất (**2–4**, chênh 2 điểm) vì điểm **4** nhìn vào tài liệu nội bộ đúng hạn, còn điểm **2** nhìn vào mức sẵn sàng thực tế với 5 SME và Pháp chế/Bảo mật trước mốc ngày 30. Nhóm thống nhất chỉ đo tiến độ bằng **đầu ra được stakeholder xác nhận trên dữ liệu thật**, đồng thời nâng hai mục thấp nhất là **Chất lượng AI (2,5)** và **Tốc độ ra sản phẩm (2,5)**.

## Kế hoạch cải thiện 30 ngày

| 3 điều cần cải thiện | Việc thực hiện trong 30 ngày | Người phụ trách | Dấu hiệu hoàn thành |
| --- | --- | --- | --- |
| **1. Đo tiến độ bằng xác nhận thực tế** *(Tiến độ 2–4)* | Rà trở ngại 15 phút/tuần theo 3 mốc: trình đề xuất xin Founder 5 SME duyệt thử nghiệm 90 ngày; chốt mẫu tệp xuất ATS với IT tuần 1; ký hợp tác Cố vấn Pháp chế & Bảo mật AI. | **Trưởng dự án** *(phối hợp PM)* | 5/5 SME xác nhận văn bản phạm vi & mẫu tệp xuất và chốt xong cố vấn Pháp chế/Bảo mật trước ngày 14. |
| **2. Kiểm thử thật chất lượng AI & PII** *(Chất lượng AI 2,5)* | Cùng Tech Lead/HR gán nhãn bộ 200 CV chuẩn đã ẩn danh; kiểm thử luồng ẩn danh PII, đo độ khớp Tech Lead và chuẩn bị khung 100 cặp chống thiên vị cho mốc ngày 45. | **Kỹ sư AI** *(PM duyệt bộ đề, Trưởng dự án duyệt cổng PII)* | Bộ 200 CV được Tech Lead xác nhận; báo cáo kiểm thử PII đạt ≥ 99%, **0 lỗi rò rỉ/200 CV** được Pháp chế/Bảo mật thông qua trước ngày 30. |
| **3. Rút ngắn vòng phản hồi HR vào bản sửa** *(Tốc độ 2,5)* | Mở tuyển **Kỹ sư triển khai & dữ liệu** (Ưu tiên 1 Bài 3); lập bảng theo dõi hằng tuần ca HR sửa điểm > ±10đ từ tuần 4 để cập nhật khung năng lực và câu lệnh AI. | **PM** *(Trưởng dự án phụ trách tuyển dụng)* | Gửi đề nghị tuyển dụng trong 30 ngày; có bảng theo dõi ca sửa > ±10đ với chu kỳ cập nhật bản sửa ≤ 7 ngày/lần từ tuần 4. |

## Năng lực cần nâng và hỗ trợ đội ngũ

- **Năng lực cần nâng:** **PM** trên trục **Business** (*Technical / Business / Governance*), từ **L1 (AI Literate)** hướng tới **L2 (AI Practitioner)** *(30 ngày là chặng thực hành trọng tâm, không mặc định hoàn tất cấp L2 trong 30 ngày)*. **Hoạt động 30 ngày:** lập bảng đo chỉ số thử nghiệm gắn với mô hình CS9 (≤ 6 phút/CV, tỷ lệ HR sửa > ±10đ < 15% trên ≥ 500 CV) và khung báo cáo ROI ngày 60/90 kiểm chứng doanh thu ≥ 4,32 triệu đồng/SME.
- **Vị trí cần tuyển hoặc hỗ trợ:** **Kỹ sư triển khai & dữ liệu** *(tự tuyển, khớp Ưu tiên 1 Bài 3)* — giải quyết trực tiếp hai điểm thấp nhất (**Chất lượng AI 2,5** và **Tốc độ 2,5**) do đội lõi 3 người không đủ nguồn lực để vừa xây luồng ẩn danh PII/chấm CV vừa bám 5 SME gom nhãn 200 CV và đưa phản hồi HR/Tech Lead vào bản sửa hằng tuần.
