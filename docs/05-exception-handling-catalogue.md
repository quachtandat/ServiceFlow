# 05. Exception Handling Catalogue

- Mã tài liệu: BA-05
- Tên hệ thống: ServiceFlow
- Phiên bản: 0.1
- Trạng thái: Bản nháp xử lý ngoại lệ; cần doanh nghiệp rà soát và phê duyệt
- Ngày lập: 24/12/2026
- Phụ thuộc: BA-01 — Business Scope và Business Context; BA-02 — Actor, Role và Responsibility; BA-03 — Business Process Flow; BA-04 — Business Rules Catalogue
- Mô hình vận hành: Doanh nghiệp trực tiếp quản lý đội kỹ thuật viên

## 1. Mục đích và phạm vi

BA-05 mô tả cách tiếp nhận, kiểm soát, xử lý và đóng các tình huống làm gián đoạn hoặc thay đổi quy trình dịch vụ. Catalogue được dùng để thống nhất cách xử lý giữa bộ phận tiếp nhận, điều phối, đội kỹ thuật, kho, mua hàng, kế toán, quản lý vận hành và các bên liên quan.

Tài liệu bao gồm các nhóm ngoại lệ:
- Khách hàng thay đổi lịch, hủy dịch vụ hoặc từ chối báo giá.
- Thiếu nhân sự, kỹ năng hoặc phát sinh vấn đề trong điều phối.
- Thiếu, sai, hỏng hoặc thất thoát vật tư.
- Phát sinh ngoài phạm vi đã được khách chấp thuận.
- Khách từ chối nghiệm thu hoặc có khiếu nại.
- Thiếu tiền bàn giao, công nợ quá hạn và tạm ứng thiếu chứng từ.
- Tranh chấp bảo hành hoặc công việc phải làm lại.
- Mất kết nối, đồng bộ trùng và dữ liệu không nhất quán.

BA-05 không tự ban hành chính sách giá, phí, bồi thường, khấu trừ lương, hạn mức tiền mặt, SLA hoặc thẩm quyền phê duyệt. Các giá trị này phải được doanh nghiệp xác nhận trong policy và Approval Matrix.

## 2. Quy ước

### 2.1. Mức xác nhận

| Mã | Ý nghĩa |
|---|---|
| CONFIRMED | Phản ánh quyết định nghiệp vụ đã chốt trong phạm vi phân tích; chưa thay thế việc ban hành policy chính thức |
| PROPOSED | Biện pháp kiểm soát đề xuất, cần doanh nghiệp rà soát |
| PENDING | Phụ thuộc policy, cơ cấu, hợp đồng hoặc thẩm quyền chưa được xác nhận |
| LEGAL-REVIEW | Cần kiểm tra pháp lý/kế toán/nhân sự trước khi áp dụng |

### 2.2. Mức độ rủi ro

| Mức | Ý nghĩa | Nguyên tắc xử lý |
|---|---|---|
| CRITICAL | Có nguy cơ an toàn, gian lận, thất thoát đáng kể, sai lệch tài chính trọng yếu hoặc vi phạm dữ liệu | Dừng bước có rủi ro, bảo toàn bằng chứng và chuyển cấp có thẩm quyền |
| HIGH | Có thể gây thiệt hại tài chính, tranh chấp, gián đoạn dịch vụ hoặc ảnh hưởng quyền lợi khách hàng/nhân viên | Không tự ý bỏ qua kiểm soát; cần người có thẩm quyền quyết định |
| MEDIUM | Ảnh hưởng lịch, nguồn lực, tiến độ hoặc chất lượng nhưng có thể xử lý trong quy trình | Ghi nhận, đánh giá tác động và điều phối lại |
| LOW | Sai sót hành chính nhỏ, chưa ảnh hưởng giao dịch đã xác nhận | Sửa theo quy trình có lưu vết |

Mức rủi ro ở từng tình huống là phân loại đề xuất ban đầu, cần doanh nghiệp rà soát theo quy mô và mức độ ảnh hưởng thực tế.

### 2.3. Nguyên tắc xử lý chung

1. Mỗi ngoại lệ phải có mã hồ sơ, đối tượng liên quan, thời điểm phát hiện, người ghi nhận và trạng thái xử lý.
2. Phân biệt sự kiện đã xác minh, thông tin do một bên cung cấp và nhận định chưa được xác minh.
3. Không tự động thay đổi báo giá, hợp đồng, Work Order, tồn kho, công nợ, khoản thu/chi hoặc bảng lương chỉ vì có ngoại lệ.
4. Giao dịch đã xác nhận không bị xóa hoặc ghi đè; điều chỉnh phải tham chiếu giao dịch gốc và lưu lý do, người thực hiện, người duyệt.
5. Khi có tranh chấp, nghi gian lận, thiếu chứng từ, vượt quyền hoặc rủi ro an toàn, phải chặn bước nhạy cảm và chuyển cấp có thẩm quyền.
6. Thông báo cho khách hàng/nhân viên phải đúng nội dung đã xác minh; không cam kết mức phí, bồi thường hay thời hạn chưa được duyệt.
7. Nếu ngoại lệ liên quan nhiều bộ phận, phải chỉ định một đầu mối chịu trách nhiệm theo dõi đến khi đóng.
8. Thời hạn xử lý/SLA chỉ được cấu hình sau khi doanh nghiệp phê duyệt.

### 2.4. Trạng thái hồ sơ ngoại lệ tham chiếu

Các trạng thái dưới đây là đề xuất để thống nhất theo dõi, chưa phải workflow đã được phê duyệt:

- OPEN: Mới ghi nhận.
- TRIAGED: Đã phân loại và xác định mức độ.
- WAITING_INFORMATION: Chờ bổ sung thông tin/chứng từ.
- WAITING_APPROVAL: Chờ người có thẩm quyền quyết định.
- IN_PROGRESS: Đang xử lý.
- ON_HOLD: Tạm dừng do rủi ro, tranh chấp hoặc phụ thuộc bên ngoài.
- RESOLVED: Đã có phương án và hoàn thành hành động xử lý.
- CLOSED: Đã kiểm tra kết quả, đủ bằng chứng và được đóng.
- REJECTED: Không chấp nhận yêu cầu sau khi có căn cứ và người có thẩm quyền quyết định.

Không chuyển sang CLOSED chỉ vì đã gửi thông báo; phải kiểm tra hành động thực tế và hồ sơ kèm theo.

## 3. Vai trò tham gia

| Vai trò | Trách nhiệm trong xử lý ngoại lệ |
|---|---|
| Nhân viên tiếp nhận/CSKH | Ghi nhận yêu cầu, phản ánh của khách, lịch sử trao đổi và thông tin ban đầu |
| Điều phối | Đánh giá ảnh hưởng lịch, nhân lực, khu vực và phân công đầu mối xử lý |
| Trưởng đội kỹ thuật | Xác minh hiện trường, năng lực nhân sự, thời gian và tình trạng công việc |
| Kỹ thuật viên | Báo cáo sự kiện thực tế, bảo toàn hiện trạng/bằng chứng, không tự ý cam kết ngoài quyền |
| Kho | Kiểm tra tồn, chứng từ xuất/nhận/hoàn trả và chênh lệch vật tư |
| Mua hàng | Xử lý sai lệch đơn hàng, giao hàng và làm việc với nhà cung cấp |
| Kế toán/thu ngân | Đối soát khoản thu/chi, công nợ, tạm ứng và chứng từ tài chính |
| Quản lý vận hành | Điều phối liên bộ phận, quyết định trong phạm vi được ủy quyền và chuyển cấp khi vượt quyền |
| Quản lý có thẩm quyền/Giám đốc | Quyết định các ngoại lệ vượt hạn mức hoặc ảnh hưởng chính sách, tài chính, khách hàng và nhân sự |
| Quản trị hệ thống | Hỗ trợ lỗi kỹ thuật, dữ liệu, quyền truy cập và nhật ký; không mặc nhiên có quyền duyệt nghiệp vụ |

Tên chức danh thực tế, cấp phê duyệt và quyền kiêm nhiệm phải được đối chiếu BA-02 và hoàn thiện tại BA-07.

## 4. Danh mục tổng hợp

