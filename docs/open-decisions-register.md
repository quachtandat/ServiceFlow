# Open Decisions Register — Sổ quyết định và vấn đề cần xác nhận

- Mã tài liệu: REG-OPEN-01
- Tên hệ thống: ServiceFlow
- Phiên bản: 0.4
- Trạng thái: Sổ tổng hợp các quyết định chưa được xác nhận
- Ngày lập: 24/12/2026
- Phạm vi nguồn: BA-01 đến BA-09
- Tổng số mục được tổng hợp: 153

## 1. Mục đích

Tài liệu tập trung các vấn đề còn mở trong bộ tài liệu BA-01 đến BA-09 để chủ sở hữu nghiệp vụ và doanh nghiệp có thể rà soát, phân công người quyết định và ghi nhận kết quả tại một nơi.

Đây là sổ tổng hợp, không thay thế nội dung chi tiết của tài liệu nguồn. Mỗi mã OPEN giữ nguyên định danh gốc để có thể truy ngược. Một chủ đề có thể xuất hiện ở nhiều tài liệu vì ảnh hưởng tới nhiều quy trình; không tự gộp hoặc xóa mã nếu chưa đối chiếu và quyết định.

## 2. Quy tắc quản lý

- Trạng thái ban đầu của các mục trong sổ là OPEN.
- Chưa tự gán người chịu trách nhiệm, người duyệt, deadline hoặc mức ưu tiên khi doanh nghiệp chưa chỉ định.
- Khi có quyết định, phải ghi nội dung quyết định, người xác nhận, ngày xác nhận, ngày hiệu lực, phạm vi áp dụng và bằng chứng.
- Nếu quyết định chỉ áp dụng một chi nhánh/khu vực/loại dịch vụ, phải ghi rõ phạm vi; không mặc định áp dụng toàn doanh nghiệp.
- Nếu quyết định bị thay thế, giữ lịch sử và liên kết quyết định mới; không xóa nội dung cũ.
- Các mục liên quan pháp lý/kế toán/nhân sự/dữ liệu cá nhân phải được chuyên môn phù hợp rà soát trước khi đưa vào baseline.
- Khi đóng một mục, phải cập nhật tài liệu BA nguồn và ma trận truy vết BA-09; không chỉ đổi trạng thái trong sổ này.

## 3. Trạng thái đề xuất

| Trạng thái | Ý nghĩa |
|---|---|
| OPEN | Chưa có quyết định |
| ASSIGNED | Đã chỉ định người/đơn vị chịu trách nhiệm |
| IN_REVIEW | Đang khảo sát hoặc rà soát chuyên môn |
| DECIDED | Đã có quyết định được xác nhận |
| DEFERRED | Được quyết định hoãn sang giai đoạn sau, có người duyệt và lý do |
| REJECTED | Đã xem xét và quyết định không áp dụng |
| SUPERSEDED | Được thay thế bởi quyết định/mã mới, vẫn giữ lịch sử |

## 4. Danh sách theo tài liệu nguồn

## BA-01 — Bối cảnh và phạm vi

Nguồn: [docs/01-business-scope-context.md](docs/01-business-scope-context.md)

| Mã | Nội dung cần quyết định/xác nhận | Ảnh hưởng hoặc tham chiếu | Đầu ra cần có | Trạng thái |
|---|---|---|---|---|
| OPEN-001 | Ngành dịch vụ kỹ thuật cụ thể và danh mục loại dịch vụ | Danh mục nghiệp vụ, biểu mẫu, định mức | Chưa nêu trong tài liệu nguồn | OPEN |
| OPEN-002 | Cơ cấu chi nhánh/khu vực và phạm vi quản lý | Phân quyền, kho, điều phối | Chưa nêu trong tài liệu nguồn | OPEN |
| OPEN-003 | Quy mô nhân sự, số đội và cách tổ chức ca | Lịch, phân công, kiểm thử tải | Chưa nêu trong tài liệu nguồn | OPEN |
| OPEN-004 | Cách tính lương, phụ cấp, thưởng và kỳ lương | HR, LAB, FIN | Chưa nêu trong tài liệu nguồn | OPEN |
| OPEN-005 | Công thức giá vốn và cách phân bổ chi phí chung | FIN, báo cáo | Chưa nêu trong tài liệu nguồn | OPEN |
| OPEN-006 | Chính sách giá, phí khảo sát/kiểm tra và miễn giảm | CRM, báo giá, thu tiền | Chưa nêu trong tài liệu nguồn | OPEN |
| OPEN-007 | Hạn mức tiền mặt, thời hạn bàn giao và đối soát theo khu vực/ca | FIN, kiểm soát | Chưa nêu trong tài liệu nguồn | OPEN |
| OPEN-008 | Cấu trúc kho, kho xe/kho đội và tần suất kiểm kê | INV | Chưa nêu trong tài liệu nguồn | OPEN |
| OPEN-009 | Ngưỡng phê duyệt mua hàng, chi phí, giảm giá và hoàn tiền | GOV, FIN, INV | Chưa nêu trong tài liệu nguồn | OPEN |
| OPEN-010 | Điều khoản thanh toán, đặt cọc, công nợ và thời hạn nợ | FIN | Chưa nêu trong tài liệu nguồn | OPEN |
| OPEN-011 | Chính sách bảo hành, điều kiện loại trừ và xử lý làm lại | WAR | Chưa nêu trong tài liệu nguồn | OPEN |
| OPEN-012 | Phần mềm kế toán, hóa đơn, ngân hàng và hệ thống ngoài cần tích hợp | Kiến trúc tích hợp | Chưa nêu trong tài liệu nguồn | OPEN |
| OPEN-013 | Kênh tiếp nhận yêu cầu và kênh giao tiếp khách hàng | CRM, thông báo | Chưa nêu trong tài liệu nguồn | OPEN |
| OPEN-014 | Chỉ tiêu KPI và mục tiêu vận hành định lượng | Báo cáo quản trị | Chưa nêu trong tài liệu nguồn | OPEN |
| OPEN-015 | Chính sách lưu trữ, thời hạn lưu và quyền truy cập dữ liệu | GOV, bảo vệ dữ liệu | Chưa nêu trong tài liệu nguồn | OPEN |

