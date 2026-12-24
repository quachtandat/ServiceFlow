# 08. Functional Requirements và Non-functional Requirements

- Mã tài liệu: BA-08
- Tên hệ thống: ServiceFlow
- Phiên bản: 0.1
- Trạng thái: Bản nháp yêu cầu hệ thống; cần chủ sở hữu nghiệp vụ rà soát
- Ngày lập: 24/12/2026
- Phụ thuộc: BA-01 đến BA-07
- Mô hình vận hành: Doanh nghiệp trực tiếp quản lý đội kỹ thuật viên

## 1. Mục đích

BA-08 chuyển phạm vi, Actor/Role, quy trình, quy tắc, ngoại lệ, chứng từ và ma trận trách nhiệm thành yêu cầu hệ thống có thể phân tích, thiết kế và kiểm thử.

Tài liệu gồm:
- Functional Requirements (FR): hệ thống phải cung cấp chức năng và hành vi nghiệp vụ nào.
- Non-functional Requirements (NFR): yêu cầu về bảo mật, hiệu năng, khả dụng, độ tin cậy, dữ liệu, khả năng sử dụng, vận hành và tích hợp.
- Điều kiện chấp nhận ở mức nghiệp vụ.
- Mức ưu tiên, trạng thái xác nhận, nguồn tham chiếu và các phụ thuộc.
- Danh sách câu hỏi cần doanh nghiệp quyết định trước khi baseline.

BA-08 chưa phải thiết kế UI, API, database, kiến trúc triển khai hay kế hoạch sprint. Không suy ra công nghệ cụ thể từ yêu cầu nghiệp vụ.

## 2. Quy ước

### 2.1. Mức ưu tiên

| Mã | Ý nghĩa |
|---|---|
| MUST | Cần có trong phạm vi cốt lõi để bảo đảm luồng nghiệp vụ chính |
| SHOULD | Quan trọng nhưng có thể triển khai sau khi chức năng cốt lõi ổn định |
| COULD | Có giá trị bổ sung, phụ thuộc phạm vi và nguồn lực |
| TBD | Chưa thể xếp ưu tiên khi chưa có quyết định/phân tích thêm |

Mức ưu tiên là đề xuất ban đầu, cần chủ sở hữu nghiệp vụ xác nhận.

### 2.2. Trạng thái yêu cầu

| Mã | Ý nghĩa |
|---|---|
| PROPOSED | Yêu cầu đề xuất từ tài liệu BA, cần rà soát |
| CONFIRMED | Đã có quyết định nghiệp vụ rõ trong phạm vi dự án |
| PENDING | Chờ doanh nghiệp xác nhận policy/giá trị/phạm vi |
| LEGAL-REVIEW | Cần rà soát pháp lý/kế toán/nhân sự/bảo vệ dữ liệu |

Yêu cầu PROPOSED/PENDING không được biến thành validation hoặc hành vi bắt buộc trước khi được duyệt.

### 2.3. Quy ước điều kiện chấp nhận

Điều kiện chấp nhận mô tả kết quả cần quan sát được ở mức nghiệp vụ. Khi thiết kế test case, BA-09 phải chuyển từng điều kiện thành tiền điều kiện, dữ liệu thử, bước thực hiện và kết quả mong đợi.

## 3. Functional Requirements

### 3.1. CRM — Khách hàng và tiếp nhận dịch vụ

| Mã | Yêu cầu chức năng | Ưu tiên | Trạng thái | Nguồn | Điều kiện chấp nhận |
|---|---|---|---|---|---|
| FR-001 | Hệ thống cho phép người có quyền tạo, xem và cập nhật hồ sơ khách hàng. | MUST | PROPOSED | BA-01, BA-02, BR-001 | Hồ sơ có mã định danh; lịch sử thay đổi được lưu; người không có quyền không thể sửa. |
| FR-002 | Hệ thống hỗ trợ nhiều người liên hệ cho một khách hàng và ghi nhận phạm vi đại diện. | MUST | PROPOSED | BR-001, BR-006, DOC-002 | Có thể liên kết nhiều người liên hệ; không mặc định mọi người liên hệ có quyền chấp thuận giao dịch. |
| FR-003 | Hệ thống hỗ trợ nhiều địa điểm dịch vụ thuộc một khách hàng. | MUST | PROPOSED | BR-002, DOC-003 | Work Order tham chiếu địa điểm cụ thể; địa chỉ không bị lấy nhầm từ hồ sơ khách hàng khác. |
| FR-004 | Hệ thống quản lý hồ sơ thiết bị theo địa điểm khi loại dịch vụ cần thiết bị. | SHOULD | PROPOSED | BR-003, DOC-004 | Thiết bị liên kết đúng địa điểm và có thể truy xuất lịch sử dịch vụ. |
| FR-005 | Hệ thống cho phép tìm kiếm và cảnh báo hồ sơ khách hàng có khả năng trùng. | SHOULD | PROPOSED | BR-004 | Kết quả trùng được gợi ý để người có quyền kiểm tra; hệ thống không tự gộp hồ sơ chỉ vì tên giống nhau. |
| FR-006 | Hệ thống cho phép tạo phiếu tiếp nhận yêu cầu dịch vụ. | MUST | PROPOSED | BP-01, BR-005, DOC-005 | Phiếu có khách/người liên hệ, mô tả yêu cầu và địa điểm hoặc thông tin liên hệ cần thiết; thiếu dữ liệu được đánh dấu chờ bổ sung. |
| FR-007 | Hệ thống lưu lịch sử trao đổi, yêu cầu thay đổi và tệp liên quan. | SHOULD | PROPOSED | BR-007, DOC-006 | Tra cứu được nội dung, thời điểm, người ghi nhận và đối tượng liên quan. |
| FR-008 | Hệ thống hỗ trợ trạng thái xử lý yêu cầu từ tiếp nhận đến chuyển khảo sát/báo giá hoặc đóng. | MUST | PROPOSED | BP-01, BA-03 | Chỉ chuyển trạng thái theo điều kiện được cấu hình; lưu người thực hiện và thời điểm. |

