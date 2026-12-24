# 01. Business Scope và Business Context

- Mã tài liệu: BA-01
- Tên hệ thống: ServiceFlow
- Phiên bản: 0.1
- Trạng thái: Bản nháp cơ sở nghiệp vụ, chờ rà soát
- Ngày lập: 24/12/2026
- Phạm vi: Mô hình doanh nghiệp trực tiếp quản lý đội kỹ thuật viên

## 1. Mục đích tài liệu

Tài liệu xác định bối cảnh kinh doanh, mục tiêu, phạm vi nghiệp vụ, ranh giới hệ thống, các năng lực cốt lõi và những vấn đề còn cần doanh nghiệp xác nhận. Đây là căn cứ để xây dựng các tài liệu BA tiếp theo.

Tài liệu này chưa phải đặc tả chức năng chi tiết, thiết kế cơ sở dữ liệu, API hay kiến trúc phần mềm.

## 2. Bối cảnh kinh doanh

ServiceFlow được định hướng là hệ thống hỗ trợ doanh nghiệp tổ chức và kiểm soát hoạt động cung cấp dịch vụ kỹ thuật tại địa điểm khách hàng.

Doanh nghiệp trực tiếp:
- Tiếp nhận và quản lý khách hàng.
- Tiếp nhận yêu cầu, khảo sát và lập báo giá.
- Quản lý hợp đồng, địa điểm và thiết bị của khách.
- Quản lý đội ngũ kỹ thuật viên nội bộ, kỹ năng, lịch làm và phân công.
- Chuẩn bị, mua, lưu kho, cấp phát, thu hồi và đối soát vật tư.
- Theo dõi tiến độ thực hiện, phát sinh, nghiệm thu và bảo hành.
- Quản lý thu tiền, công nợ, tạm ứng, chi phí, thanh toán nhà cung cấp và lương.
- Kiểm soát quyền, phê duyệt và lịch sử thao tác.

Đối tác giới thiệu khách hàng, đội kỹ thuật thuê ngoài và nhà thầu phụ có thể được hỗ trợ trong các tình huống mở rộng. Các nhóm này không làm thay đổi mô hình vận hành cốt lõi: doanh nghiệp là đơn vị trực tiếp quản lý và chịu trách nhiệm đối với dịch vụ.

## 3. Vấn đề kinh doanh cần giải quyết

Các vấn đề mục tiêu cần được kiểm soát tập trung:
1. Thông tin khách hàng, người liên hệ, địa điểm, thiết bị và lịch sử dịch vụ bị phân tán.
2. Yêu cầu dịch vụ, khảo sát, báo giá, hợp đồng và thay đổi phạm vi thiếu liên kết xuyên suốt.
3. Điều phối kỹ thuật viên, lịch làm, năng lực, thời gian thực tế và tiến độ công việc khó theo dõi.
4. Vật tư xuất kho, nhận bởi kỹ thuật viên, sử dụng thực tế, hoàn trả và hao hụt dễ bị nhầm lẫn.
5. Chi phí nhân công, vật tư, di chuyển và chi phí phát sinh chưa được tập hợp đầy đủ theo lệnh công việc.
6. Tiền khách trả trước, tiền thu sau nghiệm thu, công nợ và tiền kỹ thuật viên thu hộ cần được đối soát rõ ràng.
7. Bảo hành, khiếu nại, làm lại và hoàn tiền cần có lịch sử, trách nhiệm xử lý và căn cứ.
8. Quyền tạo, sửa, duyệt, thu, chi và điều chỉnh dữ liệu cần được phân tách để giảm sai sót và gian lận.

Đây là nhóm vấn đề mục tiêu của hệ thống; mức độ hiện hữu và mức độ ưu tiên tại doanh nghiệp cụ thể cần được khảo sát, xác nhận.

## 4. Mục tiêu kinh doanh

### 4.1. Mục tiêu chính