## BA-02 — Actor, Role và trách nhiệm

Nguồn: [docs/02-actors-roles-responsibilities.md](docs/02-actors-roles-responsibilities.md)

| Mã | Nội dung cần quyết định/xác nhận | Ảnh hưởng hoặc tham chiếu | Đầu ra cần có | Trạng thái |
|---|---|---|---|---|
| OPEN-ROLE-001 | Sơ đồ tổ chức thực tế và chức danh hiện có | Gán Actor/Role | Chưa nêu trong tài liệu nguồn | OPEN |
| OPEN-ROLE-002 | Một nhân viên có thể kiêm nhiệm những role nào | SoD và kiểm soát bù | Chưa nêu trong tài liệu nguồn | OPEN |
| OPEN-ROLE-003 | Có bao nhiêu chi nhánh/khu vực/đội | Data Scope | Chưa nêu trong tài liệu nguồn | OPEN |
| OPEN-ROLE-004 | Ai được duyệt báo giá, giảm giá và phát sinh | Quy trình SRV | Chưa nêu trong tài liệu nguồn | OPEN |
| OPEN-ROLE-005 | Ai được duyệt mua hàng, thanh toán và hoàn tiền | Approval Matrix | Chưa nêu trong tài liệu nguồn | OPEN |
| OPEN-ROLE-006 | Ai xác nhận giờ công, tăng ca và bảng lương | HR/LAB/FIN | Chưa nêu trong tài liệu nguồn | OPEN |
| OPEN-ROLE-007 | Ai được giữ tiền mặt và giới hạn theo ca/khu vực | FIN và kiểm soát | Chưa nêu trong tài liệu nguồn | OPEN |
| OPEN-ROLE-008 | Có cổng khách hàng hoặc cổng nhà cung cấp không | Actor ngoài và xác thực | Chưa nêu trong tài liệu nguồn | OPEN |
| OPEN-ROLE-009 | Có sử dụng nhà thầu phụ/đội thuê ngoài ở giai đoạn đầu không | Phạm vi mở rộng | Chưa nêu trong tài liệu nguồn | OPEN |
| OPEN-ROLE-010 | Có cần tách kế toán công nợ, kế toán kho, thủ quỹ thành các role riêng không | SoD và phân quyền | Chưa nêu trong tài liệu nguồn | OPEN |
| OPEN-ROLE-011 | Ai có quyền xác nhận nghiệm thu nội bộ và xử lý nghiệm thu có tranh chấp | WO/WAR | Chưa nêu trong tài liệu nguồn | OPEN |
| OPEN-ROLE-012 | Cơ chế ủy quyền khi người phê duyệt vắng mặt | Approval Matrix | Chưa nêu trong tài liệu nguồn | OPEN |

## BA-03 — Quy trình nghiệp vụ

Nguồn: [docs/03-business-process-flow.md](docs/03-business-process-flow.md)

| Mã | Nội dung cần quyết định/xác nhận | Ảnh hưởng hoặc tham chiếu | Đầu ra cần có | Trạng thái |
|---|---|---|---|---|
| OPEN-BP-001 | Ngành dịch vụ cụ thể, loại dịch vụ và tiêu chí phân loại ưu tiên | BP-01, BP-02, BP-04 | Chưa nêu trong tài liệu nguồn | OPEN |
| OPEN-BP-002 | Kênh tiếp nhận chính thức và thông tin bắt buộc của từng kênh | BP-01 | Chưa nêu trong tài liệu nguồn | OPEN |
| OPEN-BP-003 | Trường hợp nào bắt buộc khảo sát tại chỗ; phí kiểm tra áp dụng theo tiêu chí nào | BP-02 | Chưa nêu trong tài liệu nguồn | OPEN |
| OPEN-BP-004 | Mẫu báo giá, thời hạn hiệu lực và cấp duyệt theo giá trị/loại dịch vụ | BP-02 | Chưa nêu trong tài liệu nguồn | OPEN |
| OPEN-BP-005 | Loại giao dịch nào bắt buộc hợp đồng; ai được ký/xác nhận | BP-03 | Chưa nêu trong tài liệu nguồn | OPEN |
| OPEN-BP-006 | Cách chia một hợp đồng thành nhiều Work Order và tiêu chí đóng/hủy | BP-03 | Chưa nêu trong tài liệu nguồn | OPEN |
| OPEN-BP-007 | Quy tắc ưu tiên điều phối, ca làm, khu vực và thời gian di chuyển | BP-04 | Chưa nêu trong tài liệu nguồn | OPEN |
| OPEN-BP-008 | Danh mục kỹ năng/cấp bậc và yêu cầu nhân sự tối thiểu theo dịch vụ | BP-04 | Chưa nêu trong tài liệu nguồn | OPEN |
| OPEN-BP-009 | Cấu trúc kho, kho xe/kho đội, giữ chỗ và cấp phát | BP-05 | Chưa nêu trong tài liệu nguồn | OPEN |
| OPEN-BP-010 | Hạn mức và người duyệt yêu cầu mua, PO, mua khẩn cấp | BP-05 | Chưa nêu trong tài liệu nguồn | OPEN |
| OPEN-BP-011 | Quy trình xử lý hàng không đạt, đổi trả và công nợ NCC | BP-05, BP-08 | Chưa nêu trong tài liệu nguồn | OPEN |
| OPEN-BP-012 | Phương pháp ghi nhận giờ công, làm thêm, thời gian chờ và nghỉ giữa ca | BP-06 | Chưa nêu trong tài liệu nguồn | OPEN |
| OPEN-BP-013 | Tiêu chí nghiệm thu, nghiệm thu một phần và xác nhận điện tử | BP-07 | Chưa nêu trong tài liệu nguồn | OPEN |
| OPEN-BP-014 | Điều kiện thu trước, tỷ lệ/số tiền, mốc thanh toán và hạn công nợ | BP-08 | Chưa nêu trong tài liệu nguồn | OPEN |
| OPEN-BP-015 | Policy tiền mặt theo khu vực/ca, hạn bàn giao và giới hạn giữ tiền | BP-08 | Chưa nêu trong tài liệu nguồn | OPEN |
| OPEN-BP-016 | Phương pháp phân bổ chi phí chung và phê duyệt quyết toán | BP-08 | Chưa nêu trong tài liệu nguồn | OPEN |
| OPEN-BP-017 | Thời hạn, phạm vi, loại trừ và quy trình bảo hành | BP-09 | Chưa nêu trong tài liệu nguồn | OPEN |
| OPEN-BP-018 | Thẩm quyền xử lý khiếu nại, giảm giá, hoàn tiền và tranh chấp | BP-07, BP-08, BP-09 | Chưa nêu trong tài liệu nguồn | OPEN |
| OPEN-BP-019 | Thời gian lưu trữ hồ sơ, hình ảnh, xác nhận và nhật ký | Tất cả | Chưa nêu trong tài liệu nguồn | OPEN |

