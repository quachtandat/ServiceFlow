# 02. Danh mục Actor, Role và Responsibility

- Mã tài liệu: BA-02
- Tên hệ thống: ServiceFlow
- Phiên bản: 0.1
- Trạng thái: Bản nháp đề xuất vai trò, cần doanh nghiệp rà soát
- Ngày lập: 24/12/2026
- Phụ thuộc: BA-01 — Business Scope và Business Context
- Mô hình nền tảng: Doanh nghiệp trực tiếp quản lý đội kỹ thuật viên

## 1. Mục đích

Tài liệu xác định:
- Actor tương tác với ServiceFlow hoặc tham gia quy trình nghiệp vụ.
- Role được gán cho người dùng nội bộ và trách nhiệm của từng role.
- Phạm vi dữ liệu và quyền thao tác ở mức nghiệp vụ.
- Nguyên tắc phân tách nhiệm vụ và các điểm cần phê duyệt.
- Các actor mở rộng không thuộc mô hình vận hành cốt lõi.

Đây là mô hình vai trò nghiệp vụ ở mức khung. Chưa phải ma trận quyền kỹ thuật chi tiết, chưa xác định hạn mức phê duyệt và không khẳng định một chức danh tương ứng duy nhất với một nhân viên.

## 2. Khái niệm

| Thuật ngữ | Định nghĩa trong ServiceFlow |
|---|---|
| Actor | Cá nhân, tổ chức hoặc hệ thống bên ngoài có tương tác với ServiceFlow hoặc tham gia một quy trình. |
| User | Tài khoản được cấp để một người truy cập hệ thống. |
| Role | Tập hợp quyền và trách nhiệm nghiệp vụ được gán cho user. |
| Responsibility | Công việc hoặc kết quả mà một role phải thực hiện/chịu trách nhiệm. |
| Data Scope | Phạm vi bản ghi mà role được phép xem hoặc thao tác, ví dụ bản thân, Work Order được giao, đội, khu vực hoặc toàn doanh nghiệp. |
| Approver | Người có thẩm quyền phê duyệt một giao dịch hoặc quyết định theo chính sách doanh nghiệp. |
| Separation of Duties (SoD) | Phân tách các bước nhạy cảm để một người không tự tạo, tự duyệt và tự xác nhận toàn bộ một giao dịch có rủi ro. |

Một người có thể được gán nhiều role nếu quy mô doanh nghiệp yêu cầu. Việc kiêm nhiệm không được làm mất các kiểm soát bắt buộc; các giao dịch rủi ro cao phải có người kiểm tra/phê duyệt độc lập phù hợp.

## 3. Actor bên trong và bên ngoài

### 3.1. Actor nội bộ — mô hình cốt lõi

| Mã Actor | Actor | Mô tả | Tương tác chính |
|---|---|---|---|
| ACT-INT-01 | Ban giám đốc / Chủ doanh nghiệp | Định hướng, chịu trách nhiệm quản trị và phê duyệt theo thẩm quyền | Báo cáo, chính sách, ngoại lệ, quyết định quản trị |
| ACT-INT-02 | Quản lý vận hành | Chịu trách nhiệm vận hành dịch vụ và phối hợp các bộ phận | Tiếp nhận, điều phối, tiến độ, chất lượng, xử lý ngoại lệ |
| ACT-INT-03 | Nhân viên tiếp nhận / chăm sóc khách hàng | Tiếp nhận yêu cầu và cập nhật thông tin khách | Khách hàng, yêu cầu, lịch hẹn, phản hồi |
| ACT-INT-04 | Nhân viên khảo sát / báo giá | Khảo sát, xác định phạm vi và lập báo giá | Khảo sát, báo giá, phát sinh |
| ACT-INT-05 | Điều phối viên | Lập lịch và phân công nhân lực | Work Order, lịch, đội, kỹ thuật viên |
| ACT-INT-06 | Trưởng đội kỹ thuật | Giám sát công việc của đội và xác nhận nghiệp vụ tại hiện trường | Phân công trong đội, tiến độ, thời gian, vật tư, chất lượng |
| ACT-INT-07 | Kỹ thuật viên | Trực tiếp thực hiện công việc tại hiện trường | Work Order được giao, thời gian, vật tư, kết quả, bằng chứng |
| ACT-INT-08 | Nhân viên kho | Quản lý nhập, xuất, điều chuyển, cấp phát và hoàn trả | Tồn kho, phiếu kho, kiểm kê |
| ACT-INT-09 | Nhân viên mua hàng | Tiếp nhận nhu cầu mua và làm việc với nhà cung cấp | Yêu cầu mua, báo giá NCC, đơn mua |
| ACT-INT-10 | Kế toán / Tài chính | Kiểm tra chứng từ, công nợ, chi phí và quyết toán | Thu chi, công nợ, tạm ứng, chi phí, đối soát |
| ACT-INT-11 | Thủ quỹ / Người quản lý tiền | Quản lý tiền mặt, bàn giao và đối soát tiền | Phiếu thu/chi, bàn giao tiền, quỹ |
| ACT-INT-12 | Phụ trách chất lượng / Bảo hành | Tiếp nhận và điều phối xử lý khiếu nại, bảo hành, làm lại | Hồ sơ bảo hành, khiếu nại, kiểm tra chất lượng |
| ACT-INT-13 | Quản trị hệ thống | Quản lý tài khoản, cấu hình và vận hành kỹ thuật | User, role, cấu hình, nhật ký hệ thống |

