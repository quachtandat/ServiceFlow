# 07. RACI Matrix và Approval Matrix

- Mã tài liệu: BA-07
- Tên hệ thống: ServiceFlow
- Phiên bản: 0.1
- Trạng thái: Bản nháp phân công và kiểm soát phê duyệt; cần doanh nghiệp rà soát
- Ngày lập: 24/12/2026
- Phụ thuộc: BA-01 đến BA-06
- Mô hình vận hành: Doanh nghiệp trực tiếp quản lý đội kỹ thuật viên

## 1. Mục đích

BA-07 xác định trách nhiệm thực hiện, trách nhiệm cuối cùng, vai trò tham vấn/nhận thông tin và các điểm cần phê duyệt trong quy trình ServiceFlow.

Tài liệu gồm:
- RACI Matrix cho các hoạt động nghiệp vụ từ tiếp nhận khách đến bảo hành.
- Approval Matrix cho các quyết định có ảnh hưởng tới giá, hợp đồng, mua hàng, kho, tài chính, nhân sự, nghiệm thu và ngoại lệ.
- Nguyên tắc phân tách nhiệm vụ (SoD), ủy quyền, xử lý trường hợp kiêm nhiệm và chuyển cấp.
- Danh sách hạn mức/thẩm quyền còn cần doanh nghiệp xác nhận.

Đây là bản đề xuất nghiệp vụ. Không có hạn mức tiền, tỷ lệ giảm giá, cấp ký hợp đồng hoặc quyền duyệt mặc định nào được tự đặt trong tài liệu này. Người phê duyệt thực tế phải được doanh nghiệp chỉ định bằng quyết định/policy có hiệu lực.

## 2. Quy ước RACI

| Ký hiệu | Tên | Ý nghĩa |
|---|---|---|
| R | Responsible | Trực tiếp thực hiện công việc |
| A | Accountable | Chịu trách nhiệm cuối cùng về kết quả của hoạt động |
| C | Consulted | Được tham vấn trước khi quyết định/thực hiện |
| I | Informed | Được thông báo kết quả |
| A/R | Accountable + Responsible | Vừa thực hiện vừa chịu trách nhiệm cuối cùng; chỉ dùng khi phù hợp và không vi phạm SoD |

Nguyên tắc:
1. Mỗi hoạt động nên có đúng một A. Nếu có nhiều đơn vị cùng tham gia, phải xác định một đầu mối A.
2. Có thể có nhiều R, C và I tùy quy mô.
3. RACI không đồng nghĩa quyền phê duyệt. A chịu trách nhiệm đầu ra không mặc nhiên được ký duyệt giao dịch tài chính/hợp đồng.
4. Vai trò khách hàng là bên xác nhận/chấp thuận đối với nội dung thuộc quyền khách; không được gán A/R nội bộ.
5. Nếu role kiêm nhiệm, phải kiểm tra SoD và xác định kiểm soát bù trước khi cho phép giao dịch.

## 3. Role viết tắt

| Viết tắt | Role ID | Vai trò |
|---|---|---|
| OWN | ROLE-OWNER | Chủ doanh nghiệp/Giám đốc |
| OPS | ROLE-OPS-MGR | Quản lý vận hành |
| CRM | ROLE-CRM | Tiếp nhận/Chăm sóc khách hàng |
| SUR | ROLE-SURVEY | Khảo sát/Báo giá |
| DSP | ROLE-DISPATCH | Điều phối |
| LEAD | ROLE-TEAM-LEAD | Trưởng đội kỹ thuật |
| TECH | ROLE-TECH | Kỹ thuật viên |
| WH | ROLE-WH | Nhân viên kho |
| PROC | ROLE-PROC | Mua hàng |
| ACC | ROLE-ACCOUNTANT | Kế toán/Tài chính |
| CASH | ROLE-CASHIER | Thủ quỹ |
| QA | ROLE-QA-WARRANTY | Chất lượng/Bảo hành |
| SYS | ROLE-SYSADMIN | Quản trị hệ thống |

Khách hàng/người đại diện, nhà cung cấp, ngân hàng và hệ thống ngoài là Actor bên ngoài; được ghi trong cột ghi chú hoặc điểm xác nhận, không phải Role nội bộ trong RACI.

