# Dashboard mẫu: màn hình, nút, luật hiển thị, phần còn thiếu

File chạy được: `dashboard-mau.html` (một file HTML, JavaScript thuần, mở bằng trình duyệt, không cần server). Đây là bản mẫu để owner bấm thử và góp ý. Dữ liệu là dữ liệu giả cứng trong file, nút Lưu không ghi vào Notion hay Drive. Bản đã publish: https://claude.ai/artifact/2htA5WKnjehQsi4KDBeVzX (phiên bản 19 khi viết file này, trùng với file `dashboard-mau.html` cạnh đây).

Đặc tả bằng chữ của từng màn nằm ở `03-yeu-cau-owner.md`. File này mô tả những gì bản mẫu đang làm thật, để người sau sửa tiếp hoặc dựng lại bằng webapp thật.

## Cấu trúc chung

3 tab: KD (Kinh doanh), CU (Cung ứng), CRM. Mở thẳng tab CU hoặc CRM bằng `#cu`, `#crm` trên URL. Công tắc phạm vi "của tôi / cả phòng" lọc dữ liệu theo người (mặc định "của tôi", người dùng mẫu là Linh).

Mỗi màn có 3 tầng:
1. Tầng 1: 4 ô số. Bấm ô ra danh sách đầy đủ, bấm cột để sắp xếp, có nút xuất Excel (bản mẫu chỉ hiện thông báo).
2. Tầng 2: việc cần xử lý hôm nay. Hàng nút tạo nhanh ở đầu tầng, rồi các khối việc.
3. Tầng 3: biểu đồ và bảng theo tháng.

Mọi bản ghi (khách, báo giá, đơn, hợp đồng) bấm vào ra hồ sơ. Mọi nút "Việc cần xử lý" mở form có sẵn khách và mã.

Chế độ góp ý: nút "Góp ý chỗ cần sửa" cho owner chọn một vùng trên màn và viết bình luận. Bình luận đi vào hệ thống comment của trang đã publish. Chỉ có hiệu lực khi dùng bản publish, không có trong file chạy local.

## Màn KD

Ô số: Doanh số tháng 11, Báo giá đang treo, Báo giá thành đơn 90 ngày, Nợ quá 15 ngày.

Hàng nút tạo nhanh (theo thứ tự): Tạo báo giá standard, Tạo báo giá đặc biệt, Xin giá đặc biệt, Xin chính sách bán hàng, Xác nhận đơn từ báo giá, Nhập yêu cầu của khách, Nhập cấu hình thầu.

Khối ở tầng 2:
- Việc cần xử lý: đỏ trước rồi theo hạn (nợ quá hạn, đơn trễ, báo giá treo trên 60 ngày, nhu cầu chưa báo giá, khách im 90 ngày).
- Đơn có nguy cơ trễ: mỗi dòng một thanh, vạch đen là ngày khách cần, chấm là ETA hàng về, chấm nằm sau vạch thì đỏ. Nút "Xác nhận ngày giao mới" mở form ghi ngày giao mới đã thỏa thuận với khách.
- Báo giá gắn giá nhập đã hết hạn: hiện báo giá khách đang gắn một giá nhập đã hết hạn mà chưa có kết quả. KD có 10 ngày kể từ ngày hết hạn để chốt. Nút "Ghi kết quả deal".
- Cam kết sắp hết kỳ: hợp đồng nguyên tắc cam kết sản lượng còn phải lấy và còn 60 ngày hoặc ít hơn tới hết kỳ. Hiện đã lấy trên cam kết (phần trăm), còn phải lấy, ngày hết kỳ (đỏ khi còn 21 ngày hoặc ít hơn), đơn giá nếu không đạt. Nhắc lại mỗi 14 ngày. Nút "Ghi đã thúc khách". Hợp đồng còn xa hơn 60 ngày hoặc đã lấy đủ thì không hiện.
- Giá khuyến mãi và giá đặc biệt chờ Giám đốc duyệt.

Tầng 3: doanh số 12 tháng, lãi gộp theo nhóm hàng, báo giá đang treo theo tuổi, khách lớn và khách im.

### Form của KD

