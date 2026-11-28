# JD 6 trưởng phòng TCL Biotech

Nguồn: Claude Doc "Team trưởng phòng và JD" (ngày 28/11/2026). Bản này chép đủ nội dung để đọc độc lập. KPI là đề xuất, Giám đốc chỉnh theo số thật.

## Cách chia phòng

6 trưởng phòng, mỗi người ôm một nhóm workflow và là chủ của một nhóm bảng trong thiết kế ERP (docs/database.md, docs/app.md). Không đổi bảng nào, chỉ gán chủ.

Đấu thầu và marketing nằm trong Kinh doanh. Mua hàng, nhập khẩu, kho và giao hàng gộp thành Cung ứng. Pháp lý và giấy phép đi chung với Tư vấn vì cùng chuyên môn ISO/quy chuẩn. Nhân sự, hành chính đi chung với Vận hành số. Chưa lập phòng Marketing, Pháp chế, Nhân sự riêng cho tới khi một mảng đủ việc cho một người toàn thời gian.

| Phòng | Workflow | Bảng là chủ | Vai trong app |
|---|---|---|---|
| Kinh doanh | 1 Tư vấn - bán hàng, 2 Đấu thầu | Cơ hội, Gói thầu, Hợp đồng, Đơn bán, Dòng đơn bán, Báo giá KH, Nhu cầu, Tương tác | Sales |
| Cung ứng | 3 Mua - nhập khẩu, 4 Kho, 5a Giao hàng | Đơn mua NCC, Dòng đơn mua, Chi phí nhập, Kho, Lô, Phiếu kho, Dòng phiếu kho, Chứng từ, Giá nhập | Kho |
| Kỹ thuật - Dịch vụ | 5b Lắp đặt, 7 Bảo hành - bảo trì | Thiết bị khách, Phiếu dịch vụ | Kỹ thuật |
| Tư vấn - Tuân thủ | 8 Dự án tư vấn, hồ sơ pháp lý cho thầu và nhập khẩu | Dự án tư vấn, Mốc dự án | Kỹ thuật (thêm quyền đọc Sales) |
| Tài chính - Kế toán | 6 Hóa đơn - thu tiền, trả NCC | Hóa đơn, Thanh toán | Kế toán |
| Vận hành số - Nhân sự | Đồng bộ, nhắc việc, audit, Drive, nhân sự | Người TCL, Luật nhắc, Việc cần làm (cấu hình), log | Giám đốc (ủy quyền) |

Chuỗi bàn giao: đơn bán đi từ Kinh doanh qua Cung ứng tới Kỹ thuật, rồi Tài chính xuất hóa đơn khi giao xong hoặc khi dịch vụ, mốc dự án có phí hoàn tất.

Giám đốc duyệt giá dưới sàn, hợp đồng, PO lớn, thay đổi cấu trúc dữ liệu, luật AI. Mọi trưởng phòng nhận việc qua bảng Việc cần làm và màn Hôm nay; không giao việc qua tin nhắn mà không có bản ghi.

---

## 1. Trưởng phòng Kinh doanh

Mục tiêu: biến nhu cầu của lab và gói thầu thành đơn bán có lãi, giữ khách cũ mua lặp lại. Báo cáo cho Giám đốc.

Trách nhiệm:
1. Nhận yêu cầu (email, Zalo, gặp trực tiếp), ghi thành Nhu cầu và Tương tác trong 24 giờ; mở Cơ hội khi có ngân sách hoặc thời hạn rõ.
2. Làm Báo giá KH từ Nhu cầu, lấy giá từ Price Hub, xuất theo Template; gửi xong thì khóa, sửa bằng bản mới.
3. Theo Gói thầu: đọc hồ sơ mời thầu, chấm SKU, nhờ Tư vấn - Tuân thủ làm hồ sơ pháp lý, nộp đúng hạn.
4. Chốt Hợp đồng và xác nhận Đơn bán từ báo giá Đã gửi; báo Cung ứng ngày khách cần hàng. (Theo quyết định ngày 28/11: KD chỉ xác nhận đơn và nộp Cung ứng; Cung ứng duyệt đơn và lên PO nhà cung cấp.)
5. Chăm khách: khách ngủ đông, bán lặp vật tư, bán thêm dịch vụ bảo trì cho thiết bị đã bán.
6. Marketing gọn: catalogue, hội thảo, demo, danh sách khách mục tiêu.

