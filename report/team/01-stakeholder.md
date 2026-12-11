# Bài 1 · Sơ đồ stakeholder và chiến lược

> **Dự án:** ReCare AI — Trợ lý AI hỗ trợ bệnh nhân đăng ký tái khám (giai đoạn: Ý tưởng; thái độ và mức quan tâm là giả định ban đầu cần xác minh qua phỏng vấn thực tế).

## Ma trận ảnh hưởng – quan tâm

| | Quan tâm thấp | Quan tâm cao |
| --- | --- | --- |
| **Ảnh hưởng cao** | **Giữ hài lòng:** Giám đốc phòng khám (Ủng hộ · Champion 1); Phụ trách CNTT / HIS (Thận trọng); Trưởng phòng Kế hoạch Tổng hợp – Nguồn dữ liệu (Trung lập) | **Quản lý chặt:** Trưởng bộ phận Lễ tân / Điều phối khám (Ủng hộ · Champion 2); Phụ trách Bảo mật & Pháp chế y tế – DPO (Thận trọng / Blocker 1); Bác sĩ chuyên khoa tham gia pilot (Thận trọng / Blocker 2) |
| **Ảnh hưởng thấp** | **Theo dõi:** Các khoa/phòng chưa tham gia pilot – Dược, Xét nghiệm, khoa khác (Trung lập) | **Thông tin đầy đủ:** Bệnh nhân & người nhà đăng ký tái khám (Trung lập / kỳ vọng) |

**Cơ sở phân loại:** *Ảnh hưởng cao* gồm người có quyền duyệt/dừng dự án (Giám đốc), quyền chặn kỹ thuật/pháp lý (DPO, CNTT), nắm nguồn dữ liệu lịch khám (Phòng KHTH) hoặc quyết định vận hành/chuyên môn pilot (Trưởng lễ tân, Bác sĩ). *Quan tâm cao* gồm người chịu tác động trực tiếp tới khối lượng công việc, trách nhiệm rủi ro hoặc trải nghiệm hằng ngày (Lễ tân, DPO, Bác sĩ, Bệnh nhân). Giám đốc có quyền cao nhất nhưng chỉ theo dõi kết quả theo mốc nên xếp nhóm *Giữ hài lòng*.

## Đánh giá và chiến lược (8 stakeholder · đủ 5 nhóm vai trò)

**Ưu tiên:** Top 2 Champion là **Giám đốc phòng khám** và **Trưởng bộ phận Lễ tân**; Top 2 Thận trọng / Blocker tiềm năng là **Phụ trách Bảo mật & Pháp chế (DPO)** và **Bác sĩ chuyên khoa**.

