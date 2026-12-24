# 04. Business Rules Catalogue

- Mã tài liệu: BA-04
- Tên hệ thống: ServiceFlow
- Phiên bản: 0.1
- Trạng thái: Bản nháp quy tắc nghiệp vụ; cần doanh nghiệp rà soát và phê duyệt
- Ngày lập: 24/12/2026
- Phụ thuộc: BA-01 — Business Scope và Business Context; BA-02 — Actor, Role và Responsibility; BA-03 — Business Process Flow
- Mô hình vận hành: Doanh nghiệp trực tiếp quản lý đội kỹ thuật viên

## 1. Mục đích

BA-04 tập hợp các quy tắc nghiệp vụ có ảnh hưởng đến cách ServiceFlow tiếp nhận khách hàng, báo giá, tạo Work Order, điều phối nhân sự, quản lý vật tư, ghi nhận giờ công, nghiệm thu, thu chi, công nợ, bảo hành và kiểm soát nội bộ.

Mỗi quy tắc có mã định danh ổn định để có thể tham chiếu từ quy trình, yêu cầu chức năng, mô hình dữ liệu, kiểm thử và tài liệu hướng dẫn.

Tài liệu này là catalogue nghiệp vụ, không phải đặc tả kỹ thuật. Chưa xác định schema database, API, công thức tính lương hoàn chỉnh, hạn mức phê duyệt hoặc chính sách thuế/kế toán cụ thể nếu chưa có căn cứ và quyết định của doanh nghiệp.

## 2. Quy ước và trạng thái xác nhận

### 2.1. Mức xác nhận

| Mã | Mức | Ý nghĩa |
|---|---|---|
| CONFIRMED | Đã chốt nghiệp vụ | Đã có quyết định rõ trong phạm vi dự án; vẫn cần doanh nghiệp xác nhận chính thức nếu dùng làm chính sách vận hành |
| PROPOSED | Quy tắc kiểm soát đề xuất | Đề xuất nhằm bảo đảm truy vết, kiểm soát và nhất quán; cần rà soát trước khi baseline |
| PENDING | Chờ xác nhận | Phụ thuộc chính sách, cơ cấu, hợp đồng hoặc quy định nội bộ chưa được cung cấp |
| LEGAL-REVIEW | Cần rà soát pháp lý/kế toán | Cần đối chiếu văn bản hiện hành và tư vấn chuyên môn trước khi cấu hình hoặc áp dụng |

### 2.2. Phạm vi áp dụng

- **CORE**: áp dụng cho mô hình doanh nghiệp trực tiếp quản lý nhân viên kỹ thuật.
- **OPTIONAL**: chỉ áp dụng khi doanh nghiệp triển khai nghiệp vụ/tích hợp tương ứng.
- **CONFIGURABLE**: nguyên tắc đã xác định nhưng giá trị cụ thể phải được cấu hình theo policy được phê duyệt.

### 2.3. Nguyên tắc diễn giải

1. Quy tắc CONFIRMED phản ánh quyết định nghiệp vụ đã chốt trong quá trình phân tích, không đồng nghĩa chính sách nội bộ đã được ban hành.
2. Quy tắc PROPOSED không được triển khai như một ràng buộc cứng trước khi được duyệt.
3. Quy tắc PENDING không được tự gán giá trị mặc định làm thay đổi quyền lợi, nghĩa vụ hoặc số tiền.
4. Quy tắc LEGAL-REVIEW không thay thế kết luận của kế toán, nhân sự hoặc chuyên gia pháp lý.
5. Khi quy tắc thay đổi, phải lưu lịch sử phiên bản, ngày hiệu lực, người phê duyệt và phạm vi giao dịch áp dụng.
6. Không xóa hoặc ghi đè dấu vết của giao dịch đã xác nhận; điều chỉnh phải tạo bản ghi nghiệp vụ mới có tham chiếu giao dịch gốc.

## 3. Danh mục tổng hợp

| Nhóm | Dải mã | Nội dung |
|---|---|---|
| Khách hàng và yêu cầu | BR-001 đến BR-009 | Hồ sơ, liên hệ, địa điểm, thiết bị và tiếp nhận |
| Khảo sát và báo giá | BR-010 đến BR-019 | Khảo sát, phí kiểm tra, version, phát sinh và chấp thuận |
| Work Order và điều phối | BR-020 đến BR-029 | Căn cứ thực hiện, phân công, lịch và trạng thái |
| Vật tư và mua hàng | BR-030 đến BR-039 | Tồn kho, cấp phát, sử dụng, mua và nhận hàng |
| Giờ công và nhân sự | BR-040 đến BR-049 | Actual/standard hours, xác nhận thời gian và chi phí nhân công |
| Thu chi và công nợ | BR-050 đến BR-069 | Thu trước, khoản phải thu, tiền mặt, tạm ứng, hoàn tiền và quyết toán |
| Nghiệm thu, bảo hành | BR-070 đến BR-079 | Nghiệm thu, khiếu nại, bảo hành và làm lại |
| Phân quyền và kiểm soát | BR-080 đến BR-089 | SoD, data scope, phê duyệt và nhật ký |
| Dữ liệu và tích hợp | BR-090 đến BR-099 | Chất lượng dữ liệu, lưu trữ, tích hợp và đồng bộ |

## 4. Quy tắc khách hàng và yêu cầu dịch vụ

### BR-001 — Một khách hàng có thể có nhiều người liên hệ

- Mức: PROPOSED
- Phạm vi: CORE
- Quy trình: BP-01
- Quy tắc: Một hồ sơ khách hàng có thể liên kết nhiều người liên hệ. Mỗi người liên hệ phải có thông tin nhận diện và phương thức liên lạc phù hợp với mục đích sử dụng.
- Điều kiện áp dụng: Khi khách hàng có nhiều người phụ trách, người đặt lịch hoặc người đại diện tại địa điểm.
- Kiểm soát: Không mặc định mọi người liên hệ đều có quyền xác nhận báo giá, hợp đồng, nghiệm thu hoặc thanh toán.
- Ngoại lệ: Quyền đại diện chưa rõ thì yêu cầu xác minh trước khi ghi nhận chấp thuận có tính ràng buộc.
- Chờ xác nhận: Quy trình lưu bằng chứng ủy quyền và thời hạn ủy quyền.

### BR-002 — Một khách hàng có thể có nhiều địa điểm dịch vụ

- Mức: PROPOSED
- Phạm vi: CORE
- Quy trình: BP-01, BP-03
- Quy tắc: Địa điểm dịch vụ là đối tượng riêng, liên kết với khách hàng; không dùng địa chỉ khách hàng làm địa chỉ mặc định cho mọi Work Order nếu khách có nhiều địa điểm.
- Kiểm soát: Mỗi Work Order phải tham chiếu địa điểm thực hiện cụ thể.
- Ngoại lệ: Địa chỉ chưa đầy đủ thì giữ yêu cầu ở trạng thái cần bổ sung/xác minh.
- Chờ xác nhận: Cấu trúc chi nhánh, khu vực và địa chỉ thanh toán khác địa chỉ dịch vụ.

### BR-003 — Một địa điểm có thể có nhiều thiết bị

- Mức: PROPOSED
- Phạm vi: CORE khi dịch vụ gắn thiết bị
- Quy trình: BP-01, BP-03, BP-09
- Quy tắc: Thiết bị được liên kết với địa điểm; một thiết bị có thể có nhiều Work Order theo thời gian.
- Kiểm soát: Lịch sử sửa chữa/bảo trì phải truy ngược được thiết bị và địa điểm liên quan.
- Ngoại lệ: Dịch vụ không gắn với thiết bị thì không bắt buộc tạo hồ sơ thiết bị.
- Chờ xác nhận: Thuộc tính định danh thiết bị bắt buộc theo ngành dịch vụ.

### BR-004 — Kiểm tra trùng khách hàng trước khi tạo mới

- Mức: PROPOSED
- Phạm vi: CORE
- Quy trình: BP-01
- Quy tắc: Trước khi tạo khách hàng mới, người tiếp nhận phải tìm kiếm hồ sơ có khả năng trùng theo thông tin nhận diện đang có.
- Kiểm soát: Không tự động gộp hai hồ sơ chỉ dựa trên tên giống nhau; thao tác hợp nhất cần người có quyền và lưu lịch sử.
- Ngoại lệ: Thiếu dữ liệu để xác định trùng thì đánh dấu cần xác minh.
- Chờ xác nhận: Trường định danh và quyền hợp nhất hồ sơ.

### BR-005 — Yêu cầu dịch vụ phải có thông tin tối thiểu

- Mức: PROPOSED
- Phạm vi: CORE
- Quy trình: BP-01
- Quy tắc: Yêu cầu cần có khách/người liên hệ, mô tả nhu cầu và thông tin địa điểm hoặc phương án liên hệ để xử lý tiếp.
- Kiểm soát: Trường bắt buộc theo từng loại dịch vụ có thể khác nhau; không ép mọi loại dịch vụ dùng cùng một bộ trường.
- Ngoại lệ: Yêu cầu khẩn cấp thiếu thông tin được ghi nhận ở trạng thái cần bổ sung, đồng thời chuyển người phụ trách đánh giá.
- Chờ xác nhận: Bộ trường bắt buộc theo kênh và loại dịch vụ.

### BR-006 — Người đại diện chỉ xác nhận trong phạm vi được ủy quyền

- Mức: PROPOSED
- Phạm vi: CORE
- Quy trình: BP-01, BP-02, BP-03, BP-07, BP-08
- Quy tắc: Người liên hệ tại hiện trường không mặc nhiên có quyền thay mặt khách chấp thuận giá, thay đổi hợp đồng, nghiệm thu hoặc xác nhận nghĩa vụ thanh toán.
- Kiểm soát: Lưu vai trò, phạm vi đại diện và bằng chứng xác nhận khi cần.
- Ngoại lệ: Nếu không xác minh được thẩm quyền, ghi nhận ý kiến nhưng chưa chuyển thành chấp thuận cuối cùng.
- Chờ xác nhận: Mẫu/loại bằng chứng ủy quyền được chấp nhận.

### BR-007 — Lịch sử yêu cầu và trao đổi phải truy vết được

- Mức: PROPOSED
- Phạm vi: CORE
- Quy trình: BP-01 đến BP-09
- Quy tắc: Các trao đổi làm thay đổi phạm vi, lịch, giá, thanh toán hoặc trách nhiệm phải được ghi nhận cùng người thực hiện và thời điểm.
- Kiểm soát: Tách ghi chú nội bộ khỏi nội dung đã gửi hoặc được khách xác nhận.
- Ngoại lệ: Kênh trao đổi ngoài hệ thống cần được nhập lại hoặc đính kèm bằng chứng theo quy trình được duyệt.
- Chờ xác nhận: Kênh giao tiếp chính thức và thời hạn lưu.

### BR-008 — Thông tin cá nhân chỉ được dùng theo mục đích nghiệp vụ hợp lệ