KPI:

| Chỉ số | Cách đo trong ERP | Mục tiêu đề xuất |
|---|---|---|
| Doanh số và lãi gộp | Tổng Đơn bán theo tháng, lãi gộp theo giá vốn lô | theo kế hoạch năm |
| Thời gian ra báo giá | Nhu cầu → Báo giá Đã gửi | ≤ 2 ngày làm việc |
| Tỉ lệ thắng báo giá | Báo giá có Đơn bán / Báo giá Đã gửi | theo dõi 3 tháng rồi đặt |
| Tỉ lệ thắng thầu | Gói thầu thắng / đã nộp | theo dõi 3 tháng rồi đặt |
| Pipeline đủ dày | Giá trị Cơ hội mở / chỉ tiêu quý | ≥ 3 lần |
| Việc trễ | Việc cần làm của phòng quá hạn | 0 việc quá 3 ngày |

Quyền hạn: tự quyết giá trong khung hệ số end user/dealer đã duyệt; giao Cơ hội cho sales; từ chối nhu cầu không có lãi. Phải xin Giám đốc: giá dưới khung, điều khoản trả chậm, hợp đồng và gói thầu trên ngưỡng Giám đốc đặt.

Đầu vào: yêu cầu khách, hồ sơ mời thầu, Price Hub, Product Hub, tồn kho và ETA từ Cung ứng. Đầu ra: Nhu cầu, Báo giá KH, Cơ hội, Gói thầu, Hợp đồng, Đơn bán, báo cáo pipeline tuần.

Phối hợp: Cung ứng (giá nhập, hàng về, giao), Kỹ thuật (cấu hình máy, demo, lắp đặt), Tư vấn - Tuân thủ (hồ sơ thầu, giấy phép), Tài chính (điều khoản thanh toán, đòi nợ cùng).

Nhắc việc cần theo dõi: Hạn báo giá, Theo báo giá, Đóng thầu, Việc tiếp theo, Khách ngủ đông, Bán lặp lại, Hết bảo hành (cơ hội bán hợp đồng bảo trì).

---

## 2. Trưởng phòng Cung ứng (mua hàng, nhập khẩu, kho, giao hàng)

Mục tiêu: hàng đúng, đủ chứng từ, đến tay khách đúng hẹn với giá vốn thấp nhất; tồn kho khớp sổ, không lô nào hết hạn trong kho.

Trách nhiệm:
1. Giữ quan hệ NCC và hãng: xin Báo giá NCC, cập nhật Giá nhập và hạn hiệu lực, giữ Quan hệ phân phối.
2. Duyệt Đơn bán do KD nộp, lập Đơn mua NCC (PO nhà cung cấp) từ Đơn bán hoặc từ mức tồn tối thiểu; theo ETA, thanh toán quốc tế cùng Tài chính.
3. Nhập khẩu: thuê logistics, khai hải quan, giấy phép hóa chất và thiết bị (cùng Tư vấn - Tuân thủ); ghi đủ Chi phí nhập để ra giá vốn lô.
4. Kho: nhập bằng Phiếu kho theo Lô (số lô, serial, hạn dùng, điều kiện bảo quản), lưu CO/CQ/COA/MSDS vào Chứng từ, xuất theo FEFO, kiểm kê định kỳ.
5. Giao hàng: đóng gói đúng chuỗi lạnh, giao, lấy biên bản nhận; thiết bị cần lắp thì hẹn cùng Kỹ thuật.

KPI:

| Chỉ số | Cách đo trong ERP | Mục tiêu đề xuất |
|---|---|---|
| Giao đúng hẹn | Đơn bán giao ≤ ngày hẹn / tổng đơn | ≥ 95% |
| PO về đúng ETA | Phiếu nhập ≤ ETA / tổng PO | ≥ 90% |
| Lệch kiểm kê | Phiếu kiểm chênh / tổng dòng | 0 dòng lệch không giải thích được |
| Hàng hết hạn trong kho | Giá vốn lô hết hạn phải hủy | 0 đồng |
| Đủ chứng từ | Lô có đủ CO/CQ/COA khi nhập | 100% |
| Chi phí nhập / giá trị PO | Tổng Chi phí nhập / giá PO quy VNĐ | theo dõi rồi đặt |