## 4. RACI Matrix theo quy trình

### 4.1. BP-01 — Tiếp nhận khách hàng và yêu cầu dịch vụ

| Hoạt động | OWN | OPS | CRM | SUR | DSP | LEAD | TECH | WH | PROC | ACC | CASH | QA | SYS |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Quản lý hồ sơ khách hàng/người liên hệ | I | A | R | C | I | I | — | — | — | — | — | C | C |
| Tiếp nhận và phân loại yêu cầu | I | A | R | C | C | — | — | — | — | — | — | I | — |
| Xác minh địa điểm/thiết bị/thông tin | I | A | R | C | I | C | — | — | — | — | — | — | — |
| Chuyển khảo sát/báo giá hoặc đóng yêu cầu | I | A | R | C | C | — | — | — | — | — | — | — | — |

### 4.2. BP-02 và BP-03 — Khảo sát, báo giá, hợp đồng và Work Order

| Hoạt động | OWN | OPS | CRM | SUR | DSP | LEAD | TECH | WH | PROC | ACC | CASH | QA | SYS |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Thực hiện khảo sát/ghi nhận hiện trạng | I | A | C | R | I | C | C | — | — | — | — | C | — |
| Lập dự thảo báo giá/version | I | A | C | R | — | C | C | C | C | C | — | — | — |
| Kiểm tra giá/chi phí/điều khoản | I | A | C | R | — | C | — | C | C | C | — | — | — |
| Phê duyệt báo giá theo thẩm quyền | A* | R* | I | C | — | — | — | — | — | C | — | — | — |
| Gửi báo giá và ghi nhận phản hồi khách | I | A | R | R | — | — | — | — | — | I | — | — | — |
| Xác minh người đại diện/chấp thuận | I | A | R | C | — | — | — | — | — | C | — | — | — |
| Lập/kiểm tra hợp đồng và phụ lục | A* | R* | C | R | — | — | — | — | — | C | — | C | — |
| Tạo Work Order từ căn cứ đã duyệt | I | A | C | C | R | I | — | — | — | I | — | — | — |

*OWN/OPS ở các dòng phê duyệt chỉ là cấp có thể được giao thẩm quyền. Người duyệt thực tế, ngưỡng và phạm vi phải được cấu hình theo quyết định ủy quyền; không mặc định mọi báo giá/hợp đồng đều do Giám đốc ký.*

### 4.3. BP-04 và BP-06 — Điều phối và thực hiện dịch vụ

| Hoạt động | OWN | OPS | CRM | SUR | DSP | LEAD | TECH | WH | PROC | ACC | CASH | QA | SYS |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Lập lịch và phân công | I | A | I | C | R | C | I | C | — | — | — | — | — |
| Kiểm tra kỹ năng/nguồn lực | I | A | — | C | R | R | C | — | — | — | — | C | — |
| Kiểm tra chuẩn bị/an toàn | I | A | — | C | C | R | R | C | — | — | — | C | — |
| Thực hiện Work Order | I | A | — | C | C | R | R | C | — | — | — | C | — |
| Ghi nhận nhật ký/ảnh/bằng chứng | I | A | — | — | I | R | R | C | — | — | — | C | — |
| Ghi nhận và xác nhận giờ công | I | A | — | — | C | A/R* | R | — | — | C | — | — | — |
| Đề xuất phát sinh | I | A | C | R | C | R | R | C | C | C | — | C | — |
| Tổ chức khắc phục/làm lại | I | A | C | C | R | R | R | C | — | C | — | C | — |

*Đối với giờ công, LEAD xác nhận cấp đội nhưng không được tự sửa dữ liệu gốc của TECH mà không có lý do và lịch sử. Cơ chế kiểm tra độc lập/kiêm nhiệm cần được chốt.*

### 4.4. BP-05 — Mua hàng và kho