- Mức: LEGAL-REVIEW
- Phạm vi: CORE
- Quy trình: Tất cả
- Quy tắc: Chỉ thu thập và cho phép truy cập dữ liệu cá nhân cần thiết cho mục đích cung cấp dịch vụ, quản lý hợp đồng và nghĩa vụ liên quan.
- Kiểm soát: Phân quyền theo vai trò/phạm vi; giới hạn truy cập, lưu trữ và chia sẻ theo chính sách bảo vệ dữ liệu được phê duyệt.
- Ngoại lệ: Yêu cầu truy cập/chỉnh sửa/xóa dữ liệu hoặc sự cố dữ liệu phải được chuyển người phụ trách xử lý theo quy trình pháp lý.
- Chờ xác nhận: Vai trò kiểm soát dữ liệu, mục đích xử lý, thời hạn lưu và quy trình đáp ứng quyền chủ thể dữ liệu.

### BR-009 — Hồ sơ khách hàng không được xóa làm mất lịch sử giao dịch

- Mức: PROPOSED
- Phạm vi: CORE
- Quy trình: BP-01 đến BP-09
- Quy tắc: Hồ sơ khách hàng đã liên kết giao dịch không được xóa cứng theo cách làm mất lịch sử dịch vụ, công nợ, bảo hành hoặc chứng từ.
- Kiểm soát: Dùng trạng thái ngừng hoạt động/ẩn theo policy; xử lý dữ liệu cá nhân theo yêu cầu pháp luật mà vẫn bảo đảm nghĩa vụ lưu trữ hợp lệ.
- Ngoại lệ: Hồ sơ tạo nhầm chưa phát sinh giao dịch có thể xử lý theo quyền và quy trình được duyệt.
- Chờ xác nhận: Chính sách lưu trữ và xóa/ẩn dữ liệu.

## 5. Quy tắc khảo sát và báo giá

### BR-010 — Khảo sát phải có căn cứ và kết quả lưu lại

- Mức: PROPOSED
- Phạm vi: CORE
- Quy trình: BP-02
- Quy tắc: Khi cần khảo sát, phải ghi nhận thời điểm, người khảo sát, hiện trạng, phạm vi, điều kiện tiếp cận và bằng chứng phù hợp.
- Kiểm soát: Không biến nhận định chưa xác minh thành cam kết kỹ thuật hoặc giá cuối cùng.
- Ngoại lệ: Không thể khảo sát an toàn thì dừng và chuyển quản lý đánh giá.
- Chờ xác nhận: Checklist và loại bằng chứng theo dịch vụ.

### BR-011 — Phí kiểm tra khi khách từ chối sửa chữa

- Mức: CONFIRMED
- Phạm vi: CORE, CONFIGURABLE
- Quy trình: BP-02
- Quy tắc: Việc thu phí kiểm tra tùy trường hợp; phải thông báo trước và được khách đồng ý.
- Điều kiện: Policy phí kiểm tra áp dụng cho loại dịch vụ/trường hợp đó và khách đã được thông báo mức phí/cách tính trước khi thực hiện.
- Kiểm soát: Lưu nội dung đã thông báo, thời điểm, người thông báo và bằng chứng khách đồng ý.
- Ngoại lệ: Không có bằng chứng đồng ý thì không tự động tạo khoản phải thu phí kiểm tra.
- Chờ xác nhận: Danh mục trường hợp thu phí, mức phí, cách tính và chính sách miễn/khấu trừ khi khách đồng ý sửa.

### BR-012 — Miễn hoặc khấu trừ phí kiểm tra khi khách đồng ý sửa

- Mức: CONFIRMED về nguyên tắc có policy; PENDING về cách áp dụng
- Phạm vi: CORE, CONFIGURABLE
- Quy trình: BP-02, BP-08
- Quy tắc: Nếu khách đồng ý sửa chữa, việc miễn hoặc khấu trừ phí kiểm tra thực hiện theo policy đã thông báo trước; không tự mặc định luôn miễn hoặc luôn thu.
- Kiểm soát: Báo giá thể hiện rõ phí kiểm tra, khoản được miễn/khấu trừ và số tiền cuối.
- Ngoại lệ: Nếu chưa có policy hoặc nội dung đã thông báo không rõ, yêu cầu người có thẩm quyền xác nhận trước khi chốt.
- Chờ xác nhận: Cách tính và hạch toán khoản phí theo từng dịch vụ.

### BR-013 — Báo giá phải thể hiện phạm vi và điều kiện

- Mức: PROPOSED
- Phạm vi: CORE
- Quy trình: BP-02, BP-03
- Quy tắc: Báo giá cần thể hiện hạng mục, khối lượng/phạm vi, giá, phần loại trừ, thời hạn hiệu lực, điều kiện thanh toán và bảo hành nếu áp dụng.
- Kiểm soát: Không chỉ lưu tổng giá mà bỏ mất cấu thành và điều kiện quan trọng.
- Ngoại lệ: Dịch vụ chưa thể xác định toàn bộ khối lượng phải ghi rõ phần tạm tính và điều kiện điều chỉnh.
- Chờ xác nhận: Mẫu báo giá, cấu trúc thuế/phí và các trường bắt buộc.

### BR-014 — Báo giá có phiên bản, không ghi đè bản đã gửi

- Mức: PROPOSED
- Phạm vi: CORE
- Quy trình: BP-02, BP-07
- Quy tắc: Mỗi lần thay đổi giá, phạm vi, số lượng, điều kiện hoặc thời hạn phải tạo phiên bản mới.
- Kiểm soát: Lưu phiên bản, người tạo, thời điểm, lý do, nội dung thay đổi và trạng thái chấp thuận.
- Ngoại lệ: Bản nháp chưa gửi có thể chỉnh sửa theo quyền; bản đã gửi/được chấp thuận phải được bảo toàn.
- Chờ xác nhận: Quy tắc đánh số version và cách đánh dấu bản thay thế.

### BR-015 — Chỉ phiên bản được khách chấp thuận mới là căn cứ thực hiện

- Mức: PROPOSED
- Phạm vi: CORE
- Quy trình: BP-02, BP-03
- Quy tắc: Work Order phải tham chiếu báo giá/version hoặc hợp đồng có bằng chứng chấp thuận hợp lệ.
- Kiểm soát: Chấp thuận phải xác định được khách/người đại diện, nội dung, phiên bản và thời điểm.
- Ngoại lệ: Chấp thuận một phần chỉ cho phép tạo phạm vi tương ứng nếu doanh nghiệp hỗ trợ tách hạng mục và khách xác nhận rõ.
- Chờ xác nhận: Phương thức xác nhận điện tử/chữ ký và người có thẩm quyền phía khách.

### BR-016 — Thay đổi giá hoặc phạm vi phải được chấp thuận lại

- Mức: PROPOSED
- Phạm vi: CORE
- Quy trình: BP-02, BP-06, BP-07
- Quy tắc: Thay đổi có ảnh hưởng đến phạm vi, giá, thời gian hoặc nghĩa vụ khách phải được đánh giá, báo giá/version mới và khách chấp thuận trước khi thực hiện phần thay đổi.
- Kiểm soát: Không dùng trao đổi miệng chưa được ghi nhận làm căn cứ chốt phát sinh.
- Ngoại lệ: Tình huống an toàn yêu cầu dừng việc và báo quản lý; không dùng ngoại lệ an toàn để tự ý thực hiện phần dịch vụ tính phí.
- Chờ xác nhận: Cách xử lý tình huống khẩn cấp và thẩm quyền phê duyệt.

### BR-017 — Báo giá hết hiệu lực phải được rà soát lại

- Mức: PROPOSED
- Phạm vi: CORE
- Quy trình: BP-02, BP-03
- Quy tắc: Khi báo giá quá thời hạn hiệu lực mà chưa được chấp thuận, phải kiểm tra lại giá, vật tư, năng lực và điều kiện trước khi tiếp tục.
- Kiểm soát: Không tự gia hạn báo giá nếu policy không cho phép.
- Ngoại lệ: Có thể gia hạn nếu người có quyền xác nhận và lưu thời điểm/điều kiện.
- Chờ xác nhận: Thời hạn hiệu lực mặc định theo loại dịch vụ.

### BR-018 — Chiết khấu và giảm giá phải theo thẩm quyền

- Mức: PENDING
- Phạm vi: CORE, CONFIGURABLE
- Quy trình: BP-02, BP-07, BP-08
- Quy tắc: Mọi chiết khấu/giảm giá phải có lý do, người đề xuất và người duyệt theo Approval Matrix.
- Kiểm soát: Không cho người lập báo giá tự vượt hạn mức chưa được phân quyền.
- Ngoại lệ: Chương trình giá được phê duyệt trước có thể áp dụng theo điều kiện và thời hạn đã cấu hình.
- Chờ xác nhận: Hạn mức, cấp duyệt và loại ưu đãi.

### BR-019 — Không đủ căn cứ định giá thì không chốt giá cuối

- Mức: PROPOSED
- Phạm vi: CORE
- Quy trình: BP-02
- Quy tắc: Khi thiếu thông tin ảnh hưởng trọng yếu đến giá, báo giá phải thể hiện điều kiện/tạm tính hoặc chờ khảo sát/bổ sung.
- Kiểm soát: Phân biệt giá tạm tính với giá đã cam kết.
- Ngoại lệ: Cách báo giá theo gói chỉ áp dụng khi doanh nghiệp có bảng giá và điều kiện gói được duyệt.
- Chờ xác nhận: Danh mục dịch vụ có giá chuẩn/gói cố định.

## 6. Quy tắc Work Order và điều phối

### BR-020 — Căn cứ tạo Work Order

- Mức: PROPOSED
- Phạm vi: CORE
- Quy trình: BP-03
- Quy tắc: Work Order thực hiện phải gắn với báo giá được chấp thuận, hợp đồng hoặc căn cứ giao việc hợp lệ khác.
- Kiểm soát: Lưu tham chiếu nguồn, phạm vi, khách, địa điểm và người tạo.
- Ngoại lệ: Lệnh kiểm tra/khảo sát nội bộ có thể dùng loại lệnh riêng, không được mặc định là lệnh sửa chữa tính phí.
- Chờ xác nhận: Danh mục loại Work Order và trường hợp được tạo lệnh không có báo giá.

### BR-021 — Work Order phải có phạm vi và tiêu chí hoàn thành

- Mức: PROPOSED
- Phạm vi: CORE
- Quy trình: BP-03, BP-06, BP-07
- Quy tắc: Mỗi Work Order phải mô tả công việc, địa điểm, hạng mục, yêu cầu kỹ năng và tiêu chí nghiệm thu phù hợp.
- Kiểm soát: Không phát hành lệnh thiếu dữ liệu trọng yếu cho an toàn hoặc thực hiện.
- Ngoại lệ: Công việc nhiều giai đoạn có thể chia hạng mục/lệnh con và liên kết lệnh gốc.
- Chờ xác nhận: Mẫu Work Order theo nhóm dịch vụ.

### BR-022 — Một hợp đồng có thể tạo nhiều Work Order

