# Bài 4 · Team Health & Growth Plan

> **Dự án:** ReCare AI — Trợ lý AI hỗ trợ bệnh nhân đăng ký tái khám (kế hoạch 1 trang cho 30 ngày).
> *Ghi chú bối cảnh:* Nhóm 1 hiện có **1 thành viên** (Nguyễn Thị Thùy Dung) do bài lab thông báo muộn, chưa kịp ghép đủ 3–5 thành viên; phiếu chấm chi tiết xem tại [phiếu điểm cá nhân](../working/04-diem-ca-nhan.md).

## Hiện trạng

| Khía cạnh | Điểm trung bình | Thấp – cao | Ghi chú / bằng chứng quan sát |
| --- | ---: | --- | --- |
| **Chất lượng AI** | 2,0 / 5 | 2–2 *(1 TV)* | Mới ở giai đoạn ý tưởng và bộ nguyên tắc guardrails trên giấy; chưa có prototype và chưa đo được trên 50 test case y tế. |
| **Tiến độ** | 2,0 / 5 | 2–2 *(1 TV)* | Bài lab thông báo muộn và chưa ghép đủ thành viên nên toàn bộ khối lượng sản phẩm, phân tích stakeholder dồn vào 1 người. |
| **Tinh thần team** | 4,0 / 5 | 4–4 *(1 TV)* | Chủ động, quyết tâm cao và định hướng sản phẩm rõ ràng, nhưng có áp lực khi phải tự xoay xở nhiều vai trò cùng lúc. |
| **Tốc độ ra sản phẩm** | 2,0 / 5 | 2–2 *(1 TV)* | Chưa có nhân sự kỹ thuật để chuyển từ kịch bản hội thoại sang bản thử nghiệm tương tác cho bệnh nhân/lễ tân dùng thử. |

**Chỗ điểm lệch nhiều nhất và điều nhóm rút ra:**
- Do hiện chỉ có 1 thành viên nên chênh lệch nội bộ trong từng dòng bằng 0; **độ lệch lớn nhất trên toàn bảng là 2 điểm** (khoảng **2–4**) giữa **Tinh thần team (4/5)** và nhóm năng lực thực thi (**Chất lượng AI, Tiến độ, Tốc độ ra sản phẩm đều 2/5**).
- *Điều rút ra:* Động lực và định hướng sản phẩm đã rõ, nhưng nhóm đang bị nghẽn cổ chai ở **thiếu nhân sự kỹ thuật AI** và **chưa có dữ liệu kiểm chứng từ bệnh nhân/phòng khám thật**. Khi bổ sung thêm thành viên trong 2 tuần tới, nhóm sẽ chấm lại độc lập và ưu tiên bàn ngay khía cạnh có khoảng lệch giữa các thành viên lớn nhất.

## Kế hoạch 30 ngày

| 2–3 điều cần cải thiện | Việc thực hiện trong 30 ngày | Người phụ trách | Dấu hiệu hoàn thành |
| --- | --- | --- | --- |
| **1. Thiếu nhân sự kỹ thuật & prototype kiểm thử** *(kéo Chất lượng AI & Tốc độ ra sản phẩm)* | Kết nối tuyển/ghép tối thiểu 1 Kỹ sư AI (từ lớp K5/cộng đồng); cùng dựng prototype luồng đặt lịch tái khám có guardrails chặn chẩn đoán và chạy thử trên bộ 50 tình huống biên. | Nguyễn Thị Thùy Dung *(phối hợp Kỹ sư AI sau khi ghép nhóm)* | Có ≥ 1 Kỹ sư AI cam kết đồng hành vào **Ngày 10**; prototype chạy ổn định và vượt qua **≥ 95% bộ 50 test case** vào **Ngày 28**. |
| **2. Thiếu bằng chứng thực tế từ người dùng & phòng khám** *(giảm rủi ro giả định)* | Phỏng vấn 15 bệnh nhân tái khám và 2 nhân sự phòng khám (1 lễ tân, 1 bác sĩ) để kiểm chứng nỗi đau, chuẩn hóa bộ 50 test case và chốt từ khóa cảnh báo đỏ. | Nguyễn Thị Thùy Dung | Có báo cáo tổng hợp ≥ 15 phiếu phỏng vấn và bộ 50 test case có góp ý của ≥ 1 bác sĩ vào **Ngày 14**. |
| **3. Chưa có gói hồ sơ xin duyệt pilot đạt chuẩn bảo mật** *(gỡ nút thắt DPO & Giám đốc)* | Hoàn thiện bộ hồ sơ đề xuất pilot 4 tuần (pitch 1 trang, sơ đồ dữ liệu tối thiểu theo Nghị định 13/2023/NĐ-CP, bảng RACI) và gửi ít nhất 2 phòng khám mục tiêu. | Nguyễn Thị Thùy Dung | Gửi đủ hồ sơ và có lịch họp phản hồi với ≥ 1 lãnh đạo phòng khám trước **Ngày 30**. |

## Năng lực cần nâng và vị trí cần hỗ trợ

- **Một năng lực cần nâng cho một vai trò:** Vai trò **Trưởng nhóm / Product Lead (Nguyễn Thị Thùy Dung)** · Trục **Governance** · Mức hiện tại: **L1 (AI Literate)** → Mục tiêu hướng tới: **L2 (AI Practitioner)**. *Hoạt động phát triển cụ thể:* Xây dựng checklist tuân thủ bảo vệ dữ liệu sức khỏe cá nhân (Nghị định 13/2023/NĐ-CP), thiết kế bộ tiêu chí đánh giá an toàn (evals & guardrails) và quy trình tạm dừng khẩn cấp cho ReCare AI, sau đó rà soát với 1 cố vấn y khoa/pháp chế trong vòng 30 ngày.
- **Một vị trí cần tuyển hoặc hỗ trợ:** **Kỹ sư AI & An toàn hội thoại (AI Engineer)** *(ưu tiên số 1 trong Bài 3)* — *Lý do gắn với nhu cầu của team:* Đây là khoảng trống trực tiếp khiến 3/4 chỉ số Team Health (Chất lượng AI, Tiến độ, Tốc độ ra sản phẩm) đang ở mức 2/5; bổ sung vị trí này giúp nhóm có sản phẩm chạy thật và bằng chứng kiểm thử để xin duyệt pilot.
