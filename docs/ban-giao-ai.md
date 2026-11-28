# Bàn giao dự án TCL Biotech ERP/CRM (bản cho AI tiếp quản)

Ngày 28/11/2026. File này đủ để một AI khác (ChatGPT) làm tiếp mà không cần đọc lịch sử chat. Đọc hết trước khi làm. Phần 1 đến 3 là bối cảnh, luật làm việc và tình trạng; các phụ lục sau đó là thiết kế đã chốt, chép nguyên từ repo (nhánh `docs/he-thong-chot`, PR #3).

## 1. Bối cảnh

- Công ty: TCL Biotech, startup Việt Nam: tư vấn phòng thí nghiệm, bán thiết bị, hóa chất, vật tư lab và xét nghiệm. Hàng nhập khẩu, giao sau đơn thường hơn 3 tháng.
- Chủ: Tony (Đăng Thức), Giám đốc. Xưng hô với chủ: chủ gọi AI là "mày", AI tự xưng "tao", trả lời tiếng Việt, văn tự nhiên, câu đầy đủ, không gạch đầu dòng vụn. Lần đầu nhắc phòng ban thì ghi đủ tên rồi mới viết tắt.
- Mục tiêu: hệ thống ERP + CRM + nhắc việc. Dữ liệu gốc trên Notion (workspace TCLBio), webapp PWA đọc qua cache Postgres. File lưu trên Google Drive, Notion chỉ giữ link.
- Notion TCLBio đang có: Customer Hub (648 tổ chức, 1.201 người, 1.238 thẻ Công tác), Product Hub v02, Price Hub v02, Template Hub, Trial Hub (dữ liệu bịa để thử). Mỗi hub có trang `memory_`. Chưa dựng bảng mới nào trên Notion thật.
- Repo GitHub: `ptdthuc29-cell/tcl-biotech-erp`. PR #1 (thiết kế ban đầu, nhánh `docs/thiet-ke-ban-dau`) ← PR #2 (quy trình liên phòng, owner, nhánh `claude/project-thread-03n71b`) ← PR #3 (gộp yêu cầu mới, nhánh `docs/he-thong-chot`). Chưa PR nào merge. Merge theo thứ tự 1, 2, 3 sau khi chủ duyệt.
- 6 phòng: Kinh doanh (KD), Cung ứng (CU), Kỹ thuật - Dịch vụ (KT), Tư vấn - Tuân thủ (TV), Tài chính - Kế toán (TC), Vận hành số - Nhân sự (VH). Chưa biết người thật giữ vai nào.

## 2. Luật cứng khi làm việc (không được vi phạm)

1. Không xóa, không sửa phá dữ liệu Notion đang có khi chủ chưa đồng ý. Bảng mới dựng song song, chỉ thêm cột, không đổi cột cũ.
2. Nối bản ghi hàng loạt bằng script tra theo mã tự sinh. Không dùng CSV Merge (đã từng nối nhầm vì tên trùng).
3. Giá luôn trước VAT. Giá khuyến mãi và giá đặc biệt KHÔNG BAO GIỜ ghi vào bảng Giá bán.
4. Tên bảng: "Đơn nguyên ·" hoặc "Bảng nối ·". Khách luôn nối qua Công tác, hàng luôn nối qua SKU. Mã tự sinh làm khóa.
5. Google Drive: chỉ được đọc. KHÔNG tạo thư mục hay file trên Drive cho tới khi chủ ra lệnh.
6. Gmail: không đọc, trừ khi chủ yêu cầu lại.
7. Mọi thay đổi cấu trúc đi qua PR trên repo, chủ duyệt. Chủ duyệt ở 2 cửa: sau Data Architect (trước khi đụng Notion thật) và sau Reviewer (trước khi dùng thật).
8. Hạn chế phình dữ liệu: bảng hay cột không nghiệp vụ nào dùng thì bỏ hoặc hoãn. Ưu tiên cột công thức và view thay vì bảng mới.
9. Team ERP có 7 vai chạy tuần tự: BA, Data Architect, Notion Builder, App Architect, Developer, Reviewer, Auditor. Mỗi vai xong việc viết handoff 5 dòng ở `docs/handoffs/NN-vai-tro.md`: Đã xong, Ở đâu, Đã chốt, Còn mở, Việc cho vai sau (tối đa 3 gạch).
10. Owner (trưởng phòng) quyết nghiệp vụ, team ERP quyết cách dựng. Yêu cầu từ phòng khác phải qua owner trước.
11. Sau mỗi thay đổi cấu trúc Notion, cập nhật trang `memory_` của hub.
12. Audit: log chỉ thêm, không sửa. Mỗi lỗi AI thành một luật "khi X thì không được Y, phải Z" ghi vào `docs/rules/ai-rules.md` qua PR.

## 3. Tình trạng và việc tiếp theo

**Đã xong (chỉ là thiết kế, chưa dựng gì):** thiết kế database, app, audit, workflow 8 nghiệp vụ, hệ thống Drive mới (chưa tạo), quy trình liên phòng, owner, yêu cầu báo cáo từng phòng, dashboard mẫu KD/CU/CRM (bản HTML dữ liệu giả), luật giá khuyến mãi, giá đặc biệt, 2 loại báo giá, vòng đời báo giá NCC, hàng tồn lâu. Bản gộp cuối cùng nằm ở các phụ lục dưới đây, bắt đầu từ `docs/database.md`.

**Chủ đã chốt 28/11 (không hỏi lại):**

1. Xin chính sách bán hàng gộp vào bảng Yêu cầu đặc biệt (tên cũ: Giá đặc biệt), có cột Loại. Mỗi yêu cầu đã duyệt nối thẳng vào báo giá đặc biệt như một thuộc tính; trang khách đọc chính sách còn hạn từ bảng này.
2. Cung ứng duyệt Giá nhập và xác nhận PO có đơn; Giám đốc chỉ vào ở 6 cửa duyệt. Tạm thời trưởng phòng Cung ứng là Tony.
3. Luật nhắc và nhật ký sửa kết quả AI để trong app (Postgres), không lên Notion. Chủ muốn AI tham gia ngay trong app và đọc được luật của từng nghiệp vụ: luật viết theo nghiệp vụ trong `docs/rules/`, app nạp đúng file mỗi lần gọi AI. Các file luật theo nghiệp vụ CHƯA viết, đây là việc tiếp theo.
4. Hệ số giá dealer/end user chênh 20%, cho cả hàng TCL tự nhập khẩu và hàng mua lại trong nước. Ngưỡng lãi gộp: 50% với đơn hàng nhập khẩu, 15% với đơn hàng mua trong nước. Lãi gộp % = (giá bán trừ giá vốn) chia giá bán.
5. Duyệt 12 cột owner đề xuất, trừ cột Mã giá đặc biệt trên Đơn bán.
6. Dùng My Drive, sau này mới chuyển Shared Drive. Nhắc việc qua email (có thể thêm Slack). Hiện chỉ 3 founder dùng, 6 phòng là vai. Tiền tố mã hợp đồng là HD.

7. Số lượng tối thiểu của giá đặc biệt và luồng đơn (chủ 28/11 tối): Yêu cầu đặc biệt loại Giá ghi Số lượng tối thiểu áp dụng. KD lên đơn kế thừa từ báo giá standard thì sửa số lượng tự do; kế thừa từ báo giá đặc biệt thì vẫn sửa như thường nhưng nút Nộp CU chặn nếu thấp hơn mức tối thiểu. Luồng: KD xác nhận Đơn bán → Nộp CU → CU duyệt → CU lên PO nhà cung cấp; KD không tạo PO NCC. Chỗ nào trong tài liệu owner ghi "PO nháp do KD tạo" thì coi là sai.

8. Hợp đồng nguyên tắc cam kết sản lượng (chủ 28/11 tối): khách cam kết lấy tổng một số lượng trong năm tài chính để hưởng giá, giao nhiều đơn, CU giữ hàng gối đầu. Còn 2 tháng hết kỳ mà chưa lấy đủ thì KD phải thúc khách, nếu không thì thanh toán bị áp mức giá phạt. Đã ghi bằng loại Cam kết sản lượng trong Yêu cầu đặc biệt (4 cột riêng), không thêm bảng Hợp đồng; luật nhắc 60 ngày; PO trữ cho cam kết không cần cửa duyệt PO trữ riêng. Mức giá phạt do chủ ghi từng hợp đồng.

9. Tỷ giá và chi phí nhập về muộn (chủ 28/11 tối): không thêm cột tỷ giá, tiền tệ hay ô Chốt chi phí vào Đơn mua NCC, không kiểm lại lãi gộp khi chi phí về. Thay vào đó khi tính giá vốn để kiểm lãi gộp, hàng nhập khẩu cộng dự phòng 15% (hệ số trong cài đặt app); hàng mua trong nước không dự phòng. Đây là cách AI hiểu câu của chủ; nếu chủ nói khác thì sửa.

10. Hàng về thiếu hoặc hỏng (chủ 28/11 tối): nhập đủ số lượng vào kho, hủy phần hỏng bằng phiếu Hủy, app tự tạo Dòng đơn mua bù nháp cho Cung ứng xác nhận (không tự gửi NCC). Thêm 3 cột vào Dòng đơn mua: Đã nhận, Còn thiếu, Dòng bù cho.

11. Lô thiếu COA (chủ 28/11 tối): cột Thiếu chứng từ đổi thành chọn nhiều (CO, CQ, COA, MSDS). Lô thiếu COA không được xuất, trừ khi KD ghi khách đồng ý nhận COA sau.

## 3b. Hai bộ tài liệu cần đọc cùng nhau

Có hai bộ bàn giao trên hai nhánh, đọc cả hai:
- Bộ thiết kế (file này và các phụ lục): nhánh `docs/he-thong-chot`, PR #3.
- Bộ dashboard mẫu: thư mục `docs/handoff-dashboard/` trên nhánh `claude/project-thread-03n71b` (PR #2, commit 6ae63a5). Bắt đầu từ `docs/handoff-dashboard/README.md` (thứ tự đọc), gồm mô tả dashboard, quyết định và giả định, yêu cầu owner, JD 6 trưởng phòng, tên bài test, skills và `dashboard-mau.html` (bản 19, đã có loại Cam kết sản lượng).
- Cách hợp nhất: PR #3 đã merge nhánh PR #2 vào, nên nhánh `docs/he-thong-chot` chứa cả hai bộ. Chưa nhánh nào merge vào main. Merge theo thứ tự PR #1, PR #2, PR #3 (PR #3 nhắm vào nhánh PR #2). Nếu hai bộ nói khác nhau, bộ thiết kế trong file này (chốt sau, có quyết định mới nhất của chủ) thắng; ghi lại chỗ lệch cho chủ.

12. Đợt xin duyệt (chủ 28/11 tối): Lần xin là số đợt gửi duyệt của một Nhu cầu; đợt 6 chuyển Giám đốc quyết, có log.
13. Giá sàn chỉ áp cho báo giá standard. Giá KM và đặc biệt không bị sàn nhưng không được lỗ: đơn giá phải không thấp hơn giá vốn (hàng nhập có dự phòng 15%), thấp hơn thì chặn và chuyển Giám đốc.
14. Đơn bán được tạo ở trạng thái Chờ giá NCC mới khi giá nhập hết hạn; CU không xác nhận PO NCC trên giá hết hạn hoặc Vô hiệu.
15. Báo giá NCC sắp hết hạn 7 ngày chỉ báo Giám đốc khi đang gắn Báo giá KH còn mở.
16. Thanh toán: có cọc, nhiều đợt, nối Đơn bán/Đơn mua NCC; chênh dưới 100.000đ coi là tất toán.
17. Tên khách trên báo giá kế thừa từ Nhu cầu, không sửa trên báo giá. Địa chỉ giao khóa từ lúc tạo báo giá, người liên hệ bên khách cũng khóa từ lúc tạo báo giá; sai thì tạo bản mới.
18. "Giám đốc" là bất kỳ một trong 3 founder ngang cấp Tony.
19. Mọi Giá KM đều do Giám đốc duyệt, Cung ứng không duyệt KM.
20. Giá vốn để tính lãi gộp được chốt khi KD lên đơn, có dự phòng tỷ giá 15% cả năm, không tính lại sau đó; không thêm cột.
21. Kho (chủ 28/11 tối): hàng bắt buộc qua kho trước khi xuất; giai đoạn đầu dùng Kho ảo (giá trị cột Điểm, không thêm bảng), hàng giao thẳng cũng ghi nhập Kho ảo rồi xuất ngay; kho thật nối sau. Kiểm kho hằng tháng bằng phiếu Kiểm, chênh lệch phải có phiếu điều chỉnh do Giám đốc duyệt.
22. Chốt 29/11: 3 founder là Tony, Cương, Lương; kiểm kho không cho phép chênh lệch (mọi lệch qua phiếu điều chỉnh, Giám đốc duyệt); app chạy trên máy của chủ trước, chưa có nơi host.
23. Hóa đơn điện tử phát hành trên MISA hoặc cổng khác; ERP chỉ ghi số và theo dõi công nợ. KD có nút Xin điều chỉnh hóa đơn. Phiếu kho thêm loại Hủy, Trả hàng.

**Chưa làm:** PR #1, #2, #3 chưa merge (chờ chủ). Chưa tạo gì trên Notion thật hay Drive. Hỏi chủ trước khi merge hay dựng bảng.

**Việc tiếp theo sau khi chủ duyệt:**

1. Xin chủ merge PR #1, #2, #3 theo thứ tự (docs đã cập nhật theo quyết định trên).
2. Notion Builder: dựng 15 bảng rỗng song song theo thứ tự đợt 1 đến 4, thêm 32 cột vào bảng v02, chạy thử ở Trial Hub bằng dữ liệu bịa, cập nhật `memory_`.
3. Viết file luật theo từng nghiệp vụ trong `docs/rules/` (bán hàng, cung ứng, kho, tài chính, dịch vụ, tư vấn), rút từ quy tắc toàn vẹn và quy trình liên phòng.
4. Developer: dựng khung webapp (Next.js + TypeScript), sync worker, màn Hôm nay, rồi từng đợt; mỗi đợt owner đưa 5 đến 10 ca test và ký "dùng được".
5. Sửa dashboard mẫu cho khớp: form báo giá NCC nhắc 7 ngày (không phải 5); báo giá standard có dòng dưới sàn thì hiện nút xin giá đặc biệt, không lưu nháp chờ duyệt; form xin giá đặc biệt chọn Nhu cầu trước rồi chọn dòng hàng, không gõ mã SKU; bỏ bước "Tài chính ghi nhận" giá đặc biệt; mã đơn bán giữ DB-YYNNNN.

**Tài liệu gốc (Claude Docs, chỉ chủ mở được, AI khác không đọc được link):** Thiết kế đầy đủ https://claude.ai/artifact/U25H28JfJxtz2evW3XAAPu ; Quy trình liên phòng https://claude.ai/artifact/E7ydxmyCnYoCaqspoQuzuc ; Yêu cầu báo cáo của owner https://claude.ai/artifact/D8VJtLvvUL7YZryzEeMGpz ; Review tổng https://claude.ai/artifact/1PtBomAv1sVUVmN9aEjdi5 . Nội dung chốt của các tài liệu này đã chép vào các phụ lục dưới.

---

## Phụ lục: `docs/database.md`

## Hệ thống database TCL Biotech

Gồm 26 bảng v02 đang có trên Notion (Customer Hub, Product Hub v02, Price Hub v02, Template Hub) cộng 24 bảng mới (22 bảng thiết kế ban đầu + 2 bảng giá thêm 28/11); giai đoạn startup dựng 15. Bản đầy đủ có trong tài liệu thiết kế của dự án; file này là bản lưu trong repo.

Quy tắc: tên "Đơn nguyên ·" hoặc "Bảng nối ·"; mã tự sinh làm khóa; khách nối qua Công tác; mặt hàng nối qua SKU; giá trước VAT.

### Bảng mới

| Hub | Bảng | Một dòng là | Mã | Nối tới |
| --- | --- | --- | --- | --- |
| Sales | Bảng nối · Cơ hội | 1 thương vụ đang theo | CH-YYNNNN | Công tác, Nhu cầu, Báo giá KH, Gói thầu, Người TCL |
| Sales | Đơn nguyên · Gói thầu | 1 gói thầu công khai | GT-YYNNNN | Tổ chức (bên mời), Nhu cầu, Cơ hội |
| Sales | Đơn nguyên · Hợp đồng | 1 hợp đồng ký | HD-YYNNNN | Công tác, Tổ chức, Báo giá KH, Gói thầu |
| Sales | Bảng nối · Đơn bán | 1 đơn khách đặt | DB-YYNNNN | Công tác, Hợp đồng, Báo giá KH, Cơ hội |
| Sales | Bảng nối · Dòng đơn bán | 1 SKU trong đơn | tự ghép | Đơn bán, SKU, Dòng báo giá KH, Dòng đơn mua |
| Supply | Bảng nối · Đơn mua NCC | 1 PO | PO-YYNNNN | Tổ chức (NCC), Quan hệ phân phối, Báo giá NCC, Đơn bán |
| Supply | Bảng nối · Dòng đơn mua | 1 SKU trong PO | tự ghép | Đơn mua NCC, SKU, Giá nhập, Dòng đơn bán |
| Supply | Bảng nối · Chi phí nhập | 1 khoản phí của 1 lô nhập | tự ghép | Đơn mua NCC, Phiếu kho |
| Kho | Đơn nguyên · Kho | 1 điểm chứa hàng | KHO-NN | không nối đi |
| Kho | Đơn nguyên · Lô | 1 lô của 1 SKU (số lô, serial, hạn dùng) | LÔ-YYNNNN | SKU, Kho, Dòng đơn mua |
| Kho | Bảng nối · Phiếu kho | 1 lần nhập/xuất/chuyển/kiểm | PK-YYNNNN | Đơn mua NCC hoặc Đơn bán, Kho |
| Kho | Bảng nối · Dòng phiếu kho | 1 lô × 1 phiếu, số lượng có dấu | tự ghép | Phiếu kho, Lô, Dòng đơn bán/mua |
| Kho | Bảng nối · Chứng từ | 1 file CO, CQ, COA, MSDS | tự ghép | Lô, Đơn mua NCC, SKU |
| Finance | Bảng nối · Hóa đơn | 1 hóa đơn bán hoặc mua | HDN-YYNNNN | Đơn bán hoặc Đơn mua NCC, Tổ chức |
| Finance | Bảng nối · Thanh toán | 1 lần tiền vào/ra | TT-YYNNNN | Hóa đơn |
| Service | Đơn nguyên · Thiết bị khách | 1 máy đang ở lab khách | TB-YYNNNN | SKU, Lô, Tổ chức, Công tác, Đơn bán |
| Service | Bảng nối · Phiếu dịch vụ | 1 lần lắp đặt/đào tạo/bảo trì/hiệu chuẩn/sửa | DV-YYNNNN | Thiết bị khách, Công tác, Người TCL |
| Service | Đơn nguyên · Dự án tư vấn | 1 hợp đồng tư vấn | DA-YYNNNN | Hợp đồng, Công tác, Quy trình |
| Service | Bảng nối · Mốc dự án | 1 mốc bàn giao | tự ghép | Dự án tư vấn, Hóa đơn |
| Work | Bảng nối · Việc cần làm | 1 việc có hạn | VIEC-NNNNN | Người TCL + một bản ghi nguồn bất kỳ |
| Price | Bảng nối · Giá khuyến mãi | 1 mức giá KM cho 1 lô hoặc 1 SKU trong 1 khoảng thời gian | KM-YYNNNN | Lô, SKU |
| Price | Bảng nối · Yêu cầu đặc biệt | 1 lần xin giá hoặc chính sách riêng cho 1 khách trong 1 Nhu cầu; chính dòng này là yêu cầu duyệt | GDB-YYNNNN | Công tác, SKU, Nhu cầu, Dòng báo giá KH |
| Work | Đơn nguyên · Luật nhắc | 1 luật tự sinh việc | LN-NN | không nối đi |
| Work | Đơn nguyên · Người TCL | 1 nhân sự TCL | NV-NN | Người (nếu cần) |

### Giai đoạn startup (chủ duyệt 28/11/2026)

Dựng 15 bảng (13 bảng duyệt 28/11 + Giá khuyến mãi + Yêu cầu đặc biệt), hoãn 9. Bảng hoãn vẫn giữ thiết kế ở trên, chưa dựng trên Notion; mở lại qua PR khi đạt điều kiện. Chi tiết quy trình liên phòng: [quy-trinh.md](quy-trinh.md).

Dựng: Giá khuyến mãi, Yêu cầu đặc biệt, Đơn bán, Dòng đơn bán, Đơn mua NCC, Dòng đơn mua, Lô, Phiếu kho, Dòng phiếu kho, Hóa đơn, Thanh toán, Thiết bị khách, Phiếu dịch vụ, Việc cần làm, Người TCL.

| Bảng hoãn | Thay bằng | Mở lại khi |
| --- | --- | --- |
| Cơ hội | Báo giá KH Đã gửi chưa thành đơn | Từ 3 sales, hoặc thương vụ trước đơn kéo quá 3 tháng nhiều |
| Gói thầu | Không dùng; bán qua nhà thầu khác thì gắn vào Nhu cầu | Bắt đầu dự thầu trực tiếp |
| Hợp đồng | Số PO/hợp đồng khách + link file trên Đơn bán | Một hợp đồng sinh nhiều đơn |
| Chi phí nhập | Tổng chi phí nhập + link file Excel chi tiết trên PO | Cần so chi phí từng hãng logistics |
| Kho | Cột Điểm trên Phiếu kho (Kho ảo / Kho TCL, Kho ảo là giá trị mặc định lúc đầu) | Có kho ảo trước, kho thật nối sau |
| Chứng từ | Link thư mục Drive trên Lô, file `{Số lô}_{CO,CQ,COA,MSDS}` | Thường xuyên phải tra chứng từ theo SKU |
| Dự án tư vấn | Đơn bán dịch vụ, mỗi mốc một Dòng đơn bán | Từ 3 dự án song song |
| Mốc dự án | Dòng đơn bán + Việc cần làm | Cùng lúc với Dự án tư vấn |
| Luật nhắc | Luật viết trong code, liệt kê ở docs/app.md; số ngày và bật/tắt lưu ở cài đặt của app (Postgres), VH sửa trên màn, có log | Cần luật do người không code tự viết |

Cột tối thiểu trên bảng dựng (dòng có dấu * là đề xuất của owner, Giám đốc đã duyệt 28/11):

| Bảng | Cột |
| --- | --- |
| Đơn bán | Số PO/hợp đồng khách, Link file, Ngày khách cần, Điều khoản thanh toán (số ngày + mốc tính), Cần lắp đặt; *Bảo hành (tháng), Bảo trì, Điều kiện giao, Hạn dùng tối thiểu. Loại đơn (công thức tra từ Loại của Báo giá KH: Standard hoặc Đặc biệt). Trạng thái: Nháp (KD sửa), Đã nộp CU, CU đã duyệt, Trả lại KD, Chờ giá NCC mới, *Được xuất, *Chờ Giám đốc |
| Đơn mua NCC | Tổng chi phí nhập (VNĐ), Link file chi tiết chi phí nhập |
| Dòng đơn mua | Đã nhận (rollup Dòng phiếu kho nhập), Còn thiếu (công thức = Số lượng đặt trừ Đã nhận), Dòng bù cho (nối về chính bảng này, dùng cho dòng đặt bù hàng hủy) |
| Lô | Link chứng từ, Thiếu chứng từ (chọn nhiều: CO, CQ, COA, MSDS), Ngày nhập, Ngày xuất bán gần nhất, Số ngày không bán, Tồn lâu (4 cột cuối là công thức) |
| Phiếu kho | Điểm (Kho ảo / Kho TCL, Kho ảo là giá trị mặc định lúc đầu), Link biên bản, Mã vận đơn; *loại phiếu thêm Hủy, Trả hàng |
| Dòng phiếu kho | *Lý do không theo FEFO |
| Hóa đơn | *Tiền tệ, Tỷ giá, Điều chỉnh cho (nối về chính bảng Hóa đơn, cho phép số tiền âm). Hóa đơn điện tử phát hành trên MISA hoặc cổng hóa đơn khác, ERP chỉ ghi lại số hóa đơn và theo dõi công nợ; KD có nút Xin điều chỉnh hóa đơn trên màn của mình, tạo Việc cần làm cho TC phát hành hóa đơn điều chỉnh trên MISA rồi nhập số vào ERP |
| Thanh toán | Ngày, Số tiền, Hình thức, Hóa đơn; Đơn bán, Đơn mua NCC (cho tiền cọc và trả trước, khi chưa có hóa đơn); *Tiền tệ, Tỷ giá. Gộp nhiều hóa đơn thì tách thành nhiều dòng Thanh toán. Ngưỡng cài đặt trong app: nợ còn lại dưới 100.000 đồng thì tất toán kèm lý do, không nhắc và không chặn xuất |
| Phiếu dịch vụ | *Giờ phản hồi, Ngày hẹn, Trong bảo hành, Link biên bản, Đơn bán |
| Giá khuyến mãi | Lý do (Cận date, Tồn lâu, Thanh lý, Chương trình), Giá KM trước VAT, % so Giá bán, Từ ngày, Đến ngày (không quá hạn dùng của lô), Số lượng tối đa, Đã bán, Trạng thái (Đề xuất, Đã duyệt, Hết hiệu lực), Người duyệt |
| Yêu cầu đặc biệt | Loại (Giá, Cam kết sản lượng, Công nợ, Bảo hành, Bảo trì, Tặng hàng, Xuất hóa đơn hàng không nhập, Chăm sóc khách, Giao chậm), Nội dung, Đơn giá đặc biệt trước VAT, Số lượng tối thiểu được áp dụng (bắt buộc với loại Giá), Số lượng, Giá sàn lúc xin, Lý do, Khả năng thành công %, Giá trị ảnh hưởng, Link file, Hiệu lực đến, Dùng một lần, Lần xin (số thứ tự đợt gửi duyệt trong một Nhu cầu; từ đợt 6 chuyển Giám đốc quyết), Trạng thái (Chờ duyệt, Đã duyệt, Từ chối, Đã dùng, Hết hạn), Người duyệt, Ngày duyệt |

Loại Cam kết sản lượng (hợp đồng nguyên tắc, chủ 28/11): khách cam kết lấy tổng một số lượng trong một kỳ (thường năm tài chính) để hưởng giá đặc biệt; giao thành nhiều đơn, CU giữ hàng gối đầu. Dùng chung bảng Yêu cầu đặc biệt, thêm 4 cột chỉ dùng cho loại này: Tổng số lượng cam kết, Đã lấy (rollup Số lượng từ Dòng đơn bán gắn yêu cầu này), Còn phải lấy (công thức), Đơn giá nếu không đạt cam kết (mức giá phạt, trước VAT). Hạn cam kết dùng cột Hiệu lực đến. Loại này không đặt Dùng một lần, và tính một lần xin trong giới hạn 5 lần. Mỗi Đơn bán thuộc hợp đồng nối về yêu cầu này nên một báo giá đặc biệt sinh được nhiều đơn.

Không thêm cột Mã giá đặc biệt trên Đơn bán: Dòng đơn bán kế thừa Yêu cầu đặc biệt từ Dòng báo giá KH. Nhật ký người sửa kết quả AI nằm trong log của app, không thành bảng Notion.

Cột v02 hoãn: Báo giá KH.Cơ hội, Nhu cầu.Cơ hội, Tương tác.Cơ hội, Nhu cầu.Gói thầu, Hàng khách đang dùng.Dòng đơn bán. Thầu (bán qua nhà thầu khác) ghi ở Nhu cầu với Nhãn Thầu.

### Thêm cột vào bảng v02 (không đổi cột cũ, tổng 32 cột)

| Bảng | Thêm | Vì sao |
| --- | --- | --- |
| Nhu cầu | TCL có hàng (Có, Chưa có), Hướng (Hàng hóa, Dịch vụ tư vấn), Nhãn Thầu, Nguồn thầu (Đã khai phá, Chào đại), Link file | Ghi mọi nhu cầu, kể cả hàng chưa có; thầu ghi ở đây khi chưa có bảng Gói thầu |
| Món yêu cầu | cho phép SKU trống, chỉ có Loại hàng | Món TCL chưa có vẫn ghi được |
| Phương án chào | Kỹ thuật duyệt, Ngày duyệt | Kỹ thuật xác nhận cấu hình trước báo giá |
| Báo giá KH | Đơn bán (nối được nhiều đơn), Nhu cầu, Loại (Standard, Đặc biệt), Yêu cầu đặc biệt (nối nhiều dòng), Dấu vân tay, File PDF | Hai loại báo giá, lần ngược được từ PDF |
| Dòng báo giá KH | Giá sàn (chụp từ Giá bán), Dưới giá sàn, Nguồn giá (Giá bán, KM, Đặc biệt), Giá KM, Yêu cầu đặc biệt | Chọn giá bằng script; thay cột Đơn giá đặc biệt + Duyệt cũ |
| Báo giá NCC | Nguồn hàng (Nhập khẩu, Trong nước), Tình trạng giá (Còn hạn, Sắp hết, Hết hạn chờ KD, Vô hiệu), Hạn chốt KD (= Hạn giữ giá + 10 ngày), Người duyệt vô hiệu (chỉ Giám đốc), Ngày vô hiệu | Vòng đời báo giá NCC |
| Giá nhập | Thay bằng (nối tới dòng Giá nhập mới); trạng thái thêm Vô hiệu | Giá mới là dòng mới, không sửa đè |
| Tương tác | Việc cần làm | "Việc tiếp theo" thành việc thật có hạn |
| SKU | Bảo quản, Có hạn dùng, Quản lý serial, Tồn tối thiểu; *Mã hãng, Chu kỳ bảo trì, Cần giấy phép nhập | Kho, PO tiếng Anh, lịch bảo trì, giấy phép |

### Quyết định của chủ 28/11 (chủ duyệt bảng mục 0 của bản review tổng)

1. Xin chính sách bán hàng (công nợ, bảo hành, bảo trì, tặng hàng...) gộp vào bảng Yêu cầu đặc biệt: một đường duyệt, một bộ đếm 5 lần. Mỗi yêu cầu đã duyệt là một thuộc tính nối thẳng vào Báo giá KH loại Đặc biệt (báo giá đặc biệt nối tới mọi dòng Yêu cầu đặc biệt nó dùng, cả giá lẫn chính sách). Trang khách đọc các chính sách còn hạn từ bảng này.
2. Cung ứng (CU) duyệt Giá nhập và xác nhận PO có đơn; Giám đốc chỉ vào ở 6 cửa duyệt. Tạm thời trưởng phòng CU là Tony.
3. Luật nhắc và nhật ký sửa kết quả AI để trong cài đặt và log của app, không lên Notion. AI tham gia trong app và phải đọc được luật của đúng nghiệp vụ nó đang làm: luật viết theo từng nghiệp vụ trong `docs/rules/` (ví dụ `ban-hang.md`, `cung-ung.md`), app nạp file của nghiệp vụ đó vào mỗi lần gọi AI.
4. Hệ số giá dealer/end user chênh 20%, áp cho cả hàng TCL tự nhập khẩu và hàng mua lại trong nước. Ngưỡng lãi gộp: đơn hàng nhập khẩu 50%, đơn hàng mua trong nước 15%. Dưới ngưỡng thì app tô đỏ, và nếu giá vốn mới làm lãi gộp đơn đang mở tụt dưới ngưỡng thì báo Giám đốc trước khi xác nhận PO. Để biết ngưỡng nào áp dụng, Báo giá NCC thêm 1 cột Nguồn hàng (Nhập khẩu, Trong nước).
5. 12 cột owner đề xuất: duyệt hết, trừ Mã giá đặc biệt trên Đơn bán (thừa). Các dòng có dấu * ở trên coi như đã duyệt.
6. Tiền tố mã hợp đồng là HD. Dùng My Drive, sau này mới chuyển Shared Drive. Nhắc việc qua email, có thể thêm Slack. Hiện chỉ có 3 founder dùng hệ thống; 6 phòng là vai, một người giữ nhiều vai.

### Giá, báo giá và vòng đời báo giá NCC

- Thứ tự lấy giá cho một dòng báo giá (script làm): Yêu cầu đặc biệt loại Giá đã duyệt đúng khách và còn hạn, rồi Giá khuyến mãi đã duyệt còn hạn, rồi Giá bán. Giá KM và giá đặc biệt không bao giờ ghi vào Giá bán.
- Báo giá standard: script tạo từ Nhu cầu và Phương án chào đã được Kỹ thuật duyệt, không có ô gõ mã hàng. Nháp sửa được mọi thứ, giá từ sàn trở lên; bấm Lưu thì khóa, ghi dấu vân tay, xuất PDF.
- Báo giá đặc biệt: chỉ tạo khi mọi Yêu cầu đặc biệt của case đã duyệt; khóa ngay khi tạo; KD chỉ In PDF và Gửi. Đổi gì cũng phải xin lại (tính vào giới hạn 5 lần) và ra bản mới nối Thay cho.
- Case = một Nhu cầu. Lần xin là số thứ tự của đợt gửi duyệt trong Nhu cầu: các dòng gửi cùng lúc mang cùng số, tính cả đợt bị từ chối. Đến đợt thứ 6, app không tạo trực tiếp mà chuyển Giám đốc quyết, có log (chủ duyệt 28/11).
- Báo giá NCC: còn 7 ngày hết hạn giữ giá thì, nếu báo giá NCC đang gắn Báo giá KH còn mở, báo Giám đốc xin ý kiến vô hiệu và nhắc CU; nếu không gắn báo giá khách nào thì chỉ nhắc CU. Chỉ Giám đốc vô hiệu. Hết hạn mà còn gắn Báo giá KH chưa có kết quả thì KD có thêm 10 ngày. Khách chốt PO trên giá hết hạn: Đơn bán sang Chờ giá NCC mới, CU xin lại giá từ đầu, xác nhận PO xong thì Giá nhập cũ Vô hiệu, nối Thay bằng, Dòng đơn bán trỏ sang giá mới; đơn giá bán cho khách giữ nguyên.
- Hàng tồn lâu: Tồn lâu = còn tồn, quá 120 ngày không bán, không có Dòng đơn bán đang mở. View "Tồn lâu" trên Lô; thứ Hai hằng tuần tự tạo Giá KM Đề xuất; lô dưới 90 ngày hạn dùng được đề xuất KM Cận date. Mọi Giá KM, mọi lý do kể cả Cận date, đều do Giám đốc duyệt; Cung ứng không có quyền duyệt KM (chủ 28/11).

### Quy tắc toàn vẹn

1. Tồn kho = tổng Dòng phiếu kho đã ghi sổ theo Lô; không gõ tay. Xuất theo FEFO, lệch thì ghi lý do.
2. Báo giá đã lưu, phiếu kho và hóa đơn đã ghi sổ thì khóa; sửa bằng bản mới hoặc phiếu điều chỉnh.
3. Báo giá standard chỉ tạo từ Nhu cầu, không gõ mã hàng tay, giá từ sàn trở lên; dưới sàn chỉ đi đường Yêu cầu đặc biệt. Giá sàn chỉ áp cho báo giá standard: giá khuyến mãi và giá đặc biệt đã duyệt không bị tính là Dưới giá sàn, nhưng mọi nguồn giá phải đảm bảo công ty không lỗ: đơn giá không thấp hơn giá vốn (hàng nhập khẩu tính giá vốn có dự phòng 15%), thấp hơn thì app chặn và chuyển Giám đốc quyết.
4. Báo giá đặc biệt chỉ tạo từ Yêu cầu đặc biệt đã duyệt, khóa từ lúc tạo; mỗi Nhu cầu 5 đợt xin, từ đợt 6 chuyển Giám đốc quyết có log.
5. Giá KM và giá đặc biệt không ghi vào Giá bán.
6. Đơn bán chỉ tạo từ Báo giá KH Đã gửi; đơn giá chụp tĩnh; mọi khoản thu đi qua Đơn bán.
7. Số lượng tối thiểu của giá đặc biệt: khi duyệt Yêu cầu đặc biệt loại Giá, Giám đốc ghi Số lượng tối thiểu được áp dụng. Đơn bán kế thừa từ báo giá standard: KD sửa số lượng tự do. Đơn bán kế thừa từ báo giá đặc biệt: KD vẫn tạo và sửa số lượng như thường, nhưng khi bấm Nộp CU app chặn nếu số lượng của dòng nào thấp hơn mức tối thiểu; dòng đó không được kế thừa giá đặc biệt, phải xin lại hoặc bỏ dòng.
8a. Cam kết sản lượng: còn 60 ngày hết hạn cam kết mà Đã lấy chưa đủ Tổng số lượng cam kết thì app nhắc KD đi thúc khách lấy hết, nhắc CU giữ đủ hàng gối đầu, nhắc TC biết trước khoản có thể bị áp giá phạt. Hết hạn mà chưa đủ thì TC lập hóa đơn điều chỉnh theo Đơn giá nếu không đạt cam kết cho phần đã lấy. PO nhà cung cấp trữ hàng cho cam kết được gắn Yêu cầu đặc biệt đó và không cần cửa Giám đốc duyệt PO trữ riêng, vì Giám đốc đã duyệt cam kết.
8b. Hàng về thiếu hoặc hỏng (chủ 28/11): nhập đủ số lượng NCC giao vào kho theo phiếu Nhập, hàng hỏng thì xuất phiếu Hủy kèm lý do cho đúng số hỏng. Khi phiếu Hủy ghi sổ, app tự tạo một Dòng đơn mua bù nháp (Dòng bù cho = dòng gốc, số lượng = số hủy) trên PO nháp mới cùng NCC cho CU xác nhận; CU là người duy nhất xác nhận và gửi NCC. Chi phí nhập phân bổ theo số đã nhập; giá trị hàng hủy ghi vào báo cáo hàng hủy. Luật nhắc Hàng về chạy khi Còn thiếu lớn hơn 0 (NCC giao thiếu).
8. Chỉ Cung ứng tạo PO nhà cung cấp. Luồng: KD xác nhận Đơn bán (kế thừa từ báo giá) → Nộp CU → CU duyệt Đơn bán → CU lên PO NCC. KD không tạo hay sửa PO NCC.
9. Không xác nhận PO trên Giá nhập hết hạn hoặc Vô hiệu (Đơn bán vẫn được tạo ở trạng thái Chờ giá NCC mới, nhưng CU không xác nhận PO nhà cung cấp khi chưa có giá mới); giá mới là dòng mới, dòng cũ Vô hiệu và nối Thay bằng.
10. Giá vốn lô = giá PO × tỷ giá + chi phí nhập phân bổ; chốt khi phiếu nhập ghi sổ. Không thêm cột Tiền tệ, Tỷ giá dự kiến, Chốt chi phí vào Đơn mua NCC và không kiểm lại lãi gộp khi chi phí về muộn (chủ 28/11).
10a. Giá vốn dùng để kiểm lãi gộp lúc báo giá và xác nhận PO: hàng nhập khẩu lấy giá nhập quy đổi nhân thêm dự phòng 15% (cho tỷ giá và chi phí về muộn); hàng mua trong nước không dự phòng. Hệ số 15% nằm trong cài đặt của app, chủ chỉnh được, mọi lần chỉnh có log.
10b. Tên khách trên Báo giá KH kế thừa từ Nhu cầu và không sửa trực tiếp trên báo giá; sai thì sửa ở Nhu cầu hoặc Công tác trước khi gửi, vì không chấp nhận sai tên khách (chủ 28/11). Địa chỉ giao khóa từ lúc tạo báo giá; sai thì tạo báo giá bản mới và báo lại khách, không sửa (chủ 29/11). Người liên hệ bên khách cũng khóa từ lúc tạo báo giá, cùng cách xử lý (chủ 29/11).
10c. Giá vốn dùng để tính lãi gộp và kiểm không lỗ được chốt ngay khi KD lên đơn (báo giá standard hoặc đặc biệt), đã gồm dự phòng tỷ giá 15% cho cả năm; sau đó tỷ giá đổi không tính lại. Giá vốn thực của lô vẫn chốt khi phiếu nhập ghi sổ (rule 10) để báo cáo lãi lỗ thực tế (chủ 28/11).
11. Lô ghi sổ được khi thiếu COA/CQ nhưng gắn Thiếu chứng từ (chọn loại còn thiếu) và sinh việc nhắc. Lô thiếu COA không được chọn khi xuất bán, trừ khi KD ghi vào Lý do không theo FEFO rằng khách đồng ý nhận COA sau (chủ 28/11).
12. Bàn giao bằng bản ghi; mỗi bản ghi có đúng một phòng chủ được sửa; không nhập một số liệu hai lần.
12a. Hàng bắt buộc đi qua kho trước khi xuất: không có Dòng phiếu kho xuất nào mà Lô chưa có phiếu nhập ghi sổ. Giai đoạn đầu dùng Kho ảo (một giá trị của cột Điểm, không thêm bảng): mọi hàng nhận từ NCC đều nhập vào Kho ảo, hàng NCC giao thẳng cho khách cũng ghi phiếu nhập Kho ảo rồi phiếu xuất ngay, nên không còn đường giao thẳng tắt qua kho. Khi có kho thật, thêm giá trị Điểm cho kho thật và chuyển hàng bằng phiếu chuyển; không đổi cấu trúc (chủ 28/11).
12b. Kiểm kho hằng tháng: ngày làm việc cuối tháng app tạo việc kiểm kho cho CU; CU đếm thực tế, nhập bằng phiếu loại Kiểm. Không cho phép chênh lệch: mọi chênh lệch giữa số đếm và Tồn kho tính từ phiếu đều phải ghi bằng phiếu điều chỉnh có lý do và Giám đốc duyệt mới ghi sổ, không có ngưỡng được bỏ qua (chủ 29/11). Quá 3 ngày chưa kiểm xong thì nhắc CU và Giám đốc (chủ 28/11).
13. File nằm trên Drive; Notion chỉ giữ link drive.google.com hoặc docs.google.com.
14. Việc tự sinh có khóa chống trùng (luật + mã bản ghi nguồn); nối bản ghi chỉ qua script theo mã tự sinh; log chỉ thêm.

## Phụ lục: `docs/quy-trinh.md`

## Quy trình liên phòng (giai đoạn startup)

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

### Luật bàn giao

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

### Chấm thầu tự động (làm khi bắt đầu dự thầu)

Không lập bảng yêu cầu kỹ thuật. Haiku tách yêu cầu từ hồ sơ mời thầu ra Excel; code lọc SKU ứng viên; Haiku so từng yêu cầu với thông số/datasheet (Đạt / Không đạt / Cần hỏi, kèm trích dẫn), ô không chắc mới lên Sonnet; KT duyệt. Điều kiện: SKU hay dự thầu có thông số hoặc link datasheet trong Product Hub.

## Phụ lục: `docs/app.md`

## Webapp ERP + CRM + nhắc việc

PWA (Next.js + TypeScript) cài được trên Windows và dùng được trên điện thoại. Notion giữ dữ liệu gốc; app đọc qua cache Postgres, ghi qua hàng đợi vào Notion.

Kiến trúc: Người dùng → Webapp → Cache DB; Sync worker (5 phút/lần) đồng bộ hai chiều Cache DB ↔ Notion; Bộ máy nhắc việc (7h sáng) đọc cache, tạo Việc cần làm và gửi một thư tóm tắt duy nhất lúc 7h, không gửi thư riêng cho từng luật nhắc; giai đoạn đầu chỉ gửi cho chủ (địa chỉ nằm trong cài đặt app, không ghi vào repo) (có thể thêm Slack sau; Zalo OA không dùng giai đoạn này).

### Màn hình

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

### Luật nhắc việc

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

### Kỹ thuật

- Cache Postgres, xóa và dựng lại từ Notion được.
- Nơi host: chưa có; giai đoạn đầu chạy trên máy của chủ, chọn nơi host sau (chủ 29/11).
- Ghi Notion bằng token riêng của app, tra theo mã tự sinh, không bao giờ xóa trang; bản ghi đã khóa bị app chặn sửa.
- Giai đoạn đầu chỉ 3 founder dùng; 6 phòng là vai, một người giữ nhiều vai. Đăng nhập email công ty, phân quyền theo vai trò (Giám đốc, Sales, Kho, Kế toán, Kỹ thuật).
- Hóa đơn điện tử phát hành trên MISA hoặc cổng hóa đơn khác (ERP không phát hành); hóa đơn điều chỉnh cũng vậy, KD bấm Xin điều chỉnh hóa đơn trên màn của mình để TC xử lý; app xuất file Excel đơn bán, hóa đơn, thanh toán cho kế toán làm sổ thuế.
- Thu tiền: hạn hóa đơn tính theo Điều khoản thanh toán của Đơn bán (số ngày + mốc tính: giao, lắp hoặc hóa đơn). Khách có hóa đơn quá hạn trên 6 tháng thì Tài chính đề xuất chặn xuất hàng, Giám đốc quyết.

### AI trong app

AI làm việc ngay trong app (đọc email thành Nhu cầu nháp, đọc file báo giá NCC, soạn tin nhắc, trả lời câu hỏi về bản ghi). Mỗi lần gọi, app nạp luật chung `docs/rules/ai-rules.md` cộng file luật của đúng nghiệp vụ đang làm trong `docs/rules/` (bán hàng, cung ứng, kho, tài chính, dịch vụ, tư vấn). AI chỉ soạn nháp; người duyệt rồi mới ghi. Người sửa kết quả AI thì app ghi vào nhật ký để audit tuần viết luật mới.

### Lộ trình

1. Đợt 1, Nền tảng (owner VH): Việc cần làm, Người TCL, cài đặt, log, quyền; màn Hôm nay, nhắc 7h, CRM đọc Customer Hub.
2. Đợt 2, Bán hàng (KD, TV): Đơn bán, Dòng đơn bán, Giá khuyến mãi, Yêu cầu đặc biệt; cột mới ở Nhu cầu, Báo giá KH; nạp Product Hub và Price Hub; 2 loại báo giá; đơn tư vấn theo mốc.
3. Đợt 3, Cung ứng (CU, KT): Đơn mua NCC, Lô, Phiếu kho; vòng đời báo giá NCC; FEFO; kho ảo, hàng bắt buộc qua kho; kiểm kho tháng; tồn lâu.
4. Đợt 4, Tài chính và Dịch vụ (TC, KT): Hóa đơn, Thanh toán, Thiết bị khách, Phiếu dịch vụ; công nợ theo mốc; chặn xuất nợ trên 6 tháng; xuất Excel cho kế toán.

Mỗi đợt chạy thử ở Trial Hub bằng dữ liệu bịa; owner đưa 5 đến 10 ca test và ký "dùng được" trước khi lên Giám đốc.

## Phụ lục: `docs/audit.md`

## Audit định kỳ và luật cho AI

Mục tiêu: thiết kế không bị đổi lặng lẽ, và khi AI làm sai thì luật được viết lại để lần sau không sai nữa.

### Vai trò thứ 7: Auditor

Đọc toàn bộ log của hệ thống, so với thiết kế trong `docs/database.md` và `docs/app.md`, ra báo cáo và đề xuất sửa luật. Quyền: chỉ đọc log và Notion; được mở PR sửa `docs/rules/` nhưng không tự merge. Chủ duyệt mọi thay đổi luật.

### Log phải có (append-only, không ai sửa)

| Log | Ghi gì | Nơi lưu |
| --- | --- | --- |
| Đồng bộ | Mỗi lần sync: bảng, số dòng đọc/ghi, lỗi | Postgres + file |
| Ghi Notion | Mỗi lệnh ghi: ai/AI nào, bảng, mã bản ghi, trước/sau | Postgres |
| Nhắc việc | Luật nào chạy, sinh việc nào, bỏ qua vì trùng | Postgres |
| Hành động người dùng | Đăng nhập, sửa, xuất PDF, đổi trạng thái | Postgres |
| Gọi AI | Model, phiên bản prompt, đầu vào (đã che dữ liệu nhạy cảm), đầu ra, token, chi phí, người duyệt | Postgres |
| Thay đổi cấu trúc Notion | Notion version history của các bảng | Notion |

### Chu kỳ

1. Hằng ngày (script, không cần AI): kiểm cứng. Tồn kho khác tổng dòng phiếu kho; bản ghi khóa bị sửa; trang Notion bị xóa; tên đơn nguyên/danh mục trùng; việc nhắc trùng; lô hết hạn chưa cảnh báo; báo giá đặc biệt lệch dấu vân tay hoặc lệch Yêu cầu đặc biệt đã duyệt; Nhu cầu quá 5 lần xin; PO hoặc đơn dùng Giá nhập hết hạn hay Vô hiệu; Giá nhập bị sửa đè; báo giá NCC Vô hiệu mà người duyệt không phải Giám đốc; giá KM hoặc giá đặc biệt xuất hiện trong Giá bán; link file không phải Google Drive/Docs.
2. Hằng tuần (AI đọc log): so cấu trúc Notion với `docs/database.md` (cột thêm, bớt, đổi kiểu), đọc log gọi AI để tìm câu trả lời sai, tổng hợp lỗi lặp lại.
3. Hằng tháng: soát toàn bộ thiết kế, xem luật nào thừa, mâu thuẫn hoặc thiếu.

### Quy trình sau mỗi lần audit

1. Báo cáo: `docs/audits/YYYY-MM-DD.md` gồm phát hiện, mức độ, bằng chứng (dòng log).
2. Mỗi lỗi do AI gây ra thành một luật cụ thể: "khi X thì không được làm Y, phải làm Z" kèm ví dụ sai và đúng.
3. Mở PR sửa `docs/rules/ai-rules.md`; chủ duyệt rồi mới merge.
4. Mọi AI vận hành (kể cả Claude Code trong repo) đọc `docs/rules/ai-rules.md` khi bắt đầu; file này được nạp vào prompt hệ thống của các lệnh gọi AI trong app.

### Đóng băng thiết kế

- Cấu trúc Notion và `docs/` chỉ đổi qua yêu cầu thay đổi: một PR có lý do, chủ duyệt, rồi mới sửa Notion, rồi cập nhật memory_.
- Auditor đánh dấu mọi thay đổi cấu trúc không có PR là vi phạm.

### Mô hình AI vận hành (ưu tiên rẻ)

Phần lớn việc chạy bằng code, không gọi AI: đồng bộ, nhắc việc, tính tồn kho, chọn lô FEFO, chấm thầu, kiểm cứng hằng ngày.

| Việc | Model | Ghi chú |
| --- | --- | --- |
| Đọc email/Zalo/yêu cầu báo giá thành Nhu cầu và Món yêu cầu, soạn tin nhắc việc, tóm tắt tương tác | claude-haiku-5-5 | Rẻ nhất; người xác nhận trước khi ghi |
| Audit hằng tuần: đọc log, tìm lỗi lặp, đề xuất luật | claude-sonnet-5-5 | Chạy 1 lần/tuần nên chi phí thấp |
| Thiết kế lại cấu trúc, xử lý ca mơ hồ Haiku bỏ cuộc | claude-sonnet-5-5, hiếm khi Opus | Chỉ khi chủ yêu cầu |

Cách giữ chi phí thấp: mặc định Haiku; chỉ nâng lên Sonnet khi Haiku báo không chắc hoặc kết quả không qua bước kiểm tra schema; đặt trần chi phí theo ngày và log mọi lần gọi để Auditor thấy.

## Phụ lục: `docs/team/README.md`

## Team build hệ thống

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

### Mẫu handoff

1. Đã xong: một câu.
2. Ở đâu: link trang Notion, file, PR.
3. Đã chốt: quyết định không bàn lại.
4. Còn mở: câu hỏi chưa có lời đáp.
5. Việc cho vai trò sau: tối đa 3 gạch đầu dòng.

### Owner nghiệp vụ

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

## Phụ lục: `docs/rules/ai-rules.md`

## Luật cho AI vận hành hệ thống

File này do Auditor cập nhật sau mỗi lần audit, chủ duyệt qua PR. AI phải đọc trước khi làm việc.

### Luật gốc (từ thiết kế ban đầu)

1. Không xóa trang hay bảng Notion. Không sửa bản ghi đã khóa (Báo giá KH Đã gửi, Phiếu kho đã ghi sổ, Hóa đơn đã ghi sổ); sửa bằng bản mới hoặc phiếu điều chỉnh.
2. Nối bản ghi chỉ bằng mã tự sinh, không bằng tên.
3. Không tự sửa tồn kho; tồn kho chỉ đổi qua Dòng phiếu kho.
4. Mọi giá trước VAT.
5. Không đổi cấu trúc bảng Notion hay `docs/` ngoài một PR đã được chủ duyệt.
6. Không chắc thì hỏi người, không đoán số liệu, giá, hạn.

### Luật thêm từ audit

(Chưa có. Auditor thêm theo mẫu: ngày, lỗi đã gặp, luật mới, ví dụ sai và đúng.)

## Phụ lục: `docs/handoffs/04-reviewer.md`

## Handoff: Reviewer → Chủ duyệt → Notion Builder

1. Đã xong: review toàn bộ yêu cầu mới 28/11 (giá khuyến mãi, yêu cầu đặc biệt, 2 loại báo giá, vòng đời báo giá NCC, tồn lâu, owner và báo cáo từng phòng, dashboard KD/CU/CRM). Gộp thành 15 bảng dựng, 32 cột thêm vào bảng v02, 14 quy tắc toàn vẹn, 6 cửa Giám đốc, 18 luật nhắc.
2. Ở đâu: docs/database.md, docs/app.md, docs/quy-trinh.md, docs/audit.md; bản đọc cho chủ là tài liệu "TCL Biotech · Review tổng và hệ thống chốt" của dự án (12 chỗ lệch giữa các tài liệu và cách sửa).
3. Đã chốt: giá KM và giá đặc biệt không ghi vào Giá bán; báo giá standard chỉ từ Nhu cầu; báo giá đặc biệt khóa khi tạo, tối đa 5 lần xin mỗi Nhu cầu; báo giá NCC báo Giám đốc trước 7 ngày, chỉ Giám đốc vô hiệu; giá nhập mới là dòng mới.
4. Đã chốt thêm (chủ duyệt 28/11, chi tiết ở mục Quyết định của chủ trong docs/database.md): gộp chính sách vào Yêu cầu đặc biệt, nối thẳng vào báo giá đặc biệt; CU duyệt Giá nhập và PO có đơn, tạm thời trưởng phòng CU là Tony; luật nhắc và nhật ký sửa AI ở trong app, AI trong app đọc luật theo nghiệp vụ; dealer/end chênh 20%, ngưỡng lãi gộp 50% hàng nhập khẩu và 15% hàng trong nước; duyệt cột owner trừ Mã giá đặc biệt; mã HD; My Drive; nhắc qua email. Chủ bổ sung 28/11 (tối): Yêu cầu đặc biệt loại Giá có Số lượng tối thiểu áp dụng; KD xác nhận Đơn bán kế thừa báo giá, nộp CU, CU duyệt và là người duy nhất lên PO nhà cung cấp (yêu cầu báo cáo của owner ghi "PO nháp do KD tạo" không còn đúng). Còn mở: viết file luật theo từng nghiệp vụ trong docs/rules/.
5. Việc cho vai trò sau (chỉ sau khi chủ duyệt):
   - Dựng 15 bảng rỗng song song theo thứ tự đợt 1 đến 4 ở docs/app.md.
   - Thêm 32 cột v02, không đổi cột cũ; cập nhật trang memory_ từng hub.
   - Chạy thử ở Trial Hub với ca test của owner.

