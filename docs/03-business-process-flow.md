# 03. Business Process Flow

- Mã tài liệu: BA-03
- Tên hệ thống: ServiceFlow
- Phiên bản: 0.1
- Trạng thái: Bản nháp quy trình nghiệp vụ, cần doanh nghiệp rà soát
- Ngày lập: 24/12/2026
- Phụ thuộc: BA-01 — Business Scope và Business Context; BA-02 — Actor, Role và Responsibility
- Mô hình vận hành: Doanh nghiệp trực tiếp quản lý đội kỹ thuật viên

## 1. Mục đích và phạm vi

Tài liệu mô tả luồng nghiệp vụ đầu-cuối của ServiceFlow, xác định Actor/Role tham gia, điều kiện bắt đầu, đầu vào, trình tự xử lý, trạng thái đề xuất, chứng từ/ dữ liệu cần lưu, điều kiện kết thúc và các nhánh ngoại lệ.

Đây là đặc tả quy trình ở mức Business Analysis. Tài liệu chưa xác định giao diện, API, database, thuật toán điều phối, hạn mức phê duyệt hoặc chính sách giá cụ thể.

Các trạng thái và điểm kiểm soát được ghi là **đề xuất** để doanh nghiệp rà soát. Không coi đây là chính sách đã ban hành nếu chưa được xác nhận.

## 2. Quy ước

### 2.1. Role tham chiếu

| Mã Role | Tên |
|---|---|
| ROLE-OWNER | Chủ doanh nghiệp / Giám đốc |
| ROLE-OPS-MGR | Quản lý vận hành |
| ROLE-CRM | Tiếp nhận / Chăm sóc khách hàng |
| ROLE-SURVEY | Khảo sát / Báo giá |
| ROLE-DISPATCH | Điều phối |
| ROLE-TEAM-LEAD | Trưởng đội kỹ thuật |
| ROLE-TECH | Kỹ thuật viên |
| ROLE-WH | Nhân viên kho |
| ROLE-PROC | Mua hàng |
| ROLE-ACCOUNTANT | Kế toán / Tài chính |
| ROLE-CASHIER | Thủ quỹ |
| ROLE-QA-WARRANTY | Chất lượng / Bảo hành |
| ROLE-SYSADMIN | Quản trị hệ thống |

Khách hàng, người đại diện và nhà cung cấp là Actor bên ngoài theo BA-02. Họ tham gia xác nhận hoặc cung cấp thông tin, không mặc nhiên là người dùng có tài khoản ServiceFlow.

### 2.2. Quy ước trạng thái

- Trạng thái dưới đây là mô hình nghiệp vụ đề xuất, cần thống nhất trước khi thiết kế kỹ thuật.
- Trạng thái hồ sơ, trạng thái thanh toán, trạng thái kho và trạng thái bảo hành là các vòng đời độc lập; không gộp thành một trạng thái chung.
- Không chuyển trạng thái chỉ vì người dùng bấm nút. Phải kiểm tra điều kiện, quyền, dữ liệu bắt buộc và bằng chứng tương ứng.
- Giao dịch đã xác nhận không bị xóa cứng; sửa sai bằng nghiệp vụ điều chỉnh có lý do, người thực hiện và dấu vết phê duyệt.

### 2.3. Nguyên tắc xuyên suốt

1. Mọi yêu cầu dịch vụ phải gắn với khách hàng và có thông tin liên hệ tối thiểu để phản hồi.
2. Mọi Work Order phải truy ngược được về yêu cầu dịch vụ và báo giá/hợp đồng hoặc căn cứ được duyệt.
3. Mọi thay đổi phạm vi, giá hoặc vật tư phát sinh phải được khách hàng chấp thuận trước khi thực hiện, trừ tình huống an toàn khẩn cấp cần dừng và báo người có thẩm quyền.
4. Tách người đề xuất, người thực hiện, người kiểm tra và người phê duyệt ở giao dịch rủi ro theo BA-02.
5. Vật tư xuất kho không mặc nhiên là vật tư đã tiêu hao.
6. Giờ công thực tế và giờ định mức phải được lưu riêng.
7. Tiền khách trả trước, khoản phải thu, tiền đã thu và doanh thu là các khái niệm cần theo dõi riêng theo bản chất nghiệp vụ.
8. Các mốc thời gian, hạn mức và chính sách chưa được doanh nghiệp xác nhận phải để cấu hình hoặc chờ quyết định, không tự gán giá trị mặc định.

## 3. Bản đồ quy trình tổng thể

| Mã quy trình | Quy trình | Role chính | Đầu ra trọng yếu |
|---|---|---|---|
| BP-01 | Tiếp nhận khách hàng và yêu cầu dịch vụ | ROLE-CRM | Hồ sơ khách hàng, yêu cầu dịch vụ |
| BP-02 | Khảo sát và báo giá | ROLE-SURVEY | Kết quả khảo sát, báo giá có phiên bản |
| BP-03 | Xác nhận hợp đồng và tạo Work Order | ROLE-CRM, ROLE-OPS-MGR, ROLE-DISPATCH | Căn cứ thực hiện, Work Order |
| BP-04 | Lập lịch và điều phối kỹ thuật viên | ROLE-DISPATCH, ROLE-TEAM-LEAD | Lịch và phân công được xác nhận |
| BP-05 | Mua hàng, nhập kho và cấp phát vật tư | ROLE-WH, ROLE-PROC | Chứng từ mua/nhập/xuất/cấp phát |
| BP-06 | Thực hiện dịch vụ và ghi nhận giờ công | ROLE-TEAM-LEAD, ROLE-TECH | Nhật ký thực hiện, giờ công, vật tư sử dụng |
| BP-07 | Nghiệm thu và xử lý phát sinh | ROLE-TEAM-LEAD, ROLE-OPS-MGR, ROLE-QA-WARRANTY | Biên bản nghiệm thu hoặc hồ sơ chưa thống nhất |
| BP-08 | Thu tiền, công nợ và quyết toán | ROLE-ACCOUNTANT, ROLE-CASHIER | Phiếu thu, công nợ, chi phí và quyết toán |
| BP-09 | Bảo hành và khiếu nại | ROLE-QA-WARRANTY, ROLE-OPS-MGR | Hồ sơ bảo hành/khiếu nại và kết quả xử lý |

Luồng chính:

**BP-01 → BP-02 → BP-03 → BP-04 → BP-05 (khi cần) → BP-06 → BP-07 → BP-08 → BP-09 (khi phát sinh điều kiện bảo hành/khiếu nại).**

BP-05 có thể chạy song song với chuẩn bị lịch sau khi nhu cầu vật tư được xác định. Không phải Work Order nào cũng cần mua hàng; có thể dùng tồn kho đủ điều kiện.

## 4. BP-01 — Tiếp nhận khách hàng và yêu cầu dịch vụ

### 4.1. Mục tiêu và điều kiện bắt đầu

- Mục tiêu: ghi nhận chính xác người yêu cầu, nhu cầu, địa điểm, thiết bị và kênh liên hệ để doanh nghiệp đánh giá khả năng cung cấp dịch vụ.
- Bắt đầu khi khách hàng liên hệ qua một kênh tiếp nhận được doanh nghiệp sử dụng.
- Actor: Khách hàng / Người đại diện.
- Role thực hiện: ROLE-CRM.
- Role giám sát, xử lý ngoại lệ: ROLE-OPS-MGR.

### 4.2. Đầu vào

