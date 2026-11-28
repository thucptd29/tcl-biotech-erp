> Bản xuất từ tài liệu Claude Docs "Yêu cầu báo cáo của owner" ngày 2026-11-28. File này là bản chuẩn; tài liệu gốc chỉ để xem. Cột "Team ERP lấy từ" do team ERP điền.

# TCL Biotech · Yêu cầu báo cáo của owner

Nov 28, 2026 · @Đăng Thức

## Cách đọc

Mỗi owner ghi 4 thứ bằng lời nghiệp vụ: màn xem mỗi sáng, báo cáo tuần hoặc tháng, mẫu biểu cần in hoặc gửi khách, và điều app phải tự làm hoặc phải chặn. Cột "Team ERP lấy từ" do team ERP điền để chứng minh mỗi yêu cầu chạy được trên 13 bảng đã duyệt; owner không cần hiểu cột này. Yêu cầu nào cần dữ liệu chưa có thì nằm ở mục cuối, chờ Giám đốc quyết thêm cột hay bỏ yêu cầu.

Tiền trong mọi màn là VNĐ trước VAT, trừ khi ghi khác. Màn hằng ngày chỉ hiện việc cần làm; số tổng để ở báo cáo tháng.

## Quy ước chung của mọi màn phòng

&#91;embedded content: bố cục chung của màn phòng và 3 lớp truy xuất\]

Bố cục giống nhau ở 6 phòng để ai chuyển phòng hoặc kiêm vai cũng đọc được ngay. Tầng 1 là ô số, tầng 2 là danh sách việc lấy từ bảng "Màn mỗi sáng" của phòng, tầng 3 là biểu đồ và bảng từ "Báo cáo tháng".

1. Truy xuất 3 lớp: bấm ô số, cột biểu đồ hoặc ô bảng thì ra danh sách bản ghi tạo nên con số đó; bấm một dòng thì ra bản ghi chi tiết. Không có con số nào bấm không ra danh sách.
2. Bản ghi chi tiết có dòng thời gian (tạo, đổi trạng thái, ai làm), link file Drive và các bản ghi nối tới, ví dụ Đơn bán hiện PO, phiếu xuất, hóa đơn, thanh toán của đơn đó. Bản ghi đã khóa hiện biểu tượng khóa, ẩn nút sửa, chỉ còn nút tạo điều chỉnh.
3. Màu chỉ có 3 nghĩa: đỏ là quá hạn hoặc vượt ngưỡng, vàng là đến hạn trong 3 ngày, xám là bình thường. Biểu đồ dùng một màu, chỉ tô đỏ cái cần chú ý.
4. Thanh lọc trên cùng: kỳ (hôm nay, tuần, tháng, tự chọn), người phụ trách (mặc định là người đang đăng nhập, trưởng phòng chọn được cả phòng). Lọc đặt ở lớp 1 đi theo xuống lớp 2.
5. Ô tìm chung theo mã: gõ DB-, PO-, LÔ-, số serial, số hóa đơn hoặc tên khách thì nhảy thẳng vào bản ghi chi tiết.
6. Mọi danh sách ở lớp 2 và mọi bảng tầng 3 có nút xuất Excel, đúng các cột đang hiện.
7. Trên điện thoại chỉ hiện tầng 1 và 2; màn CU và KT có thêm nút quét mã.
8. Góc màn ghi giờ cập nhật cuối, vì dữ liệu đồng bộ từ Notion 5 phút một lần.

**Quy ước nhập file:** chỗ nào có đính kèm file, người nhập tự dán link Google Drive hoặc Google Docs của file đó. App không nhận file tải lên, chỉ lưu link vào cột Link file của chính bản ghi, và chỉ nhận link bắt đầu bằng https://drive.google.com hoặc https://docs.google.com. Ô file đánh dấu bắt buộc mà để trống thì app không cho lưu.

## Kinh doanh (KD)

Mỗi sáng KD cần biết khách nào đang chờ mình và đơn nào sẽ giao trễ hơn ngày đã hứa.

**Màn mỗi sáng**

| Mục | Cho biết | Team ERP lấy từ |
| --- | --- | --- |
| Yêu cầu chưa có báo giá | Khách, ngày nhận, số ngày đã chờ; đỏ khi quá 2 ngày làm việc | Nhu cầu chưa nối Báo giá KH Đã gửi |
| Báo giá chưa ai gọi lại | Báo giá gửi quá 5 ngày, lần liên hệ cuối | Báo giá KH (ngày gửi) + Tương tác mới nhất của Công tác |
| Báo giá sắp hết hiệu lực | Còn 3 ngày mà chưa thành đơn | Báo giá KH (hiệu lực), chưa nối Đơn bán |
| Đơn có nguy cơ giao trễ | Ngày khách cần so với ngày hàng về; đỏ khi hàng về sau ngày khách cần | Đơn bán (Ngày khách cần) → Dòng đơn bán → Dòng đơn mua → Đơn mua NCC (ETA) |
| Khách nợ quá 15 ngày | Khách, số tiền, số ngày quá hạn, phải gọi | Hóa đơn bán còn nợ (hạn, tổng Thanh toán) |
| Việc của tôi | Quá hạn, hôm nay, 7 ngày tới | Việc cần làm theo Người TCL |

**Báo cáo tháng**

| Mục | Cho biết | Team ERP lấy từ |
| --- | --- | --- |
| Doanh số | Theo tháng (12 tháng gần nhất), theo khách, theo nhóm hàng | Dòng đơn bán × đơn giá chụp, SKU (nhóm), Đơn bán (Công tác, ngày) |
| Lãi gộp | Theo đơn và theo nhóm hàng, đơn lãi dưới 15% tô đỏ | Giá bán trừ giá vốn lô đã xuất (Dòng phiếu kho → Lô) |
| Báo giá thành đơn | Số báo giá gửi, số thành đơn, tỉ lệ | Báo giá KH có/không nối Đơn bán |
| Báo giá đang treo | Tổng giá trị, chia theo tuổi 0-30, 31-60, trên 60 ngày | Báo giá KH Đã gửi chưa thành đơn |
| Khách lớn và khách im | 10 khách doanh số cao nhất; khách đã mua mà 90 ngày chưa có đơn | Đơn bán theo Công tác |

Ngưỡng 15% lãi gộp là số KD đề xuất, Giám đốc chốt.

**Mẫu biểu**