| Hoạt động | OWN | OPS | CRM | SUR | DSP | LEAD | TECH | WH | PROC | ACC | CASH | QA | SYS |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Đề xuất nhu cầu vật tư | I | A | — | C | C | R | R | C | — | — | — | — | — |
| Kiểm tra tồn/khả năng điều chuyển | I | A | — | — | C | C | — | R | C | I | — | — | — |
| Lập đề nghị mua hàng | I | A | — | — | C | C | — | R | R | C | — | — | — |
| Thu thập báo giá NCC/so sánh | I | A | — | — | — | C | — | C | R | C | — | — | — |
| Phê duyệt mua/PO | A* | R* | — | — | — | C | — | C | R | C | — | — | — |
| Nhận và kiểm nhận hàng | I | A | — | — | — | C | — | R | C | I | — | C | — |
| Ghi nhận nhập kho | I | A | — | — | — | — | — | R | C | C | — | — | — |
| Xuất/cấp phát vật tư | I | A | — | — | C | C | R | R | — | I | — | — | — |
| Xác nhận nhận/sử dụng/hoàn trả | I | A | — | — | I | R | R | R | — | C | — | C | — |
| Kiểm kê và đề nghị điều chỉnh | I | A | — | — | — | C | C | R | — | C | — | — | — |

*OWN/OPS là cấp phê duyệt tham chiếu; cấp duyệt PO, ngưỡng và mua khẩn cấp phải được doanh nghiệp xác nhận. Người lập đề nghị/PO không tự duyệt giao dịch của mình.*

### 4.5. BP-07 và BP-09 — Nghiệm thu, khiếu nại và bảo hành

| Hoạt động | OWN | OPS | CRM | SUR | DSP | LEAD | TECH | WH | PROC | ACC | CASH | QA | SYS |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Kiểm tra hoàn thành nội bộ | I | A | — | — | I | R | R | C | — | — | — | C | — |
| Tổ chức nghiệm thu | I | A | R | — | C | R | C | — | — | I | — | C | — |
| Xác nhận nghiệm thu | I | A | C | — | — | R | C | — | — | I | — | C | — |
| Tiếp nhận khiếu nại/bảo hành | I | A | R | — | I | C | C | — | — | I | — | R | — |
| Xác minh chất lượng/nguyên nhân | I | A | C | C | C | R | R | C | — | C | — | R | — |
| Duyệt phương án khắc phục | A* | R* | I | C | C | C | — | C | — | C | — | R | — |
| Đóng hồ sơ chất lượng/bảo hành | I | A | C | — | I | C | C | — | — | I | — | R | — |

### 4.6. BP-08 — Tài chính và quyết toán

| Hoạt động | OWN | OPS | CRM | SUR | DSP | LEAD | TECH | WH | PROC | ACC | CASH | QA | SYS |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Xác định căn cứ khoản phải thu | I | A | C | C | — | — | — | — | — | R | — | C | — |
| Ghi nhận khoản phải thu/thu trước | I | C | I | — | — | — | — | — | — | A/R | C | — | — |
| Thu tiền mặt tại hiện trường theo phân công | I | A | — | — | — | C | R | — | — | C | C | — | — |
| Nhận/bàn giao và đối soát tiền mặt | I | A | — | — | — | C | R | — | — | R | R | — | — |
| Xác nhận chuyển khoản | I | C | — | — | — | — | — | — | — | A/R | C | — | C |
| Theo dõi công nợ | I | C | C | — | — | — | — | — | — | A/R | — | — | — |
| Đề nghị tạm ứng | I | A | — | — | — | R | R | R | R | C | — | — | — |
| Kiểm tra/quyết toán tạm ứng | I | A | — | — | — | C | R | C | C | R | C | — | — |
| Đề nghị thanh toán NCC | I | A | — | — | — | — | — | C | R | R | C | — | — |
| Phê duyệt thanh toán/hoàn tiền | A* | R* | I | — | — | — | — | — | C | C | C | I | — |
| Tổng hợp chi phí/quyết toán Work Order | I | A | — | — | — | C | C | C | C | R | C | C | — |

*Phê duyệt tài chính phải căn cứ Approval Matrix được ban hành. ACC lập/kiểm tra hồ sơ không đồng nghĩa được tự duyệt và tự thực hiện chi tiền.*

## 5. Approval Matrix — Danh mục điểm cần phê duyệt

### 5.1. Quy ước