- Thông tin khách hàng hoặc người liên hệ.
- Mô tả vấn đề/nhu cầu dịch vụ.
- Địa chỉ thực hiện và thông tin tiếp cận địa điểm.
- Thông tin thiết bị: loại, mã/serial nếu có, tình trạng, hình ảnh/tài liệu nếu khách cung cấp.
- Thời gian mong muốn và phương thức liên hệ.
- Nguồn tiếp nhận và thông tin đồng ý xử lý dữ liệu theo quy trình áp dụng.

### 4.3. Luồng xử lý

| Bước | Người thực hiện | Hoạt động | Kết quả / kiểm soát |
|---|---|---|---|
| 1 | ROLE-CRM | Tìm kiếm khách hàng theo thông tin nhận diện để tránh tạo trùng | Chọn hồ sơ phù hợp hoặc đánh dấu cần xác minh |
| 2 | ROLE-CRM | Tạo/cập nhật hồ sơ khách hàng và người liên hệ | Lưu thông tin, nguồn và lịch sử thay đổi |
| 3 | ROLE-CRM | Chọn hoặc tạo địa điểm dịch vụ thuộc khách hàng | Địa điểm có địa chỉ và thông tin liên hệ tại chỗ |
| 4 | ROLE-CRM | Ghi nhận thiết bị liên quan nếu có | Thiết bị gắn với địa điểm; không bắt buộc nếu dịch vụ không gắn thiết bị |
| 5 | ROLE-CRM | Ghi nhận mô tả yêu cầu, mức độ ưu tiên theo tiêu chí được duyệt và thời gian mong muốn | Tạo mã yêu cầu dịch vụ |
| 6 | ROLE-CRM | Kiểm tra thông tin bắt buộc và xác nhận đã tiếp nhận với khách | Khách biết yêu cầu đã được ghi nhận |
| 7 | ROLE-CRM / ROLE-OPS-MGR | Chuyển yêu cầu đến khảo sát/báo giá hoặc đóng/từ chối có lý do | Có người/đơn vị tiếp nhận bước tiếp theo |

### 4.4. Trạng thái đề xuất

- Mới tiếp nhận.
- Chờ bổ sung thông tin.
- Đã xác minh.
- Chờ khảo sát/báo giá.
- Đang xử lý.
- Đã chuyển thành cơ hội/báo giá.
- Đã đóng.
- Từ chối tiếp nhận.

Tên trạng thái cuối cùng và điều kiện chuyển cần được doanh nghiệp xác nhận.

### 4.5. Chứng từ và dữ liệu

- Hồ sơ khách hàng.
- Người liên hệ và phạm vi đại diện.
- Hồ sơ địa điểm.
- Hồ sơ thiết bị (nếu có).
- Phiếu/yêu cầu dịch vụ.
- Tệp, hình ảnh và lịch sử trao đổi (nếu có).

### 4.6. Kết thúc và ngoại lệ

Kết thúc khi yêu cầu đủ thông tin để chuyển khảo sát/báo giá, hoặc được đóng/từ chối với lý do và người xác nhận.

Ngoại lệ:
- Khách hàng trùng hoặc không xác minh được: không tạo hồ sơ mới một cách mù quáng; đưa vào hàng chờ xác minh.
- Thiếu địa chỉ/thông tin liên hệ: chuyển Chờ bổ sung thông tin.
- Ngoài phạm vi dịch vụ: ROLE-CRM ghi nhận lý do, ROLE-OPS-MGR xử lý nếu cần ngoại lệ.
- Yêu cầu nguy hiểm/khẩn cấp: hướng dẫn khách thực hiện biện pháp an toàn phù hợp trong phạm vi được phép, chuyển người có chuyên môn; không cam kết thời gian hoặc phương án khi chưa đánh giá.

## 5. BP-02 — Khảo sát và báo giá

### 5.1. Mục tiêu và điều kiện bắt đầu

- Bắt đầu khi yêu cầu dịch vụ đã được xác minh và được chuyển khảo sát/báo giá.
- Role chính: ROLE-SURVEY.
- Phối hợp: ROLE-CRM, ROLE-TEAM-LEAD, ROLE-OPS-MGR, ROLE-ACCOUNTANT khi cần kiểm tra chi phí/điều kiện thanh toán.
- Khách hàng tham gia cung cấp điều kiện tiếp cận và xác nhận báo giá.

### 5.2. Đầu vào

- Yêu cầu dịch vụ đã xác minh.
- Hồ sơ khách hàng, địa điểm, thiết bị.
- Danh mục dịch vụ và bảng giá/định mức đã được doanh nghiệp phê duyệt (nếu có).
- Năng lực kỹ thuật và thông tin khảo sát.
- Chính sách phí kiểm tra, điều kiện thanh toán và bảo hành đã được phê duyệt.

### 5.3. Luồng xử lý

| Bước | Người thực hiện | Hoạt động | Kết quả / kiểm soát |
|---|---|---|---|
| 1 | ROLE-SURVEY | Xác định có cần khảo sát tại chỗ hay có thể báo giá từ xa | Lưu căn cứ lựa chọn |
| 2 | ROLE-SURVEY | Lập lịch khảo sát, phối hợp ROLE-DISPATCH nếu cần nhân sự | Lịch khảo sát được ghi nhận |
| 3 | ROLE-SURVEY / ROLE-TEAM-LEAD | Khảo sát hiện trạng, thiết bị, phạm vi, rủi ro và khả năng tiếp cận | Biên bản khảo sát, hình ảnh, ghi chú |
| 4 | ROLE-SURVEY | Xác định hạng mục, khối lượng, nhân công, vật tư, chi phí liên quan | Bảng cấu thành giá có căn cứ |
| 5 | ROLE-SURVEY | Lập báo giá và điều kiện: phạm vi, phần loại trừ, thời hạn hiệu lực, phí kiểm tra, thanh toán, bảo hành | Tạo phiên bản báo giá |
| 6 | Người có thẩm quyền | Kiểm tra/phê duyệt nếu báo giá thuộc trường hợp phải duyệt theo chính sách | Ghi người duyệt, thời điểm và căn cứ |
| 7 | ROLE-CRM / ROLE-SURVEY | Gửi báo giá và giải thích điều kiện cho khách | Ghi nhận phiên bản đã gửi |
| 8 | Khách hàng; ROLE-CRM ghi nhận | Khách đồng ý, yêu cầu sửa hoặc từ chối | Ghi nhận phản hồi có bằng chứng |
| 9 | ROLE-SURVEY | Nếu thay đổi, tạo phiên bản mới; không ghi đè bản đã gửi/được chấp thuận | Lưu lịch sử version |

### 5.4. Trạng thái đề xuất

- Chờ khảo sát.
- Đã lên lịch khảo sát.
- Đang khảo sát.
- Chờ lập báo giá.
- Nháp.
- Chờ phê duyệt.
- Đã gửi khách.
- Khách yêu cầu điều chỉnh.
- Khách đã chấp thuận.
- Khách từ chối.
- Hết hiệu lực.
- Đã hủy.

### 5.5. Chứng từ và dữ liệu

- Lịch khảo sát.
- Biên bản khảo sát và bằng chứng hiện trường.
- Bảng khối lượng/hạng mục.
- Bảng tính giá nội bộ (nếu doanh nghiệp sử dụng).
- Báo giá và toàn bộ phiên bản.
- Bằng chứng gửi/nhận và phản hồi chấp thuận của khách.
- Điều kiện thanh toán, phí kiểm tra và bảo hành được thông báo.

### 5.6. Kết thúc và ngoại lệ

Kết thúc khi báo giá được khách chấp thuận và chuyển BP-03, hoặc bị từ chối/hết hiệu lực/đóng có lý do.

