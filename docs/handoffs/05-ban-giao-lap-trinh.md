# Bàn giao cho team lập trình

Soạn ngày 29/11/2026. Người nhận: team lập trình (AI khác Claude) và chủ. Đọc theo thứ tự ở mục 2, không đọc cả bộ.

## 1. Ai làm gì, dùng mô hình nào

| Việc | Ai làm | Ghi chú |
|---|---|---|
| Plan, chia việc, duyệt thiết kế kỹ thuật | Claude (Sonnet 5.5, Opus chỉ khi chủ yêu cầu) | Chỉ plan; không tự viết cả app |
| Dựng Notion, viết script nạp dữ liệu, code backend, sync worker, luật nhắc, test | Gemini hoặc ChatGPT | Tạm thời, chủ chọn theo từng việc |
| Review, kiểm nhất quán với docs | Gemini hoặc ChatGPT, Claude Haiku 5.5 cho kiểm nhanh | Reviewer khác với người code |
| UI của app | Chủ làm với ChatGPT | Team lập trình không tự làm UI, chỉ cung cấp API (mục 4) |
| AI chạy trong app | Haiku 5.5 mặc định, Sonnet 5.5 audit, Opus hiếm | Xem docs/app.md mục "AI trong app" |

Luật chung cho mọi AI: không đoán nghiệp vụ. Chỗ docs chưa chốt thì ghi vào mục "Còn mở" của handoff và hỏi chủ, không tự quyết.

## 2. Thứ tự đọc

1. docs/ban-giao-ai.md, mục 1 đến 3: bối cảnh, luật cứng, các quyết định đã chốt (1 đến 22).
2. docs/database.md: bảng, cột, quy tắc toàn vẹn (đánh số 1 đến 14, có 8a, 8b, 10a, 10b, 10c, 12a, 12b).
3. docs/app.md: màn hình, luật nhắc, kỹ thuật, lộ trình 4 đợt.
4. docs/quy-trinh.md: luật bàn giao giữa phòng, 6 cửa Giám đốc duyệt.
5. docs/rules/ai-rules.md và docs/audit.md khi làm phần AI hoặc audit.
Chỉ mở docs/handoff-dashboard/ khi làm màn dashboard.

## 3. Luật cứng cho code (không được vi phạm)

1. Notion là nguồn gốc; cache Postgres xóa và dựng lại từ Notion được.
2. Không bao giờ xóa trang Notion; không sửa dữ liệu Notion có sẵn khi chủ chưa đồng ý; bảng mới dựng song song.
3. Nối dữ liệu bằng script tra theo mã tự sinh, không CSV Merge.
4. Giá trước VAT; báo giá đã gửi, phiếu kho và hóa đơn đã ghi sổ thì khóa, app chặn sửa.
5. Giá KM và giá đặc biệt không ghi vào Giá bán. Thứ tự lấy giá: Yêu cầu đặc biệt (Giá) đã duyệt, rồi KM đã duyệt, rồi Giá bán.
6. Giá sàn chỉ áp cho báo giá standard; KM và đặc biệt không được lỗ (giá vốn nhập khẩu có dự phòng 15%).
7. Hàng phải qua kho (Kho ảo lúc đầu) trước khi xuất. Tồn kho tính từ phiếu, không gõ tay.
8. Mọi KM do Giám đốc duyệt; "Giám đốc" là một trong 3 founder.
9. Hóa đơn điện tử phát hành ngoài app (MISA hoặc cổng khác); app chỉ ghi số và theo dõi công nợ.
10. Nhắc việc gộp một thư tóm tắt 7h, giai đoạn đầu chỉ gửi chủ; địa chỉ nhận để trong cài đặt, không ghi vào repo.
11. Không đưa token, khóa, email cá nhân vào repo.
12. Mỗi thay đổi cấu trúc: cập nhật trang memory_ của hub Notion tương ứng và docs trong cùng PR.

## 4. Ranh giới backend và UI