- **Người đề xuất**: người khởi tạo nhu cầu hoặc giao dịch.
- **Người kiểm tra**: người kiểm tra tính đầy đủ, căn cứ và tính hợp lệ.
- **Người phê duyệt**: cá nhân được doanh nghiệp ủy quyền bằng văn bản/policy.
- **Người thực hiện**: người phát hành, ghi nhận, chi tiền hoặc cập nhật nghiệp vụ sau khi được duyệt.
- **Người xác nhận bên ngoài**: khách hàng/đại diện hoặc nhà cung cấp khi giao dịch yêu cầu.

Approval Matrix dưới đây xác định điểm kiểm soát cần duyệt, không tự gán số tiền hoặc tên cá nhân vào thẩm quyền.

### 5.2. Ma trận phê duyệt đề xuất

| Mã | Giao dịch/quyết định | Người đề xuất | Người kiểm tra | Cấp phê duyệt cần chỉ định | Người thực hiện sau duyệt | Điều kiện/bằng chứng |
|---|---|---|---|---|---|---|
| APR-001 | Ban hành/thay đổi chính sách dịch vụ | OPS/đơn vị liên quan | Các bộ phận bị ảnh hưởng | OWN hoặc người được ủy quyền | Đơn vị chủ trì | Phiên bản policy, lý do, ngày hiệu lực |
| APR-002 | Phát hành báo giá | SUR | OPS/role kiểm tra giá theo policy | Cấp duyệt báo giá theo hạn mức chưa xác định | SUR/CRM | Báo giá version, giá vốn/đầu vào, căn cứ giá |
| APR-003 | Giảm giá/miễn phí/chiết khấu | SUR/CRM | ACC và OPS | Cấp duyệt theo tỷ lệ/hạn mức chưa xác định | Người được giao phát hành | Lý do, giá trị trước/sau, biên lợi nhuận nếu có |
| APR-004 | Phí kiểm tra/khảo sát | SUR/CRM | OPS | Người có thẩm quyền theo policy | CRM/ACC | Thông báo trước và bằng chứng khách đồng ý |
| APR-005 | Ký hợp đồng/phụ lục | SUR/OPS | ACC/pháp chế nếu cần | Người đại diện có thẩm quyền ký | Người được ủy quyền | Bản hợp đồng, version, phạm vi và điều khoản |
| APR-006 | Xác nhận thay đổi phạm vi/phát sinh | SUR/LEAD | OPS/ACC khi có tác động chi phí | Cấp duyệt báo giá và khách hàng/đại diện hợp lệ | DSP/LEAD sau khi đủ chấp thuận | DOC-027, version và bằng chứng khách đồng ý |
| APR-007 | Tạo/đóng/hủy Work Order ngoại lệ | DSP/OPS | Chủ quy trình liên quan | OPS; trường hợp ảnh hưởng hợp đồng/tiền chuyển OWN hoặc người được ủy quyền | DSP | Căn cứ, lý do và trạng thái công việc |
| APR-008 | Điều phối ngoài lịch/đổi đội ảnh hưởng cam kết | DSP | LEAD/OPS | OPS trong phạm vi được giao | DSP | Lịch cũ/mới, nguồn lực, thông báo khách |
| APR-009 | Đề nghị mua hàng | WH/LEAD | PROC/ACC | Cấp duyệt mua theo hạn mức chưa xác định | PROC | DOC-017, tồn kho, nhu cầu và Work Order |
| APR-010 | Phê duyệt lựa chọn NCC/PO | PROC | WH/ACC | Cấp duyệt mua theo hạn mức chưa xác định | PROC | Báo giá NCC, so sánh, PO |
| APR-011 | Mua khẩn cấp | OPS/WH/LEAD | PROC/ACC | Người được ủy quyền cho mua khẩn cấp | PROC/người được giao | Lý do khẩn cấp, giới hạn và hậu kiểm theo policy |
| APR-012 | Nhận hàng có sai lệch/chấp nhận có điều kiện | WH | PROC/OPS | Người có quyền chấp nhận sai lệch | WH/PROC | DOC-020, DOC-021, biên bản và xác nhận NCC |
| APR-013 | Điều chuyển kho | WH/OPS | Kho giao và kho nhận | Người duyệt điều chuyển theo policy | WH | Phiếu điều chuyển, số lượng và xác nhận hai kho |
| APR-014 | Điều chỉnh tồn kho/ghi nhận hao hụt | WH | Người kiểm kê độc lập/ACC | Người duyệt độc lập với người lập | WH sau duyệt | DOC-026, biên bản, nguyên nhân, chứng từ gốc |
| APR-015 | Xác nhận giờ công ngoại lệ | TECH/LEAD | Quản lý theo phân cấp | OPS/HR được ủy quyền | HR/LAB/ACC cập nhật sau duyệt | Mốc thời gian, lý do, xác nhận liên quan |
| APR-016 | Chi phí làm lại/bảo hành | QA/LEAD | OPS/ACC | Cấp duyệt chi phí theo policy | QA/DSP/LEAD | DOC-029, DOC-030, nguyên nhân và dự toán |
| APR-017 | Nghiệm thu ngoại lệ/giảm giá do chất lượng | LEAD/QA | OPS/CRM/ACC | Người có thẩm quyền theo hợp đồng | CRM/ACC cập nhật sau duyệt | Biên bản nghiệm thu, khiếu nại, phương án |
| APR-018 | Hoàn tiền/điều chỉnh khoản thu | CRM/QA/ACC | ACC/OPS | Người duyệt tài chính độc lập | CASH/ACC theo phân quyền | DOC-038, giao dịch gốc, lý do và chứng từ |
| APR-019 | Tạm ứng | Nhân viên/LEAD/đơn vị đề nghị | Quản lý trực tiếp/ACC | Cấp duyệt tạm ứng theo hạn mức chưa xác định | CASH/ACC | DOC-035, mục đích, người nhận, thời hạn |
| APR-020 | Quyết toán tạm ứng thiếu chứng từ | Người nhận tạm ứng | ACC/Quản lý trực tiếp | Cấp có thẩm quyền quyết định ngoại lệ | ACC | DOC-036, giải trình và chứng từ thay thế hợp lệ nếu được chấp nhận |
| APR-021 | Thanh toán nhà cung cấp | PROC/ACC | ACC/WH đối chiếu | Người duyệt chi theo hạn mức chưa xác định | CASH/ACC/ngân hàng theo phân quyền | DOC-019, DOC-020/021/022, DOC-037 |
| APR-022 | Gia hạn/điều chỉnh công nợ khách hàng | CRM/ACC | ACC/OPS | Cấp duyệt tín dụng/công nợ chưa xác định | ACC | Hợp đồng, đối chiếu công nợ, lý do và lịch mới |
| APR-023 | Xử lý thiếu tiền bàn giao | CASH/ACC | Người đối soát độc lập/OPS | OWN hoặc người được ủy quyền theo quy trình | ACC/CASH sau khi có quyết định | DOC-033, biên bản, xác minh và kết luận |
| APR-024 | Hủy dịch vụ có chi phí/hoàn tiền | CRM/OPS | ACC/PROC/WH theo phát sinh | Người duyệt theo hợp đồng và Approval Matrix | Bộ phận liên quan | EXC-002, hợp đồng, chi phí, khoản thu và phương án |
| APR-025 | Chấp nhận/từ chối bảo hành tranh chấp | QA | OPS/đơn vị chuyên môn | Người có thẩm quyền theo policy bảo hành | QA/DSP | DOC-029, DOC-030, điều khoản và bằng chứng |
| APR-026 | Tạm khóa quyền/tài khoản khi có sự cố | SYS/đầu mối kiểm soát | OPS/OWN theo quy trình khẩn cấp | Người được chỉ định trong quy trình sự cố | SYS | Lý do, phạm vi, thời điểm, audit log và hậu kiểm |
| APR-027 | Điều chỉnh dữ liệu/giao dịch đã xác nhận | Chủ nghiệp vụ | Người kiểm tra độc lập | Người duyệt theo loại giao dịch | Role sở hữu dữ liệu | Giá trị trước/sau, lý do, liên kết gốc và audit log |
| APR-028 | Đóng ngoại lệ rủi ro cao/tranh chấp | Chủ trì EXC | OPS/ACC/QA tùy nội dung | Cấp quản lý được chỉ định | Chủ trì EXC | DOC-040, bằng chứng, quyết định và hành động hoàn tất |