Ngoại lệ:
- Khách từ chối sửa: chỉ thu phí kiểm tra nếu chính sách áp dụng đã được thông báo trước và khách đồng ý; nếu khách đồng ý sửa thì việc miễn/khấu trừ phí tuân theo chính sách đã thông báo.
- Không thể khảo sát an toàn: dừng khảo sát, ghi nhận lý do và báo ROLE-OPS-MGR.
- Không đủ thông tin để định giá: giữ trạng thái chờ bổ sung, không tự ước lượng thành giá đã cam kết.
- Báo giá thay đổi: tạo version mới, yêu cầu khách chấp thuận lại phần thay đổi.
- Chiết khấu/giảm giá vượt quyền: chờ người có thẩm quyền duyệt; chưa gửi như giá cuối cùng.

## 6. BP-03 — Xác nhận hợp đồng và tạo Work Order

### 6.1. Mục tiêu và điều kiện bắt đầu

Bắt đầu khi khách đã chấp thuận báo giá hoặc có hợp đồng/căn cứ giao việc hợp lệ theo quy định doanh nghiệp.

Role chính: ROLE-CRM, ROLE-OPS-MGR, ROLE-DISPATCH. Phối hợp ROLE-SURVEY và ROLE-ACCOUNTANT.

### 6.2. Đầu vào

- Báo giá/version được khách chấp thuận hoặc hợp đồng/phụ lục.
- Thông tin khách hàng, địa điểm, thiết bị.
- Phạm vi, khối lượng, giá trị, thời gian dự kiến.
- Điều kiện thanh toán, tiền cần thu trước (nếu có), bảo hành và điều kiện nghiệm thu.
- Các yêu cầu an toàn/tiếp cận đặc biệt.

### 6.3. Luồng xử lý

| Bước | Người thực hiện | Hoạt động | Kết quả / kiểm soát |
|---|---|---|---|
| 1 | ROLE-CRM | Kiểm tra bằng chứng khách chấp thuận đúng phiên bản báo giá | Không tạo lệnh từ báo giá chưa được chấp thuận |
| 2 | ROLE-CRM / ROLE-OPS-MGR | Kiểm tra thông tin hợp đồng, phạm vi, điều kiện thanh toán và nghĩa vụ hai bên | Hồ sơ hợp đồng/căn cứ thực hiện hợp lệ |
| 3 | Người có thẩm quyền | Phê duyệt hợp đồng/ngoại lệ theo phân quyền | Lưu dấu vết phê duyệt |
| 4 | ROLE-DISPATCH | Tạo Work Order từ báo giá/hợp đồng đã xác nhận | Work Order có liên kết nguồn |
| 5 | ROLE-DISPATCH | Chia hạng mục công việc, địa điểm, thiết bị, yêu cầu kỹ năng, thời lượng dự kiến và điều kiện hoàn thành | Phạm vi thực hiện có cấu trúc |
| 6 | ROLE-OPS-MGR | Kiểm tra khả năng đáp ứng nguồn lực và điều kiện vận hành | Cho phép lập lịch hoặc trả lại để bổ sung |
| 7 | ROLE-DISPATCH | Chuyển Work Order sang bước lập lịch | Có hàng đợi điều phối |

### 6.4. Trạng thái đề xuất

- Nháp.
- Chờ xác nhận căn cứ.
- Chờ phê duyệt.
- Sẵn sàng lập lịch.
- Đã lên lịch.
- Đang thực hiện.
- Tạm dừng.
- Chờ nghiệm thu.
- Hoàn thành.
- Đóng.
- Hủy.

Đây là vòng đời Work Order mức khung. Trạng thái thanh toán và vật tư phải quản lý riêng.

### 6.5. Chứng từ và dữ liệu

- Báo giá được chấp thuận.
- Hợp đồng/phụ lục hoặc căn cứ giao việc.
- Work Order.
- Danh sách hạng mục và tiêu chí hoàn thành.
- Kế hoạch thanh toán/thu trước.
- Yêu cầu vật tư và kỹ năng.
- Điều kiện bảo hành, nghiệm thu và an toàn.

### 6.6. Kết thúc và ngoại lệ

Kết thúc khi Work Order hợp lệ được tạo và chuyển điều phối.

Ngoại lệ:
- Không có bằng chứng chấp thuận: không phát hành Work Order thực hiện; yêu cầu bổ sung xác nhận.
- Hợp đồng/báo giá hết hiệu lực: chuyển khảo sát/báo giá để xử lý lại.
- Thông tin phạm vi mâu thuẫn: tạm dừng tạo lệnh và yêu cầu làm rõ.
- Khách thay đổi/hủy: ghi nhận yêu cầu, đánh giá chi phí đã phát sinh và xin phê duyệt xử lý theo hợp đồng/policy.
- Một hợp đồng có nhiều địa điểm/hạng mục: tạo các Work Order liên kết cùng hợp đồng; không gộp làm mất khả năng theo dõi từng lần thực hiện.

## 7. BP-04 — Lập lịch và điều phối kỹ thuật viên

### 7.1. Mục tiêu và điều kiện bắt đầu

Bắt đầu khi Work Order ở trạng thái sẵn sàng lập lịch. Mục tiêu là bố trí nhân sự phù hợp với kỹ năng, lịch làm, khu vực, thời lượng và điều kiện công việc.

Role chính: ROLE-DISPATCH. Phối hợp ROLE-OPS-MGR, ROLE-TEAM-LEAD và ROLE-TECH.

### 7.2. Đầu vào

- Work Order và hạng mục công việc.
- Kỹ năng/cấp bậc cần thiết.
- Lịch làm, ca, ngày nghỉ và tình trạng sẵn sàng của nhân viên.
- Khu vực, thời gian di chuyển và điều kiện hiện trường.
- Số lượng nhân sự cần thiết, giờ định mức và thời lượng dự kiến.
- Vật tư, thiết bị, công cụ và điều kiện tiếp cận.

### 7.3. Luồng xử lý

| Bước | Người thực hiện | Hoạt động | Kết quả / kiểm soát |
|---|---|---|---|
| 1 | ROLE-DISPATCH | Kiểm tra Work Order đủ điều kiện điều phối | Lệnh có phạm vi, địa điểm, thời hạn và yêu cầu rõ |
| 2 | ROLE-DISPATCH | Xác định yêu cầu kỹ năng, cấp bậc, số người và thời lượng dự kiến | Tiêu chí phân công |
| 3 | ROLE-DISPATCH | Kiểm tra lịch/ca, tải công việc, khu vực và năng lực nhân sự | Danh sách nhân sự phù hợp |
| 4 | ROLE-DISPATCH | Đề xuất đội và thành viên; kiểm tra xung đột lịch | Phương án phân công |
| 5 | ROLE-TEAM-LEAD | Xác nhận khả năng nhận việc và yêu cầu chuẩn bị | Phản hồi nhận/không nhận, lý do |
| 6 | ROLE-DISPATCH | Chốt lịch, địa điểm, thành viên, thời gian và hướng dẫn | Lịch/phân công được phát hành |
| 7 | ROLE-TECH | Xác nhận đã nhận nhiệm vụ theo kênh được hỗ trợ | Có dấu vết tiếp nhận |
| 8 | ROLE-DISPATCH | Theo dõi thay đổi lịch, vắng mặt, trễ hoặc xung đột | Cập nhật và thông báo bên liên quan |

### 7.4. Trạng thái đề xuất