| Mã | Tình huống | Rủi ro đề xuất | Quy trình liên quan | Mức xác nhận |
|---|---|---|---|---|
| EXC-001 | Khách yêu cầu đổi lịch | MEDIUM | BP-01, BP-04 | PROPOSED |
| EXC-002 | Khách hủy dịch vụ | HIGH | BP-01 đến BP-03, BP-08 | PENDING |
| EXC-003 | Khách từ chối báo giá | MEDIUM | BP-02, BP-03 | CONFIRMED |
| EXC-004 | Kỹ thuật viên vắng mặt/đến trễ | HIGH | BP-04, BP-06 | PROPOSED |
| EXC-005 | Không đủ kỹ năng hoặc nhân lực | HIGH | BP-04, BP-06 | PROPOSED |
| EXC-006 | Thiếu vật tư tại thời điểm chuẩn bị/thực hiện | HIGH | BP-05, BP-06 | PROPOSED |
| EXC-007 | Nhà cung cấp giao sai, thiếu hoặc hàng lỗi | HIGH | BP-05 | PROPOSED |
| EXC-008 | Chênh lệch hoặc nghi thất thoát vật tư | HIGH | BP-05, BP-06, BP-08 | PROPOSED |
| EXC-009 | Phát sinh ngoài phạm vi đã duyệt | HIGH | BP-06, BP-07 | CONFIRMED |
| EXC-010 | Điều kiện hiện trường không an toàn | CRITICAL | BP-02, BP-06 | PROPOSED |
| EXC-011 | Khách từ chối nghiệm thu | HIGH | BP-07, BP-08 | PROPOSED |
| EXC-012 | Khách phản ánh chất lượng/khiếu nại | HIGH | BP-07, BP-09 | PROPOSED |
| EXC-013 | Thiếu tiền khi bàn giao khoản thu | CRITICAL | BP-08 | PROPOSED |
| EXC-014 | Công nợ khách hàng quá hạn/tranh chấp | HIGH | BP-08 | PENDING |
| EXC-015 | Tạm ứng thiếu chứng từ hoặc chưa hoàn ứng | HIGH | BP-08 | PROPOSED |
| EXC-016 | Tranh chấp phạm vi bảo hành | HIGH | BP-09 | PENDING |
| EXC-017 | Phải làm lại công việc | HIGH | BP-06, BP-07, BP-09 | PROPOSED |
| EXC-018 | Mất kết nối khi thao tác | MEDIUM | Tất cả | PROPOSED |
| EXC-019 | Đồng bộ/gửi lại tạo nguy cơ giao dịch trùng | CRITICAL | BP-05, BP-08 | PROPOSED |
| EXC-020 | Dữ liệu/chứng từ không nhất quán | HIGH | Tất cả | PROPOSED |
| EXC-021 | Nghi ngờ gian lận hoặc thao tác vượt quyền | CRITICAL | Tất cả | PROPOSED |

## 5. Chi tiết xử lý ngoại lệ

### EXC-001 — Khách hàng yêu cầu đổi lịch

- Mức: PROPOSED
- Rủi ro: MEDIUM
- Quy trình: BP-01, BP-04
- Điều kiện phát sinh: Khách đề nghị đổi ngày, giờ, địa điểm hoặc người liên hệ sau khi đã có lịch/Work Order.
- Cách phát hiện: CSKH nhận cuộc gọi/tin nhắn; nhân viên ghi nhận yêu cầu trên hồ sơ.
- Tiếp nhận: Nhân viên tiếp nhận/CSKH.
- Chịu trách nhiệm xử lý: Điều phối.
- Quyết định/phê duyệt: Điều phối trong phạm vi lịch và quyền được giao; trường hợp ảnh hưởng cam kết hợp đồng hoặc chi phí phải chuyển quản lý có thẩm quyền.
- Các bước:
  1. Ghi nhận lịch cũ, lịch khách đề xuất, lý do và người yêu cầu.
  2. Kiểm tra trạng thái Work Order, lịch đội, kỹ năng và vật tư đã chuẩn bị.
  3. Đánh giá ảnh hưởng tới lịch các công việc khác và chi phí phát sinh nếu có.
  4. Đề xuất lịch thay thế; xác nhận với khách trước khi cập nhật lịch.
  5. Thông báo cho trưởng đội/kỹ thuật viên và bộ phận liên quan.
  6. Lưu lịch sử lịch cũ và lịch mới.
- Chứng từ/dữ liệu: Yêu cầu đổi lịch, lịch sử trao đổi, lịch điều phối trước/sau, lý do và người xác nhận.
- Kết quả/đóng: Lịch mới được các bên xác nhận, nhân sự liên quan đã nhận thông tin; hoặc yêu cầu bị từ chối có lý do và được thông báo.
- BR liên quan: BR-024 đến BR-029, BR-085, BR-086.
- Chờ xác nhận: Khoảng thời gian tối thiểu được đổi lịch, phí đổi lịch, quyền duyệt và cách xử lý lịch đã đặt vật tư/nhà cung cấp.

### EXC-002 — Khách hàng hủy dịch vụ

- Mức: PENDING
- Rủi ro: HIGH
- Quy trình: BP-01, BP-02, BP-03, BP-05, BP-08
- Điều kiện phát sinh: Khách yêu cầu hủy trước hoặc sau khi báo giá được chấp thuận, hợp đồng ký hoặc Work Order được tạo.
- Cách phát hiện: CSKH tiếp nhận yêu cầu hủy hoặc khách không tiếp tục xác nhận dịch vụ.
- Tiếp nhận: Nhân viên tiếp nhận/CSKH.
- Chịu trách nhiệm xử lý: CSKH phối hợp điều phối và kế toán; mua hàng/kho tham gia nếu đã đặt hoặc xuất vật tư.
- Quyết định/phê duyệt: Quản lý có thẩm quyền theo hợp đồng, policy hủy và Approval Matrix.
- Các bước:
  1. Xác minh người yêu cầu có quyền đại diện khách hàng.
  2. Xác định trạng thái báo giá, hợp đồng, Work Order và phần công việc đã thực hiện.
  3. Kiểm tra khoản khách đã trả, chi phí đã phát sinh, vật tư đã mua/cấp phát và nghĩa vụ với nhà cung cấp.
  4. Đối chiếu điều khoản hủy/hoàn tiền đã được khách chấp thuận.
  5. Lập phương án xử lý và trình duyệt nếu có khoản thu, hoàn tiền hoặc chi phí cần quyết định.
  6. Chỉ cập nhật trạng thái/hủy giao dịch liên quan sau khi có quyết định hợp lệ; không xóa lịch sử.
  7. Thông báo kết quả và lưu bằng chứng.
- Chứng từ/dữ liệu: Yêu cầu hủy, hợp đồng/báo giá, Work Order, biên bản hiện trạng, khoản thu, chi phí phát sinh, chứng từ vật tư và quyết định duyệt.
- Kết quả/đóng: Phạm vi hủy được xác nhận; công việc, vật tư, khoản thu/hoàn tiền và công nợ liên quan được xử lý hoặc chuyển trạng thái theo quyết định.
- BR liên quan: BR-013 đến BR-020, BR-030 đến BR-039, BR-050 đến BR-069, BR-085, BR-086.
- Chờ xác nhận: Chính sách phí hủy, cách tính chi phí đã phát sinh, điều khoản hoàn tiền và thẩm quyền quyết định. Cần LEGAL-REVIEW theo hợp đồng và quy định áp dụng.

### EXC-003 — Khách hàng từ chối báo giá

- Mức: CONFIRMED
- Rủi ro: MEDIUM
- Quy trình: BP-02, BP-03
- Điều kiện phát sinh: Khách không chấp thuận báo giá hoặc từ chối tiếp tục sửa chữa sau khảo sát.
- Cách phát hiện: Khách từ chối trực tiếp hoặc hết thời hạn phản hồi theo báo giá đã thông báo.
- Tiếp nhận: Nhân viên tiếp nhận/CSKH.
- Chịu trách nhiệm xử lý: CSKH phối hợp nhân viên khảo sát/điều phối.
- Quyết định/phê duyệt: Không cần duyệt thêm nếu chỉ đóng yêu cầu và không phát sinh khoản thu ngoài policy; khoản phí kiểm tra phải tuân thủ điều kiện đã thông báo và khách đồng ý.
- Các bước:
  1. Ghi nhận báo giá/version đã gửi và phản hồi của khách.
  2. Xác định khách từ chối toàn bộ hay chỉ một phần phạm vi.
  3. Kiểm tra có phí kiểm tra áp dụng hay không, đã báo trước và có bằng chứng khách đồng ý chưa.
  4. Nếu đủ điều kiện thu phí, chuyển thông tin cho kế toán/thu ngân theo quy trình; nếu không đủ điều kiện thì không tự tạo khoản phải thu.
  5. Đóng hoặc giữ yêu cầu theo quyết định của khách; bảo toàn báo giá và lịch sử.
- Chứng từ/dữ liệu: Báo giá/version, bằng chứng gửi/nhận, phản hồi từ chối, policy phí kiểm tra và bằng chứng khách đồng ý nếu có.
- Kết quả/đóng: Yêu cầu được đóng hoặc chờ quyết định tiếp theo; mọi khoản thu (nếu có) có căn cứ rõ ràng.
- BR liên quan: BR-010 đến BR-019, đặc biệt BR-011, BR-012; BR-085, BR-086.
- Chờ xác nhận: Thời hạn hiệu lực báo giá và quy tắc lưu yêu cầu không được khách phản hồi.