- Mức: PROPOSED
- Phạm vi: CORE
- Quy trình: BP-03
- Quy tắc: Hợp đồng có nhiều địa điểm, thiết bị hoặc kỳ bảo trì có thể liên kết nhiều Work Order độc lập.
- Kiểm soát: Mỗi Work Order có trạng thái, lịch, nghiệm thu và chi phí riêng; vẫn truy ngược hợp đồng gốc.
- Ngoại lệ: Không gộp nhiều lần thực hiện thành một bản ghi nếu làm mất lịch sử và khả năng quyết toán.
- Chờ xác nhận: Quy tắc sinh Work Order định kỳ và cách quản lý lệnh cha/con.

### BR-023 — Work Order đã phát hành không bị sửa mất lịch sử

- Mức: PROPOSED
- Phạm vi: CORE
- Quy trình: BP-03 đến BP-09
- Quy tắc: Thay đổi phạm vi hoặc dữ liệu trọng yếu sau phát hành phải lưu người sửa, thời điểm, lý do và nội dung trước/sau.
- Kiểm soát: Thay đổi ảnh hưởng giá/phạm vi phải tuân BR-016; thay đổi ảnh hưởng lịch phải thông báo bên liên quan.
- Ngoại lệ: Lỗi nhập liệu được điều chỉnh theo quyền nhưng vẫn giữ audit trail.
- Chờ xác nhận: Trường nào được chỉnh trực tiếp và trường nào phải tạo yêu cầu thay đổi.

### BR-024 — Điều phối phải xét năng lực và tính sẵn sàng

- Mức: PROPOSED
- Phạm vi: CORE
- Quy trình: BP-04
- Quy tắc: Phân công dựa trên kỹ năng/cấp bậc cần thiết, lịch/ca, khu vực, tải công việc và điều kiện hiện trường.
- Kiểm soát: Không phân công người không đáp ứng kỹ năng bắt buộc nếu chưa có quyết định ngoại lệ hợp lệ.
- Ngoại lệ: Điều phối khẩn cấp phải có người chịu trách nhiệm và lý do.
- Chờ xác nhận: Ma trận kỹ năng, ưu tiên điều phối và tiêu chí ngoại lệ.

### BR-025 — Lịch phân công phải phát hiện xung đột

- Mức: PROPOSED
- Phạm vi: CORE
- Quy trình: BP-04
- Quy tắc: Một nhân viên không được xác nhận hai nhiệm vụ trùng thời gian nếu không có đánh giá và xử lý xung đột.
- Kiểm soát: Tính cả thời gian di chuyển/chuẩn bị khi policy yêu cầu.
- Ngoại lệ: Thay đổi lịch cần lưu lịch cũ, lịch mới, người đổi và lý do.
- Chờ xác nhận: Cách tính thời gian di chuyển và khoảng đệm.

### BR-026 — Phân công phải có xác nhận nhận việc

- Mức: PROPOSED
- Phạm vi: CORE
- Quy trình: BP-04
- Quy tắc: Hệ thống cần ghi nhận đội/thành viên đã nhận thông tin nhiệm vụ theo cơ chế được doanh nghiệp chọn.
- Kiểm soát: Phân biệt đã phân công với đã xác nhận nhận việc.
- Ngoại lệ: Không xác nhận trong thời hạn policy thì chuyển điều phối xử lý; thời hạn chưa được xác định.
- Chờ xác nhận: Kênh xác nhận, thời hạn phản hồi và người thay thế.

### BR-027 — Đổi lịch/đổi người phải lưu lịch sử

- Mức: PROPOSED
- Phạm vi: CORE
- Quy trình: BP-04, BP-06
- Quy tắc: Mọi thay đổi lịch, đội hoặc thành viên sau khi đã xác nhận phải lưu giá trị cũ/mới, người thay đổi, lý do và thời điểm.
- Kiểm soát: Thông báo khách và các thành viên bị ảnh hưởng theo policy.
- Ngoại lệ: Trường hợp khẩn cấp vẫn phải bổ sung lý do và xác nhận sau theo quy trình.
- Chờ xác nhận: Thẩm quyền đổi lịch và quy tắc thông báo.

### BR-028 — Tách trạng thái Work Order khỏi trạng thái thanh toán và kho

- Mức: PROPOSED
- Phạm vi: CORE
- Quy trình: BP-03 đến BP-08
- Quy tắc: Work Order, khoản phải thu, giao dịch thu, yêu cầu vật tư, cấp phát và nghiệm thu có vòng đời riêng.
- Kiểm soát: Không đánh dấu Work Order hoàn thành chỉ vì khách đã thanh toán; không đánh dấu đã thu đủ chỉ vì Work Order hoàn thành.
- Ngoại lệ: Điều kiện đóng tổng thể có thể phụ thuộc nhiều vòng đời nhưng phải thể hiện rõ từng trạng thái.
- Chờ xác nhận: Điều kiện đóng Work Order và cách xử lý lệnh còn công nợ/bảo hành.

### BR-029 — Lệnh tạm dừng phải có lý do và điều kiện tiếp tục

- Mức: PROPOSED
- Phạm vi: CORE
- Quy trình: BP-04, BP-06, BP-07
- Quy tắc: Khi dừng do an toàn, thiếu vật tư, chờ khách, chờ phê duyệt hoặc sự cố, phải ghi nguyên nhân, thời điểm, người ghi nhận và điều kiện để tiếp tục.
- Kiểm soát: Tách thời gian chờ khỏi thời gian thao tác kỹ thuật khi ghi nhận hiệu suất.
- Ngoại lệ: Sự cố khẩn cấp được ưu tiên bảo đảm an toàn trước, bổ sung hồ sơ ngay khi có thể.
- Chờ xác nhận: Danh mục mã lý do tạm dừng.

## 7. Quy tắc vật tư và mua hàng

### BR-030 — Kiểm tra tồn khả dụng trước khi đề nghị mua

- Mức: PROPOSED
- Phạm vi: CORE
- Quy trình: BP-05
- Quy tắc: Trước khi mua vật tư cho Work Order, kiểm tra tồn thực tế theo dữ liệu kho, lượng đã giữ chỗ và lượng đang chờ xử lý.
- Kiểm soát: Phân biệt tồn vật lý, tồn khả dụng và tồn đã giữ chỗ.
- Ngoại lệ: Tồn kho chưa đáng tin cậy thì yêu cầu kiểm tra/kiểm kê, không tự giả định đủ hàng.
- Chờ xác nhận: Công thức tồn khả dụng và cấu trúc kho.

### BR-031 — Yêu cầu vật tư phải gắn căn cứ sử dụng

- Mức: PROPOSED
- Phạm vi: CORE
- Quy trình: BP-05
- Quy tắc: Yêu cầu vật tư cần tham chiếu Work Order/hạng mục hoặc nhu cầu vận hành được duyệt.
- Kiểm soát: Ghi mã hàng, đơn vị tính, số lượng, người yêu cầu và lý do.
- Ngoại lệ: Vật tư dùng chung cho kho/đội cần loại yêu cầu riêng và người duyệt.
- Chờ xác nhận: Danh mục hàng hóa, định mức và trường bắt buộc.

### BR-032 — Xuất kho không đồng nghĩa đã tiêu hao

- Mức: CONFIRMED
- Phạm vi: CORE
- Quy trình: BP-05, BP-06
- Quy tắc: Phải phân biệt tối thiểu các trạng thái: đã xuất khỏi kho, kỹ thuật viên đã nhận, đã sử dụng, còn dư/hoàn trả, hỏng/không sử dụng được.
- Kiểm soát: Không tính toàn bộ lượng xuất kho là lượng tiêu hao của Work Order nếu chưa có xác nhận sử dụng hoặc căn cứ điều chỉnh.
- Ngoại lệ: Vật tư tiêu hao không thể thu hồi vẫn cần ghi nhận lượng sử dụng và quy tắc xác nhận phù hợp.
- Chờ xác nhận: Cách xác nhận sử dụng theo từng loại vật tư.

### BR-033 — Cấp phát phải có người nhận xác nhận

- Mức: PROPOSED
- Phạm vi: CORE
- Quy trình: BP-05
- Quy tắc: Mỗi lần bàn giao vật tư cho đội/kỹ thuật viên phải ghi người giao, người nhận, thời điểm, mã hàng và số lượng.
- Kiểm soát: Chênh lệch giữa phiếu xuất và thực nhận phải được ghi nhận, không tự cân chỉnh.
- Ngoại lệ: Bàn giao khẩn cấp cần bổ sung xác nhận theo cơ chế được doanh nghiệp duyệt.
- Chờ xác nhận: Chữ ký điện tử, xác nhận nhóm và trách nhiệm của trưởng đội.

### BR-034 — Vật tư hoàn trả phải được kiểm tra trạng thái

- Mức: PROPOSED
- Phạm vi: CORE
- Quy trình: BP-05, BP-06
- Quy tắc: Vật tư dư trả về phải được kiểm tra trước khi nhập lại tồn khả dụng.
- Kiểm soát: Phân loại còn nguyên, đã mở/không đủ điều kiện, hỏng hoặc chờ kiểm định.
- Ngoại lệ: Vật tư chưa kiểm tra được đưa vào trạng thái/khu vực chờ xử lý, không cộng vào tồn khả dụng.
- Chờ xác nhận: Tiêu chí nhập lại kho và xử lý vật tư đã mở.

### BR-035 — Điều chỉnh tồn kho phải có chứng từ và phê duyệt

- Mức: PROPOSED
- Phạm vi: CORE
- Quy trình: BP-05
- Quy tắc: Chênh lệch kiểm kê, mất mát, hư hỏng hoặc sai số tồn phải có biên bản, nguyên nhân, người lập và người duyệt theo thẩm quyền.
- Kiểm soát: Người tạo điều chỉnh không tự phê duyệt điều chỉnh của chính mình nếu giao dịch thuộc diện SoD.
- Ngoại lệ: Xử lý hàng nguy hiểm/hư hỏng cần cách ly ngay; chứng từ điều chỉnh phải được hoàn thiện theo quy trình.
- Chờ xác nhận: Chu kỳ kiểm kê, hạn mức và cấp duyệt.

### BR-036 — Mua hàng phải có yêu cầu và phê duyệt phù hợp

- Mức: PROPOSED
- Phạm vi: CORE
- Quy trình: BP-05
- Quy tắc: Mua hàng cần có nhu cầu, lý do, số lượng, dự kiến chi phí và phê duyệt theo Approval Matrix.
- Kiểm soát: Không để người tạo yêu cầu tự duyệt nếu vượt nguyên tắc SoD.
- Ngoại lệ: Mua khẩn cấp chỉ theo quy trình ngoại lệ được duyệt, có hậu kiểm.
- Chờ xác nhận: Ngưỡng tiền, loại mua và thẩm quyền duyệt.

### BR-037 — Lựa chọn nhà cung cấp phải có căn cứ