### 3.2. SRV — Khảo sát, báo giá và hợp đồng

| Mã | Yêu cầu chức năng | Ưu tiên | Trạng thái | Nguồn | Điều kiện chấp nhận |
|---|---|---|---|---|---|
| FR-009 | Hệ thống cho phép lập phiếu khảo sát và biên bản hiện trạng. | MUST | PROPOSED | BP-02, DOC-007 | Phiếu liên kết yêu cầu, địa điểm, người khảo sát, nội dung và bằng chứng. |
| FR-010 | Hệ thống hỗ trợ lập báo giá theo hạng mục, số lượng, đơn giá, điều khoản và tổng giá trị. | MUST | PROPOSED | BR-010 đến BR-019, DOC-008 | Báo giá có mã, version, người lập và trạng thái; không phát hành khi thiếu dữ liệu bắt buộc theo policy. |
| FR-011 | Hệ thống quản lý nhiều phiên bản báo giá và giữ nguyên phiên bản đã gửi/chấp thuận. | MUST | CONFIRMED | DEC-011, BR-013 đến BR-019 | Mỗi version truy xuất được; xác nhận khách gắn đúng version; version mới không ghi đè version cũ. |
| FR-012 | Hệ thống hỗ trợ luồng kiểm tra và phê duyệt báo giá theo Approval Matrix. | MUST | PROPOSED | BA-07, APR-002, APR-003 | Chỉ người có quyền duyệt mới được phê duyệt; lưu quyết định, thời điểm, lý do và version. |
| FR-013 | Hệ thống lưu bằng chứng khách chấp thuận hoặc từ chối báo giá. | MUST | PROPOSED | BR-015, DOC-009 | Bằng chứng gắn với người xác nhận, thời điểm, nội dung và version được xác nhận. |
| FR-014 | Hệ thống quản lý hợp đồng, phụ lục và liên kết với báo giá/Work Order. | SHOULD | PENDING | BR-015, BR-020, DOC-010 | Truy xuất được các phiên bản và quan hệ; chỉ người được ủy quyền mới phát hành/ký theo policy. |
| FR-015 | Hệ thống cho phép ghi nhận phí kiểm tra theo điều kiện đã thông báo và khách đồng ý. | MUST | CONFIRMED | DEC-001, BR-011, BR-012 | Không tạo khoản phải thu nếu thiếu căn cứ policy áp dụng, thông báo trước hoặc bằng chứng khách đồng ý. |
| FR-016 | Hệ thống hỗ trợ lập báo giá bổ sung khi có phát sinh ngoài phạm vi. | MUST | CONFIRMED | DEC-011, EXC-009, DOC-027 | Phần phát sinh có version và chấp thuận nội bộ/khách trước khi chuyển trạng thái được phép thực hiện. |

### 3.3. WO — Work Order và điều phối

