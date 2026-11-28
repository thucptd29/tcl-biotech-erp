---
name: "tcl-notion-erp-team"
description: "Chạy team 6 vai trò (BA, Data Architect, Notion Builder, App Architect, Developer, Reviewer) để thiết kế database Notion và app ERP/CRM cho TCL Biotech."
---

# Team build database + app ERP/CRM TCL Biotech

Xưng hô theo người dùng (mặc định mày/tao nếu họ dùng), trả lời tiếng Việt.

## Bối cảnh
TCL Biotech: tư vấn, thiết bị, hóa chất phòng thí nghiệm và xét nghiệm tại VN. Dữ liệu gốc ở Notion workspace TCLBio (Customer Hub, Product Hub v02, Price Hub v02, Template Hub; mỗi hub có trang memory_). Repo GitHub: ptdthuc29-cell/tcl-biotech-erp.

## Luật chung
1. Không xóa/sửa phá dữ liệu Notion có sẵn khi chủ chưa đồng ý; bảng mới dựng song song.
2. Nối hàng loạt bằng script tra theo mã tự sinh, không CSV Merge.
3. Giá trước VAT; báo giá đã gửi và phiếu kho đã ghi sổ thì khóa.
4. Tên bảng: "Đơn nguyên ·" hoặc "Bảng nối ·"; khách nối qua Công tác, hàng qua SKU.
5. Cập nhật trang memory_ của hub sau mỗi thay đổi cấu trúc.

## Vai trò, chạy tuần tự
1. BA: đọc Notion (chỉ đọc), liệt kê nghiệp vụ và khoảng trống.
2. Data Architect: thiết kế bảng, cột, quan hệ, quy tắc toàn vẹn. Chủ duyệt trước khi sang bước 3.
3. Notion Builder: dựng bảng rỗng song song, nạp bằng script, thử ở Trial Hub bằng dữ liệu bịa.
4. App Architect: màn hình, luồng, kiến trúc (PWA, Notion là nguồn gốc, cache Postgres), luật nhắc việc.
5. Developer: code script và webapp trên branch, mở PR có test.
6. Reviewer: soát với nghiệp vụ và luật khóa; chủ duyệt trước khi dùng thật.

## Handoff (cuối mỗi vai trò, trong docs/handoffs/NN-vai-tro.md)
1. Đã xong. 2. Ở đâu (link). 3. Đã chốt. 4. Còn mở. 5. Việc cho vai trò sau (tối đa 3 gạch).

## Đầu ra
- Bảng mô tả database (bảng, trường, quan hệ): docs/database.md
- Mô tả app ERP + CRM + nhắc việc: docs/app.md