### EXC-004 — Kỹ thuật viên vắng mặt hoặc đến trễ

- Mức: PROPOSED
- Rủi ro: HIGH
- Quy trình: BP-04, BP-06
- Điều kiện phát sinh: Kỹ thuật viên không có mặt, đến trễ hoặc không thể tiếp tục ca đã phân công.
- Cách phát hiện: Kỹ thuật viên báo vắng; trưởng đội/điều phối xác minh không có mặt theo lịch.
- Tiếp nhận: Trưởng đội hoặc điều phối.
- Chịu trách nhiệm xử lý: Điều phối; trưởng đội xác minh tình trạng nhân sự.
- Quyết định/phê duyệt: Điều phối quyết định đổi người/đổi lịch trong quyền được giao; xử lý kỷ luật hoặc ảnh hưởng lương thuộc quy trình nhân sự riêng và phải có căn cứ.
- Các bước:
  1. Xác minh tình trạng, lý do và thời điểm có thể tham gia.
  2. Đánh giá ảnh hưởng tới an toàn, cam kết với khách và công việc đang thực hiện.
  3. Kiểm tra nhân sự thay thế có kỹ năng, cấp bậc và lịch phù hợp.
  4. Nếu không có người phù hợp, đề xuất đổi lịch hoặc phương án khác và thông báo khách.
  5. Cập nhật phân công, thời gian thực tế và lý do thay đổi.
  6. Chuyển vấn đề chấm công/nhân sự cho bộ phận có trách nhiệm; không tự ý trừ lương.
- Chứng từ/dữ liệu: Lịch phân công, báo vắng, xác minh của trưởng đội, lịch thay thế, thông báo khách và dữ liệu chấm công.
- Kết quả/đóng: Công việc có phương án nhân lực được xác nhận; chênh lệch giờ công được ghi nhận để xử lý theo quy trình nhân sự.
- BR liên quan: BR-024 đến BR-029, BR-040 đến BR-049.
- Chờ xác nhận: Quy trình báo vắng, thời gian thông báo, danh sách nhân sự dự phòng và thẩm quyền điều phối ngoài giờ.

### EXC-005 — Không đủ kỹ năng hoặc nhân lực thực hiện

- Mức: PROPOSED
- Rủi ro: HIGH
- Quy trình: BP-04, BP-06
- Điều kiện phát sinh: Công việc yêu cầu kỹ năng/chứng chỉ/số người hoặc cấp bậc cao hơn nguồn lực được phân công.
- Cách phát hiện: Trưởng đội đánh giá trước khi đi hoặc kỹ thuật viên phát hiện tại hiện trường.
- Tiếp nhận: Trưởng đội/điều phối.
- Chịu trách nhiệm xử lý: Điều phối phối hợp quản lý kỹ thuật/nhân sự.
- Quyết định/phê duyệt: Quản lý vận hành quyết định điều phối lại trong phạm vi; trường hợp thuê ngoài hoặc phát sinh chi phí cần phê duyệt riêng.
- Các bước:
  1. Xác định yêu cầu kỹ năng, số lượng nhân sự và mức độ công việc thực tế.
  2. So sánh với hồ sơ kỹ năng/cấp bậc và tình trạng sẵn sàng của đội.
  3. Không cho thực hiện phần việc vượt năng lực hoặc điều kiện an toàn.
  4. Tìm nhân sự bổ sung/đội phù hợp hoặc đề xuất đổi lịch.
  5. Nếu phạm vi/chi phí thay đổi, xin chấp thuận theo quy trình báo giá.
  6. Cập nhật phân công và thông báo khách.
- Chứng từ/dữ liệu: Yêu cầu kỹ thuật, hồ sơ kỹ năng, phân công ban đầu/mới, biên bản đánh giá và chấp thuận phát sinh nếu có.
- Kết quả/đóng: Nguồn lực đáp ứng yêu cầu hoặc công việc được hoãn/chuyển phương án có thông báo.
- BR liên quan: BR-024, BR-025, BR-027, BR-028, BR-014 đến BR-016.
- Chờ xác nhận: Ma trận kỹ năng, công việc yêu cầu chứng chỉ, số người tối thiểu và quy trình phê duyệt thuê ngoài.

### EXC-006 — Thiếu vật tư tại thời điểm chuẩn bị hoặc thực hiện

- Mức: PROPOSED
- Rủi ro: HIGH
- Quy trình: BP-05, BP-06
- Điều kiện phát sinh: Tồn khả dụng không đủ, vật tư đã được giữ cho công việc khác hoặc số lượng thực tế khác nhu cầu.
- Cách phát hiện: Kho kiểm tra yêu cầu cấp phát; kỹ thuật viên/trưởng đội phát hiện tại hiện trường.
- Tiếp nhận: Kho hoặc trưởng đội.
- Chịu trách nhiệm xử lý: Kho phối hợp điều phối và mua hàng.
- Quyết định/phê duyệt: Người có thẩm quyền duyệt điều chuyển/mua hàng theo Approval Matrix.
- Các bước:
  1. Xác minh mã vật tư, đơn vị tính, số lượng yêu cầu, tồn thực tế và tồn đã giữ.
  2. Kiểm tra khả năng điều chuyển từ kho khác hoặc thu hồi vật tư chưa sử dụng.
  3. Nếu cần mua, lập đề nghị mua và thực hiện phê duyệt.
  4. Đánh giá ảnh hưởng tiến độ; không tự thay vật tư khác nếu chưa xác nhận tương thích và được duyệt.
  5. Thông báo điều phối/khách nếu ảnh hưởng lịch hoặc phạm vi.
  6. Cập nhật cấp phát sau khi vật tư thực sự được giao nhận.
- Chứng từ/dữ liệu: Yêu cầu vật tư, số liệu tồn, phiếu giữ/cấp phát, đề nghị điều chuyển/mua, PO và thông tin tiến độ.
- Kết quả/đóng: Đã cấp đủ vật tư phù hợp hoặc Work Order được đổi lịch/phương án có phê duyệt.
- BR liên quan: BR-030 đến BR-039, BR-085, BR-086.
- Chờ xác nhận: Tồn an toàn, mức ưu tiên cấp phát, quyền điều chuyển và ngưỡng mua khẩn cấp.

### EXC-007 — Nhà cung cấp giao sai, thiếu hoặc hàng lỗi

- Mức: PROPOSED
- Rủi ro: HIGH
- Quy trình: BP-05
- Điều kiện phát sinh: Hàng nhận không đúng PO, sai quy cách, thiếu số lượng, hư hỏng hoặc không đạt chất lượng.
- Cách phát hiện: Kho/người nhận kiểm tra khi giao hàng hoặc phát hiện khi mở kiện/đưa vào sử dụng.
- Tiếp nhận: Kho/người nhận hàng.
- Chịu trách nhiệm xử lý: Mua hàng phối hợp kho và nhà cung cấp.
- Quyết định/phê duyệt: Người có thẩm quyền quyết định nhận có điều kiện, từ chối, đổi/trả hoặc chấp nhận sai lệch theo policy.
- Các bước:
  1. Đối chiếu PO, phiếu giao, số lượng, mã hàng và tiêu chuẩn đã đặt.
  2. Ghi nhận riêng số lượng đạt, thiếu, sai và hỏng; chụp bằng chứng khi phù hợp.
  3. Cách ly hàng không đạt, không nhập chung vào tồn khả dụng.
  4. Lập biên bản sai lệch và gửi yêu cầu xử lý nhà cung cấp.
  5. Chỉ nhập kho phần hàng đạt hoặc phần được người có thẩm quyền chấp thuận.
  6. Theo dõi giao bù/đổi/trả/điều chỉnh chứng từ và công nợ.
- Chứng từ/dữ liệu: PO, phiếu giao, biên bản kiểm nhận, hình ảnh, biên bản sai lệch, xác nhận nhà cung cấp, phiếu nhập/đổi/trả.
- Kết quả/đóng: Sai lệch được giải quyết, số lượng tồn và công nợ phản ánh đúng hàng thực nhận.
- BR liên quan: BR-036 đến BR-039, BR-083, BR-085, BR-086.
- Chờ xác nhận: Tiêu chuẩn kiểm nhận, quyền từ chối hàng, quy trình hàng bảo hành/đổi trả và thời hạn khiếu nại nhà cung cấp.

### EXC-008 — Chênh lệch hoặc nghi thất thoát vật tư