1. Báo giá PDF theo Template Hub (đang có): thêm dòng điều khoản thanh toán có mốc tính, ví dụ "30 ngày kể từ ngày ký biên bản lắp đặt".
2. Xác nhận đơn hàng gửi khách: số đơn, số PO của khách, từng SKU với số lượng và đơn giá, ngày giao dự kiến, điều khoản thanh toán.

**App phải làm hoặc chặn**

1. Chặn tạo Đơn bán từ báo giá chưa Đã gửi; đơn giá trên đơn lấy nguyên từ báo giá, không sửa tay.
2. Khi tạo Đơn bán, nếu ngày hàng về dự kiến trễ hơn Ngày khách cần thì hiện cảnh báo trước khi lưu.
3. Dán email hoặc tin Zalo của khách vào, AI tách ra Nhu cầu và danh sách món; KD xác nhận rồi mới lưu.
4. Báo giá có giá dưới khung hệ số thì không cho chuyển Đã gửi cho tới khi Giám đốc duyệt.

**Cách trình bày và truy xuất**

| Khối | Trình bày | Bấm vào thì ra | Mặc định lọc, sắp xếp |
| --- | --- | --- | --- |
| 4 ô số | Doanh số tháng đến hôm nay (so cùng kỳ tháng trước), Báo giá đang treo (tiền), Tỉ lệ báo giá thành đơn 90 ngày, Nợ quá 15 ngày của khách mình | Danh sách đơn, báo giá hoặc hóa đơn tạo nên số đó | Khách của tôi |
| Việc cần xử lý | Một danh sách gộp 6 mục ở Màn mỗi sáng; mỗi dòng: loại, khách, mã, hạn, một nút (Ghi cuộc gọi, Tạo báo giá, Mở đơn) | Nút mở form ngay trên dòng; bấm tên khách ra trang khách | Đỏ trước, rồi theo hạn |
| Đơn có nguy cơ trễ | Mỗi dòng một thanh ngắn: vạch Ngày khách cần và chấm ETA, chấm nằm sau vạch thì đỏ | Đơn bán, kèm PO và tin soạn sẵn báo khách | Số ngày trễ giảm dần |
| Doanh số 12 tháng | Cột theo tháng, tháng này tô nhạt (chưa hết tháng) | Đơn của tháng đó | Cả phòng |
| Lãi gộp theo nhóm hàng | Thanh ngang xếp giảm dần, nhóm dưới ngưỡng tô đỏ | Đơn của nhóm, cột lãi gộp từng đơn | Tháng trước |
| Báo giá đang treo | Bảng 3 cột tuổi (0-30, 31-60, trên 60 ngày) × người phụ trách, ô là tiền | Báo giá trong ô đó | Cả phòng |
| Khách lớn và khách im | Hai bảng cạnh nhau, cột doanh số 12 tháng và lần mua cuối | Trang khách: dòng thời gian chung gồm tương tác, báo giá, đơn, hóa đơn, thiết bị đang dùng | Doanh số giảm dần |

Trang khách là nơi KD dùng nhiều nhất: mở từ bất kỳ tên khách nào trên màn, có nút ghi nhanh tương tác và tạo nhu cầu ngay trên đó.

**Màn nhập và xin duyệt của KD**

| Mục | Người nhập điền | Ai duyệt | Link Drive |
| --- | --- | --- | --- |
| Tạo báo giá standard | chọn nhu cầu của khách (mã hàng và giá bán do app điền, không gõ mã tay), bảng nháp sửa được mọi ô, điều khoản thanh toán có mốc tính, hiệu lực. Bấm Lưu thì khóa, rồi xuất PDF và gửi | Giám đốc, chỉ khi có dòng giá dưới khung sàn | file yêu cầu của khách, nếu có |
| Tạo báo giá đặc biệt | chọn phương án giá đặc biệt đã được Giám đốc duyệt của case. Không có ô nhập: kinh doanh không sửa hàng, số lượng, giá hay điều kiện, chỉ In PDF và Gửi. Tạo ra là khóa ngay, có phiên bản và mã kiểm tra, mọi lần in và gửi vào nhật ký | Không cần, đã duyệt ở bước xin giá đặc biệt | không có |
| Xin giá đặc biệt | khách, mã hàng (app tự điền tên hàng và đơn giá standard), số lượng, số lượng tối thiểu được áp dụng (Giám đốc duyệt thì khóa), đơn giá đề xuất (app tự tính % giảm), lý do giảm giá, % khả năng thành công với giá mới | Giám đốc | file báo giá đối thủ hoặc thư khách, nếu có |
| Xin chính sách bán hàng | loại, khách hoặc phạm vi, nội dung đề nghị, giá trị ảnh hưởng, hạn áp dụng | Giám đốc | file đề xuất, nếu có |
| Xác nhận đơn từ báo giá, nộp CU | báo giá được đặt (đơn bán kế thừa từ báo giá: standard sửa số lượng tự do, đặc biệt không được thấp hơn mức tối thiểu Giám đốc đã duyệt), ngày khách cần, có cần lắp đặt không, giá đặc biệt đã duyệt (nếu dùng), bảo hành, bảo trì, giao hàng, yêu cầu hạn sử dụng khi giao | Bấm Nộp CU thì app chặn nếu dòng nào của báo giá đặc biệt thấp hơn mức tối thiểu; dòng đó không hưởng giá đặc biệt, phải tăng số lượng, xin lại hoặc bỏ dòng. KD không tạo PO | file PO của khách, bắt buộc |
| Nhập yêu cầu của khách | khách, hướng (hàng hóa hoặc dịch vụ tư vấn), nguồn (email, Zalo, điện thoại, họp), nội dung dán vào, hạn báo giá. AI soạn bảng nháp theo hướng đã chọn, người dùng sửa bảng, bấm Duyệt mới ghi vào Notion | KD xác nhận phần AI tách | file khách gửi, nếu có |
| Nhập cấu hình thầu | tên gói và bên mời thầu, nguồn (đã khai phá hoặc chào đại), hạn nộp, cấu hình kỹ thuật | không | file hồ sơ mời thầu, bắt buộc |

Xin chính sách bán hàng có 8 loại: công nợ, bảo trì, bảo hành, xuất hóa đơn cho hàng không nhập, tặng hàng, tỉ lệ chăm sóc khách hàng, giao hàng chậm, promotion đại trà. Mỗi loại có một dòng gợi ý ghi gì (công nợ ghi số ngày và mốc tính, tặng hàng ghi giá vốn và gắn với đơn nào).