- Quản lý xuyên suốt vòng đời yêu cầu dịch vụ từ tiếp nhận đến bảo hành.
- Điều phối hiệu quả đội kỹ thuật viên nội bộ theo năng lực, lịch và phạm vi công việc.
- Kiểm soát vật tư theo từng trạng thái và từng lệnh công việc.
- Tính được doanh thu, khoản phải thu, chi phí và hiệu quả ở cấp khách hàng, hợp đồng và lệnh công việc.
- Tăng khả năng truy vết, phân quyền, phê duyệt và kiểm soát nội bộ.
- Cung cấp dữ liệu đáng tin cậy cho quản lý vận hành và quản trị doanh nghiệp.

### 4.2. Kết quả kỳ vọng

| Nhóm | Kết quả kỳ vọng | Chỉ số có thể đo lường sau khi có dữ liệu nền |
|---|---|---|
| Dịch vụ | Theo dõi đầy đủ trạng thái từng yêu cầu/lệnh công việc | Tỷ lệ hồ sơ đủ dữ liệu; thời gian xử lý |
| Điều phối | Phân công đúng kỹ năng và lịch | Tỷ lệ phân công phù hợp; tỷ lệ trễ lịch |
| Nhân sự | Ghi nhận thời gian và hiệu suất minh bạch | Giờ thực tế; chênh lệch so với định mức |
| Vật tư | Đối soát được xuất, nhận, dùng và hoàn trả | Tỷ lệ chênh lệch; giá trị tồn và tiêu hao |
| Tài chính | Theo dõi được thu, chi, công nợ và giá vốn | Tuổi nợ; tỷ lệ đối soát; biên lợi nhuận |
| Chất lượng | Theo dõi bảo hành, khiếu nại và làm lại | Tỷ lệ tái xử lý; chi phí bảo hành |
| Kiểm soát | Truy vết được thao tác và phê duyệt | Tỷ lệ giao dịch có đủ dấu vết |

Không đặt chỉ tiêu số cụ thể khi chưa có dữ liệu nền và mục tiêu được doanh nghiệp phê duyệt.

## 5. Mô hình vận hành được chọn

### 5.1. Mô hình chính

Doanh nghiệp trực tiếp quản lý đội kỹ thuật viên:
- Kỹ thuật viên là nhân sự thuộc phạm vi quản lý của doanh nghiệp.
- Doanh nghiệp quản lý lịch, ca, phân công, chấm công, thời gian làm việc, lương và đánh giá.
- Doanh nghiệp quản lý kho, mua hàng, cấp phát và thu hồi vật tư.
- Doanh nghiệp quản lý báo giá, hợp đồng, nghiệm thu, thu tiền và bảo hành.
- Quản lý vận hành có quyền điều phối và giám sát theo phạm vi được phân quyền.

### 5.2. Luồng mở rộng

Các nghiệp vụ sau có thể được xem xét trong giai đoạn mở rộng:
- Đối tác giới thiệu khách hàng và chính sách hoa hồng giới thiệu.
- Nhà thầu phụ hoặc đội kỹ thuật thuê ngoài.
- Cơ chế giao việc và thanh toán cho đơn vị cung cấp dịch vụ bên ngoài.

Không gộp các khoản sau thành một loại chi phí:
- Lương và phụ cấp của nhân viên nội bộ.
- Hoa hồng giới thiệu khách hàng.
- Khoản thanh toán cho nhà thầu phụ.

## 6. Phạm vi nghiệp vụ

### 6.1. Trong phạm vi cốt lõi