- Mức: PROPOSED
- Rủi ro: HIGH
- Quy trình: BP-05, BP-06, BP-08
- Điều kiện phát sinh: Số lượng thực tế khác số liệu hệ thống; vật tư đã xuất nhưng chưa xác định nhận, sử dụng, hoàn trả hoặc hỏng.
- Cách phát hiện: Kiểm kê, đối soát kho, xác nhận của kỹ thuật viên hoặc phản ánh từ quản lý.
- Tiếp nhận: Kho/quản lý vận hành.
- Chịu trách nhiệm xử lý: Kho phối hợp trưởng đội, kỹ thuật viên và kế toán.
- Quyết định/phê duyệt: Người có thẩm quyền độc lập với người lập giao dịch quyết định điều chỉnh; vấn đề nhân sự chuyển quy trình riêng.
- Các bước:
  1. Khóa phạm vi đối soát liên quan nếu cần để tránh phát sinh sai lệch tiếp.
  2. Đối chiếu phiếu xuất, xác nhận nhận hàng, sử dụng trên Work Order, hoàn trả, hỏng và điều chuyển.
  3. Kiểm kê thực tế có người chứng kiến phù hợp; ghi nhận thời điểm và phạm vi.
  4. Phân loại nguyên nhân: nhập liệu, đơn vị tính, giao nhận, sử dụng, hoàn trả, hư hỏng hoặc chưa xác định.
  5. Lập biên bản và trình duyệt điều chỉnh tồn nếu có căn cứ.
  6. Nếu có dấu hiệu gian lận, bảo toàn chứng từ và chuyển cấp có thẩm quyền xác minh.
  7. Không tự động quy trách nhiệm hoặc khấu trừ lương kỹ thuật viên.
- Chứng từ/dữ liệu: Phiếu kho, xác nhận giao nhận, Work Order, biên bản kiểm kê, hình ảnh, giải trình, quyết định điều chỉnh.
- Kết quả/đóng: Chênh lệch được giải thích/điều chỉnh hợp lệ hoặc chuyển hồ sơ điều tra; không đóng khi chưa có căn cứ.
- BR liên quan: BR-032 đến BR-035, BR-045, BR-049, BR-080 đến BR-086.
- Chờ xác nhận: Chu kỳ kiểm kê, thành phần kiểm kê, ngưỡng báo cáo và quy trình xử lý trách nhiệm. Việc khấu trừ/bồi thường cần LEGAL-REVIEW.

### EXC-009 — Phát sinh ngoài phạm vi đã duyệt

- Mức: CONFIRMED
- Rủi ro: HIGH
- Quy trình: BP-06, BP-07
- Điều kiện phát sinh: Khách yêu cầu thêm việc hoặc hiện trường cho thấy cần thêm vật tư, nhân công hay thay đổi kỹ thuật ngoài phạm vi đã chấp thuận.
- Cách phát hiện: Kỹ thuật viên/trưởng đội phát hiện hoặc khách yêu cầu tại hiện trường.
- Tiếp nhận: Trưởng đội/kỹ thuật viên.
- Chịu trách nhiệm xử lý: Trưởng đội phối hợp CSKH/khảo sát/báo giá.
- Quyết định/phê duyệt: Người có thẩm quyền duyệt báo giá/phạm vi; khách hàng hoặc đại diện hợp lệ phải chấp thuận trước khi thực hiện phần phát sinh.
- Các bước:
  1. Tạm dừng phần việc phát sinh, bảo đảm phần công việc đang làm không gây nguy hiểm.
  2. Ghi nhận nội dung, lý do, hình ảnh/hiện trạng và tác động tới vật tư, nhân công, thời gian.
  3. Lập báo giá/phiên bản bổ sung hoặc phương án thay đổi.
  4. Trình duyệt nội bộ theo thẩm quyền.
  5. Gửi khách và lưu bằng chứng chấp thuận.
  6. Chỉ tiếp tục phần phát sinh sau khi có chấp thuận hợp lệ.
  7. Nếu khách từ chối, ghi nhận phạm vi không thực hiện và xử lý phần việc ban đầu theo thỏa thuận.
- Chứng từ/dữ liệu: Work Order gốc, mô tả phát sinh, hình ảnh, báo giá/version, phê duyệt nội bộ và xác nhận của khách.
- Kết quả/đóng: Phần phát sinh được thực hiện đúng phiên bản đã duyệt hoặc được ghi nhận không thực hiện.
- BR liên quan: BR-014 đến BR-019, BR-020 đến BR-023, BR-070 đến BR-073, BR-085, BR-086.
- Chờ xác nhận: Hình thức chấp thuận điện tử, trường hợp khẩn cấp và người đại diện khách được quyền duyệt.

### EXC-010 — Điều kiện hiện trường không an toàn

- Mức: PROPOSED
- Rủi ro: CRITICAL
- Quy trình: BP-02, BP-06
- Điều kiện phát sinh: Có nguy cơ gây thương tích, cháy nổ, điện giật, sập đổ, hóa chất hoặc điều kiện vượt khả năng/thiết bị bảo hộ hiện có.
- Cách phát hiện: Bất kỳ nhân viên nào tại hiện trường nhận thấy nguy cơ.
- Tiếp nhận: Kỹ thuật viên/trưởng đội.
- Chịu trách nhiệm xử lý: Trưởng đội và quản lý an toàn/vận hành theo cơ cấu doanh nghiệp.
- Quyết định/phê duyệt: Người có thẩm quyền về an toàn quyết định điều kiện tiếp tục; không ai được yêu cầu nhân viên tiếp tục khi nguy cơ nghiêm trọng chưa được kiểm soát.
- Các bước:
  1. Dừng phần công việc có nguy cơ và đưa người ra khỏi khu vực nguy hiểm nếu cần.
  2. Không tự ý thực hiện biện pháp vượt năng lực hoặc thiếu thiết bị bảo hộ.
  3. Thông báo trưởng đội/quản lý và khách theo cách an toàn.
  4. Ghi nhận hiện trạng, nguy cơ, người liên quan và biện pháp đã thực hiện.
  5. Đánh giá cần chuyên gia, thiết bị hoặc điều kiện bổ sung nào.
  6. Chỉ tiếp tục khi nguy cơ đã được kiểm soát và người có thẩm quyền cho phép.
  7. Nếu không thể bảo đảm an toàn, đề xuất hoãn/hủy phần công việc.
- Chứng từ/dữ liệu: Báo cáo sự cố/nguy cơ, hình ảnh phù hợp, biên bản hiện trường, xác nhận đánh giá và quyết định tiếp tục/dừng.
- Kết quả/đóng: Nguy cơ được kiểm soát hoặc công việc được dừng/đổi phương án; hồ sơ an toàn được lưu.
- BR liên quan: BR-020 đến BR-029, BR-070 đến BR-079.
- Chờ xác nhận: Quy trình an toàn, người phụ trách an toàn, biểu mẫu sự cố và yêu cầu pháp lý theo ngành nghề. Cần LEGAL-REVIEW.

### EXC-011 — Khách hàng từ chối nghiệm thu

- Mức: PROPOSED
- Rủi ro: HIGH
- Quy trình: BP-07, BP-08
- Điều kiện phát sinh: Khách không ký/xác nhận nghiệm thu hoặc cho rằng kết quả không đạt.
- Cách phát hiện: Khách từ chối xác nhận hoặc ghi nhận ý kiến không đồng ý trong biên bản.
- Tiếp nhận: Trưởng đội/CSKH.
- Chịu trách nhiệm xử lý: Quản lý vận hành phối hợp trưởng đội và bộ phận kỹ thuật.
- Quyết định/phê duyệt: Người có thẩm quyền quyết định phương án khắc phục/tranh chấp; kế toán chỉ quyết toán theo trạng thái và căn cứ hợp lệ.
- Các bước:
  1. Ghi nhận rõ hạng mục khách không đồng ý, không ép khách ký xác nhận không đúng thực tế.
  2. Đối chiếu phạm vi hợp đồng/báo giá, checklist và kết quả thực hiện.
  3. Thu thập hình ảnh, thông số, biên bản và ý kiến các bên.
  4. Phân loại lỗi kỹ thuật, khác biệt phạm vi, kỳ vọng chưa thống nhất hoặc nguyên nhân khách quan.
  5. Đề xuất sửa chữa, kiểm tra lại, nghiệm thu một phần hoặc phương án giải quyết khác.
  6. Trình duyệt nếu phát sinh chi phí, giảm giá, hoàn tiền hoặc thay đổi nghĩa vụ.
  7. Cập nhật trạng thái thanh toán/công nợ theo kết quả được xác nhận; không tự coi toàn bộ công việc đã nghiệm thu.
