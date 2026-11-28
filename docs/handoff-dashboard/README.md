# Bàn giao dashboard mẫu và yêu cầu owner

Thư mục này đủ để người hoặc AI khác tiếp tục phần dashboard và tài liệu owner mà không cần lịch sử chat. Không file nào dựa vào skill hay công cụ riêng của Claude.

Đọc theo thứ tự:

1. `01-dashboard-mau.md`: mẫu dashboard đang có gì, nút nào làm gì, luật hiển thị, chỗ còn thiếu.
2. `02-quyet-dinh-va-gia-dinh.md`: mọi quyết định của Giám đốc (Đăng Thức, Tony), các bình luận đã xử lý, giả định tự quyết cần xác nhận lại, việc chờ chốt.
3. `03-yeu-cau-owner.md`: yêu cầu báo cáo và màn hình của từng phòng (bản chuẩn).
4. `04-jd-6-truong-phong.md`: JD, KPI, quyền hạn của 6 trưởng phòng.
5. `05-bai-test.md`: danh sách tên bài test cho owner (chưa có tiêu chí chi tiết).
6. `skills/`: 4 file hướng dẫn cho trợ lý AI của trưởng phòng và team build. Là markdown thường, dán làm chỉ dẫn hệ thống cho bất kỳ mô hình nào.
7. `dashboard-mau.html`: mẫu bấm được, một file HTML, mở thẳng bằng trình duyệt. Số liệu là dữ liệu giả.

## Bối cảnh một đoạn

TCL Biotech là công ty khởi nghiệp ở Việt Nam, bán thiết bị, hóa chất phòng thí nghiệm và dịch vụ tư vấn. Giám đốc là Đăng Thức. Hệ thống ERP chạy trên Notion và một webapp. Sáu phòng: Kinh doanh (KD), Cung ứng (CU), Kỹ thuật - Dịch vụ (KT), Tư vấn - Tuân thủ (TV), Tài chính - Kế toán (TC), Vận hành số - Nhân sự (VH). Thiết kế bảng và luật nằm ở `docs/database.md`, `docs/app.md`, `docs/quy-trinh.md`.

## Ràng buộc đang áp dụng

- Không đổi Notion hay Drive thật từ phần việc này. Mọi thay đổi cấu trúc đi qua PR để Giám đốc duyệt.
- Năm đầu không dự thầu trực tiếp, không dùng bảng Cơ hội, Gói thầu, Hợp đồng.
- Không thêm bảng hay cột nếu chưa có màn hoặc luật dùng đến. Hiện giữ 13 trong 22 bảng gốc, thêm hai bảng giá của team ERP (Giá khuyến mãi, Giá đặc biệt).
- Mô hình AI rẻ làm mặc định (Haiku 5.5), mô hình mạnh hơn chỉ cho audit tuần hoặc khi mô hình rẻ không chắc.
- Mọi nơi có file: người nhập dán link Google Drive hoặc Google Docs, không tải file lên app.