### 5.3. Nguyên tắc thiết lập hạn mức

Không đặt ngưỡng mặc định trong BA-07. Doanh nghiệp cần xác định riêng theo:
- Loại giao dịch: báo giá, giảm giá, mua hàng, chi phí, hoàn tiền, tạm ứng, điều chỉnh kho, công nợ.
- Giá trị giao dịch và mức rủi ro.
- Đơn vị/khu vực/chi nhánh và nguồn ngân sách.
- Vai trò người đề xuất, người kiểm tra và người duyệt.
- Trường hợp khẩn cấp và cơ chế hậu kiểm.
- Thời hạn ủy quyền và người thay thế khi vắng mặt.

Hạn mức tiền không nên dùng chung cho mọi nghiệp vụ. Một giao dịch có thể cần phê duyệt theo cả giá trị, loại hàng/dịch vụ, ngân sách và rủi ro.

## 6. Separation of Duties — Ma trận xung đột nhiệm vụ

| Mã SoD | Các nhiệm vụ cần tách | Rủi ro | Kiểm soát đề xuất |
|---|---|---|---|
| SOD-001 | Người lập báo giá và người duyệt giảm giá/báo giá vượt quyền | Tự tạo lợi ích hoặc giảm giá trái phép | Duyệt độc lập theo Approval Matrix |
| SOD-002 | Người đề nghị mua, người duyệt mua và người thực hiện đặt hàng | Mua sai nhu cầu/thông đồng NCC | Tách đề nghị, duyệt và đặt mua |
| SOD-003 | Người đặt mua và người kiểm nhận độc lập | Xác nhận hàng không thực nhận/không đạt | Kho/người nhận kiểm tra độc lập |
| SOD-004 | Người lập phiếu xuất và người xác nhận nhận vật tư | Xuất khống hoặc ghi nhận sai người nhận | Người nhận xác nhận thực tế |
| SOD-005 | Người đề nghị điều chỉnh kho và người phê duyệt | Che giấu hao hụt/sai lệch | Kiểm kê độc lập và duyệt điều chỉnh |
| SOD-006 | Người trực tiếp thu tiền và người đối soát cuối cùng | Thiếu hụt tiền không được phát hiện | Người nhận/đối soát độc lập |
| SOD-007 | Người đề nghị thanh toán và người phê duyệt/chi tiền | Chi sai đối tượng hoặc trùng | Tách lập hồ sơ, duyệt và thực chi |
| SOD-008 | Người nhận tạm ứng và người duyệt quyết toán ngoại lệ | Hợp thức hóa chi phí thiếu căn cứ | ACC kiểm tra, quản lý độc lập duyệt ngoại lệ |
| SOD-009 | Người yêu cầu hoàn tiền và người duyệt/thực hiện hoàn | Hoàn tiền không có căn cứ hoặc trùng | Duyệt độc lập, tham chiếu giao dịch gốc |
| SOD-010 | Người thực hiện dịch vụ và người xác nhận nghiệm thu thay khách | Tự xác nhận kết quả | Khách/đại diện hợp lệ xác nhận |
| SOD-011 | Người ghi giờ công và người sửa/duyệt dữ liệu giờ công | Thay đổi dữ liệu lương không minh bạch | Lưu lịch sử và kiểm tra độc lập |
| SOD-012 | SYSADMIN và người phê duyệt giao dịch nghiệp vụ | Quản trị kỹ thuật tự cấp quyền/tự duyệt | Tách quyền hệ thống và quyền nghiệp vụ |
| SOD-013 | Người bị phản ánh và người điều tra/đóng hồ sơ | Thiếu tính độc lập | Người xác minh không có xung đột lợi ích |