- Chứng từ/dữ liệu: Checklist nghiệm thu, biên bản từ chối/ý kiến khách, ảnh, hợp đồng/báo giá, biên bản xử lý và xác nhận sau khắc phục.
- Kết quả/đóng: Có kết quả nghiệm thu hoặc quyết định xử lý tranh chấp; nghĩa vụ tài chính được cập nhật theo căn cứ.
- BR liên quan: BR-070 đến BR-073, BR-076, BR-077, BR-085, BR-086.
- Chờ xác nhận: Tiêu chí nghiệm thu, nghiệm thu một phần, thời gian phản hồi và cấp xử lý tranh chấp.

### EXC-012 — Khách hàng phản ánh chất lượng hoặc khiếu nại

- Mức: PROPOSED
- Rủi ro: HIGH
- Quy trình: BP-07, BP-09
- Điều kiện phát sinh: Khách phản ánh chất lượng, thái độ, tiến độ, thiệt hại tài sản hoặc kết quả dịch vụ.
- Cách phát hiện: CSKH tiếp nhận qua điện thoại, văn bản, ứng dụng hoặc nhân viên báo cáo.
- Tiếp nhận: CSKH.
- Chịu trách nhiệm xử lý: Quản lý vận hành chỉ định đầu mối; trưởng đội/kỹ thuật xác minh phần chuyên môn.
- Quyết định/phê duyệt: Quản lý có thẩm quyền quyết định biện pháp khắc phục/đền bù/hoàn tiền theo policy và pháp luật.
- Các bước:
  1. Tạo hồ sơ khiếu nại riêng, ghi nhận nguyên văn nội dung và thời điểm.
  2. Xác định Work Order, nhân sự, địa điểm, thiết bị và hợp đồng liên quan.
  3. Đánh giá mức độ khẩn cấp, an toàn và nguy cơ thiệt hại tiếp diễn.
  4. Bảo toàn hình ảnh, chứng từ, trao đổi và lời trình bày các bên.
  5. Xác minh độc lập; không mặc định lỗi thuộc khách hoặc kỹ thuật viên.
  6. Đề xuất biện pháp khắc phục và trình duyệt nếu có ảnh hưởng tài chính/pháp lý.
  7. Thông báo kết quả, theo dõi việc thực hiện và ghi nhận phản hồi.
- Chứng từ/dữ liệu: Hồ sơ khiếu nại, bằng chứng, Work Order, biên bản xác minh, quyết định xử lý và xác nhận kết quả.
- Kết quả/đóng: Khiếu nại được giải quyết theo phương án có thẩm quyền; nếu chưa thống nhất phải giữ trạng thái tranh chấp/chuyển cấp.
- BR liên quan: BR-070 đến BR-079, BR-085, BR-086.
- Chờ xác nhận: Kênh tiếp nhận, phân loại mức độ, thời hạn phản hồi và cấp giải quyết. Cần LEGAL-REVIEW với trường hợp bồi thường/tranh chấp.

### EXC-013 — Thiếu tiền khi bàn giao khoản thu

- Mức: PROPOSED
- Rủi ro: CRITICAL
- Quy trình: BP-08
- Điều kiện phát sinh: Số tiền bàn giao thấp hơn khoản đã thu/được giao giữ hoặc chứng từ không khớp.
- Cách phát hiện: Đối soát theo khu vực/ca, xác nhận của thủ quỹ/kế toán hoặc báo cáo của kỹ thuật viên.
- Tiếp nhận: Người nhận bàn giao/kế toán/thu ngân.
- Chịu trách nhiệm xử lý: Kế toán/thu ngân phối hợp quản lý vận hành và người trực tiếp bàn giao.
- Quyết định/phê duyệt: Quản lý có thẩm quyền xử lý chênh lệch; mọi quyết định thu hồi/bồi thường/khấu trừ phải có căn cứ và rà soát pháp lý.
- Các bước:
  1. Lập biên bản chênh lệch, xác định ca, người giao/nhận và khoản thu liên quan.
  2. Đếm/đối soát lại có sự chứng kiến phù hợp; kiểm tra phiếu thu, hóa đơn/chứng từ và xác nhận khách.
  3. Phân biệt tiền chưa bàn giao, ghi nhận sai, hoàn tiền hợp lệ, khoản thu chưa xác nhận và thiếu hụt chưa rõ nguyên nhân.
  4. Bảo toàn chứng từ, lịch sử trao đổi và dữ liệu hệ thống.
  5. Chuyển quản lý có thẩm quyền xác minh; không tự kết luận gian lận.
  6. Chỉ ghi nhận điều chỉnh tài chính sau khi có căn cứ và phê duyệt.
  7. Rà soát policy tiền mặt theo khu vực/ca để xác định lỗ hổng kiểm soát.
- Chứng từ/dữ liệu: Phiếu thu, biên bản bàn giao, bảng đối soát, xác nhận khách, nhật ký và biên bản giải trình.
- Kết quả/đóng: Chênh lệch được giải thích và xử lý theo quyết định; nếu chưa rõ phải giữ hồ sơ mở/điều tra.
- BR liên quan: BR-056 đến BR-058, BR-080 đến BR-086.
- Chờ xác nhận: Hạn mức giữ tiền, thời hạn bàn giao, người đối soát, cách xử lý thiếu hụt. Việc khấu trừ/bồi thường cần LEGAL-REVIEW.

### EXC-014 — Công nợ khách hàng quá hạn hoặc tranh chấp

- Mức: PENDING
- Rủi ro: HIGH
- Quy trình: BP-08
- Điều kiện phát sinh: Khoản phải thu quá hạn theo thỏa thuận hoặc khách không đồng ý số tiền phải trả.
- Cách phát hiện: Báo cáo tuổi nợ, đối chiếu công nợ hoặc phản hồi của khách.
- Tiếp nhận: Kế toán công nợ.
- Chịu trách nhiệm xử lý: Kế toán phối hợp CSKH/quản lý hợp đồng.
- Quyết định/phê duyệt: Quản lý có thẩm quyền quyết định gia hạn, phương án thu hồi, giảm/điều chỉnh hoặc chuyển xử lý tranh chấp.
- Các bước:
  1. Đối chiếu hợp đồng, báo giá được duyệt, nghiệm thu, hóa đơn/chứng từ và lịch sử thanh toán.
  2. Xác định khoản đến hạn, khoản đã thu, khoản khách đang tranh chấp và căn cứ từng khoản.
  3. Liên hệ khách bằng kênh phù hợp, ghi nhận nội dung trao đổi.
  4. Nếu khách khiếu nại số tiền, chuyển xác minh nghiệp vụ trước khi tiếp tục yêu cầu thanh toán phần đang tranh chấp.
  5. Đề xuất lịch thanh toán/gia hạn hoặc phương án xử lý theo policy.
  6. Ghi nhận khoản thu từng lần và số dư còn lại.
- Chứng từ/dữ liệu: Hợp đồng, báo giá/version, nghiệm thu, hóa đơn/chứng từ, sổ công nợ, xác nhận đối chiếu và lịch sử liên hệ.
- Kết quả/đóng: Khoản nợ được thanh toán, có thỏa thuận xử lý được duyệt hoặc chuyển hồ sơ tranh chấp/thu hồi theo quy định.
- BR liên quan: BR-050 đến BR-055, BR-066, BR-067, BR-076, BR-077.
- Chờ xác nhận: Tuổi nợ cảnh báo, hạn mức tín dụng, chính sách gia hạn, quyền giảm nợ và quy trình xử lý nợ khó thu. Cần LEGAL-REVIEW với biện pháp thu hồi đặc biệt.

### EXC-015 — Tạm ứng thiếu chứng từ hoặc chưa hoàn ứng

- Mức: PROPOSED
- Rủi ro: HIGH
- Quy trình: BP-08
- Điều kiện phát sinh: Người nhận tạm ứng chưa nộp đủ chứng từ, chưa hoàn tiền dư hoặc có khoản chi vượt số tạm ứng.
- Cách phát hiện: Đến bước quyết toán tạm ứng hoặc báo cáo theo dõi tạm ứng.
- Tiếp nhận: Kế toán.
- Chịu trách nhiệm xử lý: Kế toán phối hợp người nhận tạm ứng và quản lý trực tiếp.
- Quyết định/phê duyệt: Người có thẩm quyền duyệt chi phí hợp lệ/ngoại lệ; không tự duyệt khoản chi của chính mình.
- Các bước:
  1. Đối chiếu phiếu tạm ứng, mục đích, người nhận, số tiền và thời hạn đã được duyệt.
  2. Yêu cầu bảng kê chi và chứng từ tương ứng.
  3. Phân loại khoản có chứng từ hợp lệ, thiếu chứng từ, không đúng mục đích và tiền chưa sử dụng.
  4. Yêu cầu hoàn phần dư hoặc trình duyệt khoản chi vượt tạm ứng theo policy.
  5. Khoản thiếu chứng từ phải ghi nhận trạng thái chờ bổ sung/giải trình; không tự động coi là chi phí hợp lệ.
  6. Chỉ tất toán khi có đủ căn cứ hoặc quyết định xử lý được phê duyệt.