| Mã phạm vi | Phân hệ nghiệp vụ | Nội dung |
|---|---|---|
| SCOPE-CRM | Khách hàng và quan hệ khách hàng | Khách hàng, người liên hệ, địa điểm, thiết bị, lịch sử dịch vụ |
| SCOPE-SRV | Tiếp nhận và quản lý dịch vụ | Yêu cầu, khảo sát, báo giá, phiên bản báo giá, xác nhận, hợp đồng |
| SCOPE-WO | Lệnh công việc và điều phối | Work Order, lịch, phân công, trạng thái, phát sinh, tiến độ, nghiệm thu |
| SCOPE-HR | Nhân sự kỹ thuật | Hồ sơ nhân viên, đội, kỹ năng, cấp bậc, lịch, ca, chấm công |
| SCOPE-LAB | Thời gian và chi phí nhân công | Giờ thực tế, định mức, phân bổ chi phí, chênh lệch thời gian |
| SCOPE-INV | Kho và vật tư | Tồn kho, yêu cầu, mua, nhận, nhập, xuất, cấp phát, hoàn trả, kiểm kê |
| SCOPE-FIN | Tài chính và công nợ | Thu, chi, thu trước, thu sau, công nợ, tạm ứng, hoàn tiền, thanh toán |
| SCOPE-WAR | Bảo hành và chất lượng | Bảo hành, khiếu nại, làm lại, xử lý chất lượng |
| SCOPE-GOV | Quản trị và kiểm soát | Người dùng, vai trò, phạm vi dữ liệu, phê duyệt, nhật ký kiểm toán |
| SCOPE-RPT | Báo cáo quản trị | Báo cáo vận hành, nhân sự, kho, tài chính và chất lượng |

### 6.2. Ngoài phạm vi cốt lõi ở giai đoạn đầu

- Mô hình sàn giao dịch kết nối khách hàng với thợ độc lập.
- Tự động ghép khách với nhà cung cấp dịch vụ bên ngoài như mô hình marketplace.
- Hệ thống kế toán tổng hợp thay thế phần mềm kế toán chuyên dụng.
- Hệ thống ngân hàng hoặc cổng thanh toán tự vận hành.
- Quản lý nhân sự toàn diện ngoài các nghiệp vụ cần thiết cho đội kỹ thuật.
- Tự động quyết định phạt, khấu trừ lương hoặc quy trách nhiệm nhân viên chỉ từ chênh lệch kho/tiền.
- Tự động áp dụng chính sách giá, thu phí, hoa hồng hoặc hạn mức khi chưa có quy định được phê duyệt.

Các nội dung ngoài phạm vi có thể được tích hợp hoặc mở rộng sau khi có yêu cầu và đánh giá riêng.

## 7. Quy trình kinh doanh tổng thể

Luồng dịch vụ mục tiêu:

1. Tiếp nhận yêu cầu khách hàng.
2. Xác minh thông tin, địa điểm và thiết bị.
3. Khảo sát hiện trường khi cần.
4. Lập và gửi báo giá.
5. Khách hàng xác nhận báo giá hoặc hợp đồng.
6. Tạo Work Order.
7. Lập kế hoạch và phân công đội kỹ thuật viên.
8. Kiểm tra vật tư, cấp phát hoặc thực hiện mua hàng.
9. Thực hiện dịch vụ tại địa điểm khách hàng.
10. Ghi nhận thời gian, vật tư sử dụng, phát sinh và bằng chứng công việc.
11. Nghiệm thu.
12. Thu tiền, ghi nhận công nợ và quyết toán chi phí.
13. Theo dõi bảo hành, khiếu nại và xử lý sau dịch vụ.
14. Tổng hợp báo cáo và đánh giá hiệu quả.

Ba luồng cần được quản lý liên kết trong suốt quy trình:

- Luồng dịch vụ: khách hàng → yêu cầu → báo giá/hợp đồng → Work Order → thực hiện → nghiệm thu → bảo hành.
- Luồng nhân lực và vật tư: nhân sự/lịch → phân công → cấp phát → sử dụng/hoàn trả → ghi nhận thời gian và chi phí.
- Luồng tài chính: báo giá → khoản phải thu/thu trước → thu tiền → công nợ → chi phí/tạm ứng/thanh toán → quyết toán.

Đây là quy trình tổng thể mức khung. Điều kiện chuyển trạng thái, người chịu trách nhiệm, chứng từ và ngoại lệ sẽ được đặc tả trong tài liệu Business Process Flow.

## 8. Nguyên tắc nghiệp vụ nền tảng đã thống nhất