### 6.1. Kiểm soát bù khi không đủ nhân sự

Nếu doanh nghiệp nhỏ không thể tách hoàn toàn nhiệm vụ:
- Ghi rõ role kiêm nhiệm và lý do.
- Yêu cầu người quản lý độc lập hậu kiểm chứng từ và báo cáo ngoại lệ.
- Giới hạn giá trị/phạm vi giao dịch theo policy được duyệt.
- Không cho một người tự tạo, tự duyệt và tự đối soát cùng một giao dịch nhạy cảm nếu không có kiểm soát bù được phê duyệt.
- Lưu người hậu kiểm, thời điểm, kết quả và hành động khắc phục.
- Rà soát định kỳ quyền kiêm nhiệm và giao dịch phát sinh.

Không tự cho phép kiêm nhiệm chỉ vì hệ thống có thể cấu hình.

## 7. Quy trình phê duyệt chuẩn

1. Người đề xuất tạo hồ sơ và đính kèm chứng từ/căn cứ.
2. Hệ thống kiểm tra trường bắt buộc và xác định tuyến phê duyệt theo policy có hiệu lực.
3. Người kiểm tra rà soát tính đầy đủ, hợp lệ, ngân sách và xung đột SoD.
4. Người phê duyệt xem đúng phiên bản và đưa ra quyết định: duyệt, từ chối hoặc yêu cầu bổ sung.
5. Quyết định phải lưu người duyệt, thời điểm, kết quả, lý do và phạm vi.
6. Nếu nội dung trọng yếu thay đổi sau khi duyệt, hồ sơ phải được trình duyệt lại.
7. Chỉ sau khi được duyệt, người có quyền mới phát hành chứng từ hoặc thực hiện giao dịch.
8. Người thực hiện cập nhật kết quả và bằng chứng thực tế.
9. Người kiểm tra đối chiếu sau thực hiện khi quy trình yêu cầu.
10. Hồ sơ được lưu cùng audit trail.