- Chứng từ/dữ liệu: Đề nghị/phiếu tạm ứng, phê duyệt, bảng kê, hóa đơn/chứng từ, xác nhận hoàn tiền và giải trình.
- Kết quả/đóng: Tạm ứng được quyết toán, hoàn trả hoặc chuyển xử lý theo quyết định; số dư còn phải theo dõi.
- BR liên quan: BR-059, BR-060, BR-062, BR-063, BR-085, BR-086.
- Chờ xác nhận: Hạn mức, thời hạn nộp chứng từ, loại chứng từ chấp nhận, cách xử lý trường hợp mất chứng từ. Cần LEGAL-REVIEW về hạch toán và trách nhiệm người lao động.

### EXC-016 — Tranh chấp phạm vi bảo hành

- Mức: PENDING
- Rủi ro: HIGH
- Quy trình: BP-09
- Điều kiện phát sinh: Khách yêu cầu bảo hành nhưng doanh nghiệp chưa xác định lỗi thuộc phạm vi bảo hành, lỗi sử dụng, hao mòn hoặc nguyên nhân khác.
- Cách phát hiện: Khách gửi yêu cầu bảo hành hoặc kỹ thuật viên phát hiện vấn đề sau dịch vụ.
- Tiếp nhận: CSKH/bộ phận bảo hành.
- Chịu trách nhiệm xử lý: Quản lý bảo hành phối hợp kỹ thuật và quản lý vận hành.
- Quyết định/phê duyệt: Người có thẩm quyền quyết định chấp nhận/từ chối/phương án hỗ trợ theo hợp đồng và policy.
- Các bước:
  1. Tra cứu Work Order, ngày nghiệm thu, phạm vi công việc và điều khoản bảo hành.
  2. Ghi nhận hiện tượng, thời điểm phát hiện và điều kiện sử dụng do khách cung cấp.
  3. Tổ chức kiểm tra hiện trạng; không kết luận nguyên nhân khi chưa đủ bằng chứng.
  4. Đối chiếu điều kiện bảo hành và lịch sử sửa chữa/thay thế.
  5. Lập kết quả xác minh, nêu rõ phần đủ điều kiện và phần chưa đủ căn cứ.
  6. Trình duyệt phương án sửa chữa, hỗ trợ có phí hoặc từ chối có giải thích.
  7. Thông báo khách và lưu xác nhận.
- Chứng từ/dữ liệu: Work Order gốc, nghiệm thu, điều khoản bảo hành, ảnh/video, biên bản kiểm tra và quyết định.
- Kết quả/đóng: Yêu cầu được chấp nhận, từ chối có căn cứ hoặc chuyển trạng thái tranh chấp.
- BR liên quan: BR-074 đến BR-079, BR-085, BR-086.
- Chờ xác nhận: Thời hạn, phạm vi, điều kiện loại trừ, chi phí đi lại/kiểm tra và cấp giải quyết tranh chấp. Cần LEGAL-REVIEW.

### EXC-017 — Công việc phải làm lại

- Mức: PROPOSED
- Rủi ro: HIGH
- Quy trình: BP-06, BP-07, BP-09
- Điều kiện phát sinh: Kết quả không đạt, lỗi kỹ thuật, hư hỏng hoặc khiếu nại cần thực hiện lại một phần/toàn bộ.
- Cách phát hiện: Kiểm tra chất lượng, nghiệm thu, khiếu nại hoặc kiểm tra bảo hành.
- Tiếp nhận: Trưởng đội/CSKH.
- Chịu trách nhiệm xử lý: Quản lý vận hành phối hợp trưởng đội và kỹ thuật.
- Quyết định/phê duyệt: Quản lý có thẩm quyền quyết định phương án và cách phân loại chi phí.
- Các bước:
  1. Tạo hồ sơ làm lại liên kết Work Order gốc.
  2. Xác minh nguyên nhân và phân loại: lỗi thực hiện, thay đổi yêu cầu, vật tư lỗi, điều kiện khách quan hoặc chưa xác định.
  3. Xác định phạm vi cần làm lại, nhân lực, vật tư và ảnh hưởng lịch.
  4. Phê duyệt phương án và nguồn chi phí trước khi triển khai.
  5. Thực hiện, ghi nhận giờ công/vật tư riêng để không làm sai giá vốn công việc gốc.
  6. Kiểm tra lại và lấy xác nhận kết quả.
  7. Cập nhật hồ sơ chất lượng và bài học phòng ngừa.
- Chứng từ/dữ liệu: Work Order gốc, hồ sơ nghiệm thu/khiếu nại, biên bản xác minh, phê duyệt, giờ công, vật tư và kết quả làm lại.
- Kết quả/đóng: Công việc làm lại được xác minh và nghiệm thu; nguyên nhân/chi phí được phân loại, không tự động quy trách nhiệm cá nhân.
- BR liên quan: BR-040 đến BR-049, BR-070 đến BR-079.
- Chờ xác nhận: Tiêu chí lỗi, quyền duyệt làm lại, phân bổ chi phí và cơ chế đánh giá chất lượng. Không dùng định mức giờ công đơn lẻ làm căn cứ tự động phạt nhân viên.

### EXC-018 — Mất kết nối khi thao tác

- Mức: PROPOSED
- Rủi ro: MEDIUM
- Quy trình: Tất cả
- Điều kiện phát sinh: Thiết bị mất mạng, timeout hoặc không nhận được phản hồi khi người dùng tạo/cập nhật dữ liệu.
- Cách phát hiện: Ứng dụng báo mất kết nối/timeout hoặc người dùng không xác định được thao tác đã được máy chủ ghi nhận hay chưa.
- Tiếp nhận: Người dùng; bộ phận hỗ trợ tiếp nhận nếu lỗi kéo dài.
- Chịu trách nhiệm xử lý: Quản trị hệ thống/đội kỹ thuật phần mềm; chủ nghiệp vụ xác minh dữ liệu.
- Quyết định/phê duyệt: Chủ nghiệp vụ xác nhận kết quả nghiệp vụ; quản trị kỹ thuật không tự quyết định ghi nhận khoản tài chính/kho.
- Các bước:
  1. Hiển thị rõ trạng thái chưa gửi, đang gửi, đã xác nhận hoặc chưa xác định kết quả.
  2. Giữ dữ liệu người dùng đã nhập trong phạm vi an toàn; không báo thành công khi chưa có xác nhận.
  3. Với thao tác có thể thử lại, dùng mã định danh yêu cầu ổn định để tránh tạo bản ghi lặp.
  4. Khi có kết nối, kiểm tra trạng thái giao dịch trên máy chủ trước khi gửi lại.
  5. Nếu dữ liệu xung đột, đưa vào hàng chờ xử lý và yêu cầu người có thẩm quyền/đúng vai trò giải quyết.
  6. Ghi log lỗi kỹ thuật, thời điểm và mã tham chiếu nhưng hạn chế ghi dữ liệu nhạy cảm.
- Chứng từ/dữ liệu: Mã yêu cầu, loại thao tác, trạng thái gửi, thời điểm phát sinh/đồng bộ, thông báo lỗi và kết quả kiểm tra máy chủ.
- Kết quả/đóng: Dữ liệu được xác nhận đã lưu, được gửi lại an toàn hoặc chuyển xử lý xung đột; người dùng biết trạng thái cuối cùng.
- BR liên quan: BR-090, BR-093 đến BR-099.
- Chờ xác nhận: Phạm vi hỗ trợ offline, loại dữ liệu được lưu cục bộ, thời hạn hàng đợi và quy tắc giải quyết xung đột.

### EXC-019 — Đồng bộ hoặc gửi lại có nguy cơ tạo giao dịch trùng