- Chờ điều phối.
- Đang lập lịch.
- Chờ xác nhận đội.
- Đã phân công.
- Đã xác nhận nhận việc.
- Cần điều phối lại.
- Hoãn lịch.
- Hủy lịch.

### 7.5. Chứng từ và dữ liệu

- Lịch làm/ca.
- Bảng phân công.
- Yêu cầu kỹ năng và nhân lực.
- Xác nhận nhận việc.
- Lịch sử đổi lịch, đổi đội và lý do.
- Thông báo cho khách (nếu áp dụng).

### 7.6. Kết thúc và ngoại lệ

Kết thúc khi đội và thành viên được phân công, lịch được xác nhận và các bên cần thiết được thông báo.

Ngoại lệ:
- Không có nhân sự phù hợp: báo ROLE-OPS-MGR để ưu tiên lại, đổi lịch hoặc xem xét phương án hợp lệ khác; không tự động giao cho người thiếu kỹ năng bắt buộc.
- Nhân viên nghỉ đột xuất: tạo sự kiện cần điều phối lại, lưu lịch sử thay đổi.
- Trùng lịch/quá tải: không cho xác nhận lịch xung đột nếu chưa có xử lý được duyệt.
- Khách đổi lịch/không có mặt: cập nhật lịch và ghi nhận chi phí/chính sách liên quan nếu có.
- Công việc nguy hiểm hoặc cần chuyên môn ngoài năng lực đội: dừng phân công và chuyển quản lý đánh giá.

## 8. BP-05 — Mua hàng, nhập kho và cấp phát vật tư

### 8.1. Mục tiêu và điều kiện bắt đầu

Bắt đầu khi Work Order hoặc kế hoạch vận hành phát sinh nhu cầu vật tư. Quy trình bao gồm kiểm tra tồn, mua hàng khi thiếu, nhận hàng, nhập kho, cấp phát, ghi nhận nhận hàng bởi kỹ thuật viên và hoàn trả.

Role chính: ROLE-WH, ROLE-PROC. Phối hợp ROLE-DISPATCH, ROLE-TEAM-LEAD, ROLE-TECH, ROLE-ACCOUNTANT và người phê duyệt.

### 8.2. Đầu vào

- Nhu cầu vật tư gắn với Work Order/hạng mục.
- Danh mục vật tư, đơn vị tính và yêu cầu kỹ thuật.
- Tồn kho khả dụng và vật tư đã được giữ chỗ.
- Nhà cung cấp, báo giá, điều kiện giao hàng.
- Ngưỡng phê duyệt mua hàng và ngân sách được duyệt (nếu có).

### 8.3. Luồng xử lý

| Bước | Người thực hiện | Hoạt động | Kết quả / kiểm soát |
|---|---|---|---|
| 1 | ROLE-TEAM-LEAD / ROLE-TECH | Đề xuất vật tư theo hạng mục và số lượng dự kiến | Yêu cầu vật tư có Work Order tham chiếu |
| 2 | ROLE-WH | Kiểm tra tồn khả dụng, vật tư giữ chỗ và vị trí kho | Kết quả đủ/thiếu/chờ xác minh |
| 3 | ROLE-WH / ROLE-DISPATCH | Giữ chỗ hoặc lập đề nghị cấp phát phần đủ tồn | Nhu cầu được đáp ứng từ kho nếu phù hợp |
| 4 | ROLE-PROC | Với phần thiếu, kiểm tra thông tin và lập yêu cầu mua | Đề nghị mua có căn cứ |
| 5 | Người có thẩm quyền | Phê duyệt yêu cầu mua theo Approval Matrix | Lưu người duyệt và giới hạn được duyệt |
| 6 | ROLE-PROC | Lấy báo giá, so sánh nhà cung cấp và lập đơn mua | Hồ sơ lựa chọn NCC và PO |
| 7 | Người có thẩm quyền | Phê duyệt PO khi thuộc trường hợp phải duyệt | PO được phép phát hành |
| 8 | ROLE-WH | Nhận hàng, kiểm đếm, kiểm tra chất lượng và đối chiếu PO | Phiếu nhận/biên bản sai lệch |
| 9 | ROLE-WH | Lập chứng từ nhập kho đối với hàng đạt điều kiện | Tăng tồn kho theo chứng từ hợp lệ |
| 10 | ROLE-ACCOUNTANT | Kiểm tra hóa đơn/chứng từ và đối chiếu công nợ NCC | Hồ sơ phải trả được ghi nhận |
| 11 | ROLE-WH | Soạn, xuất và bàn giao vật tư cho đội/người nhận | Phiếu xuất/cấp phát và người nhận |
| 12 | ROLE-TECH / ROLE-TEAM-LEAD | Xác nhận vật tư thực nhận | Số lượng nhận và chênh lệch được ghi |
| 13 | ROLE-TECH / ROLE-TEAM-LEAD | Ghi nhận lượng dùng, dư, hỏng và hoàn trả | Vật tư được phân loại theo trạng thái thực tế |
| 14 | ROLE-WH | Nhận lại vật tư hoàn trả, kiểm tra và nhập lại kho nếu đủ điều kiện | Chứng từ hoàn trả và trạng thái vật tư |
| 15 | ROLE-WH / ROLE-ACCOUNTANT | Đối chiếu xuất, nhận, dùng, hoàn trả và chênh lệch | Báo cáo đối soát theo Work Order |

### 8.4. Trạng thái đề xuất

Các vòng đời cần tách riêng:
- Yêu cầu vật tư: Nháp → Đã gửi → Chờ kiểm tra tồn → Đủ tồn/Một phần/Thiếu → Đã xử lý/Đóng.
- Yêu cầu mua/PO: Nháp → Chờ duyệt → Đã duyệt → Đã gửi NCC → Giao một phần/Đã giao → Đóng/Hủy.
- Nhận hàng: Chờ nhận → Đã nhận một phần/Đã nhận đủ → Có sai lệch → Chờ xử lý.
- Cấp phát: Chờ soạn → Đã xuất → Đã bàn giao → Đã xác nhận nhận.
- Vật tư theo Work Order: Đã cấp → Đã nhận → Đã sử dụng/Hoàn trả/Hỏng/Chờ xác minh.

### 8.5. Chứng từ và dữ liệu

- Yêu cầu vật tư.
- Phiếu kiểm tra tồn/giữ chỗ.
- Đề nghị mua hàng.
- Báo giá nhà cung cấp và bảng so sánh.
- Đơn mua hàng (PO).
- Phiếu nhận hàng/biên bản kiểm nhận.
- Hóa đơn và chứng từ NCC.
- Phiếu nhập kho.
- Phiếu xuất kho/cấp phát.
- Xác nhận nhận vật tư.
- Phiếu hoàn trả/điều chuyển/điều chỉnh.
- Biên bản kiểm kê và đối soát vật tư.

### 8.6. Kết thúc và ngoại lệ

Kết thúc đối với nhu cầu Work Order khi vật tư cần thiết đã được cấp và xác nhận, hoặc phần thiếu có phương án xử lý được duyệt. Đối với mua hàng, kết thúc khi hàng, chứng từ và công nợ được đối chiếu theo phạm vi giao dịch.

