# Audit định kỳ và luật cho AI

Mục tiêu: thiết kế không bị đổi lặng lẽ, và khi AI làm sai thì luật được viết lại để lần sau không sai nữa.

## Vai trò thứ 7: Auditor

Đọc toàn bộ log của hệ thống, so với thiết kế trong `docs/database.md` và `docs/app.md`, ra báo cáo và đề xuất sửa luật. Quyền: chỉ đọc log và Notion; được mở PR sửa `docs/rules/` nhưng không tự merge. Chủ duyệt mọi thay đổi luật.

## Log phải có (append-only, không ai sửa)

| Log | Ghi gì | Nơi lưu |
| --- | --- | --- |
| Đồng bộ | Mỗi lần sync: bảng, số dòng đọc/ghi, lỗi | Postgres + file |
| Ghi Notion | Mỗi lệnh ghi: ai/AI nào, bảng, mã bản ghi, trước/sau | Postgres |
| Nhắc việc | Luật nào chạy, sinh việc nào, bỏ qua vì trùng | Postgres |
| Hành động người dùng | Đăng nhập, sửa, xuất PDF, đổi trạng thái | Postgres |
| Gọi AI | Model, phiên bản prompt, đầu vào (đã che dữ liệu nhạy cảm), đầu ra, token, chi phí, người duyệt | Postgres |
| Thay đổi cấu trúc Notion | Notion version history của các bảng | Notion |

## Chu kỳ

1. Hằng ngày (script, không cần AI): kiểm cứng. Tồn kho khác tổng dòng phiếu kho; bản ghi khóa bị sửa; trang Notion bị xóa; tên đơn nguyên/danh mục trùng; việc nhắc trùng; lô hết hạn chưa cảnh báo; báo giá đặc biệt lệch dấu vân tay hoặc lệch Yêu cầu đặc biệt đã duyệt; Nhu cầu quá 5 lần xin; PO hoặc đơn dùng Giá nhập hết hạn hay Vô hiệu; Giá nhập bị sửa đè; báo giá NCC Vô hiệu mà người duyệt không phải Giám đốc; giá KM hoặc giá đặc biệt xuất hiện trong Giá bán; link file không phải Google Drive/Docs.
2. Hằng tuần (AI đọc log): so cấu trúc Notion với `docs/database.md` (cột thêm, bớt, đổi kiểu), đọc log gọi AI để tìm câu trả lời sai, tổng hợp lỗi lặp lại.
3. Hằng tháng: soát toàn bộ thiết kế, xem luật nào thừa, mâu thuẫn hoặc thiếu.

## Quy trình sau mỗi lần audit

1. Báo cáo: `docs/audits/YYYY-MM-DD.md` gồm phát hiện, mức độ, bằng chứng (dòng log).
2. Mỗi lỗi do AI gây ra thành một luật cụ thể: "khi X thì không được làm Y, phải làm Z" kèm ví dụ sai và đúng.
3. Mở PR sửa `docs/rules/ai-rules.md`; chủ duyệt rồi mới merge.
4. Mọi AI vận hành (kể cả Claude Code trong repo) đọc `docs/rules/ai-rules.md` khi bắt đầu; file này được nạp vào prompt hệ thống của các lệnh gọi AI trong app.

## Đóng băng thiết kế

- Cấu trúc Notion và `docs/` chỉ đổi qua yêu cầu thay đổi: một PR có lý do, chủ duyệt, rồi mới sửa Notion, rồi cập nhật memory_.
- Auditor đánh dấu mọi thay đổi cấu trúc không có PR là vi phạm.

## Mô hình AI vận hành (ưu tiên rẻ)

Phần lớn việc chạy bằng code, không gọi AI: đồng bộ, nhắc việc, tính tồn kho, chọn lô FEFO, chấm thầu, kiểm cứng hằng ngày.

| Việc | Model | Ghi chú |
| --- | --- | --- |
| Đọc email/Zalo/yêu cầu báo giá thành Nhu cầu và Món yêu cầu, soạn tin nhắc việc, tóm tắt tương tác | claude-haiku-5-5 | Rẻ nhất; người xác nhận trước khi ghi |
| Audit hằng tuần: đọc log, tìm lỗi lặp, đề xuất luật | claude-sonnet-5-5 | Chạy 1 lần/tuần nên chi phí thấp |
| Thiết kế lại cấu trúc, xử lý ca mơ hồ Haiku bỏ cuộc | claude-sonnet-5-5, hiếm khi Opus | Chỉ khi chủ yêu cầu |

Cách giữ chi phí thấp: mặc định Haiku; chỉ nâng lên Sonnet khi Haiku báo không chắc hoặc kết quả không qua bước kiểm tra schema; đặt trần chi phí theo ngày và log mọi lần gọi để Auditor thấy.
