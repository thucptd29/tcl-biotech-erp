# Hệ thống database TCL Biotech

Gồm 26 bảng v02 đang có trên Notion (Customer Hub, Product Hub v02, Price Hub v02, Template Hub) cộng 24 bảng mới (22 bảng thiết kế ban đầu + 2 bảng giá thêm 28/11); giai đoạn startup dựng 15. Bản đầy đủ có trong tài liệu thiết kế của dự án; file này là bản lưu trong repo.

Quy tắc: tên "Đơn nguyên ·" hoặc "Bảng nối ·"; mã tự sinh làm khóa; khách nối qua Công tác; mặt hàng nối qua SKU; giá trước VAT.

## Bảng mới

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

## Giai đoạn startup (chủ duyệt 28/11/2026)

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

## Thêm cột vào bảng v02 (không đổi cột cũ, tổng 32 cột)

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

## Quyết định của chủ 28/11 (chủ duyệt bảng mục 0 của bản review tổng)

1. Xin chính sách bán hàng (công nợ, bảo hành, bảo trì, tặng hàng...) gộp vào bảng Yêu cầu đặc biệt: một đường duyệt, một bộ đếm 5 lần. Mỗi yêu cầu đã duyệt là một thuộc tính nối thẳng vào Báo giá KH loại Đặc biệt (báo giá đặc biệt nối tới mọi dòng Yêu cầu đặc biệt nó dùng, cả giá lẫn chính sách). Trang khách đọc các chính sách còn hạn từ bảng này.
2. Cung ứng (CU) duyệt Giá nhập và xác nhận PO có đơn; Giám đốc chỉ vào ở 6 cửa duyệt. Tạm thời trưởng phòng CU là Tony.
3. Luật nhắc và nhật ký sửa kết quả AI để trong cài đặt và log của app, không lên Notion. AI tham gia trong app và phải đọc được luật của đúng nghiệp vụ nó đang làm: luật viết theo từng nghiệp vụ trong `docs/rules/` (ví dụ `ban-hang.md`, `cung-ung.md`), app nạp file của nghiệp vụ đó vào mỗi lần gọi AI.
4. Hệ số giá dealer/end user chênh 20%, áp cho cả hàng TCL tự nhập khẩu và hàng mua lại trong nước. Ngưỡng lãi gộp: đơn hàng nhập khẩu 50%, đơn hàng mua trong nước 15%. Dưới ngưỡng thì app tô đỏ, và nếu giá vốn mới làm lãi gộp đơn đang mở tụt dưới ngưỡng thì báo Giám đốc trước khi xác nhận PO. Để biết ngưỡng nào áp dụng, Báo giá NCC thêm 1 cột Nguồn hàng (Nhập khẩu, Trong nước).
5. 12 cột owner đề xuất: duyệt hết, trừ Mã giá đặc biệt trên Đơn bán (thừa). Các dòng có dấu * ở trên coi như đã duyệt.
6. Tiền tố mã hợp đồng là HD. Dùng My Drive, sau này mới chuyển Shared Drive. Nhắc việc qua email, có thể thêm Slack. Hiện chỉ có 3 founder dùng hệ thống; 6 phòng là vai, một người giữ nhiều vai.

## Giá, báo giá và vòng đời báo giá NCC

- Thứ tự lấy giá cho một dòng báo giá (script làm): Yêu cầu đặc biệt loại Giá đã duyệt đúng khách và còn hạn, rồi Giá khuyến mãi đã duyệt còn hạn, rồi Giá bán. Giá KM và giá đặc biệt không bao giờ ghi vào Giá bán.
- Báo giá standard: script tạo từ Nhu cầu và Phương án chào đã được Kỹ thuật duyệt, không có ô gõ mã hàng. Nháp sửa được mọi thứ, giá từ sàn trở lên; bấm Lưu thì khóa, ghi dấu vân tay, xuất PDF.
- Báo giá đặc biệt: chỉ tạo khi mọi Yêu cầu đặc biệt của case đã duyệt; khóa ngay khi tạo; KD chỉ In PDF và Gửi. Đổi gì cũng phải xin lại (tính vào giới hạn 5 lần) và ra bản mới nối Thay cho.
- Case = một Nhu cầu. Lần xin là số thứ tự của đợt gửi duyệt trong Nhu cầu: các dòng gửi cùng lúc mang cùng số, tính cả đợt bị từ chối. Đến đợt thứ 6, app không tạo trực tiếp mà chuyển Giám đốc quyết, có log (chủ duyệt 28/11).
- Báo giá NCC: còn 7 ngày hết hạn giữ giá thì, nếu báo giá NCC đang gắn Báo giá KH còn mở, báo Giám đốc xin ý kiến vô hiệu và nhắc CU; nếu không gắn báo giá khách nào thì chỉ nhắc CU. Chỉ Giám đốc vô hiệu. Hết hạn mà còn gắn Báo giá KH chưa có kết quả thì KD có thêm 10 ngày. Khách chốt PO trên giá hết hạn: Đơn bán sang Chờ giá NCC mới, CU xin lại giá từ đầu, xác nhận PO xong thì Giá nhập cũ Vô hiệu, nối Thay bằng, Dòng đơn bán trỏ sang giá mới; đơn giá bán cho khách giữ nguyên.
- Hàng tồn lâu: Tồn lâu = còn tồn, quá 120 ngày không bán, không có Dòng đơn bán đang mở. View "Tồn lâu" trên Lô; thứ Hai hằng tuần tự tạo Giá KM Đề xuất; lô dưới 90 ngày hạn dùng được đề xuất KM Cận date. Mọi Giá KM, mọi lý do kể cả Cận date, đều do Giám đốc duyệt; Cung ứng không có quyền duyệt KM (chủ 28/11).

## Quy tắc toàn vẹn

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