| Mã | Yêu cầu chức năng | Ưu tiên | Trạng thái | Nguồn | Điều kiện chấp nhận |
|---|---|---|---|---|---|
| FR-017 | Hệ thống tạo Work Order từ yêu cầu đã có căn cứ báo giá/hợp đồng được chấp thuận. | MUST | PROPOSED | BP-03, BR-020 đến BR-023, DOC-011 | Work Order truy ngược được khách, yêu cầu, version và địa điểm; thiếu căn cứ được chặn hoặc giữ trạng thái chờ. |
| FR-018 | Hệ thống quản lý trạng thái, lịch sử và các mốc của Work Order. | MUST | PROPOSED | BP-03 đến BP-07 | Mỗi lần chuyển trạng thái lưu người thao tác, thời điểm và lý do khi cần. |
| FR-019 | Hệ thống cho phép lập lịch và phân công một hoặc nhiều kỹ thuật viên vào Work Order. | MUST | PROPOSED | BP-04, DOC-012 | Lưu thành viên, vai trò, thời gian và lịch sử thay đổi; không phân công ngoài phạm vi quyền. |
| FR-020 | Hệ thống hỗ trợ kiểm tra kỹ năng, cấp bậc và lịch sẵn sàng khi phân công. | SHOULD | PENDING | BR-024, BR-025, EXC-005 | Hiển thị cảnh báo khi không đáp ứng điều kiện; danh mục kỹ năng và quy tắc phù hợp phải được doanh nghiệp cung cấp. |
| FR-021 | Hệ thống hỗ trợ đổi lịch, đổi người và ghi nhận lý do. | MUST | PROPOSED | EXC-001, EXC-004, DOC-006, DOC-012 | Lịch cũ/mới được lưu; người liên quan có thể truy xuất thay đổi. |
| FR-022 | Hệ thống cung cấp checklist chuẩn bị và an toàn theo loại công việc. | SHOULD | PENDING | EXC-010, DOC-013 | Checklist có phiên bản; mục chưa đạt có thể chặn bắt đầu công việc theo policy an toàn được duyệt. |
| FR-023 | Hệ thống hỗ trợ nhật ký thực hiện, ảnh và bằng chứng theo Work Order. | MUST | PROPOSED | DOC-014, BR-096 | Bằng chứng có người tải, thời điểm, loại tài liệu và liên kết đúng Work Order. |
| FR-024 | Hệ thống hỗ trợ ghi nhận phát sinh, tạm dừng và chuyển cấp xử lý. | MUST | CONFIRMED | EXC-009, EXC-010, DOC-040 | Phần việc ngoài phạm vi chưa được duyệt không thể chuyển sang trạng thái đã thực hiện; lý do dừng được lưu. |

### 3.4. HR/LAB — Nhân sự và thời gian làm việc

| Mã | Yêu cầu chức năng | Ưu tiên | Trạng thái | Nguồn | Điều kiện chấp nhận |
|---|---|---|---|---|---|
| FR-025 | Hệ thống quản lý hồ sơ nhân viên, đội, kỹ năng và trạng thái làm việc ở mức phục vụ vận hành. | SHOULD | PENDING | BA-01, BA-02 | Dữ liệu hiển thị theo quyền; danh mục và trường nhân sự phải được xác nhận. |
| FR-026 | Hệ thống ghi nhận giờ công thực tế theo nhân viên và Work Order. | MUST | CONFIRMED | DEC-005, BR-040, DOC-015 | Có mốc thời gian và người xác nhận; phân biệt dữ liệu thực tế với định mức. |
| FR-027 | Hệ thống lưu standard hours riêng với actual hours. | MUST | CONFIRMED | DEC-005, BR-041, BR-043 | Báo cáo không gộp hai loại dữ liệu; chênh lệch có thể kèm lý do. |
| FR-028 | Hệ thống hỗ trợ ghi nhận lý do chênh lệch thời gian. | SHOULD | PROPOSED | BR-043, EXC-004, EXC-017 | Người dùng có thể chọn/ghi lý do; không tự kết luận nhân viên làm chậm hoặc vi phạm. |
| FR-029 | Hệ thống hỗ trợ quy trình kiểm tra và xác nhận giờ công. | MUST | PROPOSED | BA-07, APR-015 | Có người ghi, người xác nhận và lịch sử điều chỉnh; role không đủ quyền không thể sửa dữ liệu đã xác nhận. |
| FR-030 | Hệ thống hỗ trợ tập hợp chi phí nhân công theo thời gian thực tế và định mức đã được duyệt. | SHOULD | PENDING | DEC-004, BR-042, BR-048 | Báo cáo thể hiện phương pháp và dữ liệu đầu vào; không tự tính lương chính thức khi chưa có policy. |

### 3.5. INV — Mua hàng, kho và vật tư