- Mức: PROPOSED
- Phạm vi: CORE
- Quy trình: BP-05
- Quy tắc: Hồ sơ mua hàng lưu thông tin nhà cung cấp, giá/điều kiện nhận được, lý do lựa chọn và phê duyệt khi cần.
- Kiểm soát: Không mặc định giá thấp nhất luôn là lựa chọn phù hợp; cần xét chất lượng, thời gian giao và điều kiện.
- Ngoại lệ: Nhà cung cấp duy nhất hoặc mua khẩn cấp phải ghi rõ lý do.
- Chờ xác nhận: Quy trình lấy báo giá và tiêu chí lựa chọn.

### BR-038 — Nhận hàng phải đối chiếu đơn mua

- Mức: PROPOSED
- Phạm vi: CORE
- Quy trình: BP-05
- Quy tắc: Hàng nhận phải đối chiếu mã hàng, số lượng, chất lượng và điều kiện với PO/đơn mua.
- Kiểm soát: Ghi nhận giao thiếu, thừa, sai quy cách hoặc hỏng; hàng không đạt không được nhập chung vào tồn khả dụng.
- Ngoại lệ: Nhận một phần phải theo dõi phần còn lại và thời hạn giao.
- Chờ xác nhận: Quy trình kiểm nhận theo nhóm hàng.

### BR-039 — Đối chiếu mua hàng, nhận hàng, hóa đơn và thanh toán

- Mức: PROPOSED
- Phạm vi: CORE
- Quy trình: BP-05, BP-08
- Quy tắc: Trước khi thanh toán nhà cung cấp, đối chiếu căn cứ đặt hàng, nhận hàng/nghiệm thu và chứng từ thanh toán phù hợp.
- Kiểm soát: Chênh lệch số lượng/giá/thuế/điều kiện phải được giải quyết hoặc phê duyệt ngoại lệ.
- Ngoại lệ: Khoản ứng trước NCC phải được theo dõi riêng và đối chiếu với giao hàng/công nợ sau đó.
- Chờ xác nhận: Quy trình thanh toán và bộ chứng từ kế toán theo loại giao dịch.

## 8. Quy tắc giờ công và chi phí nhân công

### BR-040 — Ghi nhận giờ công thực tế theo từng nhân viên và Work Order

- Mức: CONFIRMED
- Phạm vi: CORE
- Quy trình: BP-06, BP-08
- Quy tắc: Giờ công thực tế phải gắn với nhân viên, Work Order/hạng mục, ngày làm việc và khoảng thời gian liên quan.
- Kiểm soát: Công việc nhiều người phải cộng từ thời gian của từng thành viên; không chỉ lưu tổng thời gian của đội.
- Ngoại lệ: Bổ sung/chỉnh sửa mốc giờ phải có lý do và người xác nhận.
- Chờ xác nhận: Phương thức chấm công, làm tròn thời gian và quy tắc nghỉ giữa ca.

### BR-041 — Giờ định mức và giờ thực tế phải được lưu riêng

- Mức: CONFIRMED
- Phạm vi: CORE
- Quy trình: BP-04, BP-06, BP-08
- Quy tắc: Standard hours dùng lập kế hoạch/định mức; actual hours phản ánh thời gian thực tế đã ghi nhận.
- Kiểm soát: Không ghi đè giờ định mức bằng giờ thực tế hoặc ngược lại.
- Ngoại lệ: Dịch vụ chưa có định mức thì để chưa xác định, không tự sinh số chuẩn.
- Chờ xác nhận: Cách xây dựng định mức theo loại dịch vụ, độ phức tạp và cấp bậc.

### BR-042 — Phân bổ chi phí nhân công kết hợp thời gian thực tế và định mức

- Mức: CONFIRMED
- Phạm vi: CORE
- Quy trình: BP-06, BP-08
- Quy tắc: Phân bổ chi phí nhân công vào Work Order theo phương pháp kết hợp thời gian thực tế và định mức.
- Kiểm soát: Actual hours phản ánh nguồn lực đã dùng; standard hours là cơ sở tham chiếu/định mức. Phải lưu riêng dữ liệu và phương pháp phân bổ để có thể giải thích kết quả.
- Ngoại lệ: Thiếu giờ công hoặc đơn giá nhân công đã duyệt thì đánh dấu chi phí chưa hoàn tất, không tạo giá vốn giả.
- Chờ xác nhận: Tỷ trọng, công thức, đơn giá lao động, chi phí chung và cách xử lý thời gian chờ.

### BR-043 — Chênh lệch giờ công cần có nguyên nhân

- Mức: PROPOSED
- Phạm vi: CORE
- Quy trình: BP-06, BP-08
- Quy tắc: Khi actual hours khác đáng kể so với standard hours, ghi nhận nguyên nhân có thể xác minh.
- Ví dụ nguyên nhân: thiết bị nặng hơn dự kiến, khách thêm việc, thiếu vật tư, chờ khách/điều phối, hiện trường khó, thiếu kinh nghiệm hoặc làm lại.
- Kiểm soát: Chênh lệch là dữ liệu phân tích, không tự động chứng minh lỗi cá nhân.
- Ngoại lệ: Chưa rõ nguyên nhân thì ghi chưa xác định, không tự gán lỗi.
- Chờ xác nhận: Ngưỡng chênh lệch cần giải trình và danh mục nguyên nhân.

### BR-044 — Tách thời gian thao tác và thời gian chờ khi phù hợp

- Mức: PROPOSED
- Phạm vi: CORE
- Quy trình: BP-06
- Quy tắc: Thời gian thao tác kỹ thuật, di chuyển, chờ khách, chờ vật tư và chờ phê duyệt nên được phân loại riêng nếu doanh nghiệp cần đo năng suất/giá vốn.
- Kiểm soát: Không tự coi mọi thời gian có mặt tại hiện trường là thời gian thao tác kỹ thuật.
- Ngoại lệ: Nếu hệ thống chưa hỗ trợ phân loại, ghi nhận tổng thời gian và lý do chờ ở trường bổ sung.
- Chờ xác nhận: Các loại thời gian, cách tính công và cách trả lương.

### BR-045 — Không tự động phạt hoặc khấu trừ lương theo chênh lệch định mức

- Mức: CONFIRMED
- Phạm vi: CORE
- Quy trình: BP-06, BP-08
- Quy tắc: Không tự động kết luận kỹ thuật viên làm chậm, phạt hoặc khấu trừ lương chỉ vì actual hours vượt standard hours.
- Kiểm soát: Cần xác minh nguyên nhân, chứng cứ, quy trình nhân sự và căn cứ pháp lý trước khi xử lý quyền lợi người lao động.
- Ngoại lệ: Việc đánh giá hiệu suất có thể dùng dữ liệu này như một chỉ số tham khảo có ngữ cảnh.
- Chờ xác nhận: Quy chế đánh giá hiệu suất, kỷ luật và tiền lương; mọi chính sách phải được rà soát pháp lý.

### BR-046 — Xác nhận giờ công phải có trách nhiệm rõ ràng

- Mức: PROPOSED
- Phạm vi: CORE
- Quy trình: BP-06
- Quy tắc: Người ghi nhận giờ công và người xác nhận giờ công phải được xác định; có thể là nhân viên tự ghi và trưởng đội xác nhận theo policy.
- Kiểm soát: Chỉnh sửa sau xác nhận phải lưu giá trị cũ/mới và lý do.
- Ngoại lệ: Người xác nhận vắng mặt thì dùng cơ chế ủy quyền được duyệt.
- Chờ xác nhận: Người xác nhận, thời hạn chốt và xử lý thiếu chấm công.

### BR-047 — Làm thêm, ca đêm và ngày nghỉ phải theo policy và quy định hiện hành

- Mức: LEGAL-REVIEW
- Phạm vi: CORE
- Quy trình: BP-04, BP-06, BP-08
- Quy tắc: Lịch làm và bảng công phải phân biệt giờ bình thường, làm thêm, ban đêm, ngày nghỉ và ngày lễ theo quy định áp dụng.
- Kiểm soát: Không tự suy ra hệ số lương nếu chưa có cấu hình được kế toán/nhân sự và pháp lý xác nhận.
- Ngoại lệ: Điều chỉnh bảng công phải có phê duyệt và audit trail.
- Chờ xác nhận: Ca làm, kỳ công, cách tính phụ cấp và quy trình duyệt làm thêm.

### BR-048 — Chi phí nhân công cần phân biệt trực tiếp và chi phí chung

- Mức: PROPOSED
- Phạm vi: CORE
- Quy trình: BP-08
- Quy tắc: Phương pháp tính giá vốn cần phân biệt chi phí nhân công trực tiếp gắn Work Order với chi phí nhân công/chi phí chung cần phân bổ.
- Kiểm soát: Lưu nguồn đơn giá, kỳ áp dụng và phương pháp phân bổ.
- Ngoại lệ: Không đủ dữ liệu thì để khoản chi phí chưa phân bổ.
- Chờ xác nhận: Chính sách kế toán quản trị và phương pháp phân bổ.

### BR-049 — Không tự động khấu trừ lương do thiếu tiền hoặc chênh lệch kho

- Mức: CONFIRMED
- Phạm vi: CORE
- Quy trình: BP-05, BP-08
- Quy tắc: Thiếu tiền bàn giao hoặc chênh lệch vật tư không tự động trở thành khoản khấu trừ lương.
- Kiểm soát: Phải xác minh sự việc, chứng từ, trách nhiệm, quy trình xử lý và căn cứ pháp luật trước mọi quyết định liên quan tiền lương.
- Ngoại lệ: Không có.
- Chờ xác nhận: Quy trình xử lý chênh lệch và phối hợp nhân sự/kế toán/pháp lý.

## 9. Quy tắc thu tiền, công nợ và quyết toán

### BR-050 — Hỗ trợ cả thanh toán trước và thanh toán sau nghiệm thu

- Mức: CONFIRMED
- Phạm vi: CORE, CONFIGURABLE
- Quy trình: BP-02, BP-03, BP-08
- Quy tắc: ServiceFlow phải hỗ trợ cả trường hợp khách thanh toán trước một phần và trường hợp thanh toán sau nghiệm thu.
- Kiểm soát: Điều kiện, số tiền/tỷ lệ, thời điểm và phương thức phải lấy từ báo giá/hợp đồng/policy được chấp thuận.
- Ngoại lệ: Nhiều lần thu được ghi thành các giao dịch riêng và liên kết cùng nghĩa vụ thanh toán.
- Chờ xác nhận: Tỷ lệ thu trước, loại dịch vụ áp dụng và thời hạn thanh toán.

### BR-051 — Khoản khách trả trước được theo dõi độc lập

- Mức: CONFIRMED
- Phạm vi: CORE
- Quy trình: BP-03, BP-08
- Quy tắc: Tiền khách trả trước phải gắn khách hàng và Work Order/hợp đồng liên quan; không tự động coi khoản này là doanh thu.
- Kiểm soát: Theo dõi số tiền đã nhận, số đã phân bổ/đối trừ, số còn treo và giao dịch hoàn trả nếu có.
- Ngoại lệ: Khoản nhận chưa xác định được Work Order phải được giữ ở trạng thái cần phân bổ/xác minh.
- Chờ xác nhận: Quy tắc phân bổ tiền thu trước và xử lý khoản thừa.

