# Handoff: Reviewer → Chủ duyệt → Notion Builder

1. Đã xong: review toàn bộ yêu cầu mới 28/11 (giá khuyến mãi, yêu cầu đặc biệt, 2 loại báo giá, vòng đời báo giá NCC, tồn lâu, owner và báo cáo từng phòng, dashboard KD/CU/CRM). Gộp thành 15 bảng dựng, 32 cột thêm vào bảng v02, 14 quy tắc toàn vẹn, 6 cửa Giám đốc, 18 luật nhắc.
2. Ở đâu: docs/database.md, docs/app.md, docs/quy-trinh.md, docs/audit.md; bản đọc cho chủ là tài liệu "TCL Biotech · Review tổng và hệ thống chốt" của dự án (12 chỗ lệch giữa các tài liệu và cách sửa).
3. Đã chốt: giá KM và giá đặc biệt không ghi vào Giá bán; báo giá standard chỉ từ Nhu cầu; báo giá đặc biệt khóa khi tạo, tối đa 5 lần xin mỗi Nhu cầu; báo giá NCC báo Giám đốc trước 7 ngày, chỉ Giám đốc vô hiệu; giá nhập mới là dòng mới.
4. Đã chốt thêm (chủ duyệt 28/11, chi tiết ở mục Quyết định của chủ trong docs/database.md): gộp chính sách vào Yêu cầu đặc biệt, nối thẳng vào báo giá đặc biệt; CU duyệt Giá nhập và PO có đơn, tạm thời trưởng phòng CU là Tony; luật nhắc và nhật ký sửa AI ở trong app, AI trong app đọc luật theo nghiệp vụ; dealer/end chênh 20%, ngưỡng lãi gộp 50% hàng nhập khẩu và 15% hàng trong nước; duyệt cột owner trừ Mã giá đặc biệt; mã HD; My Drive; nhắc qua email. Chủ bổ sung 28/11 (tối): Yêu cầu đặc biệt loại Giá có Số lượng tối thiểu áp dụng; KD xác nhận Đơn bán kế thừa báo giá, nộp CU, CU duyệt và là người duy nhất lên PO nhà cung cấp (yêu cầu báo cáo của owner ghi "PO nháp do KD tạo" không còn đúng). Còn mở: viết file luật theo từng nghiệp vụ trong docs/rules/.
5. Việc cho vai trò sau (chỉ sau khi chủ duyệt):
   - Dựng 15 bảng rỗng song song theo thứ tự đợt 1 đến 4 ở docs/app.md.
   - Thêm 32 cột v02, không đổi cột cũ; cập nhật trang memory_ từng hub.
   - Chạy thử ở Trial Hub với ca test của owner.