| Mã quyết định | Nguyên tắc |
|---|---|
| DEC-001 | Doanh nghiệp trực tiếp quản lý đội kỹ thuật viên là mô hình vận hành chính. |
| DEC-002 | Phí kiểm tra khi khách từ chối sửa chữa tùy trường hợp; phải thông báo trước và được khách đồng ý. |
| DEC-003 | Hỗ trợ cả thanh toán trước một phần và thanh toán sau nghiệm thu. |
| DEC-004 | Quản lý tiền mặt kỹ thuật viên thu tại nhà theo quy định từng khu vực/ca làm. |
| DEC-005 | Phân bổ chi phí nhân công kết hợp thời gian thực tế và định mức. |
| DEC-006 | Actual hours phản ánh thời gian thực tế; standard hours là cơ sở lập kế hoạch và so sánh, không tự động dùng để phạt nhân viên. |
| DEC-007 | Vật tư xuất kho không mặc nhiên được coi là đã tiêu hao; phải theo dõi nhận, sử dụng, dư, hoàn trả và hỏng. |
| DEC-008 | Tiền khách trả trước phải được theo dõi độc lập, gắn khách hàng/Work Order và không tự động coi là doanh thu. |
| DEC-009 | Khoản phải thu sau nghiệm thu căn cứ giá trị cuối cùng được xác nhận; hỗ trợ nhiều lần thu và số dư còn nợ. |
| DEC-010 | Không tự động khấu trừ lương khi có thiếu tiền hoặc chênh lệch kho nếu chưa xác minh và chưa có căn cứ, quy trình phù hợp. |
| DEC-011 | Báo giá có phiên bản; thay đổi phạm vi/giá phải được khách chấp thuận trước khi thực hiện phần phát sinh. |
| DEC-012 | Không xóa cứng giao dịch đã xác nhận; điều chỉnh phải có lý do và lịch sử phê duyệt. |

## 9. Ranh giới trách nhiệm của hệ thống

ServiceFlow hỗ trợ ghi nhận, kiểm soát và cung cấp thông tin cho quyết định quản lý. Hệ thống không tự thay thế:
- Quyết định phê duyệt của người có thẩm quyền.
- Xác nhận thực tế của khách hàng.
- Kiểm tra chuyên môn và đánh giá an toàn tại hiện trường.
- Đối soát ngân hàng hoặc xác nhận giao dịch từ tổ chức thanh toán.
- Nghiệp vụ kế toán, kê khai và nghĩa vụ pháp lý do người có trách nhiệm thực hiện.
- Quy trình xử lý tranh chấp lao động hoặc xác minh trách nhiệm cá nhân.

Các tích hợp với phần mềm kế toán, hóa đơn điện tử, ngân hàng, bản đồ, thông báo hoặc hệ thống bên ngoài chưa được mặc định là có sẵn.

## 10. Nhóm người tham gia ở mức khái quát

Danh sách này chỉ mô tả nhóm nghiệp vụ ban đầu, chưa phải danh mục Role/Permission chính thức:
- Ban giám đốc/chủ doanh nghiệp.
- Quản lý vận hành.
- Nhân viên tiếp nhận/chăm sóc khách hàng.
- Nhân viên khảo sát/báo giá.
- Điều phối viên.
- Trưởng đội kỹ thuật.
- Kỹ thuật viên.
- Nhân viên kho.
- Nhân viên mua hàng.
- Kế toán/tài chính.
- Người phụ trách chất lượng/bảo hành.
- Quản trị hệ thống.
- Khách hàng và người đại diện khách hàng.

Phân quyền cụ thể, quyền phê duyệt, quyền xem dữ liệu và quan hệ báo cáo sẽ được xác định ở tài liệu Actor, Role và Responsibility.

## 11. Ràng buộc và nguyên tắc thiết kế nghiệp vụ