Ngoại lệ:
- Tồn kho hệ thống khác thực tế: tạo yêu cầu kiểm tra/kiểm kê; không tự sửa số tồn.
- Hàng giao thiếu, thừa, sai quy cách hoặc hỏng: lập biên bản, cách ly hàng không đạt và xử lý với NCC.
- NCC giao trễ: cập nhật ETA, đánh giá ảnh hưởng lịch Work Order và báo điều phối.
- Vật tư thừa: ghi nhận hoàn trả, không coi là tiêu hao.
- Vật tư hỏng: ghi nhận nguyên nhân và trạng thái; không tự động quy trách nhiệm cá nhân.
- Mua khẩn cấp: chỉ xử lý theo cơ chế ngoại lệ được doanh nghiệp phê duyệt; ngưỡng và người duyệt chưa xác định.
- Một người vừa tạo yêu cầu mua vừa tự duyệt hoặc vừa mua vừa xác nhận độc lập nhận hàng: áp dụng SoD/kiểm soát bù theo BA-02.

## 9. BP-06 — Thực hiện dịch vụ và ghi nhận giờ công

### 9.1. Mục tiêu và điều kiện bắt đầu

Bắt đầu khi Work Order đã được phân công và đội đã nhận nhiệm vụ, vật tư/công cụ và điều kiện an toàn cần thiết đã sẵn sàng.

Role chính: ROLE-TECH và ROLE-TEAM-LEAD. Phối hợp ROLE-DISPATCH, ROLE-OPS-MGR, ROLE-WH.

### 9.2. Đầu vào

- Work Order và phạm vi đã được chấp thuận.
- Lịch/phân công và thông tin liên hệ.
- Hướng dẫn kỹ thuật, tiêu chí nghiệm thu.
- Vật tư/công cụ và xác nhận bàn giao.
- Quy định an toàn và điều kiện hiện trường.

### 9.3. Luồng xử lý

| Bước | Người thực hiện | Hoạt động | Kết quả / kiểm soát |
|---|---|---|---|
| 1 | ROLE-TEAM-LEAD / ROLE-TECH | Kiểm tra lệnh, địa điểm, phạm vi và điều kiện thực hiện | Xác nhận sẵn sàng hoặc báo vướng mắc |
| 2 | ROLE-TECH | Ghi nhận bắt đầu công việc theo cơ chế chấm công/ghi nhận thời gian | Mốc thời gian bắt đầu có người ghi |
| 3 | ROLE-TEAM-LEAD | Phân chia hạng mục cho thành viên trong đội | Phân công chi tiết có thể truy vết |
| 4 | ROLE-TECH | Thực hiện công việc theo phạm vi được duyệt | Nhật ký công việc và bằng chứng |
| 5 | ROLE-TECH | Ghi nhận thời gian thực tế theo người và Work Order | Actual hours riêng từng nhân viên |
| 6 | ROLE-TECH | Ghi nhận vật tư thực dùng, vật tư dư, hỏng và nhu cầu bổ sung | Dữ liệu tiêu hao thực tế, không suy ra từ phiếu xuất |
| 7 | ROLE-TEAM-LEAD | Kiểm tra tiến độ, chất lượng và điều kiện an toàn | Xác nhận nội bộ hoặc yêu cầu khắc phục |
| 8 | ROLE-TECH / ROLE-TEAM-LEAD | Nếu phát sinh ngoài phạm vi, dừng phần phát sinh và lập yêu cầu thay đổi | Hồ sơ phát sinh chuyển BP-07 |
| 9 | ROLE-TECH | Ghi nhận kết thúc công việc và thời gian kết thúc | Mốc kết thúc và trạng thái thực hiện |
| 10 | ROLE-TEAM-LEAD | Kiểm tra hồ sơ, xác nhận đội đã hoàn thành phần việc | Chuyển chờ nghiệm thu hoặc tiếp tục xử lý |

### 9.4. Trạng thái đề xuất

- Chờ bắt đầu.
- Đang thực hiện.
- Tạm dừng.
- Chờ vật tư.
- Chờ khách/điều kiện hiện trường.
- Chờ phê duyệt phát sinh.
- Hoàn thành nội bộ.
- Chờ nghiệm thu.
- Không thể tiếp tục.
- Hủy theo quyết định.

### 9.5. Chứng từ và dữ liệu

- Nhật ký thực hiện Work Order.
- Mốc thời gian bắt đầu/kết thúc và giờ công theo nhân viên.
- Bảng phân công thành viên/hạng mục.
- Nhật ký vật tư sử dụng, dư, hỏng, hoàn trả.
- Hình ảnh/bằng chứng trước-trong-sau nếu phù hợp.
- Biên bản sự cố, dừng việc hoặc phát sinh.
- Lý do chênh lệch actual hours so với standard hours.

### 9.6. Kết thúc và ngoại lệ

Kết thúc khi đội xác nhận hoàn thành nội bộ, hồ sơ bắt buộc được ghi nhận và chuyển nghiệm thu; chưa được xem là đã nghiệm thu với khách.

Ngoại lệ:
- Hiện trường không an toàn: dừng công việc, bảo đảm an toàn trong phạm vi chuyên môn và báo ROLE-TEAM-LEAD/ROLE-OPS-MGR.
- Thiếu vật tư: chuyển trạng thái chờ vật tư, tạo yêu cầu bổ sung.
- Khách yêu cầu làm thêm: không thực hiện phần ngoài phạm vi trước khi có báo giá/đồng ý theo BP-07.
- Thiết bị/hiện trạng khác khảo sát: ghi bằng chứng, đánh giá lại phạm vi và giá.
- Chờ khách hoặc bên thứ ba: ghi nhận khoảng thời gian và nguyên nhân riêng, không gộp vào thời gian thao tác kỹ thuật.
- Giờ công vượt định mức: ghi nguyên nhân; định mức phục vụ so sánh và lập kế hoạch, không tự động kết luận nhân viên làm sai hoặc trừ lương.
- Nhân viên không thể hoàn thành: trưởng đội đánh giá, điều phối lại nguồn lực và ghi nhận phần việc còn lại.

## 10. BP-07 — Nghiệm thu và xử lý phát sinh

### 10.1. Mục tiêu và điều kiện bắt đầu

Bắt đầu khi đội hoàn thành nội bộ hoặc có phát sinh cần khách xác nhận. Mục tiêu là xác nhận kết quả thực hiện so với phạm vi, ghi nhận phần chưa thống nhất và chỉ cho phép thay đổi phạm vi theo chấp thuận hợp lệ.

Role chính: ROLE-TEAM-LEAD, ROLE-OPS-MGR. Phối hợp ROLE-SURVEY, ROLE-CRM, ROLE-QA-WARRANTY, ROLE-TECH và khách hàng.

### 10.2. Đầu vào

- Work Order và phạm vi đã duyệt.
- Báo giá/hợp đồng và version được chấp thuận.
- Nhật ký thực hiện, giờ công và vật tư.
- Tiêu chí nghiệm thu và bằng chứng.
- Hồ sơ phát sinh (nếu có).

### 10.3. Luồng xử lý