### BR-052 — Khoản phải thu dựa trên căn cứ thanh toán

- Mức: PROPOSED
- Phạm vi: CORE
- Quy trình: BP-08
- Quy tắc: Khoản phải thu phải gắn với điều khoản thanh toán, mốc nghiệm thu hoặc căn cứ hợp lệ đã thỏa thuận.
- Kiểm soát: Lưu số tiền gốc, hạn thanh toán, số đã thu, điều chỉnh và số dư.
- Ngoại lệ: Khoản đang tranh chấp phải được đánh dấu riêng, không tự xóa công nợ.
- Chờ xác nhận: Chính sách hạn nợ, nhắc nợ và xử lý nợ khó thu.

### BR-053 — Giá trị phải thu sau nghiệm thu căn cứ giá trị cuối cùng

- Mức: PROPOSED
- Phạm vi: CORE
- Quy trình: BP-07, BP-08
- Quy tắc: Sau nghiệm thu, khoản phải thu phải phản ánh giá trị cuối cùng được xác nhận, bao gồm phát sinh đã chấp thuận và các điều chỉnh hợp lệ.
- Kiểm soát: Đối chiếu tiền thu trước, các lần thu, giảm giá/hoàn tiền và số còn phải thu.
- Ngoại lệ: Nghiệm thu một phần thì chỉ ghi nhận nghĩa vụ thanh toán theo điều khoản tương ứng.
- Chờ xác nhận: Cách lập công nợ theo từng đợt nghiệm thu.

### BR-054 — Một khoản phải thu có thể được thanh toán nhiều lần

- Mức: PROPOSED
- Phạm vi: CORE
- Quy trình: BP-08
- Quy tắc: Mỗi lần thanh toán được ghi nhận thành giao dịch riêng, liên kết khoản phải thu và chứng từ tương ứng.
- Kiểm soát: Tổng đã thu, hoàn tiền và số dư phải được đối chiếu; không ghi đè giao dịch cũ.
- Ngoại lệ: Tiền thu thừa được đưa vào trạng thái chờ xử lý/hoàn/đối trừ theo policy, không tự phân bổ.
- Chờ xác nhận: Cách xử lý thanh toán thừa và thanh toán không xác định tham chiếu.

### BR-055 — Chuyển khoản chưa xác nhận không được coi là đã thu

- Mức: PROPOSED
- Phạm vi: CORE
- Quy trình: BP-08
- Quy tắc: Giao dịch chuyển khoản chỉ được xác nhận đã thu khi có bằng chứng đối chiếu phù hợp.
- Kiểm soát: Phân biệt thông tin khách báo đã chuyển với giao dịch đã được ngân hàng/đơn vị có thẩm quyền xác nhận.
- Ngoại lệ: Giao dịch chờ xác minh phải giữ trạng thái riêng.
- Chờ xác nhận: Nguồn đối soát ngân hàng và người xác nhận.

### BR-056 — Tiền mặt kỹ thuật viên thu tại nhà quản lý theo khu vực/ca

- Mức: CONFIRMED
- Phạm vi: CORE, CONFIGURABLE
- Quy trình: BP-08
- Quy tắc: Quản lý tiền mặt kỹ thuật viên thu tại nhà theo quy định từng khu vực/ca làm.
- Kiểm soát: Policy phải xác định người được thu, người nhận bàn giao, hạn bàn giao, giới hạn tiền được giữ, phương thức đối soát và người duyệt ngoại lệ.
- Ngoại lệ: Không có policy áp dụng thì không tự đặt hạn mức hoặc thời hạn.
- Chờ xác nhận: Giá trị cụ thể của policy từng khu vực/ca.

### BR-057 — Mọi lần bàn giao tiền mặt phải có dấu vết

- Mức: PROPOSED
- Phạm vi: CORE
- Quy trình: BP-08
- Quy tắc: Bàn giao tiền cần ghi người giao, người nhận, số tiền, thời điểm, giao dịch/Work Order liên quan và tình trạng đối chiếu.
- Kiểm soát: Người thu không tự xác nhận độc lập việc đã nhận đủ tiền vào quỹ nếu cần SoD.
- Ngoại lệ: Bàn giao thiếu/chênh lệch phải lập biên bản và chuyển xử lý.
- Chờ xác nhận: Mẫu biên bản, phương thức xác nhận và thời hạn bàn giao.

### BR-058 — Tiền thu hộ phải được đối soát với khoản phải thu

- Mức: PROPOSED
- Phạm vi: CORE
- Quy trình: BP-08
- Quy tắc: Tiền thu tại hiện trường phải liên kết khách hàng, Work Order, khoản phải thu và người thu.
- Kiểm soát: Không ghi nhận một khoản thu hai lần khi vừa nhập từ báo cáo kỹ thuật viên vừa nhập từ phiếu thu.
- Ngoại lệ: Khoản thu chưa xác định được giao dịch được đưa vào hàng chờ đối soát.
- Chờ xác nhận: Quy trình đồng bộ phiếu thu và bàn giao.

### BR-059 — Tạm ứng phải gắn người nhận, mục đích và chứng từ

- Mức: PROPOSED
- Phạm vi: CORE
- Quy trình: BP-08
- Quy tắc: Tạm ứng cần có người nhận, mục đích, số tiền, người duyệt, thời điểm và thời hạn quyết toán.
- Kiểm soát: Theo dõi riêng số đã chi, chi phí có chứng từ, số phải hoàn và số chi vượt cần thanh toán.
- Ngoại lệ: Tạm ứng chưa quyết toán phải hiển thị trạng thái còn mở.
- Chờ xác nhận: Hạn mức, thời hạn và cấp duyệt tạm ứng.

### BR-060 — Quyết toán tạm ứng phải phân loại phần sử dụng và phần còn lại

- Mức: PROPOSED
- Phạm vi: CORE
- Quy trình: BP-08
- Quy tắc: Khi quyết toán, người nhận tạm ứng nộp bảng kê và chứng từ; hoàn lại phần chưa sử dụng hoặc đề nghị thanh toán thêm khoản chi hợp lệ vượt tạm ứng.
- Kiểm soát: Không coi toàn bộ tiền tạm ứng đã chi là chi phí nếu chưa có chứng từ/căn cứ.
- Ngoại lệ: Thiếu chứng từ chuyển trạng thái chờ bổ sung hoặc xử lý theo policy.
- Chờ xác nhận: Loại chứng từ được chấp nhận và quy trình duyệt.

### BR-061 — Hoàn tiền phải liên kết giao dịch thu gốc

- Mức: PROPOSED
- Phạm vi: CORE
- Quy trình: BP-08, BP-09
- Quy tắc: Mọi khoản hoàn tiền phải tham chiếu giao dịch thu gốc, lý do, số tiền, phương thức, người đề xuất và người phê duyệt.
- Kiểm soát: Không xóa giao dịch thu ban đầu để thay bằng số tiền mới.
- Ngoại lệ: Hoàn một phần phải lưu số đã hoàn và số còn giữ.
- Chờ xác nhận: Hạn mức và cấp phê duyệt hoàn tiền.

### BR-062 — Công nợ khách hàng và nhà cung cấp được theo dõi riêng

- Mức: PROPOSED
- Phạm vi: CORE
- Quy trình: BP-05, BP-08
- Quy tắc: Phải phân biệt khoản khách hàng còn nợ doanh nghiệp với khoản doanh nghiệp còn phải trả nhà cung cấp.
- Kiểm soát: Mỗi khoản công nợ có đối tượng, chứng từ gốc, ngày phát sinh, hạn thanh toán, số đã thanh toán và số dư.
- Ngoại lệ: Bù trừ công nợ chỉ khi có căn cứ và phê duyệt phù hợp.
- Chờ xác nhận: Kỳ đối chiếu, tuổi nợ và quy trình xác nhận công nợ.

### BR-063 — Thu, chi và quỹ phải có chứng từ

- Mức: PROPOSED
- Phạm vi: CORE
- Quy trình: BP-08
- Quy tắc: Mỗi giao dịch thu/chi phải có loại giao dịch, số tiền, đối tượng, lý do, ngày giao dịch, người lập và chứng từ hỗ trợ.
- Kiểm soát: Tách người đề nghị, người duyệt, người chi/thu và người đối soát phù hợp SoD.
- Ngoại lệ: Giao dịch khẩn cấp theo policy phải được hậu kiểm và bổ sung chứng từ.
- Chờ xác nhận: Mẫu chứng từ, phương thức ký và kỳ khóa sổ.

### BR-064 — Giá vốn Work Order phải có thể truy ngược thành phần chi phí

- Mức: PROPOSED
- Phạm vi: CORE
- Quy trình: BP-05, BP-06, BP-08
- Quy tắc: Chi phí theo Work Order cần truy ngược được các thành phần như vật tư thực dùng, nhân công trực tiếp, chi phí liên quan và phần chi phí chung được phân bổ.
- Kiểm soát: Phân biệt số liệu thực tế, số liệu định mức, ước tính và số liệu đã chốt.
- Ngoại lệ: Thiếu dữ liệu phải đánh dấu chưa hoàn tất, không tự điền số.
- Chờ xác nhận: Công thức giá vốn, tiêu thức phân bổ và kỳ ghi nhận.

### BR-065 — Quyết toán Work Order không đồng nghĩa đã thu đủ tiền

- Mức: PROPOSED
- Phạm vi: CORE
- Quy trình: BP-08
- Quy tắc: Quyết toán chi phí và hiệu quả Work Order phải tách khỏi trạng thái thu tiền/công nợ.
- Kiểm soát: Một Work Order có thể đã hoàn thành/quyết toán chi phí nhưng vẫn còn khoản phải thu; trạng thái phải thể hiện riêng.
- Ngoại lệ: Điều kiện đóng quản trị có thể yêu cầu đủ các bước theo policy, nhưng không được làm mất số dư còn nợ.
- Chờ xác nhận: Tiêu chí đóng Work Order về mặt vận hành và kế toán.

### BR-066 — Không tự ghi nhận doanh thu từ mọi khoản tiền nhận

- Mức: LEGAL-REVIEW
- Phạm vi: CORE
- Quy trình: BP-08
- Quy tắc: Bản chất khoản tiền nhận phải được phân loại trước khi xác định doanh thu, khoản trả trước, khoản thu hộ, khoản hoàn hoặc khoản phải trả.
- Kiểm soát: Không dùng trạng thái “đã nhận tiền” làm căn cứ duy nhất để kết luận doanh thu.
- Ngoại lệ: Trường hợp chưa đủ căn cứ phân loại phải chuyển kế toán xác minh.
- Chờ xác nhận: Chính sách kế toán, thời điểm ghi nhận doanh thu và quy định hóa đơn áp dụng.

### BR-067 — Giao dịch tài chính đã xác nhận không bị xóa cứng