Trạng thái tham chiếu: DRAFT → SUBMITTED → UNDER_REVIEW → APPROVED/REJECTED/RETURNED → EXECUTED → VERIFIED → CLOSED.

Trạng thái trên là đề xuất. Không tự coi APPROVED là đã thực chi/đã giao hàng/đã nhận tiền; phải có trạng thái thực hiện riêng.

## 8. Ủy quyền và phê duyệt khẩn cấp

### 8.1. Ủy quyền

Mỗi ủy quyền phải ghi:
- Người ủy quyền và người được ủy quyền.
- Vai trò/phạm vi được giao.
- Loại giao dịch và phạm vi giá trị nếu có.
- Ngày bắt đầu, ngày kết thúc.
- Điều kiện thu hồi và người phê duyệt.
- Bằng chứng ủy quyền và audit trail.

Ủy quyền không được vượt thẩm quyền của người ủy quyền. Không mặc định quyền ủy quyền có thể tiếp tục được ủy quyền lại.

### 8.2. Phê duyệt khẩn cấp

Chỉ áp dụng khi có policy riêng:
- Ghi rõ lý do khẩn cấp và rủi ro nếu chờ quy trình thường.
- Chỉ định người có quyền phê duyệt khẩn cấp.
- Giới hạn giao dịch được phép thực hiện.
- Lưu bằng chứng và thực hiện hậu kiểm.
- Không dùng cơ chế khẩn cấp để bỏ qua xác nhận của khách đối với thay đổi phạm vi/giá hoặc bỏ qua yêu cầu an toàn.
- Thời hạn hậu kiểm và cấp phê duyệt phải được doanh nghiệp xác nhận.

## 9. Phân quyền dữ liệu và nhật ký

RACI/Approval Matrix phải kết hợp với Data Scope trong BA-02:
- DATA-SELF: dữ liệu cá nhân.
- DATA-ASSIGNED: bản ghi được giao.
- DATA-TEAM: dữ liệu đội.
- DATA-UNIT: dữ liệu bộ phận.
- DATA-REGION: dữ liệu khu vực.
- DATA-ALL: dữ liệu toàn doanh nghiệp theo thẩm quyền.

Nhật ký phê duyệt tối thiểu:
- Mã giao dịch/hồ sơ.
- Người đề xuất, người kiểm tra, người duyệt, người thực hiện.
- Vai trò và phạm vi quyền tại thời điểm thao tác.
- Thời điểm, hành động và kết quả.
- Phiên bản/chứng từ được duyệt.
- Giá trị trước/sau nếu có thay đổi.
- Lý do từ chối, trả lại, điều chỉnh hoặc phê duyệt ngoại lệ.
- Thông tin ủy quyền nếu người duyệt đang được ủy quyền.

## 10. Danh sách vấn đề cần doanh nghiệp quyết định