## BA-04 — Quy tắc nghiệp vụ

Nguồn: [docs/04-business-rules-catalogue.md](docs/04-business-rules-catalogue.md)

| Mã | Nội dung cần quyết định/xác nhận | Ảnh hưởng hoặc tham chiếu | Đầu ra cần có | Trạng thái |
|---|---|---|---|---|
| OPEN-BR-001 | Ngành dịch vụ và danh mục loại dịch vụ | BR-003, BR-005, BR-010, BR-021 | Danh mục dịch vụ và trường bắt buộc | OPEN |
| OPEN-BR-002 | Kênh tiếp nhận và trường thông tin tối thiểu | BR-005, BR-007 | Quy trình tiếp nhận theo kênh | OPEN |
| OPEN-BR-003 | Người liên hệ được quyền chấp thuận trong trường hợp nào | BR-006, BR-015, BR-070 | Quy tắc xác minh đại diện | OPEN |
| OPEN-BR-004 | Mức phí kiểm tra và trường hợp miễn/khấu trừ | BR-011, BR-012 | Bảng policy phí kiểm tra | OPEN |
| OPEN-BR-005 | Mẫu báo giá, thời hạn hiệu lực và hạn mức giảm giá | BR-013, BR-017, BR-018 | Mẫu báo giá và Approval Matrix | OPEN |
| OPEN-BR-006 | Trường hợp bắt buộc hợp đồng và cơ chế xác nhận | BR-015, BR-020 | Quy tắc căn cứ tạo Work Order | OPEN |
| OPEN-BR-007 | Loại Work Order, lệnh cha/con và bảo trì định kỳ | BR-020 đến BR-022 | Danh mục loại lệnh và quy tắc sinh lệnh | OPEN |
| OPEN-BR-008 | Cơ cấu chi nhánh, khu vực, đội và ca làm | BR-024 đến BR-029, BR-056 | Cấu trúc tổ chức và điều phối | OPEN |
| OPEN-BR-009 | Ma trận kỹ năng/cấp bậc và thời gian di chuyển | BR-024, BR-025 | Ma trận năng lực và lịch | OPEN |
| OPEN-BR-010 | Cấu trúc kho, kho xe/kho đội, giữ chỗ và kiểm kê | BR-030 đến BR-035 | Quy chế kho và danh mục trạng thái | OPEN |
| OPEN-BR-011 | Ngưỡng duyệt mua hàng, PO và mua khẩn cấp | BR-036 đến BR-039, BR-083 | Approval Matrix mua hàng | OPEN |
| OPEN-BR-012 | Phương thức chấm công, giờ chờ, làm thêm và ca đêm | BR-040 đến BR-047 | Quy chế thời gian làm việc | OPEN |
| OPEN-BR-013 | Đơn giá nhân công và công thức phân bổ giá vốn | BR-042, BR-048, BR-064 | Chính sách costing | OPEN |
| OPEN-BR-014 | Tỷ lệ thu trước, kỳ hạn công nợ và thanh toán từng đợt | BR-050 đến BR-055 | Điều khoản thanh toán | OPEN |
| OPEN-BR-015 | Hạn mức tiền mặt, thời hạn bàn giao và người đối soát | BR-056 đến BR-058 | Policy tiền mặt theo khu vực/ca | OPEN |
| OPEN-BR-016 | Hạn mức tạm ứng, thời hạn và chứng từ | BR-059, BR-060 | Quy chế tạm ứng | OPEN |
| OPEN-BR-017 | Quy trình hoàn tiền, giảm giá và điều chỉnh công nợ | BR-061, BR-067, BR-077 | Approval Matrix tài chính | OPEN |
| OPEN-BR-018 | Tiêu chí nghiệm thu, nghiệm thu một phần và xác nhận điện tử | BR-070 đến BR-073 | Checklist và quy trình nghiệm thu | OPEN |
| OPEN-BR-019 | Thời hạn, phạm vi và điều kiện bảo hành | BR-074 đến BR-079 | Chính sách bảo hành | OPEN |
| OPEN-BR-020 | Role kiêm nhiệm và kiểm soát bù | BR-080 đến BR-088 | Ma trận SoD theo cơ cấu thật | OPEN |
| OPEN-BR-021 | Nhà cung cấp tích hợp kế toán, hóa đơn, ngân hàng | BR-093, BR-094 | Danh mục tích hợp và hợp đồng kỹ thuật | OPEN |
| OPEN-BR-022 | Phân loại dữ liệu và thời hạn lưu trữ | BR-008, BR-089, BR-098 | Data Classification và Retention Policy | OPEN |
| OPEN-BR-023 | Bộ KPI và định nghĩa số liệu | BR-043, BR-097 | KPI Dictionary | OPEN |