| Mã | Yêu cầu chức năng | Ưu tiên | Trạng thái | Nguồn | Điều kiện chấp nhận |
|---|---|---|---|---|---|
| FR-031 | Hệ thống quản lý danh mục vật tư, đơn vị tính và kho. | MUST | PROPOSED | BR-030, BR-091, BR-092 | Mỗi mã vật tư có đơn vị chuẩn; quy đổi chỉ dùng khi có hệ số được xác nhận. |
| FR-032 | Hệ thống ghi nhận nhu cầu vật tư gắn với Work Order. | MUST | PROPOSED | BP-05, DOC-016 | Mỗi yêu cầu có mã hàng, số lượng, đơn vị, thời điểm cần và Work Order. |
| FR-033 | Hệ thống kiểm tra tồn khả dụng và vật tư đã giữ trước khi cấp phát. | MUST | PROPOSED | BR-030 đến BR-035 | Hiển thị tồn thực tế/đã giữ/khả dụng riêng; không coi cùng một lượng tồn có thể cấp hai lần. |
| FR-034 | Hệ thống hỗ trợ đề nghị mua, so sánh nhà cung cấp và PO. | MUST | PROPOSED | BP-05, DOC-017 đến DOC-019 | PO tham chiếu đề nghị và phê duyệt; người lập không tự duyệt giao dịch vượt quyền. |
| FR-035 | Hệ thống ghi nhận nhận hàng, kiểm nhận, nhập kho và sai lệch. | MUST | PROPOSED | DOC-020 đến DOC-022, EXC-007 | Số lượng đạt/thiếu/sai/hỏng được tách; hàng lỗi không vào tồn khả dụng. |
| FR-036 | Hệ thống quản lý xuất kho và xác nhận kỹ thuật viên nhận vật tư. | MUST | CONFIRMED | DEC-006, DOC-023, DOC-024 | Xuất kho và nhận thực tế là hai sự kiện riêng; có người giao/nhận và thời điểm. |
| FR-037 | Hệ thống ghi nhận vật tư đã sử dụng, còn dư, hoàn trả và hỏng. | MUST | CONFIRMED | DEC-006, DOC-025 | Không tự coi toàn bộ số lượng xuất là tiêu hao; đối chiếu được số lượng theo trạng thái. |
| FR-038 | Hệ thống hỗ trợ kiểm kê và điều chỉnh tồn có phê duyệt. | SHOULD | PROPOSED | DOC-026, APR-014, EXC-008 | Điều chỉnh có biên bản, nguyên nhân, người lập và người duyệt độc lập. |
| FR-039 | Hệ thống theo dõi nhà cung cấp và trạng thái giao hàng/đổi trả. | SHOULD | PROPOSED | BP-05, EXC-007 | Truy xuất được PO, giao nhận, kiểm nhận và xử lý sai lệch. |

### 3.6. FIN — Thu chi, công nợ và quyết toán

| Mã | Yêu cầu chức năng | Ưu tiên | Trạng thái | Nguồn | Điều kiện chấp nhận |
|---|---|---|---|---|---|
| FR-040 | Hệ thống ghi nhận khoản phải thu từ báo giá/hợp đồng/nghiệm thu đã được xác nhận. | MUST | PROPOSED | BR-050 đến BR-055, DOC-031 | Có căn cứ, mốc thanh toán, số đã thu và số còn phải thu. |
| FR-041 | Hệ thống hỗ trợ thu trước một phần và thu sau nghiệm thu. | MUST | CONFIRMED | DEC-002, BR-050 đến BR-054 | Khoản thu trước và khoản phải thu sau nghiệm thu được theo dõi đúng bản chất; hỗ trợ nhiều lần thu. |
| FR-042 | Hệ thống theo dõi khoản khách trả trước độc lập với doanh thu. | MUST | CONFIRMED | DEC-008, BR-051, BR-066 | Không tự động ghi nhận tiền trả trước là doanh thu; liên kết khách/Work Order và lịch sử phân bổ. |
| FR-043 | Hệ thống hỗ trợ ghi nhận tiền mặt, chuyển khoản và trạng thái chờ xác nhận. | MUST | PROPOSED | BP-08, DOC-032 | Chuyển khoản chưa có xác nhận giữ trạng thái chờ; không đánh dấu đã thu chỉ dựa trên ảnh do người dùng tải lên nếu chưa có quy trình xác minh. |
| FR-044 | Hệ thống quản lý bàn giao và đối soát tiền mặt kỹ thuật viên thu tại hiện trường theo khu vực/ca. | MUST | CONFIRMED | DEC-003, BR-056 đến BR-058, DOC-033 | Ghi người thu, người giao, người nhận, ca/khu vực, số tiền và chênh lệch; policy giá trị/thời hạn phải cấu hình sau khi duyệt. |
| FR-045 | Hệ thống quản lý công nợ khách hàng và lịch sử thanh toán nhiều lần. | MUST | PROPOSED | BR-052 đến BR-055, DOC-034 | Số dư được tính từ các giao dịch liên kết; khoản tranh chấp được đánh dấu riêng. |
| FR-046 | Hệ thống quản lý đề nghị tạm ứng và quyết toán tạm ứng. | SHOULD | PROPOSED | BR-059, BR-060, DOC-035, DOC-036 | Theo dõi người nhận, mục đích, số tiền, chứng từ chi, phần hoàn và phần còn phải xử lý. |
| FR-047 | Hệ thống quản lý hồ sơ thanh toán nhà cung cấp. | SHOULD | PROPOSED | BR-036 đến BR-039, DOC-037 | Đối chiếu PO, nhận hàng, chứng từ NCC và trạng thái thanh toán. |
| FR-048 | Hệ thống hỗ trợ đề nghị hoàn tiền/điều chỉnh liên kết giao dịch gốc. | MUST | PROPOSED | BR-061, BR-067, DOC-038, APR-018 | Không thực hiện hoàn tiền nếu thiếu lý do, phê duyệt và tham chiếu giao dịch gốc. |
| FR-049 | Hệ thống tổng hợp chi phí và quyết toán theo Work Order. | SHOULD | PENDING | DEC-004, BR-064, DOC-039 | Phân biệt chi phí trực tiếp/chung, actual/standard/estimate/finalized; công thức phải được duyệt. |