### 3.2. Actor bên ngoài

| Mã Actor | Actor | Vai trò trong mô hình | Phạm vi |
|---|---|---|---|
| ACT-EXT-01 | Khách hàng | Yêu cầu dịch vụ, xác nhận báo giá/hợp đồng, nghiệm thu và thanh toán | Cốt lõi |
| ACT-EXT-02 | Người đại diện / Người liên hệ của khách | Đại diện khách trao đổi, xác nhận theo phạm vi được khách ủy quyền | Cốt lõi |
| ACT-EXT-03 | Nhà cung cấp | Báo giá, giao hàng, xuất chứng từ và nhận thanh toán | Cốt lõi |
| ACT-EXT-04 | Đối tác giới thiệu khách | Giới thiệu khách và có thể nhận hoa hồng theo thỏa thuận | Mở rộng |
| ACT-EXT-05 | Nhà thầu phụ / Đội kỹ thuật thuê ngoài | Thực hiện phần việc được doanh nghiệp giao theo hợp đồng | Mở rộng |
| ACT-EXT-06 | Ngân hàng / Đơn vị thanh toán | Cung cấp trạng thái giao dịch hoặc đối soát nếu tích hợp | Tích hợp tùy chọn |
| ACT-EXT-07 | Phần mềm kế toán / Hóa đơn điện tử | Trao đổi dữ liệu kế toán hoặc hóa đơn nếu được lựa chọn tích hợp | Tích hợp tùy chọn |

Khách hàng, nhà cung cấp và các đối tác không mặc nhiên được cấp tài khoản truy cập ServiceFlow. Nếu triển khai cổng khách hàng hoặc cổng nhà cung cấp, phải có đặc tả xác thực, phạm vi dữ liệu và bảo mật riêng.

## 4. Danh mục Role nội bộ

Role là nhóm quyền nghiệp vụ, không nhất thiết trùng với tên chức danh trong sơ đồ tổ chức.

| Mã Role | Tên Role | Mục tiêu | Actor tham chiếu |
|---|---|---|---|
| ROLE-OWNER | Chủ doanh nghiệp / Giám đốc | Quản trị toàn doanh nghiệp và phê duyệt các quyết định thuộc thẩm quyền | ACT-INT-01 |
| ROLE-OPS-MGR | Quản lý vận hành | Quản lý hoạt động dịch vụ, nguồn lực và xử lý ngoại lệ vận hành | ACT-INT-02 |
| ROLE-CRM | Tiếp nhận / Chăm sóc khách hàng | Quản lý thông tin khách và yêu cầu dịch vụ | ACT-INT-03 |
| ROLE-SURVEY | Khảo sát / Báo giá | Ghi nhận khảo sát, lập và cập nhật báo giá | ACT-INT-04 |
| ROLE-DISPATCH | Điều phối | Lập lịch, phân công và theo dõi Work Order | ACT-INT-05 |
| ROLE-TEAM-LEAD | Trưởng đội kỹ thuật | Giám sát thực hiện và xác nhận thông tin cấp đội | ACT-INT-06 |
| ROLE-TECH | Kỹ thuật viên | Thực hiện công việc được giao và ghi nhận kết quả | ACT-INT-07 |
| ROLE-WH | Nhân viên kho | Thực hiện nghiệp vụ kho và đối soát vật tư | ACT-INT-08 |
| ROLE-PROC | Mua hàng | Thực hiện quy trình tìm nguồn và mua hàng | ACT-INT-09 |
| ROLE-ACCOUNTANT | Kế toán / Tài chính | Kiểm tra, ghi nhận và đối soát nghiệp vụ tài chính | ACT-INT-10 |
| ROLE-CASHIER | Thủ quỹ | Quản lý quỹ và bàn giao tiền | ACT-INT-11 |
| ROLE-QA-WARRANTY | Chất lượng / Bảo hành | Theo dõi chất lượng và xử lý sau dịch vụ | ACT-INT-12 |
| ROLE-SYSADMIN | Quản trị hệ thống | Quản trị tài khoản, cấu hình và hỗ trợ kỹ thuật | ACT-INT-13 |