Xin giá đặc biệt đi theo ba bước: KD nhập, Giám đốc duyệt, Tài chính - Kế toán (TC) ghi nhận. Giá được duyệt chỉ gắn vào dòng báo giá hoặc dòng đơn bán của đúng yêu cầu đó. Tuyệt đối không ghi giá đặc biệt vào Giá bán ở Price Hub, để giá standard và giá sàn không bị kéo thấp theo từng thỏa thuận riêng. TC thấy một dòng Ghi nhận giá đặc biệt trên màn sáng, bấm xác nhận để đóng việc.

Không thêm bảng mới nào ngoài hai bảng giá của team ERP (Giá khuyến mãi, Giá đặc biệt). Báo giá lưu ở Báo giá KH, PO lưu ở Đơn bán, yêu cầu của khách và cấu hình thầu lưu ở Nhu cầu (thầu gắn nhãn, vì năm đầu chưa có bảng Gói thầu). Xin chính sách lưu ở Việc cần làm. Xin giá đặc biệt lưu ở bảng Giá đặc biệt (mã GDB), giá khuyến mãi lưu ở bảng Giá khuyến mãi (mã KM), theo thiết kế của team ERP. Cột thêm mới, chờ duyệt cùng 12 cột đã đề xuất: Việc cần làm (Loại xin duyệt, Giá trị ảnh hưởng, Link file), Nhu cầu (Nhãn thầu, Link file).

Các yêu cầu kèm đơn do KD nhập một lần khi xác nhận PO: giá đặc biệt, bảo hành, bảo trì, giao hàng, hạn sử dụng. Các phòng sau đọc lại, không nhập lại: CU thấy hạn sử dụng và cách giao ngay trên dòng Cần đặt hàng và khi tạo PO gửi NCC; KT thấy bảo hành và bảo trì khi lắp đặt và lên lịch; TC thấy mã giá đặc biệt khi lập hóa đơn. Lưu vào 5 cột mới trên Đơn bán, chờ duyệt cùng các cột đã đề xuất: Mã giá đặc biệt, Bảo hành (tháng), Bảo trì, Điều kiện giao, Hạn dùng tối thiểu.

Cam kết sản lượng là một loại trong Xin yêu cầu đặc biệt, dùng cho hợp đồng nguyên tắc: khách cam kết lấy tổng số lượng trong một kỳ để hưởng giá thỏa thuận, không phải lấy một lần. Form có 4 mục riêng chỉ hiện với loại này: Tổng số lượng cam kết, Đã lấy (tự cộng từ các Đơn bán nối với báo giá), Còn phải lấy (tự tính), Đơn giá nếu không đạt cam kết. Hạn là Hiệu lực đến, tức hạn cuối kỳ. Một báo giá nối được nhiều Đơn bán. Khối Cam kết sắp hết kỳ hiện trên màn KD và CU khi còn 60 ngày hết kỳ mà chưa lấy đủ, nhắc lại mỗi 14 ngày. KD thúc khách lấy hết hoặc báo trước mức giá bị áp, CU giữ hàng gối đầu để giao theo từng đơn, Tài chính biết khoản chênh giá. Hết kỳ chưa đủ thì áp Đơn giá nếu không đạt cam kết.

Theo dõi báo giá nhà cung cấp: khi một giá nhập còn 7 ngày hết hạn giữ giá, CU báo Giám đốc bằng nút Báo Giám đốc; Giám đốc đồng ý thì dòng giá đó mới Vô hiệu. Báo giá khách đang gắn giá nhập đã hết hạn mà KD chưa có kết quả thì hiện thẻ "Báo giá gắn giá nhập đã hết hạn" bên KD, KD có 10 ngày kể từ ngày hết hạn để chốt và ghi kết quả deal. Nếu KD chốt được PO khi giá đã hết hạn, CU xin lại giá nhà cung cấp từ đầu rồi mới xác nhận cho KD; khi xác nhận, dòng giá nhập cũ Vô hiệu và được thay bằng dòng giá mới.

Đơn trễ có nút Xác nhận ngày giao mới để KD ghi ngày giao mới đã thỏa thuận với khách.

## Cung ứng (CU)

Mỗi sáng CU cần biết hàng nào phải đặt, hàng nào đang trễ và lô nào sắp hỏng trong kho.

**Màn mỗi sáng**

| Mục | Cho biết | Team ERP lấy từ |
| --- | --- | --- |
| Cần đặt hàng | SKU thiếu cho đơn đã duyệt và SKU dưới tồn tối thiểu, gom theo NCC | Dòng đơn bán chưa đủ hàng; tồn theo Lô so với SKU.Tồn tối thiểu |
| PO sắp về và PO trễ | PO về trong 3 ngày; PO quá ETA chưa nhập kho, kèm đơn bán bị ảnh hưởng | Đơn mua NCC (ETA) chưa có Phiếu kho nhập |
| Giá nhập sắp hết hiệu lực | SKU, NCC, ngày hết, còn 5 ngày | Giá nhập (Price Hub) |
| Lô cận hạn | Lô còn tồn hết hạn trong 90 và 30 ngày, số lượng, giá vốn | Lô (hạn dùng) + tổng Dòng phiếu kho |
| Đơn chờ giao | Đơn đủ hàng chưa xuất, xếp theo Ngày khách cần; đánh dấu đơn cần lắp đặt | Đơn bán (Đủ hàng, Cần lắp đặt) |
| Lô thiếu chứng từ | Lô đã nhập nhưng chưa có link CO/CQ/COA | Lô (Link chứng từ trống) |

**Báo cáo tháng**

| Mục | Cho biết | Team ERP lấy từ |
| --- | --- | --- |
| Tồn kho | Giá trị tồn theo nhóm hàng; tách Kho TCL và hàng giao thẳng | Dòng phiếu kho × giá vốn Lô, Phiếu kho.Điểm |
| Hàng nằm lâu | Lô còn tồn, quá 120 ngày không bán và không có dòng đơn bán đang mở (cùng danh sách Tồn lâu trên màn sáng của CU) | Ngày nhập Lô, lần xuất cuối |
| Giao đúng hẹn | % đơn giao trước hoặc đúng Ngày khách cần | Phiếu kho xuất (ngày) so với Đơn bán |
| NCC giao đúng ETA | % PO về đúng ETA, theo NCC; số ngày trễ trung bình | Phiếu kho nhập so với Đơn mua NCC (ETA) |
| Chi phí nhập | Chi phí nhập trên giá trị PO, theo NCC | Đơn mua NCC (Tổng chi phí nhập, giá trị, tỷ giá) |
| Hàng hủy | Lô hết hạn phải hủy, giá vốn | Phiếu kho điều chỉnh loại hủy |

