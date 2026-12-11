# Bài 2 · Pitch kết luận trước và RACI

## Stakeholder chính

- **Người / vai trò:** Giám đốc phòng khám (người có quyền phê duyệt phạm vi pilot, phân bổ đầu mối phối hợp và quyết định dùng chính thức).
- **Mối lo chính:** Lo ngại trợ lý AI tư vấn sai chuyên môn y khoa hoặc làm rò rỉ dữ liệu sức khỏe bệnh nhân, dẫn đến rủi ro pháp lý (Nghị định 13/2023/NĐ-CP) và ảnh hưởng nghiêm trọng đến uy tín phòng khám.

## Pitch của nhóm · tối đa nửa trang

- **Kết luận / đề xuất:** Đề xuất triển khai thử nghiệm có kiểm soát (pilot) trợ lý AI **ReCare AI** trong **4 tuần tại 1 chuyên khoa (Nội tổng quát)** để nhắc lịch và hỗ trợ bệnh nhân đăng ký tái khám, với nguyên tắc AI chỉ thu thập thông tin đặt lịch nháp, lễ tân xác nhận mọi ca và hệ thống **tuyệt đối không chẩn đoán hay kê đơn**.
- **Lý do:** (1) Giảm tải cuộc gọi đặt lịch lặp lại cho lễ tân và hạn chế tình trạng bệnh nhân quên lịch tái khám; (2) Khoanh vùng 1 chuyên khoa kèm cơ chế lễ tân duyệt (human-in-the-loop) và rào chắn chặn tư vấn y khoa giúp kiểm soát rủi ro an toàn ở mức thấp nhất trước khi cân nhắc mở rộng.
- **Bằng chứng & kế hoạch đo:** Do dự án đang ở **giai đoạn ý tưởng**, nhóm chưa có số liệu đo thực tế (giả định cần xác minh: bệnh nhân mất 5–10 phút chờ/gọi đặt lịch và một tỷ lệ đáng kể quên tái khám). Trước pilot (tuần 1–2), nhóm sẽ khảo sát 15 bệnh nhân và đo baseline 1 tuần tại quầy lễ tân (số cuộc gọi đặt lịch/ngày, thời gian xử lý/ca). Trong 4 tuần pilot, nhóm đo 3 chỉ số trên dữ liệu thật: tỷ lệ đặt lịch đúng chuyên khoa, thời gian xác nhận lịch so với baseline, và **0 sự cố AI tư vấn vượt phạm vi**.
- **Việc cần quyết định:** Xin **Giám đốc phòng khám** phê duyệt phạm vi pilot 4 tuần tại khoa Nội tổng quát và chỉ định 1 đầu mối Lễ tân + 1 đầu mối Bảo mật/CNTT phối hợp thẩm định trước **Thứ Sáu tuần 2**.

**Phản biện có khả năng gặp:** *"Nếu bệnh nhân hỏi triệu chứng nguy hiểm hoặc hỏi liều thuốc mà AI trả lời bừa gây nguy hiểm, hoặc làm lộ hồ sơ bệnh án thì phòng khám chịu trách nhiệm thế nào?"*

**Câu trả lời:** Thứ nhất, hệ thống cài rào chắn cứng (guardrails): từ chối mọi câu hỏi chẩn đoán/kê đơn và lập tức hiển thị số hotline/chuyển điều dưỡng trực khi gặp từ khóa dấu hiệu cảnh báo đỏ. Thứ hai, trước khi mở cho bệnh nhân, Bác sĩ chuyên khoa và DPO sẽ trực tiếp nghiệm thu bộ **50 tình huống kiểm thử biên** (đạt 100% mới chạy pilot). Thứ ba, pilot chỉ thu thập dữ liệu tối thiểu (mã hẹn, khung giờ, mô tả ngắn do bệnh nhân tự đồng ý nhập), không kết nối hồ sơ bệnh án chi tiết.

## RACI · 6 dòng

R: thực hiện · A: chịu trách nhiệm cuối · C: tham vấn trước · I: thông báo sau. Mỗi dòng đúng một A (là người, AI không là A) và ít nhất một R.

> *Lưu ý bối cảnh nhóm:* Ở giai đoạn ý tưởng, Trưởng dự án (`Nguyễn Thị Thùy Dung`) đang kiêm nhiệm các vai trò điều phối trong team; vai trò `Kỹ sư AI` thể hiện trách nhiệm của vị trí kỹ thuật sẽ bổ sung trước pilot. Với dòng quyết định cuối cùng, cần xác nhận phân công `A` trực tiếp với Giám đốc phòng khám.

| Công việc / quyết định | R | A | C | I |
| --- | --- | --- | --- | --- |
| 1. Chốt phạm vi pilot, chỉ số đo và kịch bản hội thoại an toàn | Trưởng dự án | Trưởng dự án | Bác sĩ chuyên khoa, Trưởng bộ phận Lễ tân | Giám đốc phòng khám |
| 2. Xây dựng prototype, guardrails chặn chẩn đoán và bộ 50 test case | Kỹ sư AI | Trưởng dự án | Bác sĩ chuyên khoa, Phụ trách Bảo mật (DPO) | Phụ trách CNTT |
| 3. Chuẩn bị hồ sơ dữ liệu tối thiểu và mẫu xin đồng ý bệnh nhân | Trưởng dự án | Trưởng dự án | Phụ trách Bảo mật (DPO), Phụ trách CNTT | Giám đốc phòng khám |
| 4. Theo dõi chỉ số vận hành pilot và tổng hợp báo cáo hằng tuần | Trưởng dự án | Trưởng dự án | Trưởng bộ phận Lễ tân, Bác sĩ chuyên khoa | Giám đốc phòng khám |
| 5. **Tạm dừng hệ thống** khi phát hiện lỗi nghiêm trọng / tư vấn vượt phạm vi | Kỹ sư AI | Trưởng dự án | Bác sĩ chuyên khoa, Phụ trách Bảo mật (DPO) | Giám đốc phòng khám, Trưởng bộ phận Lễ tân |
| 6. **Xin quyết định dùng chính thức** sau đánh giá pilot 4 tuần | Trưởng dự án | Giám đốc phòng khám *(xác nhận với stakeholder)* | Phụ trách Bảo mật (DPO), Bác sĩ chuyên khoa, Trưởng bộ phận Lễ tân | Kỹ sư AI, Phụ trách CNTT |

Pitch cá nhân 3 câu cho stakeholder khác: [phiếu nháp](../working/02-pitch-ca-nhan.md).