## 5. Trách nhiệm và quyền nghiệp vụ theo Role

### 5.1. ROLE-OWNER — Chủ doanh nghiệp / Giám đốc

**Trách nhiệm**
- Xác lập chính sách kinh doanh và nguyên tắc vận hành.
- Phê duyệt các quyết định vượt thẩm quyền của cấp quản lý khác.
- Theo dõi hiệu quả kinh doanh, tài chính, chất lượng và rủi ro.
- Chỉ định người có thẩm quyền và phạm vi phê duyệt.

**Quyền nghiệp vụ đề xuất**
- Xem báo cáo tổng hợp toàn doanh nghiệp.
- Xem các hồ sơ và chỉ số quản trị thuộc thẩm quyền.
- Phê duyệt giao dịch/ngoại lệ theo Approval Matrix được ban hành.
- Không mặc định có quyền chỉnh sửa dữ liệu giao dịch đã chốt; mọi điều chỉnh phải có dấu vết.

### 5.2. ROLE-OPS-MGR — Quản lý vận hành

**Trách nhiệm**
- Theo dõi yêu cầu dịch vụ và toàn bộ Work Order.
- Điều phối liên bộ phận và xử lý xung đột nguồn lực.
- Kiểm soát tiến độ, chất lượng, phát sinh và sự cố vận hành.
- Đề xuất hoặc phê duyệt trong phạm vi được ủy quyền.
- Theo dõi KPI vận hành và nguyên nhân chậm/trễ.

**Quyền nghiệp vụ đề xuất**
- Xem dữ liệu vận hành trong khu vực/đơn vị được giao.
- Phân công hoặc điều chỉnh điều phối theo chính sách.
- Yêu cầu khảo sát lại, bổ sung thông tin hoặc tạm dừng công việc.
- Chuyển cấp các trường hợp vượt quyền.

### 5.3. ROLE-CRM — Tiếp nhận / Chăm sóc khách hàng

**Trách nhiệm**
- Tạo và cập nhật hồ sơ khách hàng, người liên hệ, địa điểm và thiết bị.
- Tiếp nhận yêu cầu, ghi nhận nội dung và mức độ ưu tiên ban đầu.
- Lên lịch liên hệ/khảo sát theo quyền.
- Theo dõi phản hồi và cập nhật trao đổi với khách.

**Quyền nghiệp vụ đề xuất**
- Tạo yêu cầu dịch vụ và cập nhật hồ sơ chưa khóa.
- Xem lịch sử tương tác cần thiết để phục vụ khách.
- Không tự phê duyệt giảm giá, miễn phí, hoàn tiền hoặc thay đổi điều khoản hợp đồng.
- Không tự xác nhận nghiệm thu thay khách hàng.

### 5.4. ROLE-SURVEY — Khảo sát / Báo giá

**Trách nhiệm**
- Ghi nhận hiện trạng, phạm vi, khối lượng và điều kiện thi công.
- Ghi nhận rủi ro an toàn và yêu cầu chuyên môn.
- Lập báo giá, giải thích hạng mục và đề xuất phương án.
- Lập phiên bản báo giá mới khi có thay đổi.

**Quyền nghiệp vụ đề xuất**
- Tạo/cập nhật kết quả khảo sát và dự thảo báo giá.
- Gửi báo giá theo quy trình được phân quyền.
- Không tự chấp thuận thay khách hàng.
- Không tự duyệt giảm giá hoặc thay đổi chính sách giá nếu không có quyền riêng.

### 5.5. ROLE-DISPATCH — Điều phối