Thời gian giao sau đơn thường trên 3 tháng do nhập khẩu, nên CU cần số ngày trễ theo từng NCC để KD báo giá thời gian giao sát thực tế.

**Mẫu biểu**

1. PO gửi NCC (tiếng Anh): số PO, SKU của hãng, số lượng, đơn giá, tiền tệ, điều kiện giao, địa chỉ nhận (Kho TCL hoặc địa chỉ khách nếu giao thẳng).
2. Phiếu xuất kho kiêm biên bản giao nhận: khách, SKU, số lô, hạn dùng, số lượng, điều kiện bảo quản, chỗ ký hai bên.
3. Nhãn lô in dán thùng: SKU, số lô, hạn dùng, mã vạch mã Lô.

**App phải làm hoặc chặn**

1. Chặn lưu PO khi giá nhập đã hết hiệu lực.
2. Chặn ghi sổ phiếu nhập khi thiếu số lô, hạn dùng (SKU có hạn), serial (SKU quản lý serial) hoặc Tổng chi phí nhập.
3. Khi xuất, app gợi ý lô hết hạn sớm nhất; chọn lô khác thì phải ghi lý do.
4. Quét mã vạch trên nhãn lô để nhập, xuất, kiểm kê trên điện thoại.
5. Hàng giao thẳng: một thao tác tạo cả phiếu nhập và phiếu xuất cùng ngày.

**Cách trình bày và truy xuất**

| Khối | Trình bày | Bấm vào thì ra | Mặc định lọc, sắp xếp |
| --- | --- | --- | --- |
| 4 ô số | Giá trị tồn, PO đang trễ (số PO), Lô cận hạn 90 ngày (tiền), Giao đúng hẹn tháng này (%) | Danh sách lô, PO hoặc đơn tương ứng | Cả phòng |
| Cần đặt hàng | Bảng gom theo NCC, mỗi NCC một nhóm mở/đóng; dòng có ô chọn | Đơn bán KD đã xác nhận và nộp CU, cộng dòng app đề xuất khi tồn dưới mức tối thiểu. CU duyệt đơn và là người duy nhất lên PO nhà cung cấp: chọn dòng, kiểm tra giá nhập còn hiệu lực rồi bấm Duyệt đơn và lên PO NCC. Xong app soạn mail tiếng Anh đẩy PO lên NCC, CU xem lại rồi mới gửi | Dòng phục vụ đơn bán lên trên, dòng bù tồn tối thiểu xuống dưới |
| Hàng đang về | Trục thời gian 8 tuần tới, mỗi PO một chấm theo ETA; vạch hôm nay; PO quá ETA dồn bên trái vạch, màu đỏ | PO, kèm danh sách đơn bán đang chờ PO đó | Theo ETA |
| Lô cận hạn | Bảng, cột số ngày còn lại, đỏ dưới 30 ngày | Trang lô | Ngày còn lại tăng dần |
| Tồn theo nhóm hàng | Thanh ngang chia hai đoạn Kho TCL và Giao thẳng | Danh sách lô của nhóm | Giá trị giảm dần |
| NCC giao đúng ETA | Bảng NCC: % đúng, số ngày trễ trung bình, số PO 12 tháng | PO của NCC đó | % đúng tăng dần (NCC tệ nhất lên đầu) |
| Quét mã (điện thoại) | Nút camera cố định ở góc màn | Quét nhãn lô ra trang lô: tồn, hạn dùng, link chứng từ, lịch sử nhập xuất, nút Xuất và Kiểm kê |  |

Trang lô là lớp 3 quan trọng nhất của CU: từ đây biết lô đã đi cho khách nào, đơn nào, khi cần thu hồi hoặc khách xin CO/CQ.

**Hai khối nhập thêm của CU**

| Mục | Hiển thị và cách dùng | Link Drive |
| --- | --- | --- |
| Cần hỏi giá nhà cung cấp | Bảng nằm trên khối Cần đặt hàng. Mỗi dòng là món khách cần mà chưa có giá nhập còn hiệu lực, gồm cả hàng TCL chưa từng bán. Cột: hàng, nguồn (nhu cầu hoặc đơn), hạn báo giá cho khách, NCC gợi ý. Xếp theo hạn báo khách. Nút Tạo việc xin giá, hỏi rồi thì hiện Đã hỏi, chờ trả lời | không |
| Nhập báo giá của nhà cung cấp | Báo giá NCC luôn là file nên không nhập tay. CU chọn NCC và dán link Google Drive của file, AI đọc ra bảng nháp gồm mã hàng, tên hàng, đơn giá, tiền tệ, hiệu lực đến, điều kiện giao. CU sửa bảng, bấm Duyệt mới ghi vào Giá nhập. Duyệt xong, dòng chờ giá của mã hàng đó tự biến mất và app nhắc trước 5 ngày khi giá hết hiệu lực | file báo giá NCC, bắt buộc |

Báo giá NCC lưu vào Giá nhập có sẵn ở Price Hub, thêm một cột Link file. Không thêm bảng.

**Tồn lâu và giá khuyến mãi trên màn CU:** khối Tồn lâu trên 4 tháng liệt kê lô còn tồn, quá 120 ngày không bán, không có dòng đơn bán đang mở, xếp theo giá trị tồn. Cột: lô, hàng, ngày nhập, số ngày không bán, hạn dùng còn, giá vốn, giá khuyến mãi, nút Đề xuất giá khuyến mãi. Dữ liệu lấy từ 4 cột công thức mới trên bảng Lô (ngày nhập, ngày xuất bán gần nhất, số ngày không bán, Tồn lâu). Thứ Hai hằng tuần app tự tạo đề xuất khuyến mãi cho lô tồn lâu, còn lô dưới 90 ngày hạn dùng thì đề xuất khuyến mãi Cận date. Lý do có 4 loại: Cận date, Tồn lâu, Thanh lý, Chương trình.

Khối Giá khuyến mãi và giá đặc biệt đang hiệu lực, chỉ xem, hiện ở cả màn KD và CU, kèm ô số giá chờ Giám đốc duyệt. Hai loại giá này không bao giờ ghi vào Giá bán. Khi báo giá, app lấy giá theo thứ tự: giá đặc biệt đã duyệt cho đúng khách, rồi giá khuyến mãi đã duyệt, rồi Giá bán, và ghi vào cột Nguồn giá của dòng báo giá. Trạng thái giá khuyến mãi: Đề xuất, Đã duyệt, Hết hiệu lực. Trạng thái giá đặc biệt: Chờ duyệt, Đã duyệt, Từ chối, Đã dùng, Hết hạn.