## BA-05 — Xử lý ngoại lệ

Nguồn: [docs/05-exception-handling-catalogue.md](docs/05-exception-handling-catalogue.md)

| Mã | Nội dung cần quyết định/xác nhận | Ảnh hưởng hoặc tham chiếu | Đầu ra cần có | Trạng thái |
|---|---|---|---|---|
| OPEN-EXC-001 | Chính sách đổi lịch, thời hạn báo trước và phí liên quan | Policy đổi lịch | Chưa nêu trong tài liệu nguồn | OPEN |
| OPEN-EXC-002 | Điều khoản hủy theo từng giai đoạn dịch vụ | Policy hủy và điều khoản hợp đồng | Chưa nêu trong tài liệu nguồn | OPEN |
| OPEN-EXC-003 | Thời hạn hiệu lực báo giá và cách xử lý khách không phản hồi | Mẫu báo giá/Policy bán hàng | Chưa nêu trong tài liệu nguồn | OPEN |
| OPEN-EXC-004 | Quy trình báo vắng, nhân sự dự phòng và xử lý ngoài giờ | Quy chế nhân sự/điều phối | Chưa nêu trong tài liệu nguồn | OPEN |
| OPEN-EXC-005 | Ma trận kỹ năng, chứng chỉ và số người tối thiểu | Skill Matrix | Chưa nêu trong tài liệu nguồn | OPEN |
| OPEN-EXC-006 | Tồn an toàn, mua khẩn cấp và quyền điều chuyển | Quy chế kho/mua hàng | Chưa nêu trong tài liệu nguồn | OPEN |
| OPEN-EXC-007 | Tiêu chuẩn kiểm nhận và quyền xử lý hàng sai/hỏng | Quy trình mua hàng/kho | Chưa nêu trong tài liệu nguồn | OPEN |
| OPEN-EXC-008 | Kiểm kê, xử lý chênh lệch và trách nhiệm vật tư | Quy chế kho và quy trình kiểm soát | Chưa nêu trong tài liệu nguồn | OPEN |
| OPEN-EXC-009 | Hình thức chấp thuận phát sinh và người đại diện khách | Policy báo giá/hợp đồng | Chưa nêu trong tài liệu nguồn | OPEN |
| OPEN-EXC-010 | Quy trình an toàn và đầu mối xử lý sự cố | Quy trình an toàn lao động | Chưa nêu trong tài liệu nguồn | OPEN |
| OPEN-EXC-011 | Tiêu chí nghiệm thu và nghiệm thu một phần | Checklist nghiệm thu | Chưa nêu trong tài liệu nguồn | OPEN |
| OPEN-EXC-012 | Phân loại khiếu nại, thời hạn phản hồi và cấp giải quyết | Quy trình CSKH/khiếu nại | Chưa nêu trong tài liệu nguồn | OPEN |
| OPEN-EXC-013 | Hạn mức tiền mặt, thời hạn bàn giao và đối soát | Policy tiền mặt theo khu vực/ca | Chưa nêu trong tài liệu nguồn | OPEN |
| OPEN-EXC-014 | Tuổi nợ cảnh báo, gia hạn và xử lý nợ khó thu | Credit/Collection Policy | Chưa nêu trong tài liệu nguồn | OPEN |
| OPEN-EXC-015 | Hạn mức, thời hạn và chứng từ tạm ứng | Quy chế tạm ứng | Chưa nêu trong tài liệu nguồn | OPEN |
| OPEN-EXC-016 | Phạm vi, thời hạn và điều kiện loại trừ bảo hành | Warranty Policy | Chưa nêu trong tài liệu nguồn | OPEN |
| OPEN-EXC-017 | Phân loại lỗi và cách tính chi phí làm lại | Quy trình chất lượng/costing | Chưa nêu trong tài liệu nguồn | OPEN |
| OPEN-EXC-018 | Phạm vi offline và dữ liệu được phép lưu cục bộ | Quyết định kiến trúc và policy dữ liệu | Chưa nêu trong tài liệu nguồn | OPEN |
| OPEN-EXC-019 | Cơ chế chống giao dịch trùng theo từng tích hợp | Integration Design | Chưa nêu trong tài liệu nguồn | OPEN |
| OPEN-EXC-020 | Chủ sở hữu dữ liệu và thứ tự ưu tiên nguồn | Data Governance | Chưa nêu trong tài liệu nguồn | OPEN |
| OPEN-EXC-021 | Quy trình điều tra, bảo toàn bằng chứng và xử lý vượt quyền | Quy chế kiểm soát nội bộ | Chưa nêu trong tài liệu nguồn | OPEN |

## BA-06 — Chứng từ và hồ sơ

Nguồn: [docs/06-document-flow-and-records.md](docs/06-document-flow-and-records.md)