### 3.7. QA/WAR — Nghiệm thu, khiếu nại và bảo hành

| Mã | Yêu cầu chức năng | Ưu tiên | Trạng thái | Nguồn | Điều kiện chấp nhận |
|---|---|---|---|---|---|
| FR-050 | Hệ thống hỗ trợ checklist và biên bản nghiệm thu theo hạng mục. | MUST | PROPOSED | BP-07, DOC-028 | Lưu kết quả từng hạng mục, ý kiến khách, người xác nhận và bằng chứng. |
| FR-051 | Hệ thống hỗ trợ nghiệm thu một phần và trạng thái chưa đạt/tranh chấp. | MUST | PROPOSED | BP-07, EXC-011 | Chỉ hạng mục đủ điều kiện mới được ghi nhận đạt; phần còn lại tiếp tục mở. |
| FR-052 | Hệ thống tiếp nhận và quản lý hồ sơ khiếu nại/bảo hành riêng. | MUST | PROPOSED | BP-09, DOC-029 | Hồ sơ có mã riêng và liên kết Work Order gốc, khách hàng, thiết bị nếu có. |
| FR-053 | Hệ thống quản lý xác minh, phương án khắc phục và công việc làm lại. | SHOULD | PROPOSED | EXC-012, EXC-016, EXC-017, DOC-030 | Lưu nguyên nhân đã xác minh/chưa xác minh, người duyệt, giờ công/vật tư và kết quả. |
| FR-054 | Hệ thống theo dõi điều kiện bảo hành theo policy được duyệt. | SHOULD | PENDING | BR-074 đến BR-079 | Phạm vi, thời hạn và điều kiện loại trừ được lấy từ policy có version; không tự tạo thời hạn mặc định. |

### 3.8. GOV — Phân quyền, chứng từ, ngoại lệ và báo cáo

| Mã | Yêu cầu chức năng | Ưu tiên | Trạng thái | Nguồn | Điều kiện chấp nhận |
|---|---|---|---|---|---|
| FR-055 | Hệ thống quản lý user, role và Data Scope. | MUST | PROPOSED | BA-02, BR-080 đến BR-089 | Người dùng chỉ xem/thao tác trong phạm vi quyền; thay đổi quyền có lịch sử. |
| FR-056 | Hệ thống hỗ trợ luồng phê duyệt theo Approval Matrix và version giao dịch. | MUST | PROPOSED | BA-07, BR-080 đến BR-085 | Không cho người không có quyền duyệt; thay đổi trọng yếu sau duyệt phải trình duyệt lại. |
| FR-057 | Hệ thống ghi audit log cho thao tác và giao dịch trọng yếu. | MUST | PROPOSED | BR-086, DOC-042 | Log lưu người, thời điểm, hành động, đối tượng, giá trị trước/sau và lý do theo phạm vi áp dụng. |
| FR-058 | Hệ thống quản lý hồ sơ/chứng từ theo mã DOC, version, trạng thái và liên kết đối tượng. | MUST | PROPOSED | BA-06, BR-090, BR-096 | Tìm được chứng từ theo mã/đối tượng; phân biệt bản nháp, phát hành, thay thế, hủy và lưu trữ. |
| FR-059 | Hệ thống hỗ trợ tạo và theo dõi hồ sơ ngoại lệ EXC. | MUST | PROPOSED | BA-05, DOC-040 | Hồ sơ có mức rủi ro, người chủ trì, trạng thái, bằng chứng, quyết định và điều kiện đóng. |
| FR-060 | Hệ thống cung cấp báo cáo vận hành, nhân sự, kho, tài chính và chất lượng theo quyền. | SHOULD | PENDING | BA-01, BR-097 | Mỗi chỉ số có định nghĩa, kỳ dữ liệu, nguồn và trạng thái actual/standard/estimate/finalized. |
| FR-061 | Hệ thống hỗ trợ nhập/xuất hoặc tích hợp dữ liệu ngoài khi có phê duyệt tích hợp. | COULD | PENDING | BR-093, BR-094 | Dữ liệu có nguồn, mã tham chiếu và trạng thái; thử lại không tạo giao dịch trùng. |
| FR-062 | Hệ thống hỗ trợ thông báo cho người liên quan khi có sự kiện nghiệp vụ. | SHOULD | PENDING | BA-03, BA-05 | Thông báo đúng đối tượng/quyền, có trạng thái gửi và không làm lộ dữ liệu vượt mục đích. |