1. Mọi Work Order phải truy ngược được về yêu cầu dịch vụ và khách hàng.
2. Mỗi giao dịch tài chính phải có đối tượng tham chiếu, trạng thái và lịch sử xác nhận.
3. Vật tư phải phân biệt trạng thái tồn, đã xuất, đã nhận, đã sử dụng, hoàn trả và hỏng.
4. Thời gian làm việc phải ghi nhận theo nhân viên và Work Order khi cần phân bổ chi phí.
5. Dữ liệu nhạy cảm và hành động có rủi ro phải được giới hạn theo vai trò và phạm vi dữ liệu.
6. Người tạo và người duyệt các giao dịch quan trọng cần được phân tách phù hợp.
7. Mọi thay đổi quan trọng cần có lịch sử người thao tác, thời điểm, giá trị trước/sau và lý do.
8. Không đặt hạn mức, tỷ lệ, thời hạn hoặc công thức tài chính khi chưa có chính sách được phê duyệt.
9. Yêu cầu pháp lý về lao động, kế toán, thuế, hóa đơn và bảo vệ dữ liệu phải được rà soát theo văn bản hiện hành trước khi triển khai.

## 12. Các vấn đề chưa được xác nhận

Các nội dung dưới đây không được tự giả định trong tài liệu hoặc phần mềm:

| Mã | Nội dung cần xác nhận | Ảnh hưởng |
|---|---|---|
| OPEN-001 | Ngành dịch vụ kỹ thuật cụ thể và danh mục loại dịch vụ | Danh mục nghiệp vụ, biểu mẫu, định mức |
| OPEN-002 | Cơ cấu chi nhánh/khu vực và phạm vi quản lý | Phân quyền, kho, điều phối |
| OPEN-003 | Quy mô nhân sự, số đội và cách tổ chức ca | Lịch, phân công, kiểm thử tải |
| OPEN-004 | Cách tính lương, phụ cấp, thưởng và kỳ lương | HR, LAB, FIN |
| OPEN-005 | Công thức giá vốn và cách phân bổ chi phí chung | FIN, báo cáo |
| OPEN-006 | Chính sách giá, phí khảo sát/kiểm tra và miễn giảm | CRM, báo giá, thu tiền |
| OPEN-007 | Hạn mức tiền mặt, thời hạn bàn giao và đối soát theo khu vực/ca | FIN, kiểm soát |
| OPEN-008 | Cấu trúc kho, kho xe/kho đội và tần suất kiểm kê | INV |
| OPEN-009 | Ngưỡng phê duyệt mua hàng, chi phí, giảm giá và hoàn tiền | GOV, FIN, INV |
| OPEN-010 | Điều khoản thanh toán, đặt cọc, công nợ và thời hạn nợ | FIN |
| OPEN-011 | Chính sách bảo hành, điều kiện loại trừ và xử lý làm lại | WAR |
| OPEN-012 | Phần mềm kế toán, hóa đơn, ngân hàng và hệ thống ngoài cần tích hợp | Kiến trúc tích hợp |
| OPEN-013 | Kênh tiếp nhận yêu cầu và kênh giao tiếp khách hàng | CRM, thông báo |
| OPEN-014 | Chỉ tiêu KPI và mục tiêu vận hành định lượng | Báo cáo quản trị |
| OPEN-015 | Chính sách lưu trữ, thời hạn lưu và quyền truy cập dữ liệu | GOV, bảo vệ dữ liệu |

## 13. Tiêu chí rà soát và chấp nhận tài liệu

Tài liệu chỉ được xem là baseline nghiệp vụ sau khi:
- Mô hình doanh nghiệp trực tiếp quản lý đội kỹ thuật viên được xác nhận.
- Phạm vi cốt lõi và ngoài phạm vi được rà soát.
- Các nhóm nghiệp vụ và ranh giới trách nhiệm được thống nhất.
- Các quyết định đã chốt không mâu thuẫn với nhau.
- Mọi nội dung chưa xác nhận được liệt kê thành OPEN item có mã.
- Chủ sở hữu nghiệp vụ xác nhận các giả định và phạm vi có ảnh hưởng đến vận hành.

## 14. Tài liệu liên quan

- [README dự án](../README.md)
- [SYSTEM_MAP](../SYSTEM_MAP.md)

## 15. Lịch sử phiên bản

| Phiên bản | Ngày | Nội dung |
|---|---|---|
| 0.1 | 24/12/2026 | Khởi tạo phạm vi và bối cảnh kinh doanh theo mô hình doanh nghiệp trực tiếp quản lý đội kỹ thuật viên |