- Mức: PROPOSED
- Phạm vi: CORE
- Quy trình: BP-08
- Quy tắc: Thu, chi, hoàn tiền, công nợ và điều chỉnh đã xác nhận phải được bảo toàn lịch sử.
- Kiểm soát: Sai sót xử lý bằng giao dịch đảo/điều chỉnh có tham chiếu bản gốc và phê duyệt phù hợp.
- Ngoại lệ: Bản nháp chưa xác nhận có thể hủy theo quyền và lưu lý do.
- Chờ xác nhận: Quy tắc khóa kỳ và quyền điều chỉnh.

### BR-068 — Thanh toán nhà cung cấp phải qua đối chiếu và duyệt

- Mức: PROPOSED
- Phạm vi: CORE
- Quy trình: BP-05, BP-08
- Quy tắc: Thanh toán NCC cần có căn cứ mua hàng, nhận hàng/dịch vụ, chứng từ và số tiền phải trả.
- Kiểm soát: Người tạo đề nghị thanh toán không tự duyệt và tự xác nhận chi trả nếu thuộc trường hợp cần SoD.
- Ngoại lệ: Tạm ứng NCC hoặc thanh toán theo hợp đồng phải theo điều kiện đã duyệt.
- Chờ xác nhận: Lịch thanh toán, hạn mức và vai trò duyệt.

### BR-069 — Khoản tranh chấp phải được đánh dấu, không tự đóng

- Mức: PROPOSED
- Phạm vi: CORE
- Quy trình: BP-07, BP-08, BP-09
- Quy tắc: Khoản phải thu, khoản phải trả hoặc giá trị nghiệm thu đang tranh chấp phải có trạng thái và người phụ trách xử lý.
- Kiểm soát: Lưu số tiền tranh chấp, phần không tranh chấp, bằng chứng và lịch sử giải quyết.
- Ngoại lệ: Phần không tranh chấp vẫn xử lý theo hợp đồng và policy.
- Chờ xác nhận: Quy trình phân cấp xử lý tranh chấp.

## 10. Quy tắc nghiệm thu, bảo hành và khiếu nại

### BR-070 — Nghiệm thu phải đối chiếu phạm vi đã chấp thuận

- Mức: PROPOSED
- Phạm vi: CORE
- Quy trình: BP-07
- Quy tắc: Nghiệm thu phải đối chiếu từng hạng mục với báo giá/hợp đồng/version được khách chấp thuận.
- Kiểm soát: Ghi rõ hạng mục đạt, chưa đạt, chưa thực hiện và phát sinh.
- Ngoại lệ: Nghiệm thu một phần chỉ xác nhận phần đủ điều kiện, không đóng toàn bộ phần còn lại.
- Chờ xác nhận: Checklist và tiêu chí nghiệm thu theo loại dịch vụ.

### BR-071 — Không tự coi im lặng là nghiệm thu

- Mức: PROPOSED
- Phạm vi: CORE
- Quy trình: BP-07
- Quy tắc: Không tự chuyển sang nghiệm thu hoàn tất chỉ vì khách không phản hồi hoặc không có mặt, trừ khi hợp đồng và quy định áp dụng có cơ chế hợp lệ đã được rà soát.
- Kiểm soát: Lưu lịch mời nghiệm thu, liên hệ và tình trạng không thể xác nhận.
- Ngoại lệ: Cơ chế nghiệm thu mặc nhiên chỉ được cấu hình sau rà soát pháp lý/hợp đồng.
- Chờ xác nhận: Hình thức xác nhận và trường hợp được phép nghiệm thu thay thế.

### BR-072 — Nghiệm thu chưa đạt phải có hồ sơ khắc phục

- Mức: PROPOSED
- Phạm vi: CORE
- Quy trình: BP-07, BP-09
- Quy tắc: Khi khách hoặc kiểm tra nội bộ xác định hạng mục chưa đạt, phải ghi nhận vấn đề, bằng chứng, nguyên nhân sơ bộ, người phụ trách và thời hạn xử lý theo policy.
- Kiểm soát: Không đánh dấu hoàn thành toàn bộ nếu còn hạng mục chưa đạt.
- Ngoại lệ: Khách đồng ý nghiệm thu một phần thì chỉ đóng phần được xác nhận.
- Chờ xác nhận: Mốc thời gian phản hồi và xử lý.

### BR-073 — Phát sinh phải được chấp thuận trước khi thực hiện

- Mức: PROPOSED
- Phạm vi: CORE
- Quy trình: BP-06, BP-07
- Quy tắc: Công việc/vật tư ngoài phạm vi được duyệt phải được đánh giá, báo giá và khách chấp thuận trước khi thực hiện.
- Kiểm soát: Liên kết phát sinh với Work Order gốc và version báo giá.
- Ngoại lệ: Khi phát hiện rủi ro an toàn, dừng công việc và báo quản lý; không tự ý thực hiện hạng mục tính phí.
- Chờ xác nhận: Cách quản lý phát sinh khẩn cấp và phần việc chưa thể định giá.

### BR-074 — Khiếu nại là hồ sơ riêng liên kết giao dịch gốc

- Mức: PROPOSED
- Phạm vi: CORE
- Quy trình: BP-09
- Quy tắc: Mỗi khiếu nại/bảo hành có hồ sơ riêng, liên kết khách hàng, thiết bị, hợp đồng và Work Order liên quan.
- Kiểm soát: Giữ lịch sử trao đổi, bằng chứng, phân loại, người xử lý và kết quả.
- Ngoại lệ: Khiếu nại chưa xác định Work Order vẫn được tiếp nhận và xác minh.
- Chờ xác nhận: Kênh tiếp nhận và phân loại khiếu nại.

### BR-075 — Kết luận nguyên nhân bảo hành phải dựa trên xác minh

- Mức: PROPOSED
- Phạm vi: CORE
- Quy trình: BP-09
- Quy tắc: Không tự kết luận lỗi do khách, kỹ thuật viên, vật tư hoặc thiết bị khi chưa có căn cứ kiểm tra.
- Kiểm soát: Lưu kết quả kiểm tra, người đánh giá, bằng chứng và lý do.
- Ngoại lệ: Chưa đủ bằng chứng thì giữ trạng thái đang xác minh.
- Chờ xác nhận: Tiêu chí xác định lỗi thuộc phạm vi bảo hành.

### BR-076 — Chi phí bảo hành/làm lại phải được theo dõi riêng

- Mức: PROPOSED
- Phạm vi: CORE
- Quy trình: BP-09, BP-08
- Quy tắc: Công việc bảo hành, sửa lại hoặc khắc phục chất lượng cần liên kết Work Order gốc và ghi nhận chi phí phát sinh.
- Kiểm soát: Phân loại nguyên nhân và bên chịu chi phí sau khi xác minh; không tự động quy trách nhiệm nhân viên.
- Ngoại lệ: Nguyên nhân chưa rõ thì giữ trạng thái chưa phân bổ trách nhiệm.
- Chờ xác nhận: Cách phân loại chi phí bảo hành và KPI chất lượng.

### BR-077 — Giảm giá, hoàn tiền hoặc chấm dứt dịch vụ cần căn cứ và duyệt

- Mức: PROPOSED
- Phạm vi: CORE
- Quy trình: BP-07, BP-08, BP-09
- Quy tắc: Biện pháp khắc phục tài chính phải có căn cứ hợp đồng/chính sách, lý do, người đề xuất, người duyệt và giao dịch liên kết.
- Kiểm soát: Không chỉnh sửa trực tiếp giá trị hóa đơn/giao dịch đã xác nhận để thay cho quy trình điều chỉnh hợp lệ.
- Ngoại lệ: Trường hợp pháp luật yêu cầu biện pháp khắc phục cụ thể phải chuyển người phụ trách pháp lý/kế toán.
- Chờ xác nhận: Hạn mức và cấp phê duyệt.

### BR-078 — Đóng hồ sơ bảo hành phải có kết quả xử lý

- Mức: PROPOSED
- Phạm vi: CORE
- Quy trình: BP-09
- Quy tắc: Hồ sơ chỉ đóng khi có kết quả, bằng chứng, người xác nhận và nghĩa vụ tiếp theo được xử lý hoặc có quyết định đóng hợp lệ.
- Kiểm soát: Có thể đóng với kết quả “không thuộc phạm vi” hoặc “khách không tiếp tục” nếu lý do và căn cứ được ghi nhận.
- Ngoại lệ: Tranh chấp chưa giải quyết phải giữ trạng thái mở/chuyển cấp.
- Chờ xác nhận: Điều kiện đóng và thời gian phản hồi.

### BR-079 — Điều kiện bảo hành phải được thông báo và truy vết

- Mức: PROPOSED
- Phạm vi: CORE
- Quy trình: BP-02, BP-03, BP-09
- Quy tắc: Thời hạn, phạm vi, điều kiện và loại trừ bảo hành phải thể hiện trong báo giá/hợp đồng hoặc tài liệu được khách chấp thuận.
- Kiểm soát: Hồ sơ bảo hành phải tham chiếu đúng điều kiện có hiệu lực tại thời điểm giao dịch.
- Ngoại lệ: Nếu điều kiện không rõ, chuyển người có thẩm quyền xem xét; không tự áp dụng điều kiện bất lợi cho khách.
- Chờ xác nhận: Chính sách bảo hành theo dịch vụ và thiết bị.

## 11. Quy tắc phân quyền và kiểm soát nội bộ

### BR-080 — Quyền thao tác phải gắn Role và Data Scope

- Mức: PROPOSED
- Phạm vi: CORE
- Quy trình: Tất cả
- Quy tắc: Quyền xem/tạo/sửa/duyệt phải gắn với role và phạm vi dữ liệu được cấp.
- Kiểm soát: Áp dụng các phạm vi nền tảng từ BA-02: DATA-SELF, DATA-ASSIGNED, DATA-TEAM, DATA-UNIT, DATA-REGION và DATA-ALL.
- Ngoại lệ: Truy cập vượt phạm vi phải có lý do, người duyệt và thời hạn nếu là quyền tạm.
- Chờ xác nhận: Ma trận quyền chi tiết theo chức danh và cơ cấu thực tế.

### BR-081 — Không tự tạo và tự phê duyệt giao dịch rủi ro

- Mức: PROPOSED
- Phạm vi: CORE
- Quy trình: BP-02, BP-05, BP-08, BP-09
- Quy tắc: Người tạo giao dịch không đồng thời tự phê duyệt giao dịch đó trong các nghiệp vụ rủi ro theo SoD.
- Kiểm soát: Áp dụng với báo giá vượt quyền, mua hàng, nhận hàng, điều chỉnh kho, thanh toán, hoàn tiền và các giao dịch nhạy cảm.
- Ngoại lệ: Doanh nghiệp nhỏ có thể cần kiêm nhiệm; phải có kiểm soát bù được phê duyệt, ví dụ hậu kiểm độc lập và báo cáo ngoại lệ.
- Chờ xác nhận: Các trường hợp kiêm nhiệm thực tế và kiểm soát bù.

### BR-082 — Người thu tiền không tự đối soát độc lập khoản thu