| Bước | Người thực hiện | Hoạt động | Kết quả / kiểm soát |
|---|---|---|---|
| 1 | ROLE-TEAM-LEAD | Kiểm tra hoàn thành nội bộ, chất lượng và hồ sơ | Sẵn sàng nghiệm thu hoặc yêu cầu sửa nội bộ |
| 2 | ROLE-TEAM-LEAD / ROLE-CRM | Thông báo khách và tổ chức nghiệm thu theo điều kiện đã thỏa thuận | Có lịch/biên bản làm việc |
| 3 | Khách hàng / Người đại diện | Kiểm tra kết quả và xác nhận hoặc ghi ý kiến chưa đồng thuận | Chữ ký/xác nhận hoặc ý kiến được lưu |
| 4 | ROLE-TEAM-LEAD | Đối chiếu từng hạng mục với phạm vi được duyệt | Kết quả đạt/chưa đạt theo hạng mục |
| 5 | ROLE-TECH / ROLE-TEAM-LEAD | Nếu có lỗi thuộc phạm vi đã cam kết, lập yêu cầu khắc phục | Chuyển xử lý chất lượng/bảo hành tùy thời điểm và điều kiện |
| 6 | ROLE-SURVEY | Nếu phát sinh ngoài phạm vi, đánh giá công việc, vật tư, giá và thời gian bổ sung | Báo giá/version phát sinh |
| 7 | Người có thẩm quyền / Khách hàng | Phê duyệt nội bộ và khách chấp thuận phát sinh trước khi thực hiện | Có bằng chứng chấp thuận |
| 8 | ROLE-DISPATCH / ROLE-TEAM-LEAD | Bố trí nguồn lực thực hiện phần phát sinh đã duyệt | Cập nhật lịch/Work Order liên quan |
| 9 | ROLE-TEAM-LEAD | Hoàn tất kiểm tra và lập biên bản nghiệm thu cuối cùng | Trạng thái nghiệm thu được ghi nhận |
| 10 | ROLE-CRM / ROLE-ACCOUNTANT | Chuyển thông tin nghiệm thu và giá trị cuối cùng sang BP-08 | Căn cứ xác định khoản phải thu |

### 10.4. Trạng thái đề xuất

- Chờ nghiệm thu.
- Đã lên lịch nghiệm thu.
- Nghiệm thu đạt.
- Nghiệm thu đạt một phần.
- Chưa đạt / cần khắc phục.
- Khách chưa xác nhận.
- Có tranh chấp.
- Chờ báo giá phát sinh.
- Chờ khách duyệt phát sinh.
- Đã nghiệm thu cuối cùng.

### 10.5. Chứng từ và dữ liệu

- Checklist nghiệm thu.
- Biên bản nghiệm thu theo hạng mục.
- Xác nhận của khách/người đại diện.
- Ý kiến chưa đồng thuận và bằng chứng.
- Yêu cầu thay đổi/phát sinh.
- Báo giá phát sinh và version được chấp thuận.
- Biên bản khắc phục/làm lại.
- Giá trị cuối cùng được xác nhận.

### 10.6. Kết thúc và ngoại lệ

Kết thúc khi các hạng mục được nghiệm thu hoặc có biên bản ghi rõ phần đạt, phần chưa đạt, trách nhiệm xử lý và bước tiếp theo.

Ngoại lệ:
- Khách không có mặt: ghi nhận việc không thể nghiệm thu, liên hệ và đặt lịch lại; không tự coi là khách đã nghiệm thu nếu chưa có căn cứ hợp lệ.
- Khách từ chối ký: ghi nhận lý do, bằng chứng và chuyển ROLE-OPS-MGR xử lý.
- Nghiệm thu một phần: chỉ xác nhận phần đủ điều kiện; phần còn lại tiếp tục mở.
- Phát sinh ngoài phạm vi: lập báo giá/version mới và lấy chấp thuận trước khi thực hiện.
- Phần việc chưa đạt: xác định nguyên nhân và phương án khắc phục; không chuyển thành nghiệm thu hoàn tất chỉ để đóng lệnh.
- Tranh chấp: chuyển quy trình khiếu nại/giải quyết theo hợp đồng, giữ nguyên bằng chứng và lịch sử trao đổi.

## 11. BP-08 — Thu tiền, công nợ và quyết toán

### 11.1. Mục tiêu và điều kiện bắt đầu

Bắt đầu khi phát sinh nghĩa vụ thanh toán theo điều khoản đã thỏa thuận, khi cần thu trước, khi đến mốc thanh toán hoặc sau nghiệm thu.

Role chính: ROLE-ACCOUNTANT và ROLE-CASHIER. Phối hợp ROLE-CRM, ROLE-OPS-MGR, ROLE-TECH nếu được giao thu tiền và người có thẩm quyền phê duyệt.

### 11.2. Đầu vào

- Báo giá/hợp đồng và điều khoản thanh toán.
- Yêu cầu thu trước hoặc giá trị cuối cùng sau nghiệm thu.
- Biên bản nghiệm thu và hồ sơ phát sinh được chấp thuận.
- Thông tin khoản đã thu, khoản còn phải thu.
- Chứng từ chi phí, tạm ứng, vật tư, giờ công và hóa đơn NCC.

### 11.3. Luồng xử lý

| Bước | Người thực hiện | Hoạt động | Kết quả / kiểm soát |
|---|---|---|---|
| 1 | ROLE-ACCOUNTANT | Kiểm tra căn cứ thu: điều khoản hợp đồng/báo giá hoặc nghiệm thu | Xác định mốc và số tiền cần thu |
| 2 | ROLE-ACCOUNTANT | Ghi nhận khoản phải thu/đề nghị thanh toán và phần khách đã trả trước | Số dư phải thu được tính từ giao dịch có căn cứ |
| 3 | ROLE-CRM / ROLE-ACCOUNTANT | Thông báo khách về số tiền, hạn và phương thức thanh toán | Có lịch sử thông báo |
| 4 | Khách hàng / ROLE-TECH nếu được giao | Thực hiện thanh toán qua phương thức được chấp nhận | Có chứng từ hoặc tham chiếu giao dịch |
| 5 | ROLE-CASHIER / ROLE-ACCOUNTANT | Với tiền mặt, lập phiếu thu và xác nhận người nhận; với chuyển khoản, chờ xác nhận giao dịch | Phân biệt tiền đã nhận và giao dịch chờ xác minh |
| 6 | ROLE-TECH / ROLE-TEAM-LEAD | Nếu thu hộ tại hiện trường, ghi nhận số tiền, khách, Work Order và bàn giao theo policy khu vực/ca | Có chuỗi bàn giao tiền |
| 7 | ROLE-CASHIER / ROLE-ACCOUNTANT | Đối chiếu số tiền bàn giao, phiếu thu, giao dịch ngân hàng và khoản phải thu | Ghi nhận chênh lệch cần xử lý |
| 8 | ROLE-ACCOUNTANT | Theo dõi số còn nợ, tuổi nợ và lịch sử nhắc thanh toán | Công nợ được cập nhật |
| 9 | ROLE-ACCOUNTANT | Tập hợp chi phí nhân công, vật tư đã sử dụng, di chuyển, chi phí trực tiếp và chi phí chung theo quy tắc được duyệt | Hồ sơ giá vốn/chi phí theo Work Order |
| 10 | ROLE-ACCOUNTANT | Đối chiếu tạm ứng: chứng từ chi, phần hoàn lại, phần chi vượt hợp lệ | Tạm ứng được quyết toán hoặc còn mở |
| 11 | Người có thẩm quyền; ROLE-ACCOUNTANT thực hiện | Phê duyệt hoàn tiền/điều chỉnh nếu có | Liên kết khoản hoàn với giao dịch gốc |
| 12 | ROLE-ACCOUNTANT | Lập quyết toán Work Order và đóng công nợ khi đủ điều kiện | Báo cáo kết quả tài chính theo lệnh |

### 11.4. Trạng thái đề xuất

Các vòng đời riêng:
- Khoản phải thu: Chưa đến hạn → Đến hạn → Quá hạn → Đã thu một phần → Đã thu đủ → Điều chỉnh/Tranh chấp.
- Giao dịch thu: Nháp → Chờ xác nhận → Đã xác nhận → Bị từ chối/Hoàn tiền một phần/Hoàn tiền toàn bộ.
- Bàn giao tiền mặt: Chờ bàn giao → Đã bàn giao → Đã đối soát → Có chênh lệch cần xử lý.
- Tạm ứng: Đề nghị → Chờ duyệt → Đã chi → Chờ quyết toán → Đã quyết toán/Còn phải hoàn/Còn phải thanh toán.
- Quyết toán Work Order: Chưa tổng hợp → Đang đối chiếu → Chờ duyệt → Đã chốt.