Bộ máy form chung: các kiểu ô text, number, date, select, area, drive (link Google Drive hoặc Docs, bắt đầu bằng https://drive.google.com hoặc docs.google.com), ro (chỉ đọc, app tự điền), sku (gõ mã hàng, app tự điền tên và đơn giá), sep (dòng ngăn nhóm), lines (bảng dòng hàng). Ô bắt buộc có dấu sao, thiếu thì lỗi đỏ ngay dưới form, không đóng form.

Tạo báo giá standard
- Phải kế thừa từ nhu cầu của khách. Chọn mã nhu cầu (NC-0102, NC-0103, NC-0104...) thì các ô khác mới hiện ra, KD không tự gõ mã hàng.
- Sinh ra bảng nháp sửa được mọi thứ (số lượng, đơn giá, dòng). Sau đó Lưu, xuất PDF, gửi.
- Giá lấy theo thứ tự: giá đặc biệt đã duyệt, rồi giá khuyến mãi đã duyệt, rồi Giá bán. Nguồn giá ghi ở cột Nguồn giá.
- Dòng có đơn giá dưới khung sàn (bản mẫu giả định 90% Giá bán) chờ Giám đốc duyệt. Team ERP đề xuất thay bằng nút "Xin giá đặc biệt cho dòng này", chưa làm, chờ owner.

Tạo báo giá đặc biệt
- Chọn một báo giá đặc biệt đã duyệt (mã BGDB, ví dụ GDB-260013, GDB-260015). Nội dung chỉ đọc, KD không sửa phương án đã phê duyệt. Hiện phiên bản (v1) và mã kiểm tra (hash) để truy xuất toàn vẹn dữ liệu.
- KD chỉ có nút "In PDF và gửi".

Xin giá đặc biệt
- Ô: khách, case (mã nhu cầu), mã hàng (tự điền tên và đơn giá standard), số lượng, số lượng tối thiểu được áp dụng, đơn giá đề xuất (app tự tính % giảm), lý do giảm, % khả năng thành công (0 đến 100), link file.
- Mỗi case chỉ xin tối đa 5 lần. Dưới ô case hiện "Đã xin n/5 lần". Chọn case đã đủ 5 lần (NC-0087) thì bị chặn khi lưu, việc tiếp theo Giám đốc quyết ngoài hệ thống.
- Số lượng tối thiểu: Giám đốc duyệt thì số này bị khóa. Đơn của KD có dòng thấp hơn số này không hưởng giá đặc biệt và không nộp CU được (xem form xác nhận đơn).

Xin chính sách bán hàng (cũng là form Xin yêu cầu đặc biệt)
- 9 loại: công nợ, bảo trì, bảo hành, xuất hóa đơn cho hàng không nhập, tặng hàng, tỉ lệ chăm sóc khách hàng, giao hàng chậm, promotion đại trà, cam kết sản lượng. Mỗi loại có dòng gợi ý ghi gì.
- Loại Cam kết sản lượng hiện thêm 4 mục: Tổng số lượng cam kết, Đã lấy (tự cộng từ các Đơn bán nối với báo giá, bản mẫu để 0), Còn phải lấy (tự tính bằng tổng trừ đã lấy), Đơn giá nếu không đạt cam kết. Ô "Áp dụng đến ngày" lúc này là Hiệu lực đến, bắt buộc. Thiếu tổng cam kết, đơn giá hoặc hạn thì lỗi.
- Các loại khác ẩn 4 mục này.

Xác nhận đơn từ báo giá (thay cho "Xác nhận PO của khách")
- Chọn báo giá khách đã nhận (BG-0231 và BG-0214 là standard, BG-0228 là đặc biệt). Hiện các dòng hàng của báo giá, KD sửa số lượng như thường.
- Báo giá standard: sửa số lượng tự do.
- Báo giá đặc biệt: dòng nào có số lượng thấp hơn mức tối thiểu Giám đốc đã duyệt (BG-0228: S-MET25 tối thiểu 12, SA-PIP tối thiểu 3) thì cảnh báo ngay trên dòng và không nộp được, lỗi nêu rõ mã giá đặc biệt và mức tối thiểu.
- Ô yêu cầu kèm đơn: ngày khách cần, cần lắp đặt, mã yêu cầu giá đặc biệt đã duyệt, bảo hành, số tháng, bảo trì, chu kỳ, giao một lần hay nhiều đợt, địa chỉ và điều kiện giao, hạn sử dụng khi giao, link file PO của khách.
- Hai nút: "Xác nhận và nộp CU" (kiểm tra chặn số lượng, rồi báo đã nộp, KD không tạo PO) và "Lưu nháp".

Nhập yêu cầu của khách: chọn khách, hướng (hàng hóa hoặc dịch vụ tư vấn), nguồn, dán nội dung. Nút "Nhờ AI soạn bảng nháp" tách các dòng (bản mẫu tách bằng quy tắc đơn giản, bản thật gọi AI). Bảng nháp sửa được, dòng hàng TCL chưa có giá hiện nhãn "Chưa có giá" và tự lên khối Cần hỏi giá nhà cung cấp bên CU. Chỉ khi bấm Duyệt mới ghi.

Nhập cấu hình thầu: nhập gói thầu gắn nhãn thầu vào bảng Nhu cầu (năm đầu chưa có bảng Gói thầu, không đấu thầu trực tiếp).

## Màn CU

Ô số: Giá trị tồn, PO đang trễ, Lô cận hạn 90 ngày, Giao đúng hẹn tháng 11. Hàng nút: Nhập báo giá của nhà cung cấp, Đề xuất giá khuyến mãi.

Khối ở tầng 2:
- Cần hỏi giá nhà cung cấp: món khách cần mà chưa có giá nhập còn hiệu lực, kể cả hàng TCL chưa từng bán. Nút Tạo việc xin giá, hỏi rồi thì hiện "Đã hỏi, chờ trả lời".
- Cần đặt hàng: gom theo NCC, mỗi NCC một nhóm mở hoặc đóng, mỗi dòng có ô chọn. Nguồn: Đơn bán KD đã xác nhận và nộp CU, cộng dòng app đề xuất khi tồn dưới mức tối thiểu. Nút "Duyệt đơn và lên PO NCC": CU duyệt đơn rồi tạo PO nhà cung cấp, CU là người duy nhất lên PO. Dòng gắn giá nhập đã hết hạn thì CU dùng form "Xin lại giá NCC".
- Tồn lâu trên 4 tháng: lô còn tồn quá 120 ngày, không có dòng đơn bán mở; thứ Hai hằng tuần app đề xuất giá khuyến mãi.
- Theo dõi báo giá nhà cung cấp: mỗi dòng một giá nhập với số ngày tới hết hạn. Ngưỡng cảnh báo 7 ngày. Nút "Báo Giám đốc": CU báo, Giám đốc đồng ý thì dòng giá đó mới Vô hiệu, không tự Vô hiệu. Dòng quá hạn đang gắn báo giá khách thì chờ KD ghi kết quả deal trong 10 ngày.
- Cam kết sắp hết kỳ: cùng dữ liệu với KD, nhưng nút là "Giữ hàng gối đầu" và lời nhắc nói về giữ tồn đủ phần còn phải lấy.
- Giá khuyến mãi và giá đặc biệt chờ Giám đốc duyệt.
- Hàng đang về: 8 tuần tới, PO quá ETA dồn bên trái vạch hôm nay và màu đỏ.
- Lô cận hạn.

Tầng 3: tồn theo nhóm hàng, NCC giao đúng ETA.

Bảng Giá đặc biệt có cột "SL tối thiểu".

## Màn CRM

Ô số: Khách đang theo dõi, Khách im trên 90 ngày, Nhu cầu chờ báo giá, Việc chăm sóc quá hạn. Tầng 2 là bảng kéo thẻ từ nhu cầu đến đơn (kéo thẻ để đổi bước). Tầng 3: danh sách khách và lịch chăm sóc.

## Luật hiển thị chung

- Mã số theo dạng: Nhu cầu NC-nnnn, Báo giá BG-nnnn, Đơn bán DB-nnnn, Hóa đơn HD-nnnn, Giá khuyến mãi KM-YYNNNN, Giá đặc biệt GDB-YYNNNN, Giá nhập nhà cung cấp GN-nnnn, Cam kết sản lượng CK-nnnn (mã CK là mã của bản mẫu).
- Màu: đỏ khi trễ hoặc quá hạn, vàng khi cảnh báo, xám khi trung tính.
- Ngày tính từ "hôm nay" cố định là 28/11/2026 trong dữ liệu mẫu.
- Lỗi form hiện đỏ dưới form. Thành công hiện thông báo ngắn ở góc, nói rõ bản mẫu không ghi vào Notion.

## Phần còn thiếu của bản mẫu

Chưa có màn:
- Giám đốc: hộp duyệt tập trung (giá đặc biệt, chính sách, PO lớn, Báo giá NCC chờ Vô hiệu với nút Đồng ý hoặc Giữ lại). Hiện mọi thứ "chờ Giám đốc duyệt" chỉ là dòng nhãn, chưa có nơi bấm duyệt.
- Kỹ thuật (KT), Tư vấn (TV), Tài chính (TC), Vận hành (VH): đặc tả bằng chữ ở `03-yeu-cau-owner.md`, bài test ở `05-bai-test.md`, chưa có màn mẫu.

Chưa làm trong 3 màn đã có:
- Khối "Cần đặt hàng" chưa hiện riêng yêu cầu kèm đơn trên form PO gửi NCC (câu hỏi mở với owner).
- Cột "Đã lấy" của cam kết sản lượng chưa tự cộng từ đơn bán, vì bản mẫu không có quan hệ Đơn bán nối nhiều lần vào một báo giá.
- Chưa có bước hết kỳ cam kết tự áp đơn giá nếu không đạt.
- Chưa có quy tắc trừ lùi cho báo giá cả năm sinh nhiều PO theo quý ngoài việc cho nối nhiều Đơn bán.
- Khung sàn 90% Giá bán là giả định của tôi, chưa được owner xác nhận.

Dữ liệu mẫu cứng: KH001 đến KH006, NC-0087 đến NC-0104, BG-0198 đến BG-0231, DB-0388 đến DB-0431, GN-0090 đến GN-0118, CK-0006 đến CK-0011.

## Cách chạy bài kiểm tra tự động của bản mẫu

Các kịch bản kiểm tra viết bằng Playwright trong quá trình làm, không nằm trong repo. Có thể dựng lại từ các tên bài trong `05-bai-test.md` (KD-11, KD-14 đến KD-18, CU-14 đến CU-16 là những bài đã được bản mẫu này thử bằng tay hoặc bằng Playwright).
