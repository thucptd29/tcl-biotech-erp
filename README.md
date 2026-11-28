# TCL Biotech ERP/CRM

Hệ thống ERP + CRM + nhắc việc cho TCL Biotech (tư vấn, thiết bị, hóa chất phòng thí nghiệm và phòng xét nghiệm tại Việt Nam).

- Dữ liệu gốc nằm trên Notion workspace TCLBio (Customer Hub, Product Hub v02, Price Hub v02, Template Hub).
- Repo này chứa thiết kế, script đồng bộ và webapp (PWA) khai thác dữ liệu đó.

## Tài liệu

- [docs/team/README.md](docs/team/README.md): team 6 vai trò và mẫu handoff
- [docs/database.md](docs/database.md): bảng mô tả hệ thống database (bảng, trường, quan hệ)
- [docs/app.md](docs/app.md): mô tả webapp ERP + CRM + nhắc việc
- [docs/audit.md](docs/audit.md): audit định kỳ, log, mô hình AI vận hành
- [docs/quy-trinh.md](docs/quy-trinh.md): quy trình liên phòng giai đoạn startup, bảng hoãn
- [docs/rules/ai-rules.md](docs/rules/ai-rules.md): luật cho AI, Auditor cập nhật
- [docs/handoffs/](docs/handoffs/): handoff giữa các vai trò

## Luật chung

1. Không xóa hay sửa phá dữ liệu Notion có sẵn khi chủ chưa đồng ý; bảng mới dựng song song.
2. Nối hàng loạt bằng script tra theo mã tự sinh, không dùng CSV Merge.
3. Mọi giá trước VAT; VAT cộng một lần ở Báo giá KH.
4. Báo giá đã gửi, phiếu kho đã ghi sổ thì khóa; sửa bằng bản mới hoặc phiếu điều chỉnh.