## Kỹ thuật - Dịch vụ (KT)

Mỗi sáng KT cần biết máy nào đang hỏng, máy nào đến lịch và kỹ sư nào đi đâu.

**Màn mỗi sáng**

| Mục | Cho biết | Team ERP lấy từ |
| --- | --- | --- |
| Ca đang mở | Phiếu sửa chữa xếp theo số giờ đã mở; đỏ khi quá 4 giờ chưa phản hồi | Phiếu dịch vụ (loại, ngày giờ tạo, trạng thái) |
| Máy chờ lắp | Đơn đã giao có Cần lắp đặt, số ngày từ lúc giao; đỏ khi quá 7 ngày | Đơn bán Đã giao + Cần lắp đặt, chưa có Phiếu dịch vụ Lắp đặt xong |
| Đến lịch bảo trì, hiệu chuẩn | Máy đến lịch trong 14 ngày, gom theo tỉnh để đi một chuyến | Thiết bị khách (Lần bảo trì kế) + địa chỉ Tổ chức |
| Lịch kỹ sư | Ai đi ca nào hôm nay và 7 ngày tới | Phiếu dịch vụ (Người TCL, ngày hẹn) |
| Chờ linh kiện | Ca đang chờ hàng, ETA linh kiện | Phiếu dịch vụ → Đơn bán linh kiện → Đơn mua NCC (ETA) |

**Báo cáo tháng**

| Mục | Cho biết | Team ERP lấy từ |
| --- | --- | --- |
| Số ca theo loại | Lắp đặt, đào tạo, bảo trì, hiệu chuẩn, sửa; trong và ngoài bảo hành | Phiếu dịch vụ |
| Thời gian xử lý | Giờ phản hồi và số ngày sửa xong, trung bình theo tháng | Phiếu dịch vụ (tạo, phản hồi, đóng) |
| Máy hay hỏng | Model có từ 2 ca sửa trong 6 tháng | Phiếu dịch vụ → Thiết bị khách → SKU |
| Bảo trì đúng lịch | % ca bảo trì làm trước hoặc đúng ngày đến hạn | Phiếu dịch vụ so với Lần bảo trì kế |
| Doanh thu dịch vụ | Tiền từ sửa ngoài bảo hành và hợp đồng bảo trì | Đơn bán có SKU dịch vụ kỹ thuật |
| Sắp hết bảo hành | Máy hết bảo hành trong 3 tháng tới, đã có hợp đồng bảo trì chưa | Thiết bị khách (hết bảo hành) + Đơn bán bảo trì |

**Mẫu biểu**

1. Biên bản lắp đặt và bàn giao: khách, model, serial, ngày lắp, ngày hết bảo hành, danh sách phụ kiện, người được đào tạo, chỗ ký.
2. Biên bản bảo trì, hiệu chuẩn: hạng mục kiểm, kết quả đạt/không, ngày lần sau.
3. Phiếu sửa chữa: triệu chứng, nguyên nhân, linh kiện thay, trong hay ngoài bảo hành.

Cả 3 mẫu in ra từ Phiếu dịch vụ, ký xong chụp lại và dán link vào phiếu.

**App phải làm hoặc chặn**

1. Xuất kho SKU có Quản lý serial thì tự tạo Thiết bị khách với serial và khách.
2. Đóng Phiếu dịch vụ bảo trì thì tự dời Lần bảo trì kế theo chu kỳ của model.
3. Chặn đóng phiếu khi chưa có link biên bản.
4. Mở Phiếu dịch vụ bằng điện thoại tại lab khách, quét serial để tìm máy.

**Cách trình bày và truy xuất**

| Khối | Trình bày | Bấm vào thì ra | Mặc định lọc, sắp xếp |
| --- | --- | --- | --- |
| 4 ô số | Ca đang mở, Ca quá 4 giờ chưa phản hồi, Máy chờ lắp, Bảo trì đến hạn 14 ngày | Danh sách phiếu hoặc máy tương ứng | Cả phòng |
| Ca đang mở | Bảng kéo thả (kanban) 5 cột: Mới, Đã hẹn, Chờ linh kiện, Đang làm, Chờ biên bản; thẻ ghi khách, model, số giờ đã mở | Kéo thẻ sang cột khác để đổi trạng thái; bấm thẻ ra Phiếu dịch vụ | Giờ đã mở giảm dần trong mỗi cột |
| Lịch kỹ sư | Lịch tuần, mỗi hàng một kỹ sư, ô là ca đã hẹn | Phiếu dịch vụ; kéo ô sang ngày khác để dời hẹn | Tuần này |
| Bảo trì đến hạn | Danh sách gom theo tỉnh, mỗi tỉnh ghi số máy | Chọn nhiều máy cùng tỉnh rồi bấm Tạo chuyến, app tạo một phiếu cho mỗi máy cùng ngày | Ngày đến hạn |
| Máy hay hỏng | Bảng model × số ca sửa 6 tháng | Các phiếu sửa của model | Số ca giảm dần |
| Tra máy | Ô tìm serial và nút quét trên điện thoại | Trang thiết bị: khách, ngày lắp, hạn bảo hành, lịch sử mọi phiếu, file biên bản, nút Mở phiếu mới |  |

Trang thiết bị là nơi kỹ sư bắt đầu khi đứng ở lab khách: quét serial, xem máy còn bảo hành không, mở phiếu ngay.

## Tư vấn - Tuân thủ (TV)

TV cần thấy mốc dự án sắp đến hạn và giấy phép sắp hết hạn. Số dự án hiện ít nên màn hằng ngày ngắn, phần lớn nằm trong báo cáo tháng.

**Màn mỗi sáng**

| Mục | Cho biết | Team ERP lấy từ |
| --- | --- | --- |
| Mốc đến hạn | Mốc còn 14 ngày, khách, sản phẩm phải bàn giao; đỏ khi quá hạn | Việc cần làm có nguồn là Dòng đơn bán SKU tư vấn |
| Mốc xong chưa lên hóa đơn | Mốc đã nghiệm thu mà TC chưa xuất hóa đơn | Việc mốc đã xong, Dòng đơn bán chưa có Hóa đơn |
| Giấy phép sắp hết hạn | Giấy nào, hết ngày nào, còn 90 và 30 ngày | Việc cần làm lặp có hạn (xem mục cuối) |
| Lô nhập cần giấy phép | PO có hóa chất hoặc thiết bị y tế cần giấy tờ trước khi cập cảng | Đơn mua NCC → SKU (cần giấy phép, xem mục cuối) |

**Báo cáo tháng**