- Mức: PROPOSED
- Rủi ro: CRITICAL
- Quy trình: BP-05, BP-08
- Điều kiện phát sinh: Một yêu cầu được gửi nhiều lần, webhook được phát lại hoặc hệ thống ngoài gửi lại cùng sự kiện.
- Cách phát hiện: Trùng mã tham chiếu, idempotency key, nội dung, số tiền hoặc cảnh báo đối soát.
- Tiếp nhận: Hệ thống tích hợp/nhân viên đối soát.
- Chịu trách nhiệm xử lý: Quản trị tích hợp phối hợp kế toán/kho và chủ nghiệp vụ.
- Quyết định/phê duyệt: Người phụ trách nghiệp vụ xác nhận giao dịch hợp lệ; điều chỉnh tài chính/kho phải theo quyền duyệt.
- Các bước:
  1. Đánh dấu sự kiện nhận được và tra cứu mã tham chiếu nguồn/khóa chống lặp.
  2. Kiểm tra giao dịch gốc đang ở trạng thái nào trước khi tạo mới.
  3. Nếu đã xử lý, trả lại kết quả tham chiếu giao dịch cũ thay vì tạo giao dịch mới.
  4. Nếu kết quả chưa xác định, đưa vào trạng thái chờ kiểm tra, không tự tạo thêm phiếu thu/chi/nhập/xuất.
  5. Đối chiếu hệ thống nguồn và hệ thống đích; lưu bằng chứng.
  6. Nếu đã phát sinh trùng, khóa quy trình xử lý tiếp theo trong phạm vi cần thiết và lập hồ sơ điều chỉnh có phê duyệt.
  7. Kiểm thử lại luồng gửi lại sau khi xử lý.
- Chứng từ/dữ liệu: Event ID, mã tham chiếu nguồn, idempotency key, payload đã kiểm soát dữ liệu nhạy cảm, log nhận/xử lý và giao dịch liên quan.
- Kết quả/đóng: Một sự kiện nghiệp vụ chỉ tạo đúng kết quả được xác nhận; giao dịch trùng (nếu có) được xử lý có audit trail.
- BR liên quan: BR-093, BR-094, BR-096, BR-099.
- Chờ xác nhận: Chiến lược idempotency theo tích hợp, thời gian lưu khóa, quy tắc đối soát và quy trình đảo/điều chỉnh giao dịch.

### EXC-020 — Dữ liệu hoặc chứng từ không nhất quán

- Mức: PROPOSED
- Rủi ro: HIGH
- Quy trình: Tất cả
- Điều kiện phát sinh: Thông tin khách, Work Order, báo giá, vật tư, thanh toán hoặc chứng từ khác mâu thuẫn giữa các nguồn.
- Cách phát hiện: Kiểm tra chéo, báo cáo ngoại lệ, người dùng phản ánh hoặc đồng bộ dữ liệu.
- Tiếp nhận: Người phát hiện; chuyển chủ sở hữu dữ liệu/nghiệp vụ liên quan.
- Chịu trách nhiệm xử lý: Bộ phận sở hữu nghiệp vụ; quản trị hệ thống hỗ trợ truy vết.
- Quyết định/phê duyệt: Người có thẩm quyền nghiệp vụ xác nhận nguồn đúng; điều chỉnh giao dịch đã duyệt phải theo Approval Matrix.
- Các bước:
  1. Tạo hồ sơ sai lệch, ghi rõ các trường/đối tượng và nguồn dữ liệu mâu thuẫn.
  2. Xác định dữ liệu gốc, thời điểm phát sinh, người nhập và lịch sử chỉnh sửa.
  3. Phân loại sai lệch nhập liệu, đồng bộ, version, đơn vị tính hoặc chứng từ.
  4. Không tự chọn một nguồn làm đúng nếu chưa có căn cứ nghiệp vụ.
  5. Yêu cầu chủ sở hữu dữ liệu xác minh và phê duyệt phương án sửa.
  6. Sửa bằng thao tác có lưu giá trị trước/sau, lý do và người duyệt.
  7. Kiểm tra ảnh hưởng tới báo cáo, tồn kho, công nợ và Work Order liên quan.
- Chứng từ/dữ liệu: Mã đối tượng, dữ liệu các nguồn, log, chứng từ gốc, giải trình và phê duyệt điều chỉnh.
- Kết quả/đóng: Có một trạng thái dữ liệu được xác nhận, các liên kết liên quan đã đối chiếu và lưu vết.
- BR liên quan: BR-086, BR-090 đến BR-099.
- Chờ xác nhận: Chủ sở hữu từng loại dữ liệu, thứ tự ưu tiên nguồn và quy trình sửa dữ liệu đã chốt kỳ.

### EXC-021 — Nghi ngờ gian lận hoặc thao tác vượt quyền

- Mức: PROPOSED
- Rủi ro: CRITICAL
- Quy trình: Tất cả
- Điều kiện phát sinh: Có dấu hiệu tài khoản dùng sai quyền, sửa/xóa chứng từ trái phép, giao dịch bất thường, thông đồng hoặc né kiểm soát.
- Cách phát hiện: Nhật ký hệ thống, đối soát, báo cáo nhân viên hoặc kiểm tra nội bộ.
- Tiếp nhận: Quản lý/đầu mối kiểm soát được doanh nghiệp chỉ định.
- Chịu trách nhiệm xử lý: Người phụ trách kiểm soát nội bộ phối hợp chủ nghiệp vụ và quản trị hệ thống.
- Quyết định/phê duyệt: Giám đốc/người được ủy quyền quyết định biện pháp; xử lý lao động/pháp lý theo quy trình và căn cứ phù hợp.
- Các bước:
  1. Ghi nhận dấu hiệu, phạm vi, thời điểm và tài khoản/đối tượng liên quan.
  2. Bảo toàn log, chứng từ và bằng chứng; giới hạn truy cập theo thẩm quyền.
  3. Đánh giá nguy cơ tiếp diễn; đề xuất tạm khóa quyền hoặc chặn giao dịch có căn cứ và phê duyệt phù hợp.
  4. Không tự ý sửa/xóa dữ liệu để che dấu sự kiện.
  5. Phân công người xác minh độc lập với người bị phản ánh/giao dịch liên quan.
  6. Lập kết quả xác minh và trình cấp có thẩm quyền quyết định.
  7. Thực hiện biện pháp khắc phục, rà soát quyền và kiểm tra các giao dịch liên quan.
- Chứng từ/dữ liệu: Báo cáo sự kiện, audit log, chứng từ, danh sách giao dịch liên quan, biên bản xác minh và quyết định xử lý.
- Kết quả/đóng: Có kết luận hoặc quyết định chuyển cơ quan/chuyên gia có thẩm quyền; lỗ hổng kiểm soát được ghi nhận và có biện pháp theo dõi.
- BR liên quan: BR-080 đến BR-089, BR-098, BR-099.
- Chờ xác nhận: Đầu mối tiếp nhận, quy trình điều tra, quyền tạm khóa, thời hạn bảo toàn bằng chứng và cơ chế báo cáo. Cần LEGAL-REVIEW khi liên quan dữ liệu cá nhân, lao động hoặc dấu hiệu vi phạm pháp luật.

## 6. Ma trận phân tuyến xử lý

| Nhóm ngoại lệ | Đầu mối tiếp nhận | Chủ trì xử lý | Cấp quyết định khi vượt quyền |
|---|---|---|---|
| Khách đổi lịch/hủy/từ chối báo giá | CSKH | CSKH, điều phối | Quản lý vận hành/người duyệt hợp đồng |
| Nhân sự vắng mặt/thiếu kỹ năng | Trưởng đội/điều phối | Điều phối, quản lý kỹ thuật | Quản lý vận hành |
| Thiếu/sai/thất thoát vật tư | Kho/trưởng đội | Kho, mua hàng, quản lý vận hành | Người duyệt mua/điều chỉnh kho |
| Phát sinh/không an toàn | Trưởng đội | Quản lý kỹ thuật/vận hành | Người duyệt phạm vi/an toàn |
| Từ chối nghiệm thu/khiếu nại/bảo hành | CSKH/trưởng đội | Quản lý vận hành, kỹ thuật | Người có thẩm quyền hợp đồng/tài chính |
| Thiếu tiền/công nợ/tạm ứng | Kế toán/thu ngân | Kế toán, quản lý liên quan | Người duyệt tài chính |
| Lỗi hệ thống/đồng bộ/dữ liệu | Người dùng/hệ thống | Quản trị hệ thống và chủ nghiệp vụ | Chủ nghiệp vụ/người duyệt giao dịch |
| Nghi gian lận/vượt quyền | Đầu mối kiểm soát | Người xác minh độc lập | Giám đốc/người được ủy quyền |

Ma trận này là phân tuyến đề xuất. BA-07 phải xác định RACI, quyền phê duyệt, ngưỡng và trường hợp kiêm nhiệm theo cơ cấu thật.

## 7. Quy tắc tạm dừng và chuyển cấp

