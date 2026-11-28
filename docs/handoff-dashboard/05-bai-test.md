# Danh sách tên bài test

Giám đốc yêu cầu: mỗi owner tự viết bài test khi nhận bàn giao hệ thống, bao phủ các tình huống nảy sinh trong công việc. Tiêu chí chi tiết (dữ liệu vào, bước làm, kết quả đúng, kết quả bị chặn) chỉ viết sau khi Giám đốc chốt tên hoặc bỏ bớt. Hiện chưa chốt.

## Kinh doanh (KD)

- KD-01 Nhu cầu từ email hoặc Zalo thành báo giá
- KD-02 Báo giá dưới khung hệ số chờ Giám đốc duyệt
- KD-03 Báo giá thành đơn, giá không sửa tay
- KD-04 Đơn có ngày hàng về trễ hơn ngày khách cần
- KD-05 Hàng chưa có giá, tạo việc xin giá NCC
- KD-06 Khách nợ quá 6 tháng bị đề nghị chặn xuất hàng
- KD-07 Báo giá treo trên 60 ngày và khách im 90 ngày
- KD-08 Số trên dashboard khớp với đơn gốc
- KD-09 Xin giá đặc biệt, Giám đốc duyệt hoặc từ chối
- KD-10 Xin chính sách bán hàng, đủ 8 loại
- KD-11 Xác nhận đơn từ báo giá: standard sửa số lượng tự do, đặc biệt bị chặn khi nộp CU nếu dòng thấp hơn mức tối thiểu (thay cho "Xác nhận PO lệch giá hoặc số lượng" cũ, vì KD không còn tạo PO)
- KD-12 Nhập cấu hình thầu thành Nhu cầu gắn nhãn thầu
- KD-13 Báo giá standard lấy giá đúng nguồn (giá đặc biệt đã duyệt, rồi khuyến mãi đã duyệt, rồi giá bán), ghi cột Nguồn giá
- KD-14 Báo giá đặc biệt chỉ in PDF và gửi, không sửa được; xin giá đặc biệt lần thứ 6 cho một case bị chặn
- KD-15 Đơn trễ: xác nhận ngày giao mới với khách và ghi lịch sử
- KD-16 Báo giá gắn giá nhập hết hạn: KD có 10 ngày chốt, báo kết quả deal cho CU
- KD-17 Khối Cam kết sắp hết kỳ: chỉ hiện hợp đồng còn phải lấy và còn 60 ngày hoặc ít hơn, nhắc lại mỗi 14 ngày, có nút ghi đã thúc khách
- KD-18 Form xin yêu cầu đặc biệt loại Cam kết sản lượng: 4 cột (tổng cam kết, đã lấy tự cộng, còn phải lấy tự tính, đơn giá nếu không đạt) chỉ hiện với loại này; thiếu tổng cam kết, đơn giá hoặc Hiệu lực đến thì bị chặn

## Cung ứng (CU)

- CU-01 Đặt hàng từ đơn thiếu hàng và tồn tối thiểu
- CU-02 Giá nhập hết hạn, chặn lên PO
- CU-03 Nhập kho thiếu số lô, hạn dùng hoặc chi phí nhập
- CU-04 Hàng về thiếu, dư hoặc sai so với PO
- CU-05 Xuất kho theo lô hết hạn sớm nhất, chọn lô khác phải ghi lý do
- CU-06 Hàng giao thẳng từ NCC
- CU-07 Lô cận hạn và lô thiếu chứng từ
- CU-08 PO trễ ETA báo ngược về đơn bán
- CU-09 Quét mã lô trên điện thoại
- CU-10 Nhập báo giá NCC làm dòng chờ giá biến mất
- CU-11 Cần hỏi giá NCC, gồm hàng TCL chưa từng bán
- CU-12 Mail PO gửi NCC thiếu yêu cầu hạn dùng của khách
- CU-13 Tồn lâu trên 4 tháng đề xuất khuyến mãi mỗi thứ Hai
- CU-14 CU duyệt đơn KD nộp rồi lên PO NCC; KD không tạo được PO
- CU-15 Giá nhập còn 7 ngày hết hạn: báo Giám đốc, Giám đốc đồng ý mới Vô hiệu; hết hạn mà KD chốt PO thì xin lại giá từ đầu, xác nhận xong dòng cũ Vô hiệu
- CU-16 Khối Cam kết sắp hết kỳ bên CU: hiện phần còn phải lấy để giữ hàng gối đầu, có nút Giữ hàng gối đầu

## Kỹ thuật - Dịch vụ (KT)

- KT-01 Xuất máy có serial tự tạo thiết bị khách
- KT-02 Máy chờ lắp quá 7 ngày
- KT-03 Ca sửa quá 4 giờ chưa phản hồi
- KT-04 Bảo trì đến hạn, gom chuyến theo tỉnh
- KT-05 Đóng phiếu khi thiếu biên bản bị chặn
- KT-06 Ca chờ linh kiện theo ETA
- KT-07 Tra máy bằng serial tại lab khách
- KT-08 Máy sắp hết bảo hành chuyển sang hợp đồng bảo trì

## Tư vấn - Tuân thủ (TV)

- TV-01 Đơn tư vấn sinh việc cho từng mốc
- TV-02 Mốc xong khi chưa có biên bản nghiệm thu
- TV-03 Mốc xong sinh việc xuất hóa đơn cho TC
- TV-04 Giấy phép hết hạn trong 90 và 30 ngày
- TV-05 PO hóa chất cần giấy phép trước khi cập cảng
- TV-06 Mốc dời hạn vì khách duyệt trễ
- TV-07 Doanh thu tư vấn khớp hóa đơn và tiền thu

## Tài chính - Kế toán (TC)

- TC-01 Hóa đơn lập từ đơn, hạn tính theo điều khoản và mốc tính
- TC-02 Thu một phần và thu gộp nhiều hóa đơn
- TC-03 Hóa đơn quá hạn trên 6 tháng chặn xuất hàng
- TC-04 Hóa đơn sai, hủy hoặc điều chỉnh
- TC-05 Chi phí nhập từ file Excel vào PO
- TC-06 PO ngoại tệ và tỷ giá
- TC-07 Lãi gộp theo đơn và theo nhóm hàng
- TC-08 Dòng tiền 2 và 4 tuần
- TC-09 Xuất Excel gửi kế toán bên ngoài

## Vận hành số - Nhân sự (VH)

- VH-01 Đồng bộ Notion và app mỗi 5 phút, xung đột khi hai bên cùng sửa
- VH-02 Phân quyền theo vai và khoá hồ sơ đã đóng
- VH-03 Người phụ trách nghỉ việc, chuyển khách và việc
- VH-04 Nhắc lúc 7 giờ sáng, không gửi trùng
- VH-05 Giám đốc duyệt hoặc từ chối ngay trên màn
- VH-06 Nhật ký thay đổi và khôi phục bản cũ
- VH-07 Mất mạng khi ở lab khách
- VH-08 AI tách sai, người sửa và ghi nhật ký kỹ thuật
- VH-09 Dựng lại cache Postgres từ Notion
- VH-10 Link Drive sai, thiếu hoặc không mở được

## Chạy xuyên phòng, VH giữ

- LP-01 Từ nhu cầu đến thu tiền, hàng nhập khẩu trên 3 tháng
- LP-02 Từ nhu cầu đến thu tiền, hàng giao thẳng từ NCC
- LP-03 Đơn có lắp đặt: giao hàng, lắp, nghiệm thu, hóa đơn