| Mã | Nội dung cần quyết định/xác nhận | Ảnh hưởng hoặc tham chiếu | Đầu ra cần có | Trạng thái |
|---|---|---|---|---|
| OPEN-DOC-001 | Mẫu phiếu tiếp nhận, trường thông tin bắt buộc theo ngành dịch vụ | Bộ mẫu CRM | Chưa nêu trong tài liệu nguồn | OPEN |
| OPEN-DOC-002 | Cách xác minh người đại diện và bằng chứng ủy quyền được chấp nhận | Quy trình ủy quyền | Chưa nêu trong tài liệu nguồn | OPEN |
| OPEN-DOC-003 | Mẫu khảo sát, checklist hiện trạng và yêu cầu ảnh | Bộ mẫu khảo sát | Chưa nêu trong tài liệu nguồn | OPEN |
| OPEN-DOC-004 | Mẫu báo giá, version, chữ ký/xác nhận và điều khoản | Bộ mẫu báo giá | Chưa nêu trong tài liệu nguồn | OPEN |
| OPEN-DOC-005 | Trường hợp bắt buộc hợp đồng/phụ lục và người ký | Quy chế hợp đồng | Chưa nêu trong tài liệu nguồn | OPEN |
| OPEN-DOC-006 | Mã số, quy tắc đánh số và phạm vi duy nhất của từng chứng từ | Document Numbering Policy | Chưa nêu trong tài liệu nguồn | OPEN |
| OPEN-DOC-007 | Chứng từ nào cần chữ ký tay, chữ ký điện tử hoặc xác nhận khác | Legal/Accounting Review | Chưa nêu trong tài liệu nguồn | OPEN |
| OPEN-DOC-008 | Mẫu Work Order và các loại lệnh công việc | Bộ mẫu WO | Chưa nêu trong tài liệu nguồn | OPEN |
| OPEN-DOC-009 | Mẫu chấm công, giờ chờ, di chuyển, tăng ca và xác nhận | Quy chế HR/LAB | Chưa nêu trong tài liệu nguồn | OPEN |
| OPEN-DOC-010 | Mẫu yêu cầu mua, so sánh báo giá, PO và kiểm nhận | Quy chế mua hàng | Chưa nêu trong tài liệu nguồn | OPEN |
| OPEN-DOC-011 | Mẫu nhập/xuất/điều chuyển/cấp phát/hoàn trả/kiểm kê | Quy chế kho | Chưa nêu trong tài liệu nguồn | OPEN |
| OPEN-DOC-012 | Chứng từ mua hàng và hóa đơn đầu vào cần đối chiếu theo quy định | Kế toán rà soát | Chưa nêu trong tài liệu nguồn | OPEN |
| OPEN-DOC-013 | Mẫu nghiệm thu, nghiệm thu một phần và cách xác nhận từ xa | Bộ mẫu nghiệm thu | Chưa nêu trong tài liệu nguồn | OPEN |
| OPEN-DOC-014 | Mẫu phiếu thu, bàn giao tiền mặt và đối soát | Quy chế thu tiền | Chưa nêu trong tài liệu nguồn | OPEN |
| OPEN-DOC-015 | Mẫu công nợ, thông báo thanh toán và xác nhận đối chiếu | Quy trình công nợ | Chưa nêu trong tài liệu nguồn | OPEN |
| OPEN-DOC-016 | Mẫu tạm ứng, thanh toán tạm ứng và chứng từ hợp lệ | Quy chế tạm ứng | Chưa nêu trong tài liệu nguồn | OPEN |
| OPEN-DOC-017 | Chứng từ thanh toán nhà cung cấp và đối chiếu PO–nhận hàng | Quy trình thanh toán NCC | Chưa nêu trong tài liệu nguồn | OPEN |
| OPEN-DOC-018 | Mẫu hoàn tiền, giảm giá và điều chỉnh | Approval Matrix tài chính | Chưa nêu trong tài liệu nguồn | OPEN |
| OPEN-DOC-019 | Mẫu khiếu nại, bảo hành, xác minh và làm lại | Quy trình QA/Warranty | Chưa nêu trong tài liệu nguồn | OPEN |
| OPEN-DOC-020 | Mẫu hồ sơ ngoại lệ và cấp phê duyệt | Quy trình Exception Management | Chưa nêu trong tài liệu nguồn | OPEN |
| OPEN-DOC-021 | Thời hạn lưu, nơi lưu, quyền truy cập và quy trình hủy theo từng loại hồ sơ | Retention/Data Policy | Chưa nêu trong tài liệu nguồn | OPEN |
| OPEN-DOC-022 | Cơ chế lưu bản gốc, bản scan và chứng từ điện tử | Document Management Policy | Chưa nêu trong tài liệu nguồn | OPEN |
| OPEN-DOC-023 | Quy trình khóa sổ, chứng từ điều chỉnh và xử lý chứng từ lập sai | Kế toán rà soát | Chưa nêu trong tài liệu nguồn | OPEN |

## BA-07 — RACI và phê duyệt

Nguồn: [docs/07-raci-and-approval-matrix.md](docs/07-raci-and-approval-matrix.md)