**Trách nhiệm**
- Lập kế hoạch lịch và phân công kỹ thuật viên/đội.
- Kiểm tra kỹ năng, phạm vi công việc, ca làm và khả năng sẵn sàng.
- Theo dõi tiến độ, thay đổi lịch và lý do điều chỉnh.
- Phối hợp vật tư, khách hàng và trưởng đội.

**Quyền nghiệp vụ đề xuất**
- Xem lịch và năng lực nguồn lực trong phạm vi quản lý.
- Phân công, thay đổi lịch theo quyền.
- Không tự xác nhận công việc đã hoàn thành nếu không có bằng chứng/xác nhận phù hợp.
- Không tự sửa giờ công của nhân viên sau khi đã xác nhận mà không có lịch sử và lý do.

### 5.6. ROLE-TEAM-LEAD — Trưởng đội kỹ thuật

**Trách nhiệm**
- Phân bổ nhiệm vụ trong đội theo lệnh đã được điều phối.
- Kiểm tra điều kiện thực hiện và an toàn tại hiện trường.
- Theo dõi tiến độ, chất lượng và hỗ trợ kỹ thuật viên.
- Kiểm tra ghi nhận thời gian, vật tư, phát sinh và kết quả công việc của đội.
- Báo cáo sự cố và đề xuất xử lý.

**Quyền nghiệp vụ đề xuất**
- Xem Work Order và dữ liệu nhân sự thuộc đội.
- Xác nhận bước kiểm tra nội bộ cấp đội.
- Ghi nhận/đề xuất thay đổi nguồn lực và vật tư.
- Không tự duyệt chi phí, mua hàng hoặc điều chỉnh tồn kho ngoài thẩm quyền.
- Không thay khách hàng ký/xác nhận nghiệm thu.

### 5.7. ROLE-TECH — Kỹ thuật viên

**Trách nhiệm**
- Tiếp nhận và thực hiện Work Order được giao.
- Ghi nhận thời gian bắt đầu/kết thúc và thời gian thực tế.
- Ghi nhận vật tư nhận, sử dụng, còn dư, hoàn trả hoặc hỏng.
- Cập nhật kết quả, hình ảnh/bằng chứng và vấn đề phát sinh.
- Báo cáo điều kiện không an toàn, thiếu vật tư hoặc phạm vi ngoài báo giá.
- Bàn giao tiền thu tại nhà theo quy định khu vực/ca.

**Quyền nghiệp vụ đề xuất**
- Chỉ xem Work Order được giao và dữ liệu cần thiết để thực hiện.
- Ghi nhận thời gian, vật tư và kết quả của bản thân.
- Đề xuất phát sinh; không tự thực hiện phần phát sinh cần khách chấp thuận trước.
- Không tự sửa báo giá, công nợ, số dư kho hoặc bảng lương.
- Không tự xác nhận đã bàn giao tiền nếu chưa có bước nhận/đối soát tương ứng.

### 5.8. ROLE-WH — Nhân viên kho

**Trách nhiệm**
- Quản lý nhập, xuất, điều chuyển và tồn kho.
- Kiểm tra số lượng, tình trạng khi nhận và xuất vật tư.
- Ghi nhận người nhận, Work Order và chứng từ liên quan.
- Tiếp nhận vật tư hoàn trả và tổ chức kiểm kê.
- Báo cáo chênh lệch, hư hỏng và hàng không đủ điều kiện sử dụng.

**Quyền nghiệp vụ đề xuất**
- Tạo và thực hiện chứng từ kho trong phạm vi được giao.
- Xem tồn kho theo kho được phân công.
- Không tự duyệt yêu cầu điều chỉnh tồn do chính mình tạo.
- Không được coi toàn bộ vật tư đã xuất là vật tư đã tiêu hao.

### 5.9. ROLE-PROC — Mua hàng

**Trách nhiệm**
- Tiếp nhận yêu cầu mua đã được đề xuất.
- Thu thập báo giá và thông tin nhà cung cấp.
- Lập bảng so sánh và đề xuất lựa chọn.
- Lập đơn mua theo phê duyệt.
- Theo dõi giao hàng và phối hợp kho/kế toán.

**Quyền nghiệp vụ đề xuất**
- Tạo yêu cầu báo giá, hồ sơ so sánh và dự thảo đơn mua.
- Theo dõi đơn mua và nhà cung cấp.
- Không tự phê duyệt đơn mua do chính mình lập nếu giao dịch yêu cầu phê duyệt độc lập.
- Không tự xác nhận độc lập số lượng/chất lượng hàng đã nhận.