### 11.5. Chứng từ và dữ liệu

- Đề nghị thanh toán/Thông báo khoản phải thu.
- Phiếu thu, chứng từ chuyển khoản và tham chiếu ngân hàng.
- Biên bản bàn giao tiền mặt.
- Bảng đối soát tiền.
- Sổ công nợ khách hàng.
- Phiếu chi/tạm ứng và bảng thanh toán tạm ứng.
- Chứng từ chi phí nhân công, vật tư và chi phí khác.
- Hồ sơ thanh toán nhà cung cấp.
- Chứng từ hoàn tiền/điều chỉnh.
- Bảng quyết toán Work Order.

### 11.6. Kết thúc và ngoại lệ

Kết thúc khi các khoản phải thu/đã thu, công nợ, chi phí và tạm ứng được đối chiếu, các khoản còn mở được ghi rõ và quyết toán được duyệt theo thẩm quyền.

Ngoại lệ:
- Khách trả trước: ghi nhận riêng khoản thu trước gắn khách hàng/Work Order; không tự động ghi nhận là doanh thu.
- Thanh toán nhiều lần: mỗi lần thu là giao dịch riêng, liên kết cùng khoản phải thu; số dư được cập nhật.
- Chuyển khoản chưa xác nhận: giữ trạng thái chờ xác minh, không đánh dấu đã thu.
- Kỹ thuật viên thu tiền mặt: tuân theo policy từng khu vực/ca; giới hạn giữ tiền, thời hạn bàn giao và người đối soát phải được doanh nghiệp xác nhận.
- Thiếu tiền bàn giao: lập biên bản/chênh lệch, kiểm tra chứng từ và xác minh; không tự động khấu trừ lương.
- Khách thanh toán thiếu hoặc quá hạn: theo dõi số dư và nhắc theo policy; không tự đóng công nợ.
- Hoàn tiền: phải có lý do, người duyệt, liên kết khoản thu gốc và trạng thái thực chi.
- Tạm ứng thiếu chứng từ: giữ khoản chưa quyết toán, yêu cầu bổ sung; không tự coi là chi phí hợp lệ.
- Giá vốn chưa đủ dữ liệu: đánh dấu chưa hoàn tất phân bổ, không tạo số liệu giả.
- Hóa đơn/thuế: xử lý theo quy định hiện hành và quy trình kế toán của doanh nghiệp; tài liệu này không thay thế tư vấn kế toán/thuế.

## 12. BP-09 — Bảo hành và khiếu nại

### 12.1. Mục tiêu và điều kiện bắt đầu

Bắt đầu khi khách gửi yêu cầu bảo hành, phản ánh chất lượng, khiếu nại hoặc khi nội bộ phát hiện vấn đề cần hậu kiểm.

Role chính: ROLE-QA-WARRANTY. Phối hợp ROLE-CRM, ROLE-OPS-MGR, ROLE-TEAM-LEAD, ROLE-TECH, ROLE-ACCOUNTANT và khách hàng.

### 12.2. Đầu vào

- Khách hàng, địa điểm, thiết bị và Work Order gốc.
- Báo giá/hợp đồng, điều kiện bảo hành và biên bản nghiệm thu.
- Mô tả vấn đề, thời điểm phát hiện và bằng chứng.
- Lịch sử xử lý trước đó.
- Chi phí dự kiến và mức độ ảnh hưởng.

### 12.3. Luồng xử lý

| Bước | Người thực hiện | Hoạt động | Kết quả / kiểm soát |
|---|---|---|---|
| 1 | ROLE-CRM / ROLE-QA-WARRANTY | Tiếp nhận phản ánh và tạo hồ sơ riêng | Mã khiếu nại/bảo hành |
| 2 | ROLE-QA-WARRANTY | Liên kết Work Order, thiết bị, hợp đồng và chính sách bảo hành | Có căn cứ tra cứu |
| 3 | ROLE-QA-WARRANTY | Phân loại: yêu cầu bảo hành, khiếu nại chất lượng, lỗi vận hành, yêu cầu ngoài bảo hành hoặc chưa xác định | Nhóm xử lý ban đầu |
| 4 | ROLE-QA-WARRANTY / ROLE-TEAM-LEAD | Đánh giá bằng chứng, yêu cầu khảo sát/kiểm tra nếu cần | Kết luận sơ bộ và phương án |
| 5 | ROLE-OPS-MGR / người có thẩm quyền | Duyệt phương án xử lý và nguồn lực/chi phí khi cần | Quyết định có dấu vết |
| 6 | ROLE-DISPATCH | Lập lịch kiểm tra/khắc phục và phân công đội | Lệnh xử lý liên kết hồ sơ gốc |
| 7 | ROLE-TECH / ROLE-TEAM-LEAD | Thực hiện kiểm tra, sửa chữa, làm lại hoặc biện pháp đã duyệt | Nhật ký và bằng chứng xử lý |
| 8 | ROLE-QA-WARRANTY | Xác nhận kết quả, lấy phản hồi khách và kiểm tra điều kiện đóng | Kết quả xử lý |
| 9 | ROLE-ACCOUNTANT | Ghi nhận chi phí, giảm giá/hoàn tiền nếu có phê duyệt | Giao dịch tài chính liên kết |
| 10 | ROLE-QA-WARRANTY | Đóng hồ sơ hoặc chuyển cấp xử lý nếu chưa thống nhất | Lịch sử và kết quả cuối |

### 12.4. Trạng thái đề xuất

- Mới tiếp nhận.
- Chờ phân loại.
- Chờ kiểm tra.
- Đang xác minh.
- Chờ phê duyệt phương án.
- Đã lên lịch xử lý.
- Đang xử lý.
- Chờ khách xác nhận.
- Đã giải quyết.
- Không thuộc phạm vi bảo hành.
- Từ chối có căn cứ.
- Đang tranh chấp.
- Đã đóng.

### 12.5. Chứng từ và dữ liệu

- Phiếu tiếp nhận khiếu nại/bảo hành.
- Hồ sơ Work Order gốc và điều kiện bảo hành.
- Bằng chứng hiện trạng.
- Biên bản kiểm tra/xác minh nguyên nhân.
- Phương án xử lý và phê duyệt.
- Work Order khắc phục/làm lại.
- Biên bản hoàn thành và xác nhận khách.
- Chứng từ giảm giá/hoàn tiền nếu có.
- Chi phí bảo hành/làm lại và nguyên nhân.

### 12.6. Kết thúc và ngoại lệ

Kết thúc khi kết quả xử lý được ghi nhận, khách đã được phản hồi và các nghĩa vụ liên quan được hoàn thành hoặc có quyết định đóng hồ sơ hợp lệ.

Ngoại lệ:
- Không đủ căn cứ xác định lỗi: chuyển xác minh, không tự kết luận lỗi do khách hoặc do kỹ thuật viên.
- Ngoài thời hạn/phạm vi bảo hành: giải thích căn cứ và có thể lập báo giá dịch vụ mới nếu khách đồng ý.
- Khách không đồng ý kết quả: giữ hồ sơ mở, chuyển ROLE-OPS-MGR xem xét.
- Có nguy cơ an toàn: ưu tiên dừng sử dụng/kiểm tra an toàn theo hướng dẫn chuyên môn.
- Làm lại nhiều lần: ghi nhận liên kết các lần xử lý, chi phí và nguyên nhân gốc để phân tích chất lượng.
- Hoàn tiền/giảm giá: chuyển BP-08 và tuân theo phê duyệt; không xử lý ngoài sổ giao dịch.