Phải tạm dừng bước có rủi ro và chuyển cấp khi có một trong các điều kiện:
- Nguy cơ an toàn chưa được kiểm soát.
- Chưa xác định người yêu cầu có quyền đại diện khách hàng.
- Phát sinh ngoài báo giá/hợp đồng nhưng chưa được khách chấp thuận.
- Giao dịch tài chính/kho có kết quả chưa xác định hoặc có nguy cơ bị ghi nhận trùng.
- Chênh lệch tiền/vật tư chưa được đối soát.
- Có tranh chấp về nghiệm thu, bảo hành, trách nhiệm hoặc chi phí.
- Thiếu chứng từ bắt buộc hoặc người xử lý không đủ thẩm quyền.
- Có dấu hiệu gian lận, truy cập trái phép hoặc rò rỉ dữ liệu.

Việc tạm dừng chỉ áp dụng cho phần nghiệp vụ bị ảnh hưởng; phần công việc an toàn, độc lập và đã được chấp thuận có thể tiếp tục nếu người có thẩm quyền xác nhận.

## 8. Dữ liệu và audit trail tối thiểu

Mỗi hồ sơ ngoại lệ nên lưu các thông tin sau:

| Nhóm dữ liệu | Trường thông tin |
|---|---|
| Định danh | Mã ngoại lệ, loại ngoại lệ, mức rủi ro, trạng thái |
| Liên kết | Khách hàng, địa điểm, thiết bị, báo giá, hợp đồng, Work Order, phiếu kho hoặc giao dịch tài chính liên quan |
| Phát hiện | Thời điểm, người phát hiện, kênh tiếp nhận, mô tả sự kiện |
| Phân công | Người tiếp nhận, người chủ trì, người phối hợp, người quyết định |
| Xác minh | Sự kiện đã xác nhận, thông tin chưa xác minh, bằng chứng, kết quả kiểm tra |
| Quyết định | Phương án, người duyệt, thời điểm, lý do, phạm vi được duyệt |
| Hành động | Các bước đã thực hiện, người thực hiện, kết quả và thời điểm |
| Kết thúc | Kết quả cuối, điều kiện đóng, người xác nhận đóng, liên kết hồ sơ liên quan |
| Lịch sử | Trạng thái trước/sau, dữ liệu trước/sau, người thao tác và lý do thay đổi |

Không lưu thông tin cá nhân hoặc nội dung nhạy cảm vượt quá mục đích xử lý. Quyền truy cập và thời hạn lưu phải theo policy được rà soát.

## 9. Liên kết với Business Rules và Business Process

| Nhóm ngoại lệ | BR tham chiếu chính | BP liên quan |
|---|---|---|
| Khách đổi lịch/hủy/từ chối | BR-001 đến BR-019, BR-024 đến BR-029 | BP-01, BP-02, BP-03, BP-04 |
| Nhân sự/điều phối | BR-024 đến BR-029, BR-040 đến BR-049 | BP-04, BP-06 |
| Vật tư/mua hàng | BR-030 đến BR-039, BR-083 | BP-05, BP-06 |
| Phát sinh/an toàn | BR-014 đến BR-023, BR-070 đến BR-073 | BP-02, BP-06, BP-07 |
| Nghiệm thu/khiếu nại/bảo hành | BR-070 đến BR-079 | BP-07, BP-09 |
| Tiền mặt/công nợ/tạm ứng | BR-050 đến BR-069, BR-080 đến BR-086 | BP-08 |
| Mất kết nối/đồng bộ/dữ liệu | BR-090 đến BR-099 | Tất cả |
| Gian lận/vượt quyền | BR-080 đến BR-089, BR-098, BR-099 | Tất cả |

Khi triển khai chi tiết, phải kiểm tra mã BR cụ thể trong BA-04 thay vì chỉ dựa vào dải mã tổng hợp.

## 10. Các vấn đề cần doanh nghiệp quyết định

| Mã | Vấn đề cần quyết định | Tài liệu/đầu ra cần có |
|---|---|---|
| OPEN-EXC-001 | Chính sách đổi lịch, thời hạn báo trước và phí liên quan | Policy đổi lịch |
| OPEN-EXC-002 | Điều khoản hủy theo từng giai đoạn dịch vụ | Policy hủy và điều khoản hợp đồng |
| OPEN-EXC-003 | Thời hạn hiệu lực báo giá và cách xử lý khách không phản hồi | Mẫu báo giá/Policy bán hàng |
| OPEN-EXC-004 | Quy trình báo vắng, nhân sự dự phòng và xử lý ngoài giờ | Quy chế nhân sự/điều phối |
| OPEN-EXC-005 | Ma trận kỹ năng, chứng chỉ và số người tối thiểu | Skill Matrix |
| OPEN-EXC-006 | Tồn an toàn, mua khẩn cấp và quyền điều chuyển | Quy chế kho/mua hàng |
| OPEN-EXC-007 | Tiêu chuẩn kiểm nhận và quyền xử lý hàng sai/hỏng | Quy trình mua hàng/kho |
| OPEN-EXC-008 | Kiểm kê, xử lý chênh lệch và trách nhiệm vật tư | Quy chế kho và quy trình kiểm soát |
| OPEN-EXC-009 | Hình thức chấp thuận phát sinh và người đại diện khách | Policy báo giá/hợp đồng |
| OPEN-EXC-010 | Quy trình an toàn và đầu mối xử lý sự cố | Quy trình an toàn lao động |
| OPEN-EXC-011 | Tiêu chí nghiệm thu và nghiệm thu một phần | Checklist nghiệm thu |
| OPEN-EXC-012 | Phân loại khiếu nại, thời hạn phản hồi và cấp giải quyết | Quy trình CSKH/khiếu nại |
| OPEN-EXC-013 | Hạn mức tiền mặt, thời hạn bàn giao và đối soát | Policy tiền mặt theo khu vực/ca |
| OPEN-EXC-014 | Tuổi nợ cảnh báo, gia hạn và xử lý nợ khó thu | Credit/Collection Policy |
| OPEN-EXC-015 | Hạn mức, thời hạn và chứng từ tạm ứng | Quy chế tạm ứng |
| OPEN-EXC-016 | Phạm vi, thời hạn và điều kiện loại trừ bảo hành | Warranty Policy |
| OPEN-EXC-017 | Phân loại lỗi và cách tính chi phí làm lại | Quy trình chất lượng/costing |
| OPEN-EXC-018 | Phạm vi offline và dữ liệu được phép lưu cục bộ | Quyết định kiến trúc và policy dữ liệu |
| OPEN-EXC-019 | Cơ chế chống giao dịch trùng theo từng tích hợp | Integration Design |
| OPEN-EXC-020 | Chủ sở hữu dữ liệu và thứ tự ưu tiên nguồn | Data Governance |
| OPEN-EXC-021 | Quy trình điều tra, bảo toàn bằng chứng và xử lý vượt quyền | Quy chế kiểm soát nội bộ |

## 11. Tiêu chí chấp nhận BA-05

BA-05 chỉ được xem là baseline khi:
- Mọi tình huống trọng yếu đã được doanh nghiệp rà soát và xác nhận phạm vi.
- Vai trò tiếp nhận, chủ trì, phối hợp và cấp quyết định được ánh xạ chính thức vào BA-02/BA-07.
- Các policy về phí, hạn mức, SLA, bảo hành, tiền mặt, tạm ứng và mua hàng đã được cung cấp hoặc đánh dấu chưa áp dụng.
- Từng ngoại lệ có điều kiện phát sinh, cách phát hiện, bước xử lý, chứng từ và điều kiện đóng rõ ràng.
- Ngoại lệ tài chính/kho có kiểm soát chống ghi nhận trùng và điều chỉnh không có căn cứ.
- Ngoại lệ an toàn, gian lận và dữ liệu có cơ chế dừng/chuyển cấp.
- Các điểm pháp lý/kế toán/nhân sự đã được rà soát trước khi chuyển thành quy tắc hệ thống.
- Có thể tạo test scenario từ từng tình huống mà không phải tự suy diễn policy.

## 12. Hướng dẫn sử dụng trong các tài liệu tiếp theo

- BA-06 liên kết mỗi ngoại lệ với chứng từ, biểu mẫu và hồ sơ cần lưu.
- BA-07 xác định RACI, quyền duyệt, ngưỡng phê duyệt và kiểm soát kiêm nhiệm.
- BA-08 chuyển các bước xử lý đã được xác nhận thành yêu cầu chức năng/phi chức năng.
- BA-09 truy vết EXC đến quy trình, BR, yêu cầu, dữ liệu và test case.
- SYSTEM_MAP phải được cập nhật khi bổ sung tài liệu BA-05.
- Không triển khai cứng các nội dung PROPOSED/PENDING trước khi được duyệt.

## 13. Lịch sử phiên bản

| Phiên bản | Ngày | Nội dung |
|---|---|---|
| 0.1 | 24/12/2026 | Khởi tạo catalogue 21 tình huống ngoại lệ; mô tả vai trò, xử lý, chứng từ, kết quả, BR liên quan và vấn đề cần doanh nghiệp quyết định |
