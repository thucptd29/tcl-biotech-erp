# Team build hệ thống

6 vai đầu chạy tuần tự khi xây; Auditor chạy định kỳ sau đó (xem docs/audit.md). Chạy tuần tự, mỗi vai trò xong để lại một handoff trong `docs/handoffs/NN-vai-tro.md`.

| # | Vai trò | Làm gì | Quyền | Đầu ra | Giao cho |
| --- | --- | --- | --- | --- | --- |
| 1 | Business Analyst | Đọc Notion hiện có, liệt kê nghiệp vụ, chỉ ra chỗ trống | Notion: chỉ đọc | Danh sách nghiệp vụ + khoảng trống | Data Architect |
| 2 | Data Architect | Thiết kế bảng, cột, khóa, quan hệ, quy tắc toàn vẹn | Notion: chỉ đọc | docs/database.md | Chủ duyệt, rồi Notion Builder |
| 3 | Notion Builder | Dựng bảng rỗng song song bộ cũ, view, nạp dữ liệu bằng script | Notion: tạo mới, không xóa | Bảng thật + cập nhật trang memory_ | App Architect |
| 4 | App Architect | Thiết kế màn hình, luồng, kiến trúc, đồng bộ Notion | GitHub: ghi docs/ | docs/app.md | Developer |
| 5 | Developer | Code script và webapp, test bằng dữ liệu bịa ở Trial Hub | GitHub: branch + PR | PR có test | Reviewer |
| 6 | Reviewer | Soát thiết kế và code với nghiệp vụ, luật khóa, rủi ro mất dữ liệu | Chỉ đọc, comment | Danh sách lỗi, việc cần chủ duyệt | Chủ |
| 7 | Auditor | Đọc toàn bộ log, so với thiết kế, báo lỗi, viết lại luật cho AI | Chỉ đọc log và Notion; mở PR sửa docs/rules | docs/audits/, docs/rules/ai-rules.md | Chủ duyệt |

Cửa duyệt của chủ: sau Data Architect (trước khi đụng Notion thật) và sau Reviewer (trước khi code lên dùng).

## Mẫu handoff

1. Đã xong: một câu.
2. Ở đâu: link trang Notion, file, PR.
3. Đã chốt: quyết định không bàn lại.
4. Còn mở: câu hỏi chưa có lời đáp.
5. Việc cho vai trò sau: tối đa 3 gạch đầu dòng.

## Owner nghiệp vụ

Mỗi nghiệp vụ có đúng một owner là trưởng phòng chủ quy trình (xem [docs/quy-trinh.md](../quy-trinh.md)). Owner quyết nghiệp vụ chạy thế nào; team ERP quyết cách dựng; Giám đốc duyệt ở 2 cửa trên.

| Nghiệp vụ | Owner | Đồng owner (chỉ bước của họ) | Đợt build |
| --- | --- | --- | --- |
| Nền tảng: Việc cần làm, màn Hôm nay, Người TCL, quyền | Vận hành số - Nhân sự (VH) | cả 6 phòng duyệt việc của mình | Đợt 1 |
| 1 Tư vấn - bán hàng | Kinh doanh (KD) | Tài chính - Kế toán (TC): duyệt công nợ | Đợt 2 |
| 8 Dự án tư vấn (chạy như Đơn bán dịch vụ) | Tư vấn - Tuân thủ (TV) | KD: báo giá, đơn | Đợt 2 |
| 3 + 4 Mua - nhập khẩu, Kho | Cung ứng (CU) | TC: hóa đơn mua, trả NCC; TV: giấy phép | Đợt 3 |
| 5 Giao hàng - lắp đặt | CU | Kỹ thuật - Dịch vụ (KT): lắp đặt, Thiết bị khách | Đợt 3 |
| 6 Hóa đơn - thu tiền | TC | KD: đòi nợ từ ngày 15 | Đợt 4 |
| 7 Bảo hành - bảo trì | KT | CU: linh kiện; KD: hợp đồng bảo trì | Đợt 4 |
| 2 Đấu thầu | KD | TV: hồ sơ pháp lý | Hoãn |

| Vai team ERP | Owner đưa vào | Owner duyệt |
| --- | --- | --- |
| Business Analyst | Quy trình đang chạy thật, mẫu chứng từ, 3-5 ca thực tế | Bản mô tả nghiệp vụ của phòng |
| Data Architect | Cột nào bước nào dùng | Bảng, cột của phòng; cột không ai dùng thì bỏ |
| Notion Builder | Dữ liệu gốc đã làm sạch | Kết quả nạp: đếm dòng, soi 10 dòng |
| App Architect | Việc hằng ngày, thứ tự ưu tiên | Màn hình, luồng của phòng |
| Developer | 5-10 ca test input → output mong đợi, dữ liệu bịa ở Trial Hub | Không duyệt code |
| Reviewer | Chạy thử đủ ca test | Ký "dùng được" trước khi lên Giám đốc |
| Auditor | Giải thích lỗi thuộc nghiệp vụ | Luật AI mới đụng tới nghiệp vụ của phòng |

Luật: yêu cầu thay đổi từ phòng khác qua owner trước rồi mới thành PR; owner không tự sửa cấu trúc Notion; owner trả lời team ERP trong 1 ngày làm việc, quá hạn thì team làm theo đề xuất đã ghi; VH là đầu mối, không quyết nghiệp vụ thay owner.