## 4. Non-functional Requirements

Các NFR dưới đây là yêu cầu chất lượng ở mức định hướng. Những chỉ tiêu số như thời gian phản hồi, thời gian phục hồi, tỷ lệ sẵn sàng, RPO/RTO và tải đồng thời chưa được đặt vì chưa có dữ liệu quy mô, ngân sách và môi trường vận hành. Phải được xác nhận trong OPEN-NFR.

| Mã | Nhóm | Yêu cầu phi chức năng | Mức | Trạng thái | Cách xác minh/tiêu chí |
|---|---|---|---|---|---|
| NFR-001 | Bảo mật | Người dùng phải xác thực trước khi truy cập chức năng nội bộ. | MUST | PROPOSED | Kiểm thử truy cập không đăng nhập, phiên hết hạn và đăng xuất. |
| NFR-002 | Bảo mật | Quyền phải áp dụng theo role và Data Scope; mặc định từ chối khi không có quyền. | MUST | PROPOSED | Kiểm thử truy cập chéo user/đội/khu vực và thao tác trái quyền. |
| NFR-003 | Bảo mật | Tách quyền quản trị kỹ thuật khỏi quyền phê duyệt nghiệp vụ. | MUST | PROPOSED | Tài khoản SYSADMIN không tự có quyền duyệt giao dịch nếu không được cấp role nghiệp vụ riêng. |
| NFR-004 | Bảo mật | Dữ liệu nhạy cảm phải được giới hạn theo mục đích và vai trò. | MUST | LEGAL-REVIEW | Rà soát phân loại dữ liệu, quyền xem/tải, masking và log truy cập. |
| NFR-005 | Bảo mật | Thông tin xác thực và dữ liệu truyền qua mạng phải được bảo vệ phù hợp. | MUST | PROPOSED | Kiểm tra cấu hình truyền dữ liệu, lưu trữ bí mật và không ghi lộ thông tin xác thực trong log. |
| NFR-006 | Audit | Thao tác trọng yếu phải có audit trail không thể bị người dùng nghiệp vụ tự sửa/xóa. | MUST | PROPOSED | Kiểm thử log tạo/sửa/duyệt/hủy và quyền truy cập log. |
| NFR-007 | Toàn vẹn dữ liệu | Giao dịch tài chính/kho phải tránh ghi nhận trùng khi gửi lại hoặc đồng bộ lại. | MUST | PROPOSED | Kiểm thử cùng một sự kiện được gửi lại nhiều lần; chỉ tạo một kết quả nghiệp vụ tương ứng. |
| NFR-008 | Toàn vẹn dữ liệu | Cập nhật đồng thời phải phát hiện hoặc kiểm soát xung đột dữ liệu. | MUST | PROPOSED | Kiểm thử hai người sửa cùng bản ghi; không âm thầm ghi đè thay đổi. |
| NFR-009 | Toàn vẹn dữ liệu | Chứng từ/giao dịch đã xác nhận phải được điều chỉnh có tham chiếu và lịch sử. | MUST | PROPOSED | Kiểm thử sửa/hủy; bản gốc và lý do điều chỉnh vẫn truy xuất được. |
| NFR-010 | Khả dụng | Hệ thống phải cung cấp trạng thái rõ ràng khi thao tác thành công, thất bại hoặc chưa xác định kết quả. | MUST | PROPOSED | Kiểm thử timeout/mất kết nối; không báo thành công khi chưa có xác nhận. |
| NFR-011 | Khả dụng | Phạm vi hỗ trợ offline phải được xác định theo loại nghiệp vụ và rủi ro. | TBD | PENDING | Chỉ kiểm thử offline sau khi doanh nghiệp phê duyệt danh sách thao tác được hỗ trợ. |
| NFR-012 | Hiệu năng | Các thao tác thường dùng phải đáp ứng ngưỡng thời gian phản hồi được doanh nghiệp thống nhất. | MUST | PENDING | Thiết lập workload và ngưỡng đo sau khi biết số user, dữ liệu và hạ tầng. |
| NFR-013 | Hiệu năng | Báo cáo và tìm kiếm phải xử lý được khối lượng dữ liệu dự kiến mà không làm sai lệch kết quả. | SHOULD | PENDING | Kiểm thử với dữ liệu đại diện và tiêu chí thời gian được xác nhận. |
| NFR-014 | Khả năng mở rộng | Hệ thống phải cho phép mở rộng số chi nhánh, khu vực, đội, kho và người dùng mà không làm sai phạm vi dữ liệu. | SHOULD | PROPOSED | Kiểm thử cấu hình nhiều đơn vị/khu vực và quyền truy cập tương ứng. |
| NFR-015 | Sao lưu/khôi phục | Dữ liệu nghiệp vụ phải có phương án sao lưu và khôi phục được kiểm thử. | MUST | PENDING | RPO/RTO, chu kỳ sao lưu và thời gian khôi phục phải được doanh nghiệp phê duyệt; có biên bản diễn tập. |
| NFR-016 | Tương thích | Giao diện phải hoạt động trên thiết bị/trình duyệt nằm trong danh sách hỗ trợ được duyệt. | SHOULD | PENDING | Kiểm thử ma trận thiết bị/trình duyệt sau khi chốt môi trường người dùng. |
| NFR-017 | Khả năng sử dụng | Biểu mẫu phải nêu rõ trường bắt buộc, lỗi nhập liệu và trạng thái lưu/gửi. | MUST | PROPOSED | Kiểm thử người dùng theo kịch bản; thông báo lỗi chỉ rõ trường và cách xử lý. |
| NFR-018 | Khả năng truy cập | Màu sắc không phải phương tiện duy nhất truyền đạt trạng thái; nội dung điều khiển cần nhãn rõ. | SHOULD | PROPOSED | Kiểm tra tương phản, nhãn, bàn phím và trạng thái không phụ thuộc riêng màu. |
| NFR-019 | Bảo vệ dữ liệu | Thu thập, sử dụng, chia sẻ, lưu trữ và xóa dữ liệu cá nhân phải theo policy và quy định áp dụng. | MUST | LEGAL-REVIEW | Rà soát mục đích xử lý, quyền truy cập, retention, xử lý yêu cầu chủ thể dữ liệu và nhà cung cấp. |
| NFR-020 | Tích hợp | Tích hợp ngoài phải có xác thực, mã tham chiếu, log, xử lý lỗi và cơ chế thử lại an toàn. | SHOULD | PENDING | Kiểm thử timeout, thông điệp lặp, lỗi xác thực và đối soát hai phía. |
| NFR-021 | Quan sát/vận hành | Lỗi kỹ thuật và sự kiện quan trọng phải có log/metric đủ để điều tra mà không lộ dữ liệu nhạy cảm. | SHOULD | PROPOSED | Kiểm tra log theo mã tương quan, thời điểm, kết quả và chính sách che dữ liệu. |
| NFR-022 | Bảo trì | Cấu hình policy, danh mục và workflow phải có version, người thay đổi và ngày hiệu lực. | SHOULD | PROPOSED | Kiểm thử thay đổi cấu hình; giao dịch cũ vẫn truy xuất được policy/version đã áp dụng. |
| NFR-023 | Lưu trữ | Hồ sơ phải tìm kiếm, truy xuất và xuất được theo quyền trong thời hạn lưu được phê duyệt. | MUST | PENDING | Kiểm thử truy xuất theo mã, khách, Work Order, thời gian và quyền; retention do doanh nghiệp xác nhận. |
| NFR-024 | Tính nhất quán | Ngày nghiệp vụ, thời điểm hệ thống và múi giờ phải được thể hiện nhất quán. | SHOULD | PROPOSED | Kiểm thử nhập trễ, đổi múi giờ và phân biệt thời điểm sự kiện với thời điểm ghi nhận. |
| NFR-025 | Định danh | Mã khách hàng, chứng từ, Work Order và giao dịch phải duy nhất trong phạm vi đã quy định. | MUST | PROPOSED | Kiểm thử trùng mã, tạo đồng thời và nhập dữ liệu ngoài. |

