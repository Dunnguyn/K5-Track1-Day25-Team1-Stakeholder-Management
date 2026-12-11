# Bài 3 · Thiết kế AI team

> **Dự án:** ReCare AI — Trợ lý AI hỗ trợ bệnh nhân đăng ký tái khám (định dạng 1 trang).

- **Giai đoạn dự án:** Ý tưởng → chuẩn bị thử nghiệm có kiểm soát (Pilot 4 tuần tại 1 chuyên khoa Nội tổng quát, lộ trình 0–6 tháng).
- **Kiến trúc:** **Tập trung (Centralized)** — **lý do:**
  - *Nhu cầu phối hợp:* Team hiện rất gọn (1 thành viên ở giai đoạn ý tưởng, mục tiêu 2–3 người ở giai đoạn pilot) và chỉ phục vụ 1 luồng nghiệp vụ duy nhất (đăng ký tái khám tại 1 khoa), cần gom toàn bộ sản phẩm, kỹ thuật AI và kiểm thử an toàn vào một nhóm chung để phản hồi nhanh.
  - *Lợi ích:* Thống nhất tiêu chuẩn an toàn y khoa (guardrails chặn chẩn đoán), dễ kiểm soát chi phí và không phân tán nguồn lực khi chưa chứng minh được giá trị thực tế.
  - *Hạn chế cần quản lý:* Nguy cơ xa rời thực tế vận hành tại quầy lễ tân và chuyên môn bác sĩ; cách quản lý là thiết lập lịch quan sát hằng tuần tại phòng khám và mời Bác sĩ/Lễ tân trực tiếp nghiệm thu bộ 50 test case.
- **Loại team theo Team Topologies:** **Stream-aligned team** (đội ngũ gắn theo dòng giá trị) — **lý do phù hợp:** sở hữu trọn vẹn một luồng giá trị nghiệp vụ độc lập cho người dùng cuối mà không phải chờ bàn giao qua nhiều đội chức năng khác.
  - *Đầu ra sở hữu:* Luồng đăng ký tái khám qua AI an toàn, đúng chuyên khoa, có lễ tân xác nhận và không tư vấn y khoa trái phạm vi.
  - *Phạm vi trách nhiệm:* Chịu trách nhiệm end-to-end từ thiết kế kịch bản hội thoại, guardrails/kiểm thử an toàn, đồng bộ lịch khám đến đo lường tỷ lệ đặt lịch thành công trong pilot (không chịu trách nhiệm khám chữa bệnh hay vận hành lõi hệ thống HIS).

## Sơ đồ và vai trò

```mermaid
flowchart LR
    PM["Trưởng dự án / PM (Hiện có: Nguyễn Thị Thùy Dung)"] --> Flow["Luồng đặt lịch tái khám (Stream-aligned)"]
    AIEng["Kỹ sư AI & An toàn hội thoại (Thiếu hiện tại · Ưu tiên 1)"] --> Flow
    MedAdv["Cố vấn Y khoa & Pháp chế (Thiếu hiện tại · Ưu tiên 2)"] -.->|Thẩm định guardrails & NĐ 13| Flow
    HISInt["Kỹ sư Tích hợp HIS (Cần trong 6 tháng · Ưu tiên 3)"] -.->|API hai chiều khi mở rộng| Flow
    Flow --> Clinic["Lễ tân xác nhận & Bác sĩ chuyên khoa"]
    Flow --> Patient["Bệnh nhân / Người nhà"]
```

| Vai trò | Hiện tại: có / thiếu | Sau 6 tháng: cần có / còn thiếu | Trách nhiệm chính |
| --- | --- | --- | --- |
| **Trưởng dự án / Product Lead** | **Có** (Nguyễn Thị Thùy Dung) | **Cần có** (duy trì toàn thời gian) | Làm việc với stakeholder, định nghĩa phạm vi pilot, đo KPI, quản trị rủi ro & RACI |
| **Kỹ sư AI & An toàn hội thoại** | **Thiếu** | **Cần có** (nòng cốt toàn thời gian) | Xây prototype hội thoại, cài guardrails chặn chẩn đoán, chạy bộ 50 test case tự động |
| **Cố vấn Y khoa & Pháp chế dữ liệu** | **Thiếu** | **Cần có** (duy trì hợp tác định kỳ) | Xác định từ khóa cảnh báo đỏ, rà soát tuân thủ Nghị định 13/2023/NĐ-CP và nghiệm thu an toàn |
| **Kỹ sư Tích hợp HIS / Backend** | Chưa bắt buộc (pilot dùng đồng bộ bán tự động) | **Cần có** (còn thiếu khi mở rộng) | Kết nối API lịch trống hai chiều với HIS, đảm bảo hiệu năng và bảo mật khi mở nhiều chuyên khoa |
| **Nhân sự Vận hành / Triển khai tại cơ sở** | Kiêm nhiệm cùng Trưởng dự án & Lễ tân | **Cần có** (khi mở rộng nhiều phòng khám) | Đào tạo lễ tân, thu thập phản hồi bệnh nhân trực tiếp tại quầy và theo dõi tỷ lệ dùng thật |

## Thứ tự bổ sung 3 vị trí

| Thứ tự | Vị trí (thời điểm) | Tự tuyển / thuê ngoài / hợp tác | Vì sao cần ở thứ tự này |
| ---: | --- | --- | --- |
| **1** | **Kỹ sư AI & An toàn hội thoại** *(Hiện tại · tháng 1)* | **Tự tuyển** *(tuyển thành viên nòng cốt / đồng sáng lập kỹ thuật)* | Nút thắt lớn nhất hiện nay: nhóm chỉ có 1 người thiên về sản phẩm, chưa có người dựng prototype và guardrails để vượt qua bộ test an toàn và thuyết phục phòng khám duyệt pilot. |
| **2** | **Cố vấn Y khoa & Pháp chế dữ liệu** *(Hiện tại · tháng 1–2)* | **Hợp tác** *(bán thời gian / theo mốc thẩm định)* | Không cần tuyển toàn thời gian ở giai đoạn ý tưởng, nhưng bắt buộc có trước khi mở pilot cho bệnh nhân thật để tháo gỡ mối lo lớn nhất của DPO và Bác sĩ chuyên khoa. |
| **3** | **Kỹ sư Tích hợp HIS / Backend** *(Trong 6 tháng · sau pilot)* | **Thuê ngoài** *(theo gói tích hợp & bàn giao vận hành)* | Pilot 4 tuần chỉ cần đồng bộ lịch bán tự động để kiểm chứng nhu cầu nhanh; chỉ khi pilot đạt KPI mới đầu tư tích hợp sâu API HIS, thuê ngoài theo gói giúp triển khai gọn và kiểm soát chi phí. |
