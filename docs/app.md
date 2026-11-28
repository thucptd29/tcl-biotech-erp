# Webapp ERP + CRM + nhắc việc

PWA (Next.js + TypeScript) cài được trên Windows và dùng được trên điện thoại. Notion giữ dữ liệu gốc; app đọc qua cache Postgres, ghi qua hàng đợi vào Notion.

Kiến trúc: Người dùng → Webapp → Cache DB; Sync worker (5 phút/lần) đồng bộ hai chiều Cache DB ↔ Notion; Bộ máy nhắc việc (7h sáng) đọc cache, tạo Việc cần làm và gửi một thư tóm tắt duy nhất lúc 7h, không gửi thư riêng cho từng luật nhắc; giai đoạn đầu chỉ gửi cho chủ (địa chỉ nằm trong cài đặt app, không ghi vào repo) (có thể thêm Slack sau; Zalo OA không dùng giai đoạn này).

## Màn hình

| Màn hình | Dùng để |
| --- | --- |
| Hôm nay | Việc quá hạn, hôm nay, 7 ngày tới; báo giá chờ, đơn chờ hàng, công nợ quá hạn, lô sắp hết hạn |
| Khách hàng | Tra người/tổ chức, dòng thời gian chung, ghi nhanh tương tác |
| Khách hàng (CRM) | Bảng kéo thả Nhu cầu mới → Đã báo giá → Chờ PO khách → Đã lên đơn (đọc trạng thái Nhu cầu, Báo giá KH, Đơn bán; chưa có bảng Cơ hội) |
| Sản phẩm | Tra SKU, so 2 SKU, chấm thầu, gợi ý bán thêm |
| Báo giá | Hai nút: Tạo báo giá standard (từ Nhu cầu, nháp sửa được, Lưu rồi xuất PDF) và Tạo báo giá đặc biệt (từ Yêu cầu đặc biệt đã duyệt, chỉ In PDF và Gửi) |
| Đơn bán | KD xác nhận đơn kế thừa từ báo giá (standard: sửa số lượng tự do; đặc biệt: sửa được nhưng nút Nộp CU chặn nếu thấp hơn số lượng tối thiểu của giá đặc biệt). CU duyệt đơn, xem thiếu hàng, rồi mới lên PO nhà cung cấp. KD không tạo PO |
| Mua hàng | PO theo NCC, ETA, chi phí nhập, giá vốn; theo dõi báo giá NCC Sắp hết / Hết hạn chờ KD / Chờ giá NCC mới |
| Giám đốc | Một hàng chờ cho 6 cửa duyệt (xem quy-trinh.md), nút Đồng ý / Từ chối |
| Kho | Tồn theo SKU/lô/kho, quét mã vạch, FEFO, chứng từ |
| Công nợ | Phải thu, phải trả, tuổi nợ, ghi thanh toán |
| Dịch vụ | Thiết bị đã bán, lịch bảo trì/hiệu chuẩn, phiếu dịch vụ, dự án tư vấn |
| Báo cáo | Doanh số, lãi gộp, tỉ lệ thắng báo giá và thầu |

## Luật nhắc việc

Chạy 7h sáng. Số ngày và bật/tắt nằm ở cài đặt của app, VH sửa trên màn, mọi lần sửa có log.

| Luật | Điều kiện | Báo trước | Ai nhận |
| --- | --- | --- | --- |
| Hạn báo giá | Nhu cầu chưa có Báo giá KH đã gửi | 2 ngày | KD |
| Theo báo giá | Báo giá Đã gửi, chưa có tương tác mới | sau 5 ngày | KD |
| Chưa có giá bán | Món yêu cầu có SKU nhưng không có Giá bán còn hạn: tự tạo Báo giá NCC nháp | ngay | CU |
| Yêu cầu đặc biệt chờ duyệt | Dòng Chờ duyệt quá 4 giờ làm việc | 4 giờ | Giám đốc |
| Báo giá NCC sắp hết | Còn 7 ngày hết hạn giữ giá; chỉ Giám đốc vô hiệu | 7 ngày | CU; Giám đốc chỉ khi báo giá NCC đang gắn Báo giá KH còn mở |
| Hết hạn chờ KD | Báo giá NCC hết hạn còn gắn Báo giá KH chưa có kết quả | mỗi 3 ngày, tối đa 10 ngày | KD, CU; quá hạn thì Giám đốc |
| Xin lại giá NCC | Đơn bán Chờ giá NCC mới | ngay, rồi mỗi 2 ngày | CU |
| Hàng về | Dòng đơn mua còn thiếu hàng (Còn thiếu lớn hơn 0) và có ETA | 3 ngày, và khi quá ETA | CU, KD |
| Kiểm kho tháng | Ngày làm việc cuối tháng | ngay, nhắc lại sau 3 ngày chưa xong | CU, Giám đốc |
| Bù hàng hủy | Phiếu Hủy ghi sổ: app tự tạo Dòng đơn mua bù nháp cho CU xác nhận | ngay | CU |
| Thiếu chứng từ | Lô gắn Thiếu chứng từ | mỗi 3 ngày | CU |
| Lô sắp hết hạn | Lô còn tồn sắp hết hạn dùng | 90 và 30 ngày | CU, KD |
| Tồn lâu | Lô Tồn lâu: tự tạo Giá KM Đề xuất | thứ Hai hằng tuần | CU, Giám đốc |
| Dưới tồn tối thiểu | Tồn SKU thấp hơn mức tối thiểu | ngay | CU |
| Thu tiền | Hóa đơn còn nợ, theo điều khoản có mốc tính | 3 ngày, rồi mỗi 7 ngày | TC, KD |
| Cam kết sản lượng sắp hết kỳ | Yêu cầu đặc biệt loại Cam kết sản lượng còn 60 ngày hết hạn mà Đã lấy chưa đủ; hết hạn mà thiếu thì TC lập hóa đơn điều chỉnh theo giá phạt | 60 ngày, rồi mỗi 14 ngày | KD (thúc khách), CU (giữ hàng gối đầu), TC |
| Nợ trên 6 tháng | Khách có hóa đơn quá hạn trên 6 tháng mà có đơn chờ xuất | ngay | TC, Giám đốc |
| Trả NCC | Hóa đơn mua còn nợ | 5 ngày | TC |
| Bảo trì, hiệu chuẩn | Thiết bị đến lần bảo trì kế (Chu kỳ bảo trì trên SKU) | 14 ngày | KT |
| Hết bảo hành | Thiết bị sắp hết bảo hành: chào gói bảo trì | 30 ngày | KT, KD |
| Việc đến hạn | Việc cần làm có hạn (gồm giấy phép TV, việc tiếp theo của Tương tác) | đúng ngày | người phụ trách |