### 5.10. ROLE-ACCOUNTANT — Kế toán / Tài chính

**Trách nhiệm**
- Kiểm tra tính đầy đủ và hợp lệ của hồ sơ tài chính.
- Theo dõi khoản phải thu, phải trả, thu trước và công nợ.
- Kiểm tra tạm ứng, hoàn ứng, chi phí và thanh toán nhà cung cấp.
- Đối soát tiền thu, tiền bàn giao và giao dịch ngân hàng.
- Tập hợp chi phí và phối hợp xác định giá vốn.
- Cung cấp báo cáo tài chính quản trị theo phạm vi được giao.

**Quyền nghiệp vụ đề xuất**
- Xem và kiểm tra chứng từ tài chính.
- Ghi nhận nghiệp vụ tài chính theo phân quyền.
- Đề xuất thanh toán/hoàn tiền; phê duyệt chỉ khi được ủy quyền và có kiểm soát độc lập.
- Không tự xác nhận giao dịch ngân hàng chỉ dựa trên thông tin do người thu cung cấp.
- Không tự thay đổi dữ liệu chấm công gốc.

### 5.11. ROLE-CASHIER — Thủ quỹ

**Trách nhiệm**
- Quản lý tiền mặt và số dư quỹ được giao.
- Ghi nhận thu/chi có chứng từ.
- Nhận bàn giao tiền từ nhân viên/kỹ thuật viên.
- Đối chiếu tiền thực tế với chứng từ và báo cáo chênh lệch.

**Quyền nghiệp vụ đề xuất**
- Ghi nhận thu/chi trong phạm vi quỹ.
- Xác nhận đã nhận tiền thực tế.
- Không tự duyệt khoản chi do mình đề xuất nếu cần phê duyệt độc lập.
- Không tự đóng chênh lệch chưa được xác minh.

### 5.12. ROLE-QA-WARRANTY — Chất lượng / Bảo hành

**Trách nhiệm**
- Tiếp nhận và phân loại khiếu nại/bảo hành.
- Kiểm tra điều kiện bảo hành và lịch sử dịch vụ.
- Điều phối kiểm tra, sửa chữa lại hoặc biện pháp khắc phục.
- Theo dõi nguyên nhân, chi phí và kết quả xử lý.
- Đóng hồ sơ khi có đủ bằng chứng và xác nhận theo quy trình.

**Quyền nghiệp vụ đề xuất**
- Xem lịch sử Work Order, nghiệm thu và bảo hành liên quan.
- Tạo hồ sơ khiếu nại/bảo hành và đề xuất phương án.
- Không tự kết luận lỗi thuộc trách nhiệm nhân viên hoặc tự phê duyệt hoàn tiền/giảm giá ngoài thẩm quyền.

### 5.13. ROLE-SYSADMIN — Quản trị hệ thống

**Trách nhiệm**
- Tạo, khóa, mở khóa và quản lý vòng đời tài khoản.
- Cấu hình role, quyền và tham số hệ thống theo phê duyệt.
- Theo dõi nhật ký kỹ thuật, sao lưu và tính sẵn sàng.
- Hỗ trợ người dùng và xử lý sự cố kỹ thuật.

**Quyền nghiệp vụ đề xuất**
- Quản lý cấu hình kỹ thuật và tài khoản.
- Không mặc định được quyền phê duyệt giao dịch kinh doanh.
- Không tự sửa/xóa dữ liệu nghiệp vụ để che giấu lỗi.
- Truy cập dữ liệu nhạy cảm phải có lý do, phạm vi và nhật ký; quyền hỗ trợ khẩn cấp cần được kiểm soát.

## 6. Ma trận trách nhiệm theo phân hệ

Ký hiệu:
- **Thực hiện**: trực tiếp thao tác nghiệp vụ.
- **Chịu trách nhiệm**: chịu trách nhiệm đầu ra/quy trình ở mức quản lý.
- **Kiểm tra**: kiểm tra tính đầy đủ, hợp lệ hoặc kết quả.
- **Phê duyệt**: chỉ thực hiện khi được ủy quyền theo Approval Matrix.
- **Phối hợp**: cung cấp thông tin hoặc hỗ trợ.
- **—**: không phải trách nhiệm thông thường của role.