- Mức: PROPOSED
- Phạm vi: CORE
- Quy trình: BP-08
- Quy tắc: Người trực tiếp thu/bàn giao tiền không nên là người duy nhất xác nhận đối soát cuối cùng.
- Kiểm soát: Người nhận tiền/quỹ hoặc kế toán thực hiện đối chiếu độc lập theo cơ cấu doanh nghiệp.
- Ngoại lệ: Nếu không đủ nhân sự tách vai trò, cần báo cáo đối soát cho quản lý độc lập.
- Chờ xác nhận: Phân công thủ quỹ, kế toán và người kiểm tra.

### BR-083 — Người đề xuất mua không tự xác nhận độc lập toàn bộ nhận hàng

- Mức: PROPOSED
- Phạm vi: CORE
- Quy trình: BP-05
- Quy tắc: Tách người đề xuất, người duyệt, người đặt mua, người nhận/kiểm nhận và người thanh toán khi quy mô cho phép.
- Kiểm soát: Nếu kiêm nhiệm, cần đối chiếu PO, phiếu nhận, tồn kho và chứng từ NCC bởi người độc lập.
- Ngoại lệ: Giao dịch nhỏ/khẩn cấp theo policy cần hậu kiểm.
- Chờ xác nhận: Mô hình phân công thực tế.

### BR-084 — Quyền quản trị hệ thống không mặc nhiên là quyền duyệt nghiệp vụ

- Mức: PROPOSED
- Phạm vi: CORE
- Quy trình: Tất cả
- Quy tắc: ROLE-SYSADMIN quản lý tài khoản/cấu hình kỹ thuật không mặc nhiên có quyền duyệt báo giá, chi tiền, hoàn tiền hoặc điều chỉnh giao dịch.
- Kiểm soát: Quyền quản trị kỹ thuật và quyền nghiệp vụ phải tách riêng.
- Ngoại lệ: Tài khoản hỗ trợ khẩn cấp phải có kiểm soát, lý do và nhật ký.
- Chờ xác nhận: Quy trình cấp quyền khẩn cấp và kiểm tra định kỳ.

### BR-085 — Phê duyệt phải ghi nhận người duyệt và căn cứ

- Mức: PROPOSED
- Phạm vi: CORE
- Quy trình: BP-02 đến BP-09
- Quy tắc: Mọi bước cần duyệt phải lưu người duyệt, thời điểm, quyết định, lý do và phiên bản/giao dịch được duyệt.
- Kiểm soát: Phê duyệt gắn với đúng nội dung/version; nội dung thay đổi trọng yếu phải duyệt lại.
- Ngoại lệ: Ủy quyền phải có người ủy quyền, người được ủy quyền, phạm vi và thời hạn.
- Chờ xác nhận: Cơ chế ủy quyền và phương thức xác thực phê duyệt.

### BR-086 — Giao dịch đã xác nhận phải có audit trail

- Mức: PROPOSED
- Phạm vi: CORE
- Quy trình: Tất cả
- Quy tắc: Lưu người thao tác, thời điểm, hành động, đối tượng, giá trị trước/sau và lý do đối với thay đổi trọng yếu.
- Kiểm soát: Nhật ký không được cho người dùng nghiệp vụ tự sửa/xóa.
- Ngoại lệ: Truy cập nhật ký phục vụ điều tra phải được giới hạn và ghi nhận.
- Chờ xác nhận: Thời hạn lưu, quyền đọc và cơ chế bảo vệ log.

### BR-087 — Thu hồi quyền khi thay đổi nhân sự/vai trò

- Mức: PROPOSED
- Phạm vi: CORE
- Quy trình: Tất cả
- Quy tắc: Khi nhân viên nghỉ việc, chuyển bộ phận hoặc đổi nhiệm vụ, quyền truy cập phải được rà soát và cập nhật kịp thời.
- Kiểm soát: Tách tài khoản cá nhân; không dùng chung tài khoản làm mất khả năng truy vết.
- Ngoại lệ: Quyền tạm thời cần thời hạn và người chịu trách nhiệm.
- Chờ xác nhận: Quy trình HR thông báo biến động và SLA thu hồi quyền.

### BR-088 — Kiểm tra quyền định kỳ và xử lý truy cập bất thường

- Mức: PROPOSED
- Phạm vi: CORE
- Quy trình: Tất cả
- Quy tắc: Quyền truy cập, role kiêm nhiệm và quyền vượt phạm vi cần được rà soát định kỳ.
- Kiểm soát: Báo cáo tài khoản không hoạt động, quyền đặc quyền, đăng nhập bất thường và giao dịch vượt thẩm quyền.
- Ngoại lệ: Tần suất kiểm tra phụ thuộc quy mô/rủi ro doanh nghiệp.
- Chờ xác nhận: Người rà soát, tần suất và tiêu chí cảnh báo.

### BR-089 — Dữ liệu nhạy cảm chỉ hiển thị theo nhu cầu công việc

- Mức: LEGAL-REVIEW
- Phạm vi: CORE
- Quy trình: Tất cả
- Quy tắc: Thông tin liên hệ cá nhân, lương, tài khoản thanh toán và dữ liệu nhạy cảm khác phải giới hạn theo vai trò và mục đích.
- Kiểm soát: Không đưa dữ liệu nhạy cảm vào báo cáo chung hoặc thông báo không cần thiết.
- Ngoại lệ: Truy cập phục vụ kiểm tra/điều tra phải có căn cứ và ghi nhận.
- Chờ xác nhận: Phân loại dữ liệu, masking, lưu trữ và quyền truy cập theo luật hiện hành.

## 12. Quy tắc dữ liệu và tích hợp

### BR-090 — Mỗi đối tượng nghiệp vụ cần định danh có thể truy vết

- Mức: PROPOSED
- Phạm vi: CORE
- Quy trình: Tất cả
- Quy tắc: Khách hàng, yêu cầu, báo giá, hợp đồng, Work Order, phiếu kho, khoản phải thu, giao dịch thu và hồ sơ bảo hành phải có mã tham chiếu ổn định.
- Kiểm soát: Mã không tái sử dụng gây nhầm lẫn giữa các hồ sơ.
- Ngoại lệ: Chứng từ bên ngoài có mã riêng phải lưu song song mã nội bộ và mã nguồn.
- Chờ xác nhận: Quy tắc đánh số và phạm vi duy nhất.

### BR-091 — Dữ liệu tham chiếu phải thống nhất

- Mức: PROPOSED
- Phạm vi: CORE
- Quy trình: Tất cả
- Quy tắc: Danh mục dịch vụ, vật tư, đơn vị tính, kỹ năng, khu vực, trạng thái và phương thức thanh toán cần có nguồn quản lý thống nhất.
- Kiểm soát: Hạn chế nhập tự do gây trùng hoặc sai đơn vị.
- Ngoại lệ: Giá trị mới chưa có danh mục được đưa vào quy trình đề nghị bổ sung.
- Chờ xác nhận: Người quản trị từng danh mục và quy trình thay đổi.

### BR-092 — Đơn vị tính và số lượng vật tư phải nhất quán

- Mức: PROPOSED
- Phạm vi: CORE
- Quy trình: BP-05, BP-06
- Quy tắc: Mỗi mã vật tư cần đơn vị tính chuẩn; nếu mua, xuất và sử dụng theo đơn vị khác nhau phải có quy tắc quy đổi được xác nhận.
- Kiểm soát: Không tự quy đổi khi chưa có hệ số và quy tắc làm tròn.
- Ngoại lệ: Hàng không có đơn vị chuẩn phải chờ quản lý danh mục xác nhận.
- Chờ xác nhận: Đơn vị cơ sở, đơn vị mua và hệ số quy đổi.

### BR-093 — Dữ liệu đồng bộ từ hệ thống ngoài cần có trạng thái nguồn

- Mức: PROPOSED
- Phạm vi: OPTIONAL
- Quy trình: BP-05, BP-08
- Quy tắc: Dữ liệu từ ngân hàng, phần mềm kế toán hoặc hóa đơn điện tử phải lưu nguồn, mã tham chiếu ngoài, thời điểm nhận và trạng thái đồng bộ.
- Kiểm soát: Phân biệt dữ liệu nhận, dữ liệu đã đối chiếu và dữ liệu được ghi nhận vào sổ nghiệp vụ.
- Ngoại lệ: Đồng bộ lỗi phải có khả năng thử lại mà không tạo giao dịch trùng.
- Chờ xác nhận: Nhà cung cấp tích hợp, phạm vi dữ liệu và cơ chế xác thực.

### BR-094 — Tích hợp không được tạo giao dịch trùng khi thử lại

- Mức: PROPOSED
- Phạm vi: OPTIONAL
- Quy trình: BP-05, BP-08
- Quy tắc: Mỗi giao dịch đồng bộ cần khóa tham chiếu/idempotency phù hợp để xử lý việc gửi lại hoặc nhận lại thông điệp.
- Kiểm soát: Cùng một sự kiện nguồn không được tạo nhiều phiếu thu/chi/nhập kho ngoài ý muốn.
- Ngoại lệ: Sự kiện nguồn bị điều chỉnh phải được xử lý như bản cập nhật/điều chỉnh có lịch sử, không giả làm giao dịch mới nếu không đúng bản chất.
- Chờ xác nhận: Cơ chế kỹ thuật theo từng hệ thống tích hợp.

### BR-095 — Thời gian và múi giờ phải nhất quán

- Mức: PROPOSED
- Phạm vi: CORE
- Quy trình: Tất cả
- Quy tắc: Thời điểm tạo, cập nhật, bắt đầu/kết thúc công việc và giao dịch phải lưu theo chuẩn thống nhất; hiển thị theo múi giờ cấu hình của doanh nghiệp/khu vực.
- Kiểm soát: Phân biệt ngày nghiệp vụ với thời điểm hệ thống ghi nhận khi cần.
- Ngoại lệ: Dữ liệu nhập trễ phải giữ cả thời điểm sự kiện và thời điểm nhập.
- Chờ xác nhận: Múi giờ, quy tắc ngày chốt và xử lý nhập liệu ngoại tuyến.

### BR-096 — Hồ sơ đính kèm phải liên kết đúng đối tượng

- Mức: PROPOSED
- Phạm vi: CORE
- Quy trình: Tất cả
- Quy tắc: Hình ảnh, biên bản, chữ ký và tệp đính kèm phải gắn với đối tượng nghiệp vụ, loại tài liệu, người tải lên và thời điểm.
- Kiểm soát: Kiểm soát quyền xem/tải và lịch sử thay thế tệp.
- Ngoại lệ: Tệp lỗi hoặc không đọc được phải được đánh dấu và yêu cầu tải lại.
- Chờ xác nhận: Loại tệp, dung lượng, thời hạn lưu và vị trí lưu trữ.

### BR-097 — Dữ liệu báo cáo phải phân biệt thực tế, định mức và ước tính

- Mức: PROPOSED
- Phạm vi: CORE
- Quy trình: BP-04 đến BP-09
- Quy tắc: Báo cáo cần chỉ rõ số liệu là actual, standard, estimate hay finalized.
- Kiểm soát: Không so sánh hoặc cộng gộp các loại số liệu khác bản chất mà không nêu phương pháp.
- Ngoại lệ: Dữ liệu thiếu phải hiển thị thiếu/chưa hoàn tất thay vì tự điền số.
- Chờ xác nhận: Bộ KPI và định nghĩa chỉ số.

