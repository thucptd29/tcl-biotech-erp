# Quy trình liên phòng (giai đoạn startup)

6 trưởng phòng: Kinh doanh (KD), Cung ứng (CU), Kỹ thuật - Dịch vụ (KT), Tư vấn - Tuân thủ (TV), Tài chính - Kế toán (TC), Vận hành số - Nhân sự (VH). JD và bảng chi tiết từng bước (input, output, hạn, phản biện) nằm trong tài liệu "TCL Biotech · Quy trình liên phòng" của dự án; file này giữ phần đã chốt.

| Quy trình | Phòng (chủ in đậm) | Startup |
| --- | --- | --- |
| 1 Tư vấn - bán hàng | **KD**, CU, TC | Giữ, không dùng Cơ hội và Hợp đồng |
| 2 Đấu thầu | **KD**, TV, CU, TC | Lược bỏ năm đầu (không dự thầu trực tiếp) |
| 3 Mua - nhập khẩu | **CU**, TC, TV | Giữ, chi phí nhập là 1 cột + file Excel |
| 4 Kho | **CU**, TC | Giữ, kho ảo rồi kho thật, hàng bắt buộc qua kho, kiểm kho tháng |
| 5 Giao hàng - lắp đặt | **CU**, KT, KD | Giữ |
| 6 Hóa đơn - thu tiền | **TC**, KD | Giữ, ERP chỉ theo công nợ; kế toán làm từ file Excel |
| 7 Bảo hành - bảo trì | **KT**, CU, KD, TC | Giữ, hợp đồng bảo trì bán qua Đơn bán |
| 8 Dự án tư vấn | **TV**, KD, KT, TC | Lược bỏ quy trình riêng, chạy như Đơn bán dịch vụ |

## Luật bàn giao

1. Bàn giao bằng bản ghi: phòng giao đổi trạng thái, hệ thống sinh Việc cần làm cho phòng nhận.
2. Mỗi bản ghi có đúng một phòng chủ được sửa; phòng khác chỉ đọc và bình luận.
3. Phòng nhận trả lại nếu input thiếu trường bắt buộc.
4. File nằm trên Drive; Notion chỉ giữ link.
5. Không nhập một số liệu hai lần; đơn giá chụp tĩnh khi báo giá đã gửi.
6. "Giám đốc" là bất kỳ một trong 3 founder ngang cấp (Tony, Cương và Lương), nên Tony vắng thì người khác duyệt. Giám đốc duyệt ở 6 cửa: Yêu cầu đặc biệt mọi loại (giá dưới sàn, công nợ, bảo hành, tặng hàng...), giá khuyến mãi, vô hiệu báo giá NCC, PO trữ hàng chưa có đơn, chặn/mở xuất hàng vì nợ (hóa đơn quá hạn trên 6 tháng), giá vốn mới làm lãi gộp đơn đang mở tụt dưới ngưỡng (50% với hàng nhập khẩu, 15% với hàng mua trong nước). Nộp thầu hoãn cùng Gói thầu. CU tự duyệt Giá nhập và xác nhận PO có đơn (tạm thời trưởng phòng CU là Tony).
7. Mọi khoản thu đi qua Đơn bán, kể cả dịch vụ và tư vấn.
8. Không lên PO khi giá nhập đã hết hiệu lực. Báo giá NCC còn 7 ngày hết hạn thì báo Giám đốc; chỉ Giám đốc vô hiệu. Khách chốt PO trên giá hết hạn thì CU xin lại giá từ đầu rồi mới xác nhận PO.
9. Luồng đơn: KD xác nhận Đơn bán kế thừa từ báo giá, nộp CU, CU duyệt, CU lên PO nhà cung cấp. KD không tạo PO NCC. Đơn từ báo giá đặc biệt bị chặn khi nộp CU nếu số lượng thấp hơn Số lượng tối thiểu của giá đặc biệt; đơn từ báo giá standard không bị giới hạn này.
10. Hợp đồng nguyên tắc cam kết sản lượng: ghi bằng Yêu cầu đặc biệt loại Cam kết sản lượng (tổng số lượng, hạn, giá phạt nếu không đạt). KD có trách nhiệm thúc khách lấy đủ trước hạn; CU giữ hàng gối đầu; TC áp giá phạt khi hết hạn mà thiếu.

## Chấm thầu tự động (làm khi bắt đầu dự thầu)

Không lập bảng yêu cầu kỹ thuật. Haiku tách yêu cầu từ hồ sơ mời thầu ra Excel; code lọc SKU ứng viên; Haiku so từng yêu cầu với thông số/datasheet (Đạt / Không đạt / Cần hỏi, kèm trích dẫn), ô không chắc mới lên Sonnet; KT duyệt. Điều kiện: SKU hay dự thầu có thông số hoặc link datasheet trong Product Hub.