Quyền hạn: tự đặt PO cho hàng đã có Đơn bán hoặc dưới tồn tối thiểu, trong ngưỡng Giám đốc đặt; chọn logistics; chặn xuất lô không đủ chứng từ hoặc cận hạn. Phải xin Giám đốc: PO trữ hàng chưa có đơn, đổi NCC chính, hủy lô. Không ai, kể cả trưởng phòng, sửa tay tồn kho.

Đầu vào: Đơn bán, mức tồn tối thiểu trên SKU, báo giá NCC, hồ sơ hải quan. Đầu ra: Đơn mua NCC, Chi phí nhập, Lô, Phiếu kho, Chứng từ, Giá nhập mới, lịch hàng về và lịch giao.

Phối hợp: Kinh doanh (ngày cần hàng, giá vốn để báo giá), Tài chính (hóa đơn mua, trả NCC, tỷ giá), Kỹ thuật (serial, lắp đặt), Tư vấn - Tuân thủ (giấy phép nhập khẩu, hóa chất nguy hiểm).

Nhắc việc cần theo dõi: Hàng về, Báo giá NCC hết hiệu lực, Lô sắp hết hạn, Dưới tồn tối thiểu, Trả NCC (cùng Tài chính).

---

## 3. Trưởng phòng Kỹ thuật - Dịch vụ

Mục tiêu: máy TCL bán ra chạy đúng ngay từ ngày đầu và chạy ổn suốt vòng đời; dịch vụ sau bán thành nguồn doanh thu đều.

Trách nhiệm:
1. Hỗ trợ bán: tư vấn cấu hình, khảo sát mặt bằng, demo, so thông số khi chấm thầu.
2. Lắp đặt, đào tạo, IQ/OQ: mỗi lần là một Phiếu dịch vụ; tạo Thiết bị khách với serial, ngày hết bảo hành, Lần bảo trì kế.
3. Bảo hành, sửa chữa: nhận ca, chẩn đoán, làm việc với hãng, đặt linh kiện qua Cung ứng.
4. Bảo trì, hiệu chuẩn định kỳ: lên lịch, báo giá hợp đồng bảo trì (đưa Cơ hội cho Kinh doanh), lưu biên bản.
5. Giữ tay nghề: chứng chỉ hãng, tài liệu service manual, kho linh kiện dự phòng tối thiểu.

KPI:

| Chỉ số | Cách đo trong ERP | Mục tiêu đề xuất |
|---|---|---|
| Phản hồi ca hỏng | Tạo Phiếu dịch vụ → liên hệ khách | ≤ 4 giờ làm việc |
| Thời gian sửa xong | Mở → đóng Phiếu dịch vụ sửa | theo dõi rồi đặt |
| Bảo trì đúng lịch | Phiếu bảo trì làm ≤ Lần bảo trì kế | ≥ 95% |
| Lắp xong sau giao | Ngày giao → biên bản lắp đặt | ≤ 7 ngày |
| Doanh thu dịch vụ | Hóa đơn từ Phiếu dịch vụ có phí và hợp đồng bảo trì | tăng theo quý |
| Thiết bị đủ hồ sơ | Thiết bị khách có serial, bảo hành, lịch bảo trì | 100% |

Quyền hạn: phân công kỹ sư cho Phiếu dịch vụ; từ chối bàn giao khi mặt bằng không đạt; kết luận lỗi thuộc bảo hành hay không. Phải xin Giám đốc: sửa miễn phí ngoài bảo hành, đổi máy mới cho khách.

Đầu vào: Đơn bán có thiết bị, Lô/serial từ Cung ứng, yêu cầu sửa của khách. Đầu ra: Thiết bị khách, Phiếu dịch vụ, biên bản lắp đặt/đào tạo/hiệu chuẩn, Cơ hội bán hợp đồng bảo trì.