| Phân hệ / Hoạt động | Owner | Ops Mgr | CRM | Survey | Dispatch | Team Lead | Tech | WH | Proc | Accountant | Cashier | QA |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Chính sách và mục tiêu | Chịu trách nhiệm | Phối hợp | — | — | — | — | — | — | — | Phối hợp | — | Phối hợp |
| Hồ sơ khách/yêu cầu | Giám sát | Chịu trách nhiệm | Thực hiện | Phối hợp | Phối hợp | — | — | — | — | — | — | Phối hợp |
| Khảo sát/báo giá | Phê duyệt theo quyền | Kiểm tra | Phối hợp | Thực hiện | — | Phối hợp | Phối hợp | — | Phối hợp | Phối hợp | — | — |
| Lập Work Order | Giám sát | Chịu trách nhiệm | Phối hợp | Phối hợp | Thực hiện | Phối hợp | — | Phối hợp | — | — | — | — |
| Phân công/lịch | Giám sát | Chịu trách nhiệm | — | — | Thực hiện | Phối hợp | Phối hợp | — | — | — | — | — |
| Thực hiện dịch vụ | Giám sát | Chịu trách nhiệm | — | Phối hợp | Phối hợp | Kiểm tra cấp đội | Thực hiện | Phối hợp | — | — | — | Kiểm tra khi cần |
| Ghi nhận giờ công | Giám sát | Chịu trách nhiệm | — | — | Phối hợp | Kiểm tra | Thực hiện | — | — | Kiểm tra dữ liệu tính chi phí | — | — |
| Cấp phát/hoàn trả | Giám sát | Phối hợp | — | — | Phối hợp | Kiểm tra | Nhận/hoàn | Thực hiện | — | Kiểm tra chi phí | — | — |
| Mua hàng | Phê duyệt theo quyền | Chịu trách nhiệm/đề xuất | — | Phối hợp | Phối hợp | Đề xuất nhu cầu | Đề xuất nhu cầu | Kiểm tra tồn | Thực hiện | Kiểm tra chứng từ | — | — |
| Thu tiền mặt | Giám sát | Chịu trách nhiệm | — | — | — | Bàn giao nếu được giao | Thu/bàn giao theo policy | — | — | Đối soát | Nhận và đối chiếu | — |
| Công nợ/thanh toán | Phê duyệt theo quyền | Phối hợp | — | — | — | — | — | — | Phối hợp | Thực hiện/kiểm tra | Thực hiện chi tiền nếu được giao | — |
| Nghiệm thu | Giám sát | Chịu trách nhiệm | Phối hợp | — | Phối hợp | Kiểm tra nội bộ | Báo cáo hoàn thành | — | — | Phối hợp | — | Kiểm tra khi cần |
| Bảo hành/khiếu nại | Giám sát | Chịu trách nhiệm | Tiếp nhận | Phối hợp | Điều phối | Phối hợp | Thực hiện xử lý | Phối hợp | Phối hợp | Kiểm tra chi phí | Hoàn tiền theo lệnh duyệt | Thực hiện |
| Báo cáo quản trị | Chịu trách nhiệm | Chịu trách nhiệm vận hành | Phối hợp | Phối hợp | Phối hợp | Phối hợp | Cung cấp dữ liệu | Phối hợp | Phối hợp | Phối hợp | Phối hợp | Phối hợp |

Ma trận trên là phân công đề xuất ở mức nghiệp vụ, không thay thế RACI chính thức. Vai trò chịu trách nhiệm cuối cùng và quyền phê duyệt sẽ được chốt ở tài liệu RACI/Approval Matrix.

## 7. Phạm vi dữ liệu đề xuất

Phân quyền phải kết hợp Role-Based Access Control (RBAC) với phạm vi dữ liệu (Data Scope). Có role không đồng nghĩa được xem toàn bộ dữ liệu.

| Mức phạm vi | Ý nghĩa | Ví dụ áp dụng |
|---|---|---|
| DATA-SELF | Dữ liệu của chính người dùng | Giờ công cá nhân, nhiệm vụ cá nhân |
| DATA-ASSIGNED | Bản ghi được giao hoặc có tham gia | Work Order được phân công |
| DATA-TEAM | Dữ liệu đội được quản lý | Lịch, tiến độ, giờ công của đội |
| DATA-UNIT | Dữ liệu đơn vị/bộ phận | Yêu cầu thuộc bộ phận |
| DATA-REGION | Dữ liệu khu vực/chi nhánh | Kho và Work Order trong khu vực |
| DATA-ALL | Toàn doanh nghiệp | Báo cáo quản trị và dữ liệu theo thẩm quyền |