| Mã | Vấn đề | Đầu ra cần có |
|---|---|---|
| OPEN-APR-001 | Ai là người có thẩm quyền cao nhất và người thay thế | Danh sách người duyệt/ủy quyền |
| OPEN-APR-002 | Hạn mức duyệt báo giá theo loại dịch vụ/giá trị | Approval Policy báo giá |
| OPEN-APR-003 | Hạn mức giảm giá, miễn phí và phí khảo sát | Pricing/Discount Policy |
| OPEN-APR-004 | Ai được ký hợp đồng/phụ lục và trường hợp bắt buộc hợp đồng | Quy chế hợp đồng |
| OPEN-APR-005 | Hạn mức mua hàng, PO và mua khẩn cấp | Procurement Approval Matrix |
| OPEN-APR-006 | Thẩm quyền nhận hàng sai lệch/thiếu/hỏng | Quy chế mua hàng/kho |
| OPEN-APR-007 | Thẩm quyền điều chuyển và điều chỉnh kho | Quy chế kho |
| OPEN-APR-008 | Vai trò xác nhận giờ công và sửa dữ liệu chấm công | Quy chế HR/LAB |
| OPEN-APR-009 | Hạn mức tạm ứng và duyệt quyết toán thiếu chứng từ | Quy chế tạm ứng |
| OPEN-APR-010 | Hạn mức thanh toán NCC và hoàn tiền | Finance Approval Matrix |
| OPEN-APR-011 | Quyền gia hạn/giảm/điều chỉnh công nợ | Credit/Collection Policy |
| OPEN-APR-012 | Quyền duyệt làm lại, bảo hành và chi phí chất lượng | Warranty/Quality Policy |
| OPEN-APR-013 | Role kiêm nhiệm thực tế và kiểm soát bù | SoD Matrix được duyệt |
| OPEN-APR-014 | Người được quyền tạm khóa tài khoản/giao dịch khẩn cấp | Incident Response Policy |
| OPEN-APR-015 | Quy trình ủy quyền, thời hạn và thu hồi | Delegation Policy |
| OPEN-APR-016 | Chu kỳ hậu kiểm và rà soát quyền | Internal Control Plan |
| OPEN-APR-017 | Cấu trúc đơn vị/khu vực ảnh hưởng tuyến phê duyệt | Organization/Data Scope Matrix |

## 11. Tiêu chí chấp nhận BA-07

BA-07 chỉ được xem là baseline khi:
- Mỗi hoạt động quan trọng có một đầu mối A và các vai trò R/C/I phù hợp.
- Mọi điểm phê duyệt có người/role được chỉ định và căn cứ policy.
- Hạn mức và ngưỡng được xác nhận; không để hệ thống tự suy đoán.
- Các xung đột SoD được chấp nhận hoặc có kiểm soát bù được phê duyệt.
- Quy trình ủy quyền, khẩn cấp, từ chối và hậu kiểm được thống nhất.
- Quyền dữ liệu khớp với trách nhiệm nghiệp vụ và Data Scope.
- Mọi thay đổi phê duyệt có audit trail và gắn đúng version/giao dịch.
- Người có thẩm quyền thực tế được doanh nghiệp xác nhận.

## 12. Tài liệu liên quan

- [BA-01 — Business Scope và Business Context](01-business-scope-context.md)
- [BA-02 — Actor, Role và Responsibility](02-actors-roles-responsibilities.md)
- [BA-03 — Business Process Flow](03-business-process-flow.md)
- [BA-04 — Business Rules Catalogue](04-business-rules-catalogue.md)
- [BA-05 — Exception Handling Catalogue](05-exception-handling-catalogue.md)
- [BA-06 — Document Flow và hồ sơ chứng từ](06-document-flow-and-records.md)
- [README dự án](../README.md)
- [SYSTEM_MAP](../SYSTEM_MAP.md)

## 13. Lịch sử phiên bản

| Phiên bản | Ngày | Nội dung |
|---|---|---|
| 0.1 | 24/12/2026 | Khởi tạo RACI theo quy trình, 28 điểm phê duyệt, 13 nhóm SoD, quy trình ủy quyền và các vấn đề cần doanh nghiệp xác nhận |