## 5. Quy tắc chuyển yêu cầu thành thiết kế và kiểm thử

1. Chỉ yêu cầu đã được xác nhận hoặc được chủ sở hữu nghiệp vụ chấp thuận mới được đưa vào baseline.
2. Mỗi FR phải có ít nhất một nguồn tham chiếu BP/BR/EXC/DOC/Role.
3. Mỗi FR phải có điều kiện chấp nhận đủ rõ để tạo test case.
4. Yêu cầu liên quan số tiền, quyền duyệt, lương, thuế, hóa đơn, lưu trữ hoặc dữ liệu cá nhân phải có policy/căn cứ được duyệt.
5. NFR có chỉ tiêu số phải được xác định dựa trên quy mô, ngân sách và môi trường; không tự đặt mục tiêu hiệu năng hoặc SLA.
6. Các yêu cầu có phụ thuộc tích hợp chỉ được thiết kế sau khi xác định hệ thống nguồn/đích, chủ sở hữu và phương thức trao đổi.
7. Khi FR/NFR thay đổi, phải cập nhật Traceability Matrix ở BA-09 và các tài liệu liên quan.
8. Không chuyển thẳng FR thành database/API trước khi nghiệp vụ, trạng thái, quyền và chứng từ được rà soát.

## 6. Các vấn đề cần doanh nghiệp xác nhận