Hoãn: Đóng thầu (năm đầu chưa dự thầu); Khách ngủ đông và Bán lặp lại (cần 6 tháng lịch sử; trước đó CRM chỉ hiện ô Khách im trên 90 ngày).

## Kỹ thuật

- Cache Postgres, xóa và dựng lại từ Notion được.
- Đợt 0 (A2, tag v0.2.0): bảng Postgres `users`, `user_roles`, `notion_cache` (khóa `(table_key, code)`, xóa mềm `deleted_at`), `sync_runs`. API Hono bind 127.0.0.1: `/health`, `/auth/login`, `/auth/me`, `/sync/status`, `/cache/:table`, `/cache/:table/:code`. Ma trận quyền đọc bảng và thứ tự kiểm 401 → 404 bảng → 403 quyền xem `reports/release_note.md` ở repo thucptd29/tci-bio_webapp-AI.
- Nơi host: chưa có; giai đoạn đầu chạy trên máy của chủ, chọn nơi host sau (chủ 29/11).
- Ghi Notion bằng token riêng của app, tra theo mã tự sinh, không bao giờ xóa trang; bản ghi đã khóa bị app chặn sửa.
- Giai đoạn đầu chỉ 3 founder dùng; 6 phòng là vai, một người giữ nhiều vai. Đăng nhập email công ty, phân quyền theo vai trò (Giám đốc, Sales, Kho, Kế toán, Kỹ thuật).
- Hóa đơn điện tử phát hành trên MISA hoặc cổng hóa đơn khác (ERP không phát hành); hóa đơn điều chỉnh cũng vậy, KD bấm Xin điều chỉnh hóa đơn trên màn của mình để TC xử lý; app xuất file Excel đơn bán, hóa đơn, thanh toán cho kế toán làm sổ thuế.
- Thu tiền: hạn hóa đơn tính theo Điều khoản thanh toán của Đơn bán (số ngày + mốc tính: giao, lắp hoặc hóa đơn). Khách có hóa đơn quá hạn trên 6 tháng thì Tài chính đề xuất chặn xuất hàng, Giám đốc quyết.

## AI trong app

AI làm việc ngay trong app (đọc email thành Nhu cầu nháp, đọc file báo giá NCC, soạn tin nhắc, trả lời câu hỏi về bản ghi). Mỗi lần gọi, app nạp luật chung `docs/rules/ai-rules.md` cộng file luật của đúng nghiệp vụ đang làm trong `docs/rules/` (bán hàng, cung ứng, kho, tài chính, dịch vụ, tư vấn). AI chỉ soạn nháp; người duyệt rồi mới ghi. Người sửa kết quả AI thì app ghi vào nhật ký để audit tuần viết luật mới.

## Lộ trình

1. Đợt 1, Nền tảng (owner VH): Việc cần làm, Người TCL, cài đặt, log, quyền; màn Hôm nay, nhắc 7h, CRM đọc Customer Hub.
2. Đợt 2, Bán hàng (KD, TV): Đơn bán, Dòng đơn bán, Giá khuyến mãi, Yêu cầu đặc biệt; cột mới ở Nhu cầu, Báo giá KH; nạp Product Hub và Price Hub; 2 loại báo giá; đơn tư vấn theo mốc.
3. Đợt 3, Cung ứng (CU, KT): Đơn mua NCC, Lô, Phiếu kho; vòng đời báo giá NCC; FEFO; kho ảo, hàng bắt buộc qua kho; kiểm kho tháng; tồn lâu.
4. Đợt 4, Tài chính và Dịch vụ (TC, KT): Hóa đơn, Thanh toán, Thiết bị khách, Phiếu dịch vụ; công nợ theo mốc; chặn xuất nợ trên 6 tháng; xuất Excel cho kế toán.

Mỗi đợt chạy thử ở Trial Hub bằng dữ liệu bịa; owner đưa 5 đến 10 ca test và ký "dùng được" trước khi lên Giám đốc.