Phối hợp: Kinh doanh (cấu hình, gia hạn bảo trì), Cung ứng (linh kiện, hẹn giao), Tài chính (hóa đơn dịch vụ), Tư vấn - Tuân thủ (hồ sơ hiệu chuẩn cho lab làm ISO 17025/15189).

Nhắc việc cần theo dõi: Bảo trì, hiệu chuẩn; Hết bảo hành; Việc tiếp theo trên Phiếu dịch vụ; đơn thiết bị đã giao chưa có biên bản lắp (luật mới đề xuất, cần Giám đốc duyệt).

---

## 4. Trưởng phòng Tư vấn - Tuân thủ

Mục tiêu: bán được dự án tư vấn lab (thiết kế, ISO 17025/15189, quy trình, đào tạo) và bàn giao đúng mốc; giữ công ty luôn đủ giấy phép để nhập, bán và dự thầu.

Trách nhiệm:
1. Dự án tư vấn: khảo sát, đề cương, báo giá (qua Kinh doanh), lập Dự án tư vấn và các Mốc dự án; mỗi mốc xong thì báo Tài chính xuất hóa đơn.
2. Thư viện chuyên môn: mẫu SOP, biểu mẫu, bài đào tạo để mỗi dự án sau làm nhanh hơn (lưu Template Hub và Drive).
3. Hồ sơ pháp lý công ty: đăng ký kinh doanh, giấy phép hóa chất, phân loại và công bố trang thiết bị y tế, ủy quyền phân phối của hãng; theo hạn từng giấy.
4. Hỗ trợ thầu và nhập khẩu: bộ hồ sơ năng lực, pháp lý, giấy phép cho từng Gói thầu và lô hàng cần.
5. Soát hợp đồng mẫu: điều khoản bảo hành, phạt, an toàn hóa chất trước khi Kinh doanh ký.

KPI:

| Chỉ số | Cách đo trong ERP | Mục tiêu đề xuất |
|---|---|---|
| Mốc đúng hạn | Mốc dự án xong ≤ hạn / tổng mốc | ≥ 90% |
| Doanh thu tư vấn | Hóa đơn nối Mốc dự án | theo kế hoạch năm |
| Khách đạt đánh giá | Dự án ISO có kết quả đánh giá đạt | 100% |
| Giấy phép hết hạn | Giấy đã quá hạn mà chưa gia hạn | 0 |
| Hồ sơ thầu bị loại vì pháp lý | Gói thầu trượt do thiếu giấy tờ | 0 |

Quyền hạn: đặt phạm vi và mốc dự án; từ chối bàn giao mốc chưa đạt; chặn nộp thầu hoặc nhập hàng khi thiếu giấy phép. Phải xin Giám đốc: thuê chuyên gia ngoài, cam kết kết quả đánh giá, ký văn bản với cơ quan nhà nước.

Đầu vào: Hợp đồng tư vấn, yêu cầu hồ sơ từ Gói thầu và PO, văn bản pháp luật mới. Đầu ra: Dự án tư vấn, Mốc dự án, bộ hồ sơ pháp lý, danh mục giấy phép kèm hạn, mẫu SOP.

Phối hợp: Kinh doanh (bán dự án, hồ sơ thầu), Kỹ thuật (hiệu chuẩn, IQ/OQ trong dự án), Cung ứng (giấy phép nhập), Tài chính (hóa đơn theo mốc).

Nhắc việc cần theo dõi: Đóng thầu (phần hồ sơ), hạn Mốc dự án, hạn giấy phép. Hai luật sau chưa có trong docs/app.md, và giấy phép chưa có bảng; tạm theo dõi bằng Việc cần làm có hạn cho tới khi Giám đốc duyệt thêm.

---

## 5. Trưởng phòng Tài chính - Kế toán

Mục tiêu: thu đủ tiền đúng hạn, trả NCC đúng hạn, luôn biết còn bao nhiêu tiền và đơn nào lãi thật; sổ sách thuế sạch.