| Mã | Vấn đề | Yêu cầu ảnh hưởng | Đầu ra cần có |
|---|---|---|---|
| OPEN-NFR-001 | Số người dùng, số chi nhánh, số đội và khối lượng dữ liệu dự kiến | NFR-012 đến NFR-015 | Capacity Baseline |
| OPEN-NFR-002 | Thời gian phản hồi mục tiêu cho từng nhóm thao tác | NFR-012, NFR-013 | Performance Targets |
| OPEN-NFR-003 | Mức sẵn sàng, thời gian bảo trì và hỗ trợ ngoài giờ | NFR-010, NFR-015 | Availability/SLA Policy |
| OPEN-NFR-004 | RPO, RTO, chu kỳ sao lưu và người chịu trách nhiệm khôi phục | NFR-015 | Backup/Recovery Policy |
| OPEN-NFR-005 | Thiết bị, hệ điều hành và trình duyệt được hỗ trợ | NFR-016 | Compatibility Matrix |
| OPEN-NFR-006 | Phạm vi và loại dữ liệu được thao tác offline | FR-061, NFR-010, NFR-011 | Offline Policy |
| OPEN-NFR-007 | Cơ chế xác thực, MFA/SSO và quản lý phiên | NFR-001, NFR-005 | Security Policy |
| OPEN-NFR-008 | Phân loại dữ liệu cá nhân/nhạy cảm và retention | NFR-004, NFR-019, NFR-023 | Data Classification/Retention |
| OPEN-NFR-009 | Hệ thống kế toán, hóa đơn, ngân hàng và dịch vụ ngoài cần tích hợp | FR-061, NFR-020 | Integration Register |
| OPEN-NFR-010 | Mục tiêu truy cập, hỗ trợ và khả năng sử dụng cho nhân viên hiện trường | NFR-016 đến NFR-018 | User Environment/UX Criteria |
| OPEN-NFR-011 | Yêu cầu lưu log, thời hạn lưu và người được xem log | NFR-006, NFR-021 | Audit/Logging Policy |
| OPEN-NFR-012 | Ngôn ngữ, múi giờ và quy tắc ngày nghiệp vụ | NFR-024 | Localization Policy |
| OPEN-NFR-013 | Yêu cầu xuất dữ liệu, lưu trữ hồ sơ và xử lý yêu cầu chủ thể dữ liệu | NFR-019, NFR-023 | Data Governance Policy |

## 7. Tiêu chí chấp nhận BA-08

BA-08 chỉ được xem là baseline khi:
- Chủ sở hữu nghiệp vụ xác nhận phạm vi FR và mức ưu tiên.
- Từng FR có mã duy nhất, mô tả rõ và điều kiện chấp nhận kiểm thử được.
- Từng FR có liên kết đến quy trình, quy tắc, ngoại lệ, chứng từ hoặc vai trò liên quan.
- Không có yêu cầu nào tự đặt hạn mức, chính sách giá/lương, quyền duyệt hoặc thời hạn lưu chưa được xác nhận.
- NFR có phương pháp kiểm tra; chỉ tiêu số được xác định từ nhu cầu và môi trường thực tế.
- Các yêu cầu LEGAL-REVIEW được kế toán/pháp chế/nhân sự rà soát.
- Các phụ thuộc tích hợp và phạm vi offline được xác nhận.
- BA-09 có thể truy vết đầy đủ yêu cầu tới quy trình, dữ liệu và test case.

## 8. Tài liệu liên quan

- [BA-01 — Business Scope và Business Context](01-business-scope-context.md)
- [BA-02 — Actor, Role và Responsibility](02-actors-roles-responsibilities.md)
- [BA-03 — Business Process Flow](03-business-process-flow.md)
- [BA-04 — Business Rules Catalogue](04-business-rules-catalogue.md)
- [BA-05 — Exception Handling Catalogue](05-exception-handling-catalogue.md)
- [BA-06 — Document Flow và hồ sơ chứng từ](06-document-flow-and-records.md)
- [BA-07 — RACI Matrix và Approval Matrix](07-raci-and-approval-matrix.md)
- [README dự án](../README.md)
- [SYSTEM_MAP](../SYSTEM_MAP.md)

## 9. Lịch sử phiên bản

| Phiên bản | Ngày | Nội dung |
|---|---|---|
| 0.1 | 24/12/2026 | Khởi tạo 62 Functional Requirements FR-001–FR-062 và 25 Non-functional Requirements NFR-001–NFR-025; phân loại ưu tiên, trạng thái, nguồn và điều kiện chấp nhận |
