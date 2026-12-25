# QA-BA-03 — Rà soát bộ biểu mẫu GOV-04

- Mã tài liệu: QA-BA-03
- Phiên bản: 0.1
- Ngày rà soát: 25/12/2026
- Trạng thái: Đã rà soát cấu trúc và các kiểm soát tài liệu; chưa có dữ liệu doanh nghiệp được nhập vào biểu mẫu
- Phạm vi: GOV-04, GOV-03, GOV-02, README và SYSTEM_MAP
- Phương pháp: Fetch file trên nhánh main; kiểm tra heading, cấu trúc bảng, nhóm biểu mẫu, trạng thái phê duyệt và liên kết tài liệu

## 1. Mục đích và giới hạn

QA-BA-03 kiểm tra GOV-04 có cấu trúc phù hợp để làm bộ biểu mẫu thu thập dữ liệu khảo sát hay không. Rà soát này không xác nhận tính đúng đắn của dữ liệu kế toán, không thay thế kiểm tra pháp lý, không xác nhận doanh nghiệp đã phê duyệt biểu mẫu và không phải bằng chứng pilot đã diễn ra.

## 2. Kết quả cấu trúc

| Hạng mục | Kết quả |
|---|---|
| File | docs/14-operational-and-financial-data-capture-forms.md |
| Phiên bản | 0.1 |
| Số dòng | 407 |
| Mục chính | 21 |
| Dòng bảng bắt đầu bằng ký tự `|` | 157 |
| Dòng bảng không kết thúc bằng `|` | 0 |
| Liên kết README | Có |
| Liên kết SYSTEM_MAP | Có |
| Trạng thái phê duyệt | Ghi rõ chưa được doanh nghiệp phê duyệt |
| Dữ liệu giao dịch | Không có dữ liệu doanh nghiệp được điền; các giá trị ví dụ là placeholder |

## 3. Nhóm biểu mẫu đã có

| Nhóm | Nội dung được cung cấp |
|---|---|
| Evidence | Evidence Register, loại nguồn, phạm vi sử dụng và vị trí lưu |
| Work Order | Header, version phạm vi/báo giá, lịch sử trạng thái |
| Nhân sự/thời gian | Nhật ký hoạt động theo nhân viên, tổng hợp thời gian, dữ liệu ca |
| Vật tư | Vòng đời yêu cầu/duyệt/xuất/nhận/dùng/hoàn/hỏng, bàn giao kho, kiểm kê |
| Thu khách hàng | Khoản phải thu, từng lần thu, phân loại thu trước/sau |
| Tiền mặt | Tiền nhân viên đang giữ, biên bản bàn giao, trạng thái quỹ và đối soát |
| Ngân hàng | Bank matching, trạng thái chờ/khớp/không khớp/hoàn |
| Tạm ứng | Đề nghị, phê duyệt, quyết toán, hoàn lại và thanh toán thêm |
| Mua hàng/NCC | PR, PO, GRN, công nợ phải trả |
| Costing | Nhân công trực tiếp, vật tư, chi phí khác, lãi góp WO |
| Hậu mãi | Bảo hành, làm lại, khiếu nại |
| Data quality | Discrepancy Register, Correction Log và checklist chất lượng |

## 4. Kiểm tra các nguyên tắc kiểm soát

| Nguyên tắc | Nội dung trong GOV-04 | Kết quả rà soát tài liệu |
|---|---|---|
| Truy nguyên | Mỗi bản ghi liên kết Evidence ID hoặc lý do thiếu | Có |
| Không ghi đè | Có Correction Log và giữ giá trị gốc trong dataset khảo sát | Có |
| Phân biệt trạng thái tiền | Tách tiền nhân viên giữ, đã bàn giao, thủ quỹ nhận, kế toán đối soát | Có |
| Vòng đời vật tư | Tách xuất, nhận, dùng, hoàn, hỏng và thu hồi | Có |
| Actual time | Theo dõi theo người và activity code | Có |
| Tách doanh thu/tiền thu | Có trường thu trước/sau và yêu cầu kế toán xác nhận | Có |
| Tách lãi góp/lợi nhuận | Nêu rõ giới hạn của chỉ tiêu lãi góp WO | Có |
| Bảo mật | Giả danh, tối thiểu hóa, giới hạn nơi lưu, không đưa dữ liệu nhạy cảm lên GitHub | Có |
| Phân tách nhiệm vụ | Có trường người lập, kiểm tra, xác nhận và duyệt theo role | Có; cần doanh nghiệp chỉ định vai trò thực tế |

Kết quả “Có” chỉ xác nhận nội dung được thể hiện trong tài liệu, không chứng minh quy trình kiểm soát đã vận hành hiệu quả ngoài thực tế.

## 5. Điều kiện cần xác nhận trước khi dùng

1. Doanh nghiệp phê duyệt bộ biểu mẫu và xác định biểu mẫu nào áp dụng.
2. Chỉ định data owner, người cấp dữ liệu, người kiểm tra và người phê duyệt.
3. Xác nhận nguồn dữ liệu gốc, quyền truy cập, nơi lưu và thời hạn lưu.
4. Xác nhận cách giả danh và người quản lý bảng ánh xạ.
5. Kế toán/HR xác nhận phương pháp phân loại giờ, đơn giá chi phí lao động và costing.
6. Kế toán xác nhận phân loại khoản thu, doanh thu, hóa đơn, khoản thu hộ, công nợ và hoàn tiền.
7. Kho/vận hành xác nhận quy trình bàn giao, kiểm kê, cấp phát, hoàn trả và xử lý chênh lệch.
8. Xác nhận cách xử lý sai lệch, correction log và phê duyệt dữ liệu đã xác minh.

## 6. Giới hạn và rủi ro còn lại

- Biểu mẫu hiện là bảng Markdown để khảo sát và thiết kế; chưa phải workbook có validation, công thức tự động hoặc phân quyền.
- Các mã ví dụ là mã giả danh gợi ý, chưa phải quy tắc mã chính thức.
- Chưa có dữ liệu mẫu thật để kiểm tra tính đầy đủ, khả năng đối soát hoặc thời gian nhập liệu.
- Chưa thử nghiệm biểu mẫu với nhân viên hiện trường, kế toán, kho hoặc điều phối.
- Chưa có xác nhận chuyên môn về công thức định khoản, thuế, lương hoặc đơn giá giá thành.
- Không được dùng GOV-04 như chứng từ để thu/chi, xuất kho, duyệt mua hoặc hạch toán giao dịch.

## 7. Kết luận

GOV-04 **đạt rà soát cấu trúc tài liệu ở mức bộ biểu mẫu chuẩn bị khảo sát**: có nhóm biểu mẫu chính cho WO, thời gian, vật tư, thu chi, tiền mặt, ngân hàng, tạm ứng, mua hàng, công nợ, costing, hậu mãi và kiểm soát dữ liệu. README và SYSTEM_MAP đã liên kết đến tài liệu.

GOV-04 **chưa được phê duyệt để sử dụng trong vận hành hoặc pilot**. Cần doanh nghiệp xác nhận quyền dữ liệu, vai trò, phương pháp kế toán/HR và quy trình áp dụng. Chưa có test người dùng hoặc dữ liệu thực tế; không tuyên bố đã kiểm thử nghiệp vụ.

## 8. Lịch sử phiên bản

| Phiên bản | Ngày | Nội dung |
|---|---|---|
| 0.1 | 25/12/2026 | Rà soát cấu trúc, nhóm biểu mẫu và nguyên tắc kiểm soát của GOV-04 |