| Mã | Nội dung cần quyết định/xác nhận | Ảnh hưởng hoặc tham chiếu | Đầu ra cần có | Trạng thái |
|---|---|---|---|---|
| OPEN-APR-001 | Ai là người có thẩm quyền cao nhất và người thay thế | Danh sách người duyệt/ủy quyền | Chưa nêu trong tài liệu nguồn | OPEN |
| OPEN-APR-002 | Hạn mức duyệt báo giá theo loại dịch vụ/giá trị | Approval Policy báo giá | Chưa nêu trong tài liệu nguồn | OPEN |
| OPEN-APR-003 | Hạn mức giảm giá, miễn phí và phí khảo sát | Pricing/Discount Policy | Chưa nêu trong tài liệu nguồn | OPEN |
| OPEN-APR-004 | Ai được ký hợp đồng/phụ lục và trường hợp bắt buộc hợp đồng | Quy chế hợp đồng | Chưa nêu trong tài liệu nguồn | OPEN |
| OPEN-APR-005 | Hạn mức mua hàng, PO và mua khẩn cấp | Procurement Approval Matrix | Chưa nêu trong tài liệu nguồn | OPEN |
| OPEN-APR-006 | Thẩm quyền nhận hàng sai lệch/thiếu/hỏng | Quy chế mua hàng/kho | Chưa nêu trong tài liệu nguồn | OPEN |
| OPEN-APR-007 | Thẩm quyền điều chuyển và điều chỉnh kho | Quy chế kho | Chưa nêu trong tài liệu nguồn | OPEN |
| OPEN-APR-008 | Vai trò xác nhận giờ công và sửa dữ liệu chấm công | Quy chế HR/LAB | Chưa nêu trong tài liệu nguồn | OPEN |
| OPEN-APR-009 | Hạn mức tạm ứng và duyệt quyết toán thiếu chứng từ | Quy chế tạm ứng | Chưa nêu trong tài liệu nguồn | OPEN |
| OPEN-APR-010 | Hạn mức thanh toán NCC và hoàn tiền | Finance Approval Matrix | Chưa nêu trong tài liệu nguồn | OPEN |
| OPEN-APR-011 | Quyền gia hạn/giảm/điều chỉnh công nợ | Credit/Collection Policy | Chưa nêu trong tài liệu nguồn | OPEN |
| OPEN-APR-012 | Quyền duyệt làm lại, bảo hành và chi phí chất lượng | Warranty/Quality Policy | Chưa nêu trong tài liệu nguồn | OPEN |
| OPEN-APR-013 | Role kiêm nhiệm thực tế và kiểm soát bù | SoD Matrix được duyệt | Chưa nêu trong tài liệu nguồn | OPEN |
| OPEN-APR-014 | Người được quyền tạm khóa tài khoản/giao dịch khẩn cấp | Incident Response Policy | Chưa nêu trong tài liệu nguồn | OPEN |
| OPEN-APR-015 | Quy trình ủy quyền, thời hạn và thu hồi | Delegation Policy | Chưa nêu trong tài liệu nguồn | OPEN |
| OPEN-APR-016 | Chu kỳ hậu kiểm và rà soát quyền | Internal Control Plan | Chưa nêu trong tài liệu nguồn | OPEN |
| OPEN-APR-017 | Cấu trúc đơn vị/khu vực ảnh hưởng tuyến phê duyệt | Organization/Data Scope Matrix | Chưa nêu trong tài liệu nguồn | OPEN |

## BA-08 — Yêu cầu hệ thống/NFR

Nguồn: [docs/08-functional-and-non-functional-requirements.md](docs/08-functional-and-non-functional-requirements.md)

| Mã | Nội dung cần quyết định/xác nhận | Ảnh hưởng hoặc tham chiếu | Đầu ra cần có | Trạng thái |
|---|---|---|---|---|
| OPEN-NFR-001 | Số người dùng, số chi nhánh, số đội và khối lượng dữ liệu dự kiến | NFR-012 đến NFR-015 | Capacity Baseline | OPEN |
| OPEN-NFR-002 | Thời gian phản hồi mục tiêu cho từng nhóm thao tác | NFR-012, NFR-013 | Performance Targets | OPEN |
| OPEN-NFR-003 | Mức sẵn sàng, thời gian bảo trì và hỗ trợ ngoài giờ | NFR-010, NFR-015 | Availability/SLA Policy | OPEN |
| OPEN-NFR-004 | RPO, RTO, chu kỳ sao lưu và người chịu trách nhiệm khôi phục | NFR-015 | Backup/Recovery Policy | OPEN |
| OPEN-NFR-005 | Thiết bị, hệ điều hành và trình duyệt được hỗ trợ | NFR-016 | Compatibility Matrix | OPEN |
| OPEN-NFR-006 | Phạm vi và loại dữ liệu được thao tác offline | FR-061, NFR-010, NFR-011 | Offline Policy | OPEN |
| OPEN-NFR-007 | Cơ chế xác thực, MFA/SSO và quản lý phiên | NFR-001, NFR-005 | Security Policy | OPEN |
| OPEN-NFR-008 | Phân loại dữ liệu cá nhân/nhạy cảm và retention | NFR-004, NFR-019, NFR-023 | Data Classification/Retention | OPEN |
| OPEN-NFR-009 | Hệ thống kế toán, hóa đơn, ngân hàng và dịch vụ ngoài cần tích hợp | FR-061, NFR-020 | Integration Register | OPEN |
| OPEN-NFR-010 | Mục tiêu truy cập, hỗ trợ và khả năng sử dụng cho nhân viên hiện trường | NFR-016 đến NFR-018 | User Environment/UX Criteria | OPEN |
| OPEN-NFR-011 | Yêu cầu lưu log, thời hạn lưu và người được xem log | NFR-006, NFR-021 | Audit/Logging Policy | OPEN |
| OPEN-NFR-012 | Ngôn ngữ, múi giờ và quy tắc ngày nghiệp vụ | NFR-024 | Localization Policy | OPEN |
| OPEN-NFR-013 | Yêu cầu xuất dữ liệu, lưu trữ hồ sơ và xử lý yêu cầu chủ thể dữ liệu | NFR-019, NFR-023 | Data Governance Policy | OPEN |

## BA-09 — Truy vết yêu cầu

Nguồn: [docs/09-requirements-traceability-matrix.md](docs/09-requirements-traceability-matrix.md)