Nguyên tắc mặc định đề xuất:
- Kỹ thuật viên: DATA-SELF và DATA-ASSIGNED.
- Trưởng đội: DATA-TEAM.
- Điều phối: dữ liệu lịch và Work Order thuộc phạm vi được giao.
- Nhân viên kho: dữ liệu kho được phân công.
- Mua hàng: yêu cầu mua/đơn mua thuộc phạm vi được giao.
- Kế toán: dữ liệu tài chính theo đơn vị và nhiệm vụ được phân công.
- Quản lý vận hành: DATA-UNIT hoặc DATA-REGION tùy cơ cấu thực tế.
- Chủ doanh nghiệp: DATA-ALL theo thẩm quyền quản trị.
- Quản trị hệ thống: quyền kỹ thuật; không mặc định quyền nghiệp vụ toàn diện.

Cơ cấu chi nhánh, khu vực, kho và đơn vị chưa được xác nhận. Vì vậy, các mức phạm vi là mô hình khái niệm, chưa phải cấu hình quyền thực tế.

## 8. Nguyên tắc phân tách nhiệm vụ (SoD)

Các cặp nhiệm vụ dưới đây cần được tách biệt hoặc có bước kiểm tra độc lập:

| Mã SoD | Không nên để cùng một người tự thực hiện toàn bộ | Kiểm soát đề xuất |
|---|---|---|
| SOD-001 | Tạo yêu cầu mua và phê duyệt chính yêu cầu đó | Người có thẩm quyền khác phê duyệt |
| SOD-002 | Lập đơn mua và xác nhận độc lập hàng đã nhận | Kho/người nhận hàng xác nhận |
| SOD-003 | Tạo phiếu điều chỉnh kho và tự duyệt điều chỉnh | Người kiểm tra/duyệt độc lập |
| SOD-004 | Thu tiền và tự đối soát khoản tiền đã thu | Thủ quỹ/kế toán đối chiếu độc lập |
| SOD-005 | Đề xuất hoàn tiền và tự phê duyệt hoàn tiền | Người có thẩm quyền phê duyệt |
| SOD-006 | Tạo bảng lương và tự phê duyệt bảng lương | Quản lý/kế toán có thẩm quyền kiểm tra |
| SOD-007 | Ghi nhận chấm công và tự duyệt điều chỉnh chấm công | Trưởng bộ phận/quản lý xác nhận |
| SOD-008 | Tạo giao dịch tài chính và tự xóa/sửa dấu vết giao dịch | Không cho xóa cứng; điều chỉnh có phê duyệt và audit log |
| SOD-009 | Quản trị hệ thống và tự thay đổi dữ liệu nghiệp vụ để bỏ qua quy trình | Quyền kỹ thuật tách khỏi quyền phê duyệt nghiệp vụ |

Nếu doanh nghiệp nhỏ không đủ nhân sự để tách vai trò, cần áp dụng kiểm soát bù như rà soát độc lập định kỳ, báo cáo ngoại lệ, xác nhận của cấp quản lý và lưu nhật ký.

## 9. Quyền của khách hàng và người đại diện

Khách hàng hoặc người đại diện hợp lệ có thể:
- Cung cấp thông tin và yêu cầu dịch vụ.
- Nhận và xác nhận báo giá/hợp đồng theo thẩm quyền.
- Đồng ý hoặc từ chối phí kiểm tra/phát sinh sau khi được thông báo.
- Xác nhận nghiệm thu hoặc ghi nhận ý kiến chưa đồng thuận.
- Thanh toán và yêu cầu chứng từ theo quy định.
- Gửi phản ánh, khiếu nại hoặc yêu cầu bảo hành.

Không mặc định khách hàng có tài khoản trong hệ thống. Nếu có cổng khách hàng, chỉ cho phép truy cập hồ sơ của chính khách hàng và các địa điểm/hợp đồng được ủy quyền.

## 10. Actor mở rộng: đối tác và nhà thầu phụ

Các role sau không thuộc phạm vi cốt lõi của phiên bản nghiệp vụ đầu tiên:

- Đối tác giới thiệu: chỉ xem/được ghi nhận khách do mình giới thiệu nếu có chính sách; không xem dữ liệu khách khác.
- Nhà thầu phụ: chỉ nhận thông tin Work Order/phạm vi được giao; không có quyền quản lý nhân viên nội bộ hoặc kho doanh nghiệp ngoài thỏa thuận.
- Đội thuê ngoài: cần có quy trình riêng về nghiệm thu, chi phí, trách nhiệm, bảo hành và chứng từ.
- Hoa hồng đối tác và khoản thanh toán nhà thầu phụ phải tách khỏi lương nhân viên nội bộ.

Khi mở rộng phải tạo role, data scope, quy trình, quy tắc tính tiền và kiểm soát riêng.

## 11. Nguyên tắc cấp và thu hồi quyền

1. Mỗi user phải gắn với một danh tính cá nhân; không dùng chung tài khoản cho nhiều nhân viên.
2. Role được cấp theo nhiệm vụ được giao và phải có người có thẩm quyền chấp thuận.
3. Quyền dữ liệu phải giới hạn ở mức tối thiểu cần thiết.
4. Thay đổi vị trí, đội, khu vực hoặc nghỉ việc phải kích hoạt rà soát/thu hồi quyền.
5. Tài khoản bị khóa không được tiếp tục thực hiện giao dịch.
6. Quyền quản trị và quyền phê duyệt kinh doanh phải được tách biệt.
7. Thao tác nhạy cảm cần ghi nhật ký người thực hiện, thời điểm, đối tượng, hành động, dữ liệu trước/sau và lý do.
8. Không dùng quyền quản trị để bỏ qua phê duyệt nghiệp vụ.
9. Tài khoản tích hợp hệ thống phải có danh tính và quyền riêng, không dùng tài khoản nhân viên.

## 12. Nội dung chưa xác nhận

| Mã | Nội dung cần xác nhận | Tác động |
|---|---|---|
| OPEN-ROLE-001 | Sơ đồ tổ chức thực tế và chức danh hiện có | Gán Actor/Role |
| OPEN-ROLE-002 | Một nhân viên có thể kiêm nhiệm những role nào | SoD và kiểm soát bù |
| OPEN-ROLE-003 | Có bao nhiêu chi nhánh/khu vực/đội | Data Scope |
| OPEN-ROLE-004 | Ai được duyệt báo giá, giảm giá và phát sinh | Quy trình SRV |
| OPEN-ROLE-005 | Ai được duyệt mua hàng, thanh toán và hoàn tiền | Approval Matrix |
| OPEN-ROLE-006 | Ai xác nhận giờ công, tăng ca và bảng lương | HR/LAB/FIN |
| OPEN-ROLE-007 | Ai được giữ tiền mặt và giới hạn theo ca/khu vực | FIN và kiểm soát |
| OPEN-ROLE-008 | Có cổng khách hàng hoặc cổng nhà cung cấp không | Actor ngoài và xác thực |
| OPEN-ROLE-009 | Có sử dụng nhà thầu phụ/đội thuê ngoài ở giai đoạn đầu không | Phạm vi mở rộng |
| OPEN-ROLE-010 | Có cần tách kế toán công nợ, kế toán kho, thủ quỹ thành các role riêng không | SoD và phân quyền |
| OPEN-ROLE-011 | Ai có quyền xác nhận nghiệm thu nội bộ và xử lý nghiệm thu có tranh chấp | WO/WAR |
| OPEN-ROLE-012 | Cơ chế ủy quyền khi người phê duyệt vắng mặt | Approval Matrix |

## 13. Tiêu chí rà soát và chấp nhận

Tài liệu được xem là baseline sau khi:
- Actor nội bộ và bên ngoài được rà soát với mô hình tổ chức thực tế.
- Từng Role có mục tiêu, trách nhiệm và ranh giới quyền rõ ràng.
- Phạm vi dữ liệu được xác định theo tổ chức thực tế.
- Các trường hợp kiêm nhiệm và kiểm soát bù được thống nhất.
- Các điểm SoD trọng yếu được chấp nhận.
- Người có thẩm quyền phê duyệt danh mục role và nguyên tắc cấp quyền.

## 14. Tài liệu liên quan

- [BA-01 — Business Scope và Business Context](01-business-scope-context.md)
- [README dự án](../README.md)
- [SYSTEM_MAP](../SYSTEM_MAP.md)

## 15. Lịch sử phiên bản

| Phiên bản | Ngày | Nội dung |
|---|---|---|
| 0.1 | 24/12/2026 | Khởi tạo danh mục Actor, Role, Responsibility, Data Scope và nguyên tắc SoD |