| Mục | Cho biết | Team ERP lấy từ |
| --- | --- | --- |
| Tiến độ từng dự án | Số mốc xong trên tổng số mốc, mốc trễ bao nhiêu ngày | Dòng đơn bán theo Đơn bán + Việc cần làm |
| Doanh thu tư vấn | Đã xuất hóa đơn, đã thu, còn lại theo hợp đồng | Dòng đơn bán SKU tư vấn + Hóa đơn + Thanh toán |
| Danh mục giấy phép | Mọi giấy còn hiệu lực, ngày hết, link file | Thư mục Drive pháp lý + Việc cần làm lặp |

**Mẫu biểu**

1. Đề cương dự án: phạm vi, danh sách mốc, sản phẩm bàn giao và tiêu chí đạt của từng mốc, giá từng mốc. Đây là báo giá KH dạng dịch vụ, dùng chung Template Hub.
2. Biên bản nghiệm thu mốc: tên mốc, sản phẩm đã giao, kết luận đạt, chỗ ký khách.
3. Bộ hồ sơ năng lực công ty: giữ sẵn trên Drive, cập nhật mỗi quý.

**App phải làm hoặc chặn**

1. Tạo Đơn bán tư vấn thì tự sinh một Việc cần làm cho mỗi mốc, hạn lấy từ đề cương.
2. Chặn đánh dấu mốc xong khi chưa có link biên bản nghiệm thu; mốc xong thì sinh việc cho TC xuất hóa đơn.

**Cách trình bày và truy xuất**

| Khối | Trình bày | Bấm vào thì ra | Mặc định lọc, sắp xếp |
| --- | --- | --- | --- |
| 4 ô số | Dự án đang chạy, Mốc trễ, Giấy phép hết hạn trong 90 ngày, Tiền tư vấn chưa thu | Danh sách dự án, mốc, giấy hoặc hóa đơn |  |
| Tiến độ dự án | Mỗi dự án một hàng trên trục thời gian, mốc là hình thoi đặt đúng hạn: xong tô đặc, chưa xong để rỗng, trễ tô đỏ | Bấm mốc ra việc của mốc, link biên bản, trạng thái hóa đơn; bấm tên dự án ra Đơn bán | Dự án có mốc gần nhất lên đầu |
| Giấy phép | Bảng: tên giấy, ngày hết, số ngày còn lại, link file | Mở file trên Drive | Ngày còn lại tăng dần |
| Lô nhập cần giấy phép | Danh sách PO kèm ETA và đã đủ giấy hay chưa | PO và thư mục Drive của PO | ETA tăng dần |

## Tài chính - Kế toán (TC)

Mỗi sáng TC cần biết hôm nay phải thu ai, trả ai, và 2 tuần tới tiền có đủ không. Chưa có phần mềm kế toán nên các file Excel xuất ra phải đủ để kế toán làm sổ.

**Màn mỗi sáng**

| Mục | Cho biết | Team ERP lấy từ |
| --- | --- | --- |
| Đơn chờ duyệt công nợ | Đơn mới, khách đang nợ bao nhiêu, có hóa đơn quá hạn trên 6 tháng không; còn bao nhiêu giờ trong 4 giờ | Đơn bán Chờ hàng chưa duyệt + Hóa đơn của Công tác |
| Cần xuất hóa đơn | Đơn đã tới mốc tính (giao, lắp, nghiệm thu) mà chưa có hóa đơn | Đơn bán (trạng thái, Điều khoản thanh toán) chưa nối Hóa đơn |
| Phải thu | Hóa đơn đến hạn trong 3 ngày và đã quá hạn, theo khách | Hóa đơn bán (hạn) trừ tổng Thanh toán |
| Phải trả | Hóa đơn mua đến hạn trong 5 ngày, số tiền theo ngoại tệ và quy VNĐ | Hóa đơn mua (hạn, tiền tệ) |
| Tiền 2 tuần tới | Thu dự kiến, chi dự kiến, chênh lệch theo tuần; tuần âm tô đỏ | Hóa đơn bán và mua còn nợ theo hạn; chi cố định nhập tay |

**Báo cáo tháng**

| Mục | Cho biết | Team ERP lấy từ |
| --- | --- | --- |
| Doanh thu, giá vốn, lãi gộp | Toàn công ty, tách hàng hóa / dịch vụ kỹ thuật / tư vấn | Hóa đơn bán trong tháng → Dòng đơn bán → SKU (loại) + giá vốn Lô |
| Tuổi nợ phải thu | Theo khách: chưa hạn, 1-30, 31-90, 91-180, trên 180 ngày | Hóa đơn bán còn nợ |
| Phải trả NCC | Theo NCC và tiền tệ, chênh lệch tỷ giá khi trả | Hóa đơn mua + Thanh toán |
| Đối chiếu | Danh sách hóa đơn trên cổng hóa đơn điện tử chưa có trong ERP và ngược lại | Hóa đơn so với file tải từ cổng |

**Mẫu biểu và file xuất**

1. Thư nhắc nợ gửi khách: số hóa đơn, ngày, số tiền còn nợ, hạn, số tài khoản.
2. Biên bản đối chiếu công nợ cuối quý theo khách.
3. File Excel tháng cho kế toán: sổ hóa đơn bán, sổ hóa đơn mua, sổ thanh toán, phiếu nhập xuất kèm giá vốn. Cột do kế toán chốt một lần rồi giữ cố định.

**App phải làm hoặc chặn**

1. Tính hạn hóa đơn tự động từ Điều khoản thanh toán của Đơn bán, không gõ tay.
2. Chặn sửa hóa đơn đã ghi sổ; sai thì tạo hóa đơn điều chỉnh.
3. Thanh toán vượt số còn nợ của hóa đơn thì cảnh báo trước khi lưu.
4. Khách có hóa đơn quá hạn trên 6 tháng thì đơn mới của khách đó tự vào trạng thái Chờ Giám đốc.

**Cách trình bày và truy xuất**