## 13. Các điểm kiểm soát liên quy trình

| Mã kiểm soát | Điểm kiểm soát | Quy trình | Bằng chứng cần lưu |
|---|---|---|---|
| PC-001 | Không tạo Work Order thực hiện khi thiếu căn cứ chấp thuận hợp lệ | BP-02, BP-03 | Version báo giá/hợp đồng và xác nhận |
| PC-002 | Thay đổi phạm vi/giá phải được duyệt nội bộ và khách chấp thuận trước khi làm | BP-02, BP-06, BP-07 | Version phát sinh, phê duyệt, xác nhận khách |
| PC-003 | Phân công phải xét kỹ năng, lịch và điều kiện an toàn | BP-04 | Tiêu chí và lịch phân công |
| PC-004 | Tách yêu cầu mua, phê duyệt, nhận hàng và thanh toán phù hợp SoD | BP-05, BP-08 | Người tạo/duyệt/nhận/đối soát |
| PC-005 | Tách xuất kho, nhận, sử dụng, hoàn trả và hỏng | BP-05, BP-06 | Phiếu kho và xác nhận thực tế |
| PC-006 | Ghi giờ công theo từng nhân viên và Work Order | BP-06 | Mốc thời gian và người xác nhận |
| PC-007 | Không tự động dùng giờ định mức để phạt hoặc khấu trừ lương | BP-06, BP-08 | Actual/standard hours và lý do chênh lệch |
| PC-008 | Chỉ xác nhận nghiệm thu theo bằng chứng và ý kiến khách | BP-07 | Biên bản/xác nhận/ý kiến khác biệt |
| PC-009 | Tách tiền trả trước, phải thu, đã thu và doanh thu theo bản chất | BP-08 | Chứng từ thu và đối tượng tham chiếu |
| PC-010 | Tiền mặt thu tại hiện trường phải có bàn giao và đối soát | BP-08 | Người thu, người nhận, thời điểm, số tiền |
| PC-011 | Hoàn tiền/điều chỉnh phải có phê duyệt và liên kết giao dịch gốc | BP-08, BP-09 | Phiếu hoàn/điều chỉnh |
| PC-012 | Khiếu nại/bảo hành có hồ sơ độc lập và liên kết Work Order gốc | BP-09 | Hồ sơ, bằng chứng và kết quả |

## 14. Quan hệ giữa quy trình và phân hệ

| Quy trình | Phân hệ nghiệp vụ liên quan |
|---|---|
| BP-01 | CRM |
| BP-02 | CRM, SRV, GOV |
| BP-03 | CRM, SRV, WO, GOV |
| BP-04 | WO, HR, LAB |
| BP-05 | INV, WO, FIN, GOV |
| BP-06 | WO, HR, LAB, INV |
| BP-07 | WO, SRV, WAR, FIN |
| BP-08 | FIN, INV, LAB, GOV |
| BP-09 | WAR, WO, CRM, FIN, GOV |

## 15. Vấn đề cần doanh nghiệp xác nhận

| Mã | Nội dung cần xác nhận | Ảnh hưởng |
|---|---|---|
| OPEN-BP-001 | Ngành dịch vụ cụ thể, loại dịch vụ và tiêu chí phân loại ưu tiên | BP-01, BP-02, BP-04 |
| OPEN-BP-002 | Kênh tiếp nhận chính thức và thông tin bắt buộc của từng kênh | BP-01 |
| OPEN-BP-003 | Trường hợp nào bắt buộc khảo sát tại chỗ; phí kiểm tra áp dụng theo tiêu chí nào | BP-02 |
| OPEN-BP-004 | Mẫu báo giá, thời hạn hiệu lực và cấp duyệt theo giá trị/loại dịch vụ | BP-02 |
| OPEN-BP-005 | Loại giao dịch nào bắt buộc hợp đồng; ai được ký/xác nhận | BP-03 |
| OPEN-BP-006 | Cách chia một hợp đồng thành nhiều Work Order và tiêu chí đóng/hủy | BP-03 |
| OPEN-BP-007 | Quy tắc ưu tiên điều phối, ca làm, khu vực và thời gian di chuyển | BP-04 |
| OPEN-BP-008 | Danh mục kỹ năng/cấp bậc và yêu cầu nhân sự tối thiểu theo dịch vụ | BP-04 |
| OPEN-BP-009 | Cấu trúc kho, kho xe/kho đội, giữ chỗ và cấp phát | BP-05 |
| OPEN-BP-010 | Hạn mức và người duyệt yêu cầu mua, PO, mua khẩn cấp | BP-05 |
| OPEN-BP-011 | Quy trình xử lý hàng không đạt, đổi trả và công nợ NCC | BP-05, BP-08 |
| OPEN-BP-012 | Phương pháp ghi nhận giờ công, làm thêm, thời gian chờ và nghỉ giữa ca | BP-06 |
| OPEN-BP-013 | Tiêu chí nghiệm thu, nghiệm thu một phần và xác nhận điện tử | BP-07 |
| OPEN-BP-014 | Điều kiện thu trước, tỷ lệ/số tiền, mốc thanh toán và hạn công nợ | BP-08 |
| OPEN-BP-015 | Policy tiền mặt theo khu vực/ca, hạn bàn giao và giới hạn giữ tiền | BP-08 |
| OPEN-BP-016 | Phương pháp phân bổ chi phí chung và phê duyệt quyết toán | BP-08 |
| OPEN-BP-017 | Thời hạn, phạm vi, loại trừ và quy trình bảo hành | BP-09 |
| OPEN-BP-018 | Thẩm quyền xử lý khiếu nại, giảm giá, hoàn tiền và tranh chấp | BP-07, BP-08, BP-09 |
| OPEN-BP-019 | Thời gian lưu trữ hồ sơ, hình ảnh, xác nhận và nhật ký | Tất cả |

## 16. Tiêu chí rà soát và chấp nhận

BA-03 chỉ được xem là baseline nghiệp vụ sau khi:
- Từng quy trình được đối chiếu với cách doanh nghiệp thực sự vận hành.
- Actor/Role thực hiện, kiểm tra và phê duyệt được xác định.
- Điều kiện bắt đầu/kết thúc và trạng thái được thống nhất.
- Chứng từ bắt buộc và bằng chứng xác nhận được thống nhất.
- Các ngoại lệ phổ biến được rà soát và có người chịu trách nhiệm.
- Các điểm SoD được chấp nhận hoặc có kiểm soát bù.
- Những nội dung OPEN-BP được quyết định hoặc được chấp nhận là cấu hình/chưa thuộc giai đoạn đầu.

## 17. Tài liệu liên quan

- [BA-01 — Business Scope và Business Context](01-business-scope-context.md)
- [BA-02 — Actor, Role và Responsibility](02-actors-roles-responsibilities.md)
- [README dự án](../README.md)
- [SYSTEM_MAP](../SYSTEM_MAP.md)

## 18. Lịch sử phiên bản

| Phiên bản | Ngày | Nội dung |
|---|---|---|
| 0.1 | 24/12/2026 | Khởi tạo 9 quy trình nghiệp vụ đầu-cuối, luồng xử lý, trạng thái đề xuất, chứng từ, ngoại lệ và điểm cần xác nhận |