Team lập trình làm: sync worker, API (đọc/ghi qua cache, kiểm luật), bộ máy nhắc việc, phân quyền theo vai, xuất Excel, AI trong app.
Chủ làm với ChatGPT: giao diện (Next.js, PWA).
Hợp đồng giữa hai bên: API mô tả bằng OpenAPI hoặc kiểu TypeScript dùng chung, đặt trong thư mục packages/contract của repo. Team lập trình viết hợp đồng trước mỗi đợt, chủ duyệt, rồi UI mới dựng theo. UI không gọi Notion trực tiếp. Mọi luật chặn (khóa, giá sàn, qua kho, duyệt Giám đốc) nằm ở backend; UI chỉ hiển thị lỗi.

## 5. Thứ tự dựng (theo lộ trình 4 đợt trong docs/app.md)

Mỗi đợt: dựng bảng Notion rỗng song song, thử ở Trial Hub bằng dữ liệu bịa, owner đưa 5 đến 10 ca test và ký "dùng được", rồi mới lên Giám đốc.
- Đợt 0: dựng khung repo, CI, sync worker đọc Customer Hub và Price Hub, đăng nhập và phân quyền.
- Đợt 1 Nền tảng: Việc cần làm, Người TCL, cài đặt, log, màn Hôm nay, nhắc 7h.
- Đợt 2 Bán hàng: Đơn bán, Dòng đơn bán, Giá KM, Yêu cầu đặc biệt, 2 loại báo giá, luồng Nộp CU.
- Đợt 3 Cung ứng: Đơn mua NCC, Lô, Phiếu kho, vòng đời báo giá NCC, FEFO, Kho ảo, kiểm kho tháng.
- Đợt 4 Tài chính và Dịch vụ: Hóa đơn, Thanh toán, Thiết bị khách, Phiếu dịch vụ, công nợ.

## 6. Tình trạng hiện tại

- Docs thiết kế xong, nằm ở PR #1, #2, #3 (chưa merge; chỉ merge khi chủ nói, thứ tự #1, #2, #3).
- Chưa dựng gì trên Notion thật hay Drive. Chưa có code.
- Chưa viết các file docs/rules/ theo nghiệp vụ (bán hàng, cung ứng, kho, tài chính, dịch vụ, tư vấn). Việc này của Claude plan cùng owner.
- Đã chốt 29/11: địa chỉ giao khóa từ lúc tạo báo giá (sai thì tạo bản mới); kiểm kho không cho phép chênh lệch; app chạy trên máy của chủ trước, chưa có nơi host; 3 founder là Tony, Cương, Lương.
- Người liên hệ bên khách trên báo giá cũng khóa từ lúc tạo, giống địa chỉ giao. Hiện không còn mục nào chưa chốt về báo giá.
- Chưa duyệt: 5 mâu thuẫn và vài việc quá nặng cho 3 người trong /mnt/project-files/handoff/phan-bien-opus-12-tinh-huong.md.

## 7. Cách làm việc và tiết kiệm token

1. Mỗi AI đọc docs/ban-giao-ai.md trước, chỉ đọc thêm đúng phần cần.
2. Không chép lại tài liệu dài vào chat; trỏ tới file và mục.
3. Quyết định của chủ ghi vào docs, không lặp lại trong chat.
4. Mỗi vai kết thúc bằng một handoff ngắn trong docs/handoffs/NN-vai-tro.md: 1 Đã xong, 2 Ở đâu, 3 Đã chốt, 4 Còn mở, 5 Việc cho vai sau (tối đa 3 gạch).
5. Mỗi đợt một nhánh và một PR có test; chủ duyệt trước khi dùng thật.
6. Khi AI khác sửa docs, ghi rõ lý do trong commit để Claude plan kiểm lại được.

## 8. Việc đầu tiên cho team lập trình (tối đa 3)

- Dựng khung repo (Next.js + TypeScript, Postgres, CI) và packages/contract.
- Viết sync worker đọc Customer Hub và Price Hub vào cache, có test với Trial Hub.
- Soạn hợp đồng API cho đợt 1 và gửi chủ duyệt.