| Khối | Trình bày | Bấm vào thì ra | Mặc định lọc, sắp xếp |
| --- | --- | --- | --- |
| 4 ô số | Phải thu, Trong đó quá hạn, Phải trả 7 ngày tới, Số dư dự kiến cuối tuần sau | Hóa đơn tạo nên số; ô số dư mở khối dòng tiền |  |
| Duyệt công nợ | Hàng đợi trên cùng màn, mỗi đơn ghi khách đang nợ bao nhiêu, còn bao nhiêu giờ trong 4 giờ, hai nút Được xuất và Chờ Giám đốc | Bấm tên khách ra sổ công nợ của khách: mọi hóa đơn, thanh toán, số còn nợ | Sắp hết 4 giờ lên đầu |
| Tuổi nợ | Ma trận khách × 5 nhóm tuổi, ô là tiền, ô trên 180 ngày tô đỏ | Danh sách hóa đơn trong ô, nút Soạn thư nhắc nợ | Tổng nợ giảm dần |
| Dòng tiền | Cột thu và cột chi theo tuần, đường số dư chạy qua; tuần âm tô đỏ | Hóa đơn và khoản chi cố định rơi vào tuần đó | 2 tuần tới, chọn được 4 tuần |
| Doanh thu, lãi gộp | Bảng 3 dòng (hàng hóa, dịch vụ kỹ thuật, tư vấn) × 12 tháng | Hóa đơn của loại và tháng đó | 12 tháng gần nhất |
| File cho kế toán | Một nút Xuất file tháng, chọn tháng | Tải 1 file Excel nhiều sheet: hóa đơn bán, hóa đơn mua, thanh toán, nhập xuất có giá vốn | Tháng trước |

## Vận hành số - Nhân sự (VH) và màn của Giám đốc

VH cần biết hệ thống có chạy đúng không và dữ liệu có đang phình không. Giám đốc cần một màn duy nhất gom việc chờ duyệt và vài số sống còn.

**Màn mỗi sáng của VH**

| Mục | Cho biết | Team ERP lấy từ |
| --- | --- | --- |
| Lỗi kiểm cứng | Lỗi script 7h sáng chưa xử lý: tồn lệch, bản ghi khóa bị sửa, việc trùng | Log kiểm cứng |
| Đồng bộ | Số lần sync lỗi trong 24 giờ, bảng nào | Log đồng bộ |
| Chi phí AI | Hôm qua bao nhiêu, bao nhiêu % trần ngày, model nào | Log gọi AI |
| Việc quá hạn theo phòng | Số việc quá hạn của mỗi phòng, việc quá 3 ngày | Việc cần làm theo Người TCL |
| Người không vào app | Ai 3 ngày không đăng nhập | Log hành động người dùng |

**Báo cáo tháng của VH**

| Mục | Cho biết | Team ERP lấy từ |
| --- | --- | --- |
| Dữ liệu phình | Số dòng mới mỗi bảng trong tháng; cột trống trên 90% số dòng (ứng viên bỏ) | Đếm trên cache Postgres |
| AI | Số lần gọi, chi phí theo model và theo việc, % lần Haiku phải nâng lên Sonnet | Log gọi AI |
| Lỗi lặp | Lỗi gặp từ 2 lần, đã thành luật AI chưa | Báo cáo audit, docs/rules/ai-rules.md |
| KPI các phòng | Số theo JD của từng trưởng phòng | Báo cáo tháng của 5 phòng ở trên |

Cột trống trên 90% là cách đo luật "không nghiệp vụ nào dùng thì bỏ" bằng số, thay vì đoán.

**Màn của Giám đốc (mỗi sáng, một trang)**

| Mục | Cho biết | Team ERP lấy từ |
| --- | --- | --- |
| Chờ tôi duyệt | Giá dưới khung, PO trữ hàng, đơn bị chặn vì nợ, PR đổi cấu trúc | Báo giá KH, Đơn mua NCC, Đơn bán ở trạng thái chờ duyệt; danh sách PR |
| Doanh số tháng này | Đến hôm nay, so cùng kỳ tháng trước | Đơn bán |
| Tiền 2 tuần tới | Tuần nào âm | Màn TC |
| Đơn giao trễ | Đơn hàng về sau ngày khách cần | Màn KD |
| Nợ xấu | Khách có hóa đơn quá hạn trên 6 tháng | Màn TC |

**App phải làm hoặc chặn**

1. Mỗi màn ở trên chỉ hiện cho vai được phân quyền; Giám đốc xem được mọi màn.
2. Dừng mọi lệnh gọi AI khi chi phí ngày chạm trần, báo VH.
3. Người nghỉ việc: một thao tác thu hết quyền app, Notion, Drive và chuyển việc đang mở cho người khác.

**Cách trình bày và truy xuất: màn VH**

| Khối | Trình bày | Bấm vào thì ra | Mặc định lọc, sắp xếp |
| --- | --- | --- | --- |
| 4 ô số | Lỗi kiểm cứng chưa xử lý, Sync lỗi 24 giờ, Chi phí AI hôm qua (% trần), Việc quá hạn toàn công ty | Dòng log hoặc danh sách việc tương ứng |  |
| Việc quá hạn theo phòng | Thanh ngang 6 phòng | Danh sách việc quá hạn của phòng | Số việc giảm dần |
| Chi phí AI | Đường theo ngày 30 ngày qua, vạch ngang là trần ngày | Log gọi AI của ngày đó: việc gì, model, token, chi phí | 30 ngày |
| Dữ liệu phình | Bảng: tên bảng, dòng mới tháng này, cột trống trên 90% | Danh sách cột trống, nút Đề xuất bỏ (tạo nháp PR) | Số cột trống giảm dần |
| Lỗi lặp | Danh sách lỗi gặp từ 2 lần, cột đã thành luật AI chưa | Báo cáo audit có dòng log làm bằng chứng | Chưa thành luật lên đầu |

**Cách trình bày và truy xuất: màn Giám đốc**

Một trang, không có tầng 3. Hàng đợi duyệt nằm trên cùng, 4 ô số nằm dưới.

| Khối | Trình bày | Bấm vào thì ra |
| --- | --- | --- |
| Chờ tôi duyệt | Danh sách gộp 4 loại (giá dưới khung, PO trữ hàng, đơn bị chặn vì nợ, PR cấu trúc); mỗi dòng có nút Duyệt và Từ chối kèm ô lý do | Bản ghi cần duyệt, kèm số liệu phòng đề nghị đã ghi (giá khung, công nợ, tồn) |
| Doanh số tháng này | Ô số, so cùng kỳ tháng trước | Màn KD, lọc tháng này |
| Tiền 2 tuần tới | Ô số dư thấp nhất trong 2 tuần, đỏ nếu âm | Khối dòng tiền của màn TC |
| Đơn giao trễ | Ô số đơn | Khối đơn có nguy cơ trễ của màn KD |
| Nợ xấu | Ô số tiền quá hạn trên 6 tháng | Khối tuổi nợ của màn TC, lọc trên 180 ngày |