| Người / vai trò | Nhóm · thái độ | Được / mất | Mối lo | Hành động tiếp theo | Khi nào |
| --- | --- | --- | --- | --- | --- |
| **Giám đốc phòng khám** *(Người quyết định)* | Giữ hài lòng · **Ủng hộ (Champion 1)** | Được: tăng tỷ lệ tái khám, hình ảnh số hóa / Mất: chịu trách nhiệm uy tín nếu AI tư vấn sai | AI vượt phạm vi y khoa hoặc rò rỉ dữ liệu gây rủi ro pháp lý, mất uy tín phòng khám | Trình pitch 1 trang kèm phạm vi pilot 1 khoa (không chẩn đoán), tiêu chí đo và điều kiện dừng khẩn cấp | Tuần 2 (trước khi chốt pilot) |
| **Trưởng bộ phận Lễ tân** *(Người dùng vận hành)* | Quản lý chặt · **Ủng hộ (Champion 2)** | Được: giảm cuộc gọi đặt lịch lặp lại / Mất: thêm việc duyệt lịch nháp và xử lý ca lỗi lúc đầu | Tốn thêm thời gian rà soát ca AI nhập sai, gây ùn ứ giờ cao điểm | Cùng đo baseline 1 tuần tại quầy lễ tân và đồng thiết kế màn hình xác nhận lịch nhanh (1 chạm) | Tuần 1–2 (trước pilot) |
| **Phụ trách Bảo mật & Pháp chế (DPO)** *(Bảo mật / Pháp lý)* | Quản lý chặt · **Thận trọng (Blocker 1)** | Được: chuẩn hóa luồng dữ liệu có kiểm soát / Mất: chịu trách nhiệm trực tiếp nếu lộ dữ liệu sức khỏe | Rò rỉ dữ liệu sức khỏe cá nhân trái Nghị định 13/2023/NĐ-CP khi kết nối AI bên ngoài | Gửi sơ đồ tối thiểu hóa dữ liệu (không lấy bệnh án chi tiết), mẫu xin đồng ý bệnh nhân và mời thẩm định trước kết nối | Tuần 1 (trước khi dựng prototype) |
| **Bác sĩ chuyên khoa** *(Người bị ảnh hưởng)* | Quản lý chặt · **Thận trọng (Blocker 2)** | Được: nhận tóm tắt triệu chứng trước khám / Mất: mất thời gian xử lý ca đặt nhầm chuyên khoa hoặc bệnh nhân hiểu lầm AI chẩn đoán | AI đặt sai chuyên khoa hoặc trả lời cảm tính khiến bệnh nhân bỏ qua dấu hiệu cấp cứu | Mời định nghĩa danh sách từ khóa cảnh báo đỏ (chuyển ngay hotline) và duyệt bộ 50 tình huống kiểm thử | Tuần 2–3 (trước mở pilot) |
| **Phụ trách CNTT / HIS** *(Giữ cửa kỹ thuật)* | Giữ hài lòng · **Thận trọng** | Được: có tài liệu tích hợp chuẩn / Mất: tăng tải mở API, bảo trì và xử lý sự cố đồng bộ lịch | Ảnh hưởng hiệu năng hệ thống HIS lõi hoặc phát sinh lỗ hổng bảo mật khi mở API | Đề xuất phương án pilot đồng bộ lịch bán tự động (không chạm sâu lõi HIS); gửi đặc tả kỹ thuật gọn | Tuần 2 (sau khi DPO góp ý) |
| **Trưởng phòng Kế hoạch Tổng hợp** *(Nguồn dữ liệu)* | Giữ hài lòng · **Trung lập** | Được: thống kê tỷ lệ tái khám rõ hơn / Mất: tốn công chuẩn hóa danh mục lịch và khung giờ | Dữ liệu lịch bác sĩ thay đổi đột xuất gây sai lệch khung giờ hiển thị | Thống nhất mẫu file/bảng danh mục khung giờ chuyên khoa Nội tổng quát và lịch cập nhật hằng tuần | Tuần 2 (trước pilot) |
| **Bệnh nhân & người nhà** *(Người dùng cuối)* | Thông tin đầy đủ · **Trung lập** | Được: đặt tái khám nhanh, được nhắc lịch đúng hạn / Mất: ngại thao tác phức tạp (nhất là người lớn tuổi) | Giao diện khó dùng, không rõ lịch đã được xác nhận hay chưa | Phỏng vấn 15 bệnh nhân, thử mẫu hội thoại tiếng Việt ngắn gọn kèm nút "Gọi lễ tân ngay" ở mọi bước | Tuần 1–2 và khảo sát cuối tuần 2 pilot |
| **Các khoa/phòng chưa tham gia pilot** *(Dược, Xét nghiệm, khoa khác)* | Theo dõi · **Trung lập** | Được: hưởng lợi nếu nhân rộng thành công / Mất: có thể phải điều chỉnh quy trình sau này | Lo xáo trộn quy trình chung khi dự án chưa ổn định | Gửi bản tin ngắn 1 lần/tháng về phạm vi pilot tại khoa Nội tổng quát và tổng kết kết quả sau 4 tuần | Cuối tháng 1 (sau pilot) |