| Mã | Nội dung cần quyết định/xác nhận | Ảnh hưởng hoặc tham chiếu | Đầu ra cần có | Trạng thái |
|---|---|---|---|---|
| OPEN-TRACE-001 | Chủ sở hữu nghiệp vụ xác nhận các FR PROPOSED/PENDING | Toàn bộ FR | Chưa nêu trong tài liệu nguồn | OPEN |
| OPEN-TRACE-002 | Chính sách và quyết định pháp lý/kế toán/nhân sự chưa hoàn tất | FR/NFR LEGAL-REVIEW | Chưa nêu trong tài liệu nguồn | OPEN |
| OPEN-TRACE-003 | Hạn mức và người duyệt thực tế chưa được chỉ định | APR, FR-012, FR-034, FR-038, FR-048, FR-056 | Chưa nêu trong tài liệu nguồn | OPEN |
| OPEN-TRACE-004 | Danh mục kỹ năng, dịch vụ, vật tư, kho và đơn vị tính chưa được cung cấp | FR-020, FR-031 đến FR-039 | Chưa nêu trong tài liệu nguồn | OPEN |
| OPEN-TRACE-005 | Policy giá, phí, hợp đồng, bảo hành, tạm ứng, công nợ chưa baseline | FR-014 đến FR-016, FR-040 đến FR-054 | Chưa nêu trong tài liệu nguồn | OPEN |
| OPEN-TRACE-006 | Quy mô người dùng/dữ liệu và mục tiêu NFR chưa xác định | NFR-012 đến NFR-016 | Chưa nêu trong tài liệu nguồn | OPEN |
| OPEN-TRACE-007 | Hệ thống ngoài và phạm vi tích hợp chưa lựa chọn | FR-061, NFR-020 | Chưa nêu trong tài liệu nguồn | OPEN |
| OPEN-TRACE-008 | Phạm vi offline và xử lý xung đột chưa được quyết định | NFR-010, NFR-011, EXC-018 | Chưa nêu trong tài liệu nguồn | OPEN |
| OPEN-TRACE-009 | Mẫu test data, môi trường và quyền truy cập test chưa chuẩn bị | Toàn bộ TC/NTC | Chưa nêu trong tài liệu nguồn | OPEN |
| OPEN-TRACE-010 | Chủ sở hữu dữ liệu và retention policy chưa xác nhận | NFR-004, NFR-019, NFR-023 | Chưa nêu trong tài liệu nguồn | OPEN |

## RSH-01 — Câu hỏi mở về chi phí và năng lực đội kỹ thuật

Các mục dưới đây được phát hiện trong nghiên cứu RSH-01 phiên bản 1.6. Đây là danh sách câu hỏi nghiên cứu bổ sung, **không nằm trong tổng 153 mục OPEN được trích xuất từ BA-01 đến BA-09** ở phần đầu tài liệu. Không tự động coi các mục này là quyết định đã được doanh nghiệp chấp thuận.

| Mã | Nội dung cần quyết định/xác nhận | Ảnh hưởng | Bằng chứng/đầu ra cần có | Trạng thái |
|---|---|---|---|---|
| RSH-OPEN-001 | Khung lương, cấp bậc và kỹ năng cho từng nhóm kỹ thuật | HR, phân công, giá vốn | Khung chức danh, mô tả công việc, benchmark theo địa bàn | OPEN |
| RSH-OPEN-002 | Khoản phụ cấp, thưởng và khoản trả có/không thuộc căn cứ đóng bảo hiểm | Payroll, kế toán, tuân thủ | Quy chế lương và rà soát nhân sự/kế toán | OPEN |
| RSH-OPEN-003 | Địa bàn/vùng áp dụng lương tối thiểu và mức lương theo địa điểm làm việc | Payroll, chi nhánh | Danh sách địa điểm hoạt động và đối chiếu phụ lục Nghị định hiện hành | OPEN |
| RSH-OPEN-004 | Số đội, số người/đội, cấp bậc và kỹ năng tối thiểu | Điều phối, năng lực phục vụ | Cơ cấu nhân sự và ma trận kỹ năng được duyệt | OPEN |
| RSH-OPEN-005 | Chính sách xe công ty/xe cá nhân, định mức và cách hoàn trả di chuyển | Điều phối, tài chính, giá vốn | Quy chế phương tiện, hồ sơ km/nhiên liệu và chứng từ | OPEN |
| RSH-OPEN-006 | Bộ công cụ, thiết bị đo và PPE cho từng nhóm công việc | Kho, an toàn, vận hành | Danh mục theo đánh giá rủi ro, tiêu chuẩn và báo giá | OPEN |
| RSH-OPEN-007 | Yêu cầu huấn luyện, chứng chỉ, kiểm định và hiệu chuẩn theo công việc | An toàn, năng lực kỹ thuật | Ma trận công việc-nguy cơ-huấn luyện/kiểm định | OPEN |
| RSH-OPEN-008 | Quy tắc phân loại giờ trực tiếp, di chuyển, chờ, đào tạo và giờ làm thêm | Chấm công, payroll, giá vốn | Quy chế chấm công, ví dụ tình huống và ý kiến nhân sự/pháp chế | OPEN |
| RSH-OPEN-009 | Định mức thời gian và công suất bình thường theo nhóm dịch vụ | Lập lịch, báo giá, KPI | Dữ liệu timestamp pilot phân tầng theo dịch vụ/độ phức tạp | OPEN |
| RSH-OPEN-010 | Quy tắc phân bổ chi phí tuyến đi phục vụ nhiều Work Order | Giá vốn, lợi nhuận | Phương pháp phân bổ được kế toán/phê duyệt | OPEN |
| RSH-OPEN-011 | Cơ sở phân bổ chi phí chung và chi phí năng lực nhàn rỗi | Báo cáo lợi nhuận, quản trị đội | Chính sách costing, công suất bình thường và dữ liệu thực tế | OPEN |
| RSH-OPEN-012 | Cách ghi nhận và quy thuộc chi phí bảo hành/làm lại | Chất lượng, giá vốn, đánh giá nhân sự | Quy tắc phân loại nguyên nhân và quy trình duyệt chi phí | OPEN |
| RSH-OPEN-013 | Ngưỡng sử dụng năng lực, SLA và điều kiện nhận việc khẩn cấp/ngoài giờ | Điều phối, OT, chất lượng | Mục tiêu SLA, lịch trực, quy tắc ưu tiên và chính sách OT | OPEN |
| RSH-OPEN-014 | Phạm vi công việc đội nội bộ đủ năng lực thực hiện và công việc phải chuyển đơn vị chuyên môn | Danh mục dịch vụ, an toàn, trách nhiệm | Ma trận dịch vụ-năng lực-chứng chỉ-thiết bị-rủi ro | OPEN |
| RSH-OPEN-015 | Bảng giá theo nhóm dịch vụ, công suất, địa bàn và điều kiện phục vụ | Giá bán, báo giá, doanh thu | Bảng giá có phạm vi, VAT, điều kiện và ngày hiệu lực | OPEN |
| RSH-OPEN-016 | Cách tách phí kiểm tra, di chuyển, công sửa, linh kiện và vật tư | Báo giá, nghiệm thu, hóa đơn | Cấu trúc giá và quy tắc báo giá được duyệt | OPEN |
| RSH-OPEN-017 | Chiết khấu theo số lượng/khách B2B và thẩm quyền duyệt | Báo giá, hợp đồng, lãi góp | Chính sách chiết khấu và ma trận phê duyệt | OPEN |
| RSH-OPEN-018 | Cơ sở phân bổ chi phí tuyến, chi phí chung và công suất nhàn rỗi | Giá vốn, báo cáo quản trị | Chính sách costing và dữ liệu đối soát | OPEN |
| RSH-OPEN-019 | Ngưỡng lãi góp/điểm hòa vốn và tiêu chí nhận hoặc từ chối việc | Định giá, điều phối, kinh doanh | Mục tiêu tài chính và quy tắc phê duyệt | OPEN |
| RSH-OPEN-020 | Quy tắc đo doanh thu ghi nhận, tiền thu, khách trả trước và công nợ theo Work Order | Kế toán, dòng tiền, báo cáo | Quy trình đối soát doanh thu/thu tiền và ý kiến kế toán | OPEN |
| RSH-OPEN-021 | Cách quy thuộc chi phí bảo hành/làm lại và xử lý nguyên nhân | Chất lượng, giá vốn, trách nhiệm | Quy tắc phân loại nguyên nhân và duyệt chi phí | OPEN |
| RSH-OPEN-022 | Cỡ mẫu, thời gian pilot và tiêu chí mở rộng theo nhóm dịch vụ | Nghiên cứu thị trường, vận hành | Kế hoạch pilot và tiêu chí đánh giá được duyệt | OPEN |