Từ màn Giám đốc bấm vào đâu cũng rơi vào màn của phòng chủ số liệu, đã lọc sẵn. Giám đốc và trưởng phòng nhìn cùng một con số, không có bản báo cáo riêng.

## Yêu cầu cần thêm dữ liệu

Team ERP so từng yêu cầu ở trên với 13 bảng đã duyệt. Phần lớn chạy được ngay; 12 yêu cầu dưới đây cần thêm một giá trị lựa chọn, một cột, hoặc một con số từ Giám đốc. Không yêu cầu nào cần bảng mới.

| Yêu cầu | Owner | Cần thêm | Đề xuất |
| --- | --- | --- | --- |
| Chặn giá dưới khung | KD | Hệ số giá end user và dealer | Giám đốc cho số; không thêm cột nếu Price Hub đã có hệ số |
| Báo cáo theo nhóm hàng; tách hàng hóa / dịch vụ / tư vấn | KD, CU, TC | Nhóm hàng trên SKU | Kiểm Product Hub; nếu đã có thì thêm 2 giá trị Dịch vụ kỹ thuật, Tư vấn |
| PO tiếng Anh ghi mã hãng | CU | Mã hàng của hãng trên SKU | Kiểm Product Hub; thiếu thì thêm 1 cột |
| Lý do không xuất theo FEFO | CU | 1 cột chữ trên Dòng phiếu kho | Thêm, Auditor cần để soi xuất sai lô |
| Báo cáo hàng hủy | CU | Giá trị "Hủy" trong loại Phiếu kho | Thêm giá trị, không thêm cột |
| Ca hỏng quá 4 giờ, lịch kỹ sư, đóng phiếu cần biên bản | KT | Trên Phiếu dịch vụ: Giờ phản hồi, Ngày hẹn, Trong bảo hành, Link biên bản, nối Đơn bán | Thêm 5 cột; đây là đủ cho KPI của KT |
| Tự dời lịch bảo trì | KT | Chu kỳ bảo trì (tháng) trên SKU | Thêm 1 cột, chỉ điền cho SKU thiết bị |
| Giấy phép sắp hết hạn | TV | Nơi ghi ngày hết hạn | Không lập bảng: mỗi giấy một Việc cần làm có hạn, link file ở Drive |
| Lô nhập cần giấy phép | TV | Cần giấy phép nhập (có/không) trên SKU | Thêm 1 cột; bỏ yêu cầu nếu TV chấp nhận tự xem từng PO |
| Duyệt công nợ trong 4 giờ | TC | Giá trị "Được xuất", "Chờ Giám đốc" trong trạng thái Đơn bán | Thêm giá trị, không thêm cột |
| Phải trả theo ngoại tệ | TC | Tiền tệ, Tỷ giá trên Hóa đơn và Thanh toán | Kiểm thiết kế; thiếu thì thêm 2 cột. Thanh toán lên 6 cột |
| Tiền 2 tuần tới | TC | Chi cố định (lương, thuê, phần mềm) | Một file Excel TC cập nhật tháng, app đọc; không lập bảng |

Tổng nếu duyệt hết: thêm tối đa 12 cột (4 trên SKU, 5 trên Phiếu dịch vụ, 1 trên Dòng phiếu kho, 2 trên Hóa đơn hoặc Thanh toán), không thêm bảng.

**Cần mày quyết**

- [x] Duyệt 12 đề xuất trên (gạch dòng nào không đồng ý)
- [x] Hệ số giá end user và dealer (chênh 20%)
- [x] Ngưỡng lãi gộp thấp để tô đỏ (KD đề xuất 15%)

## Làm ngay trên màn và cách bố trí CRM

Nguyên tắc: người dùng làm được nghiệp vụ của phòng mình ngay trên màn của phòng, không phải mở Notion. Mỗi thao tác ghi vào bảng đã có, không thêm bảng. Chỗ nào đính kèm file thì dán link Google Drive.

| Phòng | Làm ngay trên màn |
| --- | --- |
| KD | ghi tương tác, tạo nhu cầu, tạo báo giá, xin giá đặc biệt, xin chính sách bán hàng, xác nhận PO, nhập cấu hình thầu, gửi lại báo giá treo, nhắc nợ |
| CU | duyệt đơn KD nộp và lên PO nhà cung cấp từ Cần đặt hàng, tạo việc xin giá, nhập báo giá NCC, lập phiếu nhập kèm số lô, xuất kho theo lô, giao thẳng một thao tác, kiểm kê bằng quét mã, gắn link chứng từ cho lô, đổi ETA của PO |
| KT | kéo thẻ đổi trạng thái ca, kéo ô dời lịch hẹn, tạo chuyến bảo trì theo tỉnh, mở và đóng phiếu dịch vụ kèm link biên bản, ghi linh kiện thay, thêm thiết bị khách thủ công |
| TV | tạo đơn tư vấn tự sinh mốc, đánh dấu mốc xong kèm link nghiệm thu, nhập giấy phép và hạn, dời hạn mốc kèm lý do |
| TC | lập hóa đơn từ đơn, ghi thanh toán một phần hoặc gộp nhiều hóa đơn, xin điều chỉnh hoặc hủy hóa đơn, nhập chi phí nhập từ link file Excel, nhắc nợ, xuất Excel cho kế toán bên ngoài |
| VH | duyệt hoặc từ chối hàng chờ của Giám đốc, đổi người phụ trách, chỉnh phân quyền, sửa luật nhắc, xem nhật ký và khôi phục bản cũ |

**Màn Khách hàng (CRM)** là tab riêng, dùng chung cho KD, TV, TC và KT, và vẫn theo 3 tầng. Tầng 1 có 4 ô: khách đang theo dõi, khách im trên 90 ngày, nhu cầu chờ báo giá, việc chăm sóc quá hạn. Tầng 2 là bảng kéo thả 4 cột: Nhu cầu mới, Đã báo giá, Chờ PO khách, Đã lên đơn; kéo thẻ vào Đã lên đơn thì mở form Xác nhận đơn từ báo giá. Tầng 3 là danh sách khách lọc theo người phụ trách và lịch chăm sóc. Bấm tên khách ra trang khách, nơi gom mọi thứ về một khách: đầu mối, chính sách đang áp dụng, công nợ, thiết bị đang dùng, dòng thời gian chung (tương tác, báo giá, đơn, hóa đơn, phiếu dịch vụ) và các nút ghi cuộc gọi, tạo nhu cầu, tạo báo giá, xin chính sách. Năm đầu chưa có bảng Cơ hội, nên bảng kéo thả đọc từ trạng thái của Nhu cầu, Báo giá KH và Đơn bán.