### BR-098 — Lưu trữ và hủy dữ liệu theo policy đã rà soát

- Mức: LEGAL-REVIEW
- Phạm vi: CORE
- Quy trình: Tất cả
- Quy tắc: Thời hạn lưu, khóa, ẩn, xóa và hủy dữ liệu phải theo nghĩa vụ pháp lý, kế toán, hợp đồng và chính sách bảo vệ dữ liệu áp dụng.
- Kiểm soát: Không tự đặt thời hạn lưu chung cho mọi loại hồ sơ.
- Ngoại lệ: Hồ sơ đang tranh chấp/kiểm tra phải được giữ theo yêu cầu hợp lệ.
- Chờ xác nhận: Bảng thời hạn lưu theo loại dữ liệu và người phê duyệt.

### BR-099 — Mọi thay đổi quy tắc phải có phiên bản và ngày hiệu lực

- Mức: PROPOSED
- Phạm vi: CORE
- Quy trình: Tất cả
- Quy tắc: Thay đổi policy/quy tắc cần lưu nội dung cũ/mới, lý do, người đề xuất, người duyệt, ngày hiệu lực và phạm vi áp dụng.
- Kiểm soát: Giao dịch đã phát sinh áp dụng phiên bản quy tắc có hiệu lực tại thời điểm tương ứng, trừ khi có quyết định chuyển đổi được duyệt.
- Ngoại lệ: Sửa lỗi khẩn cấp phải có ghi nhận và hậu kiểm.
- Chờ xác nhận: Quy trình quản trị thay đổi policy.

## 13. Những quyết định nghiệp vụ đã chốt cần bảo toàn

Các quyết định sau đã được người dùng chốt trong quá trình phân tích và phải được giữ nhất quán khi triển khai các tài liệu tiếp theo:

| Mã quyết định | Nội dung đã chốt | Quy tắc liên quan |
|---|---|---|
| DEC-001 | Phí kiểm tra khi khách từ chối sửa: tùy trường hợp, phải báo trước và khách đồng ý | BR-011, BR-012 |
| DEC-002 | Thanh toán khách hàng hỗ trợ cả trả trước một phần và thanh toán sau nghiệm thu | BR-050 đến BR-054 |
| DEC-003 | Tiền mặt kỹ thuật viên thu tại nhà quản lý theo quy định từng khu vực/ca | BR-056 đến BR-058 |
| DEC-004 | Phân bổ chi phí nhân công kết hợp thời gian thực tế và định mức | BR-040 đến BR-048 |
| DEC-005 | Actual hours và standard hours là hai dữ liệu riêng; định mức không tự động là căn cứ phạt/khấu trừ | BR-041, BR-043, BR-045 |
| DEC-006 | Xuất kho, nhận vật tư, sử dụng, hoàn trả và hỏng phải được phân biệt | BR-032 đến BR-035 |
| DEC-007 | Không tự động khấu trừ lương khi thiếu tiền hoặc chênh lệch kho | BR-045, BR-049 |
| DEC-008 | Tiền khách trả trước theo dõi độc lập và không tự động coi là doanh thu | BR-051, BR-066 |

## 14. Ma trận quy tắc theo quy trình

| Quy trình | Nhóm quy tắc chính |
|---|---|
| BP-01 Tiếp nhận | BR-001 đến BR-009, BR-080, BR-089, BR-090 |
| BP-02 Khảo sát/báo giá | BR-010 đến BR-019, BR-080, BR-085 |
| BP-03 Hợp đồng/Work Order | BR-013 đến BR-017, BR-020 đến BR-023, BR-050, BR-051 |
| BP-04 Điều phối | BR-024 đến BR-029, BR-040, BR-041, BR-047 |
| BP-05 Mua hàng/kho | BR-030 đến BR-039, BR-049, BR-062, BR-068 |
| BP-06 Thực hiện/giờ công | BR-032 đến BR-034, BR-040 đến BR-047, BR-073 |
| BP-07 Nghiệm thu/phát sinh | BR-014 đến BR-016, BR-070 đến BR-077 |
| BP-08 Tài chính | BR-040 đến BR-049, BR-050 đến BR-069, BR-076, BR-077 |
| BP-09 Bảo hành/khiếu nại | BR-061, BR-069, BR-070 đến BR-079 |
| Xuyên suốt | BR-080 đến BR-099 |

## 15. Danh sách vấn đề cần doanh nghiệp quyết định

| Mã | Vấn đề | Quy tắc ảnh hưởng | Đầu ra cần quyết định |
|---|---|---|---|
| OPEN-BR-001 | Ngành dịch vụ và danh mục loại dịch vụ | BR-003, BR-005, BR-010, BR-021 | Danh mục dịch vụ và trường bắt buộc |
| OPEN-BR-002 | Kênh tiếp nhận và trường thông tin tối thiểu | BR-005, BR-007 | Quy trình tiếp nhận theo kênh |
| OPEN-BR-003 | Người liên hệ được quyền chấp thuận trong trường hợp nào | BR-006, BR-015, BR-070 | Quy tắc xác minh đại diện |
| OPEN-BR-004 | Mức phí kiểm tra và trường hợp miễn/khấu trừ | BR-011, BR-012 | Bảng policy phí kiểm tra |
| OPEN-BR-005 | Mẫu báo giá, thời hạn hiệu lực và hạn mức giảm giá | BR-013, BR-017, BR-018 | Mẫu báo giá và Approval Matrix |
| OPEN-BR-006 | Trường hợp bắt buộc hợp đồng và cơ chế xác nhận | BR-015, BR-020 | Quy tắc căn cứ tạo Work Order |
| OPEN-BR-007 | Loại Work Order, lệnh cha/con và bảo trì định kỳ | BR-020 đến BR-022 | Danh mục loại lệnh và quy tắc sinh lệnh |
| OPEN-BR-008 | Cơ cấu chi nhánh, khu vực, đội và ca làm | BR-024 đến BR-029, BR-056 | Cấu trúc tổ chức và điều phối |
| OPEN-BR-009 | Ma trận kỹ năng/cấp bậc và thời gian di chuyển | BR-024, BR-025 | Ma trận năng lực và lịch |
| OPEN-BR-010 | Cấu trúc kho, kho xe/kho đội, giữ chỗ và kiểm kê | BR-030 đến BR-035 | Quy chế kho và danh mục trạng thái |
| OPEN-BR-011 | Ngưỡng duyệt mua hàng, PO và mua khẩn cấp | BR-036 đến BR-039, BR-083 | Approval Matrix mua hàng |
| OPEN-BR-012 | Phương thức chấm công, giờ chờ, làm thêm và ca đêm | BR-040 đến BR-047 | Quy chế thời gian làm việc |
| OPEN-BR-013 | Đơn giá nhân công và công thức phân bổ giá vốn | BR-042, BR-048, BR-064 | Chính sách costing |
| OPEN-BR-014 | Tỷ lệ thu trước, kỳ hạn công nợ và thanh toán từng đợt | BR-050 đến BR-055 | Điều khoản thanh toán |
| OPEN-BR-015 | Hạn mức tiền mặt, thời hạn bàn giao và người đối soát | BR-056 đến BR-058 | Policy tiền mặt theo khu vực/ca |
| OPEN-BR-016 | Hạn mức tạm ứng, thời hạn và chứng từ | BR-059, BR-060 | Quy chế tạm ứng |
| OPEN-BR-017 | Quy trình hoàn tiền, giảm giá và điều chỉnh công nợ | BR-061, BR-067, BR-077 | Approval Matrix tài chính |
| OPEN-BR-018 | Tiêu chí nghiệm thu, nghiệm thu một phần và xác nhận điện tử | BR-070 đến BR-073 | Checklist và quy trình nghiệm thu |
| OPEN-BR-019 | Thời hạn, phạm vi và điều kiện bảo hành | BR-074 đến BR-079 | Chính sách bảo hành |
| OPEN-BR-020 | Role kiêm nhiệm và kiểm soát bù | BR-080 đến BR-088 | Ma trận SoD theo cơ cấu thật |
| OPEN-BR-021 | Nhà cung cấp tích hợp kế toán, hóa đơn, ngân hàng | BR-093, BR-094 | Danh mục tích hợp và hợp đồng kỹ thuật |
| OPEN-BR-022 | Phân loại dữ liệu và thời hạn lưu trữ | BR-008, BR-089, BR-098 | Data Classification và Retention Policy |
| OPEN-BR-023 | Bộ KPI và định nghĩa số liệu | BR-043, BR-097 | KPI Dictionary |

## 16. Hướng dẫn sử dụng catalogue

- BA-03 dùng mã BR để tham chiếu quy tắc tại từng bước quy trình.
- BA-05 sẽ dùng các quy tắc này để xác định ngoại lệ, điều kiện phát sinh, người xử lý và kết quả.
- BA-06 sẽ liên kết quy tắc với chứng từ/bằng chứng bắt buộc.
- BA-07 sẽ xác định người chịu trách nhiệm, người phê duyệt và kiểm soát SoD.
- BA-08 sẽ chuyển các quy tắc đủ rõ thành Functional Requirements và Non-functional Requirements.
- BA-09 sẽ liên kết từng BR với quy trình, yêu cầu, dữ liệu và test case.
- Không chuyển PENDING/PROPOSED thành validation cứng trước khi có quyết định được ghi nhận.

## 17. Tiêu chí chấp nhận BA-04

BA-04 chỉ được xem là baseline khi:
- Mỗi quy tắc có mã duy nhất, nội dung không mơ hồ và phạm vi áp dụng rõ.
- Quy tắc đã chốt được đối chiếu với quyết định trong BA-01 và BA-03.
- Các quy tắc đề xuất được doanh nghiệp rà soát và chấp thuận hoặc loại bỏ.
- Các quy tắc chờ xác nhận có người chịu trách nhiệm và phương án ra quyết định.
- Các quy tắc pháp lý/kế toán được kiểm tra theo văn bản hiện hành và nghiệp vụ thực tế.
- Các quy tắc trọng yếu có thể chuyển thành điều kiện kiểm thử được.

## 18. Tài liệu liên quan

- [BA-01 — Business Scope và Business Context](01-business-scope-context.md)
- [BA-02 — Actor, Role và Responsibility](02-actors-roles-responsibilities.md)
- [BA-03 — Business Process Flow](03-business-process-flow.md)
- [README dự án](../README.md)
- [SYSTEM_MAP](../SYSTEM_MAP.md)

## 19. Lịch sử phiên bản

| Phiên bản | Ngày | Nội dung |
|---|---|---|
| 0.1 | 24/12/2026 | Khởi tạo catalogue quy tắc BR-001 đến BR-099; phân loại mức xác nhận, quy tắc theo nhóm nghiệp vụ và danh sách vấn đề cần doanh nghiệp quyết định |