## 5. Trường thông tin cần bổ sung khi doanh nghiệp ra quyết định

Với mỗi mục, cần ghi thêm các trường sau trong lần cập nhật tiếp theo:
- Người/đơn vị chịu trách nhiệm chuẩn bị phương án.
- Người có thẩm quyền quyết định/phê duyệt.
- Kết quả quyết định và lý do.
- Ngày quyết định và ngày hiệu lực.
- Phạm vi áp dụng: toàn doanh nghiệp, đơn vị, khu vực, loại dịch vụ hoặc loại giao dịch.
- Policy, biểu mẫu, hợp đồng hoặc văn bản làm căn cứ.
- Tài liệu BA cần cập nhật và mã yêu cầu/test bị ảnh hưởng.

## 6. Thứ tự ưu tiên rà soát đề xuất

Thứ tự dưới đây là thứ tự phụ thuộc nghiệp vụ, không phải đánh giá mức độ khẩn cấp của doanh nghiệp:

1. Mô hình hoạt động thực tế, ngành dịch vụ, danh mục dịch vụ, chi nhánh/khu vực và cơ cấu nhân sự.
2. Người đại diện khách hàng, quy trình tiếp nhận, khảo sát, báo giá, hợp đồng và thay đổi phạm vi.
3. Cơ cấu đội, kỹ năng, lịch, ca, giờ công và cách phân bổ chi phí nhân công.
4. Cấu trúc kho, mua hàng, kiểm nhận, cấp phát, hoàn trả và kiểm kê.
5. Điều khoản thu trước/thu sau, tiền mặt theo khu vực/ca, công nợ, tạm ứng, thanh toán và hoàn tiền.
6. Tiêu chí nghiệm thu, bảo hành, khiếu nại, làm lại và xử lý tranh chấp.
7. RACI, quyền phê duyệt, hạn mức, ủy quyền và kiểm soát kiêm nhiệm.
8. Mẫu chứng từ, chữ ký/xác nhận, retention và yêu cầu kế toán/pháp lý.
9. Quy mô người dùng/dữ liệu, hiệu năng, sao lưu, offline, tích hợp và môi trường vận hành.

## 7. Điều kiện trước khi bắt đầu BA-10

Chưa chuyển sang mô hình dữ liệu/thiết kế kỹ thuật cho đến khi:
- Các quyết định ảnh hưởng tới quan hệ dữ liệu và vòng đời giao dịch được xác nhận.
- Quy trình, trạng thái, ngoại lệ và chứng từ cốt lõi được rà soát.
- RACI/Approval Matrix đủ rõ để xác định quyền tạo, sửa, duyệt, thực hiện và đối soát.
- Các yêu cầu FR/NFR trọng yếu có chủ sở hữu và tiêu chí chấp nhận.
- Các điểm pháp lý/kế toán/nhân sự được đánh dấu và xử lý đúng chuyên môn.
- Các mục chưa quyết định được ghi nhận là deferred/out-of-scope có phê duyệt, không âm thầm bỏ qua.

## 8. Tài liệu liên quan

- [README dự án](../README.md)
- [SYSTEM_MAP](../SYSTEM_MAP.md)
- Tài liệu nguồn BA-01 đến BA-09 được liên kết tại từng nhóm ở trên.

## 9. Lịch sử phiên bản

| Phiên bản | Ngày | Nội dung |
|---|---|---|
| 0.2 | 24/12/2026 | Chuẩn hóa sổ quyết định; trích xuất đúng các dòng OPEN từ BA-01 đến BA-09 và giữ nguyên mã nguồn |
| 0.3 | 25/12/2026 | Bổ sung 14 câu hỏi mở từ nghiên cứu RSH-01 về chi phí lao động, phương tiện, PPE, năng lực phục vụ, phân bổ chi phí và chất lượng; tách riêng khỏi 153 mục BA-01 đến BA-09 |\n| 0.4 | 25/12/2026 | Bổ sung 8 câu hỏi mở về bảng giá, cấu trúc phí, chiết khấu B2B, costing, điểm hòa vốn, doanh thu/thu tiền, bảo hành và pilot unit economics |