Trách nhiệm:
1. Xuất Hóa đơn bán từ Đơn bán đã giao hoặc Mốc dự án đã xong; ghi Hóa đơn mua từ Đơn mua NCC. Ghi sổ xong thì khóa, sai thì điều chỉnh.
2. Thu tiền: theo tuổi nợ, nhắc khách, ghi Thanh toán, báo Kinh doanh khi khách trễ để cùng đòi.
3. Trả tiền: trả NCC trong nước và quốc tế, chốt tỷ giá để Cung ứng tính giá vốn lô.
4. Dòng tiền: dự báo 8 tuần từ công nợ phải thu, phải trả, PO sắp trả; báo sớm khi thiếu.
5. Kế toán thuế trên phần mềm kế toán: nhập file đơn bán, hóa đơn do app xuất; báo cáo thuế, lương, bảo hiểm.
6. Báo cáo quản trị tháng: doanh thu, lãi gộp theo đơn và theo phòng, chi phí, công nợ.

KPI:

| Chỉ số | Cách đo trong ERP | Mục tiêu đề xuất |
|---|---|---|
| Nợ quá hạn | Phải thu quá hạn / tổng phải thu | ≤ 10% |
| Số ngày thu tiền (DSO) | Phải thu / doanh thu ngày | theo dõi rồi đặt |
| Trả NCC đúng hạn | Hóa đơn mua trả ≤ hạn | 100% |
| Xuất hóa đơn kịp | Giao xong → Hóa đơn bán | ≤ 2 ngày |
| Chốt sổ tháng | Ngày có báo cáo quản trị | trước ngày 10 tháng sau |
| Lệch ERP với phần mềm kế toán | Số hóa đơn không khớp | 0 |

Quyền hạn: chặn xuất hàng cho khách đang nợ quá hạn trên ngưỡng Giám đốc đặt; duyệt chi trong hạn mức; yêu cầu chứng từ trước khi chi. Phải xin Giám đốc: chi ngoài kế hoạch, vay, giãn nợ cho khách, xóa nợ.

Đầu vào: Đơn bán đã giao, Đơn mua NCC, Mốc dự án xong, sao kê ngân hàng. Đầu ra: Hóa đơn, Thanh toán, báo cáo công nợ tuần, dự báo dòng tiền, báo cáo quản trị tháng, file xuất sang phần mềm kế toán.

Phối hợp: Kinh doanh (điều khoản thanh toán, đòi nợ), Cung ứng (trả NCC, tỷ giá, chi phí nhập), Kỹ thuật và Tư vấn (hóa đơn dịch vụ, theo mốc), Vận hành số (lương, hồ sơ nhân sự).

Nhắc việc cần theo dõi: Thu tiền, Trả NCC; thêm lịch thuế và chốt sổ tháng bằng Việc cần làm lặp.

---

## 6. Trưởng phòng Vận hành số - Nhân sự

Mục tiêu: ERP (Notion, webapp, nhắc việc, Drive) chạy đúng thiết kế, dữ liệu sạch, chi phí AI thấp; có đủ người đúng việc và hồ sơ nhân sự gọn. Người giữ team build 7 vai (BA đến Auditor) trong docs/team.

Trách nhiệm:
1. Giữ thiết kế: mọi thay đổi bảng, cột, luật nhắc đi qua PR Giám đốc duyệt; cập nhật trang memory_ sau mỗi thay đổi.
2. Chạy audit theo docs/audit.md: kiểm cứng hằng ngày bằng script, AI đọc log hằng tuần, soát tháng; viết luật mới vào docs/rules/ai-rules.md.
3. Quản trị AI: giữ Haiku làm mặc định, đặt trần chi phí ngày, xem log gọi AI.
4. Quyền truy cập: cấp và thu quyền Notion, Drive, app theo vai khi người vào hoặc nghỉ.
5. Nhân sự, hành chính: tuyển theo JD này, giữ bảng Người TCL, onboarding 1 tuần (đọc docs, dùng app, Trial Hub), đánh giá KPI quý, hợp đồng lao động cùng Tài chính.

KPI:

| Chỉ số | Cách đo | Mục tiêu đề xuất |
|---|---|---|
| Lỗi kiểm cứng hằng ngày | Số lỗi script audit báo chưa xử lý sau 48 giờ | 0 |
| Thay đổi cấu trúc không có PR | Auditor đánh dấu vi phạm | 0 |
| Đồng bộ lỗi | Log đồng bộ có lỗi / tổng lần | ≤ 1% |
| Chi phí AI | Tổng chi phí log gọi AI / tháng | dưới trần Giám đốc đặt |
| Người dùng app | Nhân sự vào app ≥ 4 ngày/tuần | 100% |
| Onboarding | Người mới tự làm được việc chính trên app | ≤ 7 ngày |

Quyền hạn: cấp và thu quyền truy cập; dừng một luật nhắc hoặc tác vụ AI đang chạy sai; mở PR sửa docs. Phải xin Giám đốc: merge PR, đổi cấu trúc Notion thật, nâng model AI, tuyển hoặc cho nghỉ người. Không xóa trang hay bảng Notion.

Đầu vào: log hệ thống, yêu cầu thay đổi từ các phòng, KPI từ các trưởng phòng. Đầu ra: báo cáo audit docs/audits/, PR luật AI, danh sách quyền, hồ sơ nhân sự, báo cáo KPI quý.

Phối hợp: tất cả các phòng (yêu cầu tính năng, lỗi dữ liệu), Tài chính (lương, chi phí phần mềm).

Nhắc việc cần theo dõi: kết quả kiểm cứng 7h sáng, audit tuần, việc trùng mà luật nhắc bỏ qua, chi phí AI vượt 80% trần, hợp đồng lao động sắp hết hạn.

---

## Skill AI đi kèm

6 trưởng phòng dùng chung 3 skill, gom theo dòng việc. Mọi skill đọc docs/rules/ai-rules.md trước, chạy mặc định trên Haiku 5.5, chỉ soạn và đề xuất, người xác nhận trước khi ghi Notion. Nội dung từng skill nằm ở thư mục `skills/` cạnh file này.

| Skill | Cho trưởng phòng | Việc chính |
|---|---|---|
| tcl-tp-kinh-doanh-tu-van | Kinh doanh, Tư vấn - Tuân thủ | Brief sáng, đọc yêu cầu thành Nhu cầu, soát báo giá, check-list gói thầu và hồ sơ pháp lý, báo cáo pipeline tuần, theo mốc dự án |
| tcl-tp-cung-ung-ky-thuat | Cung ứng, Kỹ thuật - Dịch vụ | Brief sáng, đề xuất PO, theo hàng về, soát chứng từ lô, lịch giao và lắp, lịch bảo trì, soạn biên bản dịch vụ |
| tcl-tp-tai-chinh-van-hanh | Tài chính - Kế toán, Vận hành số - Nhân sự | Brief sáng, tuổi nợ và tin đòi nợ, dự báo dòng tiền, báo cáo tháng, đọc kết quả audit, onboarding và KPI quý |

## Nhịp họp

Mỗi sáng trưởng phòng xem màn Hôm nay của phòng (15 phút). Sáng thứ Hai giao ban 6 phòng với Giám đốc (45 phút: việc trễ, đơn kẹt giữa hai phòng, quyết định cần duyệt). Đầu tháng xem KPI sau khi Tài chính chốt sổ.

## Câu hỏi đã trả lời (Tony, 28/11/2026)

1. Nhân sự hiện tại: chỉ có 3 giám đốc, founder quyền ngang nhau. Giai đoạn đầu sales được thuê kiểu affiliate.
2. Ngưỡng duyệt (giá trị hợp đồng, PO, khoản chi, nợ quá hạn để chặn xuất hàng): tất cả do Giám đốc duyệt.
3. Kho: cả hai kiểu, có kho riêng và có giao thẳng từ NCC.
4. Phần mềm kế toán và hệ số giá end user/dealer: chưa có. Xuất toàn bộ thông tin kế toán cần ra Excel.
5. Bảng Giấy phép và 3 luật nhắc mới (hạn giấy phép, hạn mốc dự án, thiết bị đã giao chưa lắp): chờ team này review lại hệ thống rồi mới quyết.
