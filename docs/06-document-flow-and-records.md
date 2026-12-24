# 06. Document Flow và Hồ sơ chứng từ

- Mã tài liệu: BA-06
- Tên hệ thống: ServiceFlow
- Phiên bản: 0.1
- Trạng thái: Bản nháp danh mục và luồng chứng từ; cần doanh nghiệp rà soát
- Ngày lập: 24/12/2026
- Phụ thuộc: BA-01 — Business Scope và Business Context; BA-02 — Actor, Role và Responsibility; BA-03 — Business Process Flow; BA-04 — Business Rules Catalogue; BA-05 — Exception Handling Catalogue
- Mô hình vận hành: Doanh nghiệp trực tiếp quản lý đội kỹ thuật viên

## 1. Mục đích và phạm vi

BA-06 xác định hồ sơ, biểu mẫu và chứng từ nghiệp vụ cần được tạo, tiếp nhận, kiểm tra, phê duyệt, chuyển giao và lưu trữ trong vòng đời dịch vụ của ServiceFlow.

Tài liệu nhằm:
- Xác định chứng từ/bằng chứng cần có ở từng bước quy trình.
- Liên kết chứng từ với khách hàng, địa điểm, thiết bị, báo giá, hợp đồng, Work Order, nhân viên, vật tư và giao dịch tài chính.
- Phân biệt tài liệu nội bộ, tài liệu gửi khách, chứng từ từ nhà cung cấp và chứng từ kế toán/pháp lý.
- Xác định người lập, người kiểm tra, người phê duyệt và người nhận ở mức nghiệp vụ.
- Làm căn cứ cho BA-07 về RACI/Approval Matrix, BA-08 về yêu cầu chức năng và BA-09 về truy vết.

BA-06 là danh mục nghiệp vụ, không phải kết luận về hình thức chứng từ bắt buộc theo pháp luật. Tên biểu mẫu, chữ ký, chữ ký điện tử, hóa đơn, chứng từ kế toán, thời hạn lưu và cách đánh số phải được kế toán/pháp chế/doanh nghiệp xác nhận theo quy định hiện hành và loại hình hoạt động.

## 2. Nguyên tắc quản lý chứng từ

1. Mỗi chứng từ có mã định danh ổn định, loại chứng từ, ngày lập, người lập, trạng thái và đối tượng nghiệp vụ liên quan.
2. Chứng từ phải liên kết được với hồ sơ gốc; không lưu rời rạc khiến không xác định được khách hàng, Work Order hoặc giao dịch liên quan.
3. Phân biệt chứng từ nháp, đã gửi, đã xác nhận, đã phê duyệt, đã phát hành, đã hủy và bản thay thế.
4. Không sửa âm thầm chứng từ đã phát hành/xác nhận. Mọi thay đổi phải có phiên bản hoặc chứng từ điều chỉnh, lý do, người thực hiện và người duyệt.
5. Chứng từ gửi khách phải thể hiện đúng phiên bản báo giá/phạm vi/giá trị mà khách chấp thuận.
6. Chứng từ kho phải phân biệt yêu cầu, phê duyệt, xuất kho, giao nhận, sử dụng, hoàn trả, hỏng và điều chỉnh.
7. Chứng từ thu/chi phải liên kết với khoản phải thu/phải trả, giao dịch gốc, người giao/nhận và trạng thái xác nhận thực tế.
8. Bản scan/ảnh không mặc nhiên thay thế bản gốc hoặc chứng từ điện tử hợp lệ nếu quy định áp dụng yêu cầu khác.
9. Không coi ảnh chụp, tin nhắn hoặc chữ ký trên màn hình là bằng chứng pháp lý đủ điều kiện trong mọi tình huống; phải xác định phương thức xác nhận được doanh nghiệp và pháp luật chấp nhận.
10. Quyền xem, tải, sửa và phát hành chứng từ phải theo vai trò và phạm vi dữ liệu; truy cập dữ liệu cá nhân cần đúng mục đích.
11. Thời hạn lưu trữ, cách hủy và nơi lưu phải theo retention policy được rà soát; không đặt một thời hạn chung cho mọi loại hồ sơ.
12. Không tạo chứng từ giả lập để lấp dữ liệu thiếu; trường hợp thiếu phải đánh dấu chờ bổ sung.

## 3. Phân loại hồ sơ/chứng từ

| Nhóm | Mã nhóm | Phạm vi |
|---|---|---|
| Hồ sơ khách hàng và tiếp nhận | CRM | Khách hàng, người liên hệ, địa điểm, thiết bị, yêu cầu |
| Khảo sát, báo giá và hợp đồng | SRV | Khảo sát, báo giá, phiên bản, chấp thuận, hợp đồng |
| Lệnh công việc và điều phối | WO | Work Order, phân công, lịch, nhật ký hiện trường |
| Nhân sự và thời gian | HR/LAB | Chấm công, giờ công, xác nhận thời gian, chi phí nhân công |
| Mua hàng và kho | INV | Đề nghị mua, PO, nhận hàng, nhập/xuất, cấp phát, hoàn trả |
| Nghiệm thu và chất lượng | QA/WAR | Checklist, nghiệm thu, khiếu nại, bảo hành, làm lại |
| Tài chính và công nợ | FIN | Phải thu, phiếu thu, bàn giao tiền, tạm ứng, chi phí, thanh toán |
| Quản trị và kiểm soát | GOV | Phê duyệt, ủy quyền, nhật ký, biên bản kiểm tra và xử lý ngoại lệ |

## 4. Quy ước vai trò và trạng thái

### 4.1. Vai trò tham chiếu

Sử dụng Role ID từ BA-02/BA-03:
- ROLE-CRM: Tiếp nhận/chăm sóc khách hàng.
- ROLE-SURVEY: Khảo sát/báo giá.
- ROLE-DISPATCH: Điều phối.
- ROLE-TEAM-LEAD: Trưởng đội kỹ thuật.
- ROLE-TECH: Kỹ thuật viên.
- ROLE-WH: Nhân viên kho.
- ROLE-PROC: Mua hàng.
- ROLE-ACCOUNTANT: Kế toán/tài chính.
- ROLE-CASHIER: Thủ quỹ.
- ROLE-QA-WARRANTY: Chất lượng/bảo hành.
- ROLE-OPS-MGR: Quản lý vận hành.
- ROLE-OWNER: Chủ doanh nghiệp/Giám đốc.

Các vai trò trên là vai trò nghiệp vụ tham chiếu. Người lập, người kiểm tra và người duyệt cụ thể phải theo phân quyền và cơ cấu thực tế; không mặc định mọi tài liệu đều cần đủ ba cấp ký.

### 4.2. Trạng thái tham chiếu

- DRAFT: Nháp, chưa phát hành.
- SUBMITTED: Đã trình kiểm tra/phê duyệt.
- APPROVED: Đã được duyệt nội bộ.
- ISSUED: Đã phát hành/gửi cho bên nhận.
- ACKNOWLEDGED: Đã có xác nhận nhận/đồng ý theo phương thức được chấp nhận.
- COMPLETED: Đã hoàn tất nghiệp vụ và đủ bằng chứng.
- REJECTED: Bị từ chối, có lý do.
- CANCELLED: Đã hủy theo quy trình, giữ lịch sử.
- SUPERSEDED: Được thay thế bởi phiên bản/chứng từ mới.
- DISPUTED: Đang có tranh chấp.
- ARCHIVED: Đã lưu trữ theo policy.

Đây là trạng thái đề xuất. Một số loại chứng từ có thể cần vòng đời riêng; BA-08 sẽ đặc tả sau khi doanh nghiệp duyệt.

## 5. Danh mục chứng từ tổng hợp

| Mã | Tên hồ sơ/chứng từ | Nhóm | Tạo bởi | Quy trình |
|---|---|---|---|---|
| DOC-001 | Hồ sơ khách hàng | CRM | ROLE-CRM | BP-01 |
| DOC-002 | Hồ sơ người liên hệ/ủy quyền | CRM/GOV | ROLE-CRM | BP-01 đến BP-08 |
| DOC-003 | Hồ sơ địa điểm dịch vụ | CRM | ROLE-CRM | BP-01 |
| DOC-004 | Hồ sơ thiết bị | CRM | ROLE-CRM/ROLE-TEAM-LEAD | BP-01, BP-06, BP-09 |
| DOC-005 | Phiếu tiếp nhận yêu cầu dịch vụ | CRM | ROLE-CRM | BP-01 |
| DOC-006 | Lịch sử trao đổi/yêu cầu thay đổi | CRM | ROLE-CRM | BP-01 đến BP-09 |
| DOC-007 | Phiếu khảo sát/biên bản hiện trạng | SRV | ROLE-SURVEY | BP-02 |
| DOC-008 | Báo giá và các phiên bản báo giá | SRV | ROLE-SURVEY | BP-02, BP-07 |
| DOC-009 | Bằng chứng khách chấp thuận/từ chối | SRV/GOV | ROLE-CRM/ROLE-SURVEY | BP-02, BP-03 |
| DOC-010 | Hợp đồng/phụ lục/thỏa thuận dịch vụ | SRV | Người được ủy quyền | BP-03 |
| DOC-011 | Work Order/Lệnh công việc | WO | ROLE-DISPATCH | BP-03 |
| DOC-012 | Phiếu phân công/lịch làm việc | WO/HR | ROLE-DISPATCH | BP-04 |
| DOC-013 | Checklist chuẩn bị và an toàn | WO/QA | ROLE-TEAM-LEAD | BP-04, BP-06 |
| DOC-014 | Nhật ký thực hiện công việc | WO | ROLE-TECH/ROLE-TEAM-LEAD | BP-06 |
| DOC-015 | Phiếu ghi nhận giờ công | HR/LAB | ROLE-TECH/ROLE-TEAM-LEAD | BP-06 |
| DOC-016 | Yêu cầu vật tư theo Work Order | INV/WO | ROLE-TEAM-LEAD | BP-05 |
| DOC-017 | Phiếu đề nghị mua hàng | INV | ROLE-WH/ROLE-TEAM-LEAD | BP-05 |
| DOC-018 | Yêu cầu báo giá nhà cung cấp/bảng so sánh | INV | ROLE-PROC | BP-05 |
| DOC-019 | Đơn đặt hàng (PO) | INV/FIN | ROLE-PROC | BP-05 |
| DOC-020 | Phiếu giao hàng/biên bản nhận hàng | INV | ROLE-WH | BP-05 |
| DOC-021 | Biên bản kiểm nhận hàng hóa | INV | ROLE-WH/người kiểm nhận | BP-05 |
| DOC-022 | Phiếu nhập kho | INV | ROLE-WH | BP-05 |
| DOC-023 | Phiếu xuất kho/phiếu cấp phát | INV | ROLE-WH | BP-05, BP-06 |
| DOC-024 | Phiếu xác nhận kỹ thuật viên nhận vật tư | INV/WO | ROLE-TECH/ROLE-WH | BP-05 |
| DOC-025 | Phiếu sử dụng/hoàn trả/hỏng vật tư | INV/WO | ROLE-TECH/ROLE-TEAM-LEAD | BP-06 |
| DOC-026 | Biên bản kiểm kê/điều chỉnh kho | INV/GOV | ROLE-WH/người kiểm kê | BP-05 |
| DOC-027 | Yêu cầu thay đổi/phát sinh và báo giá bổ sung | SRV/WO | ROLE-TEAM-LEAD/ROLE-SURVEY | BP-06, BP-07 |
| DOC-028 | Checklist và biên bản nghiệm thu | QA/WO | ROLE-TEAM-LEAD | BP-07 |
| DOC-029 | Phiếu tiếp nhận khiếu nại/bảo hành | QA/WAR | ROLE-CRM/ROLE-QA-WARRANTY | BP-09 |
| DOC-030 | Biên bản xác minh/khắc phục/làm lại | QA/WAR | ROLE-QA-WARRANTY/ROLE-TEAM-LEAD | BP-07, BP-09 |
| DOC-031 | Đề nghị thanh toán/thông báo khoản phải thu | FIN | ROLE-ACCOUNTANT | BP-08 |
| DOC-032 | Phiếu thu/chứng từ nhận tiền | FIN | ROLE-CASHIER/ROLE-ACCOUNTANT | BP-08 |
| DOC-033 | Biên bản bàn giao và đối soát tiền mặt | FIN/GOV | Người giao và người nhận | BP-08 |
| DOC-034 | Hồ sơ công nợ/xác nhận đối chiếu công nợ | FIN | ROLE-ACCOUNTANT | BP-08 |
| DOC-035 | Đề nghị tạm ứng/phiếu chi | FIN | Người đề nghị/ROLE-ACCOUNTANT | BP-08 |
| DOC-036 | Bảng thanh toán và quyết toán tạm ứng | FIN | Người nhận tạm ứng | BP-08 |
| DOC-037 | Hồ sơ thanh toán nhà cung cấp | FIN | ROLE-ACCOUNTANT | BP-05, BP-08 |
| DOC-038 | Đề nghị hoàn tiền/điều chỉnh tài chính | FIN/GOV | ROLE-CRM/ROLE-ACCOUNTANT | BP-08, BP-09 |
| DOC-039 | Bảng quyết toán Work Order | FIN/LAB/INV | ROLE-ACCOUNTANT | BP-08 |
| DOC-040 | Phiếu xử lý ngoại lệ | GOV | Người phát hiện/đầu mối xử lý | Tất cả |
| DOC-041 | Phiếu phê duyệt/ủy quyền | GOV | Người đề xuất/đầu mối quản trị | Tất cả |
| DOC-042 | Nhật ký kiểm toán/audit log | GOV | Hệ thống | Tất cả |

## 6. Đặc tả nghiệp vụ từng nhóm chứng từ

### 6.1. Khách hàng và tiếp nhận

| Mã | Mục đích và nội dung tối thiểu | Kiểm tra/xác nhận | Liên kết |
|---|---|---|---|
| DOC-001 | Lưu mã khách, tên/định danh phù hợp, thông tin liên hệ, trạng thái và lịch sử dịch vụ | ROLE-CRM kiểm tra trùng và thông tin tối thiểu | DOC-002 đến DOC-006 |
| DOC-002 | Lưu người liên hệ, chức vụ/vai trò, kênh liên hệ và phạm vi đại diện nếu có | Xác minh bằng chứng ủy quyền khi người này chấp thuận nội dung ràng buộc | Khách hàng, báo giá, hợp đồng, nghiệm thu, thanh toán |
| DOC-003 | Lưu địa chỉ, hướng dẫn tiếp cận, người liên hệ tại chỗ và điều kiện hiện trường đã biết | ROLE-CRM xác minh với khách | DOC-005, DOC-007, DOC-011 |
| DOC-004 | Lưu loại thiết bị, mã/serial nếu có, hãng/model, vị trí và lịch sử dịch vụ | ROLE-TEAM-LEAD xác minh hiện trạng khi khảo sát | DOC-007, DOC-011, DOC-014, DOC-029 |
| DOC-005 | Ghi thời điểm, kênh, khách, người liên hệ, nhu cầu, địa điểm, mức độ ưu tiên theo tiêu chí được duyệt | ROLE-CRM kiểm tra thông tin tối thiểu | DOC-001 đến DOC-004, DOC-007 |
| DOC-006 | Ghi nội dung trao đổi, yêu cầu thay đổi, người gửi/nhận, thời điểm và tệp liên quan | Người ghi nhận phải phân biệt nội dung khách xác nhận với ghi chú nội bộ | Tất cả hồ sơ liên quan |

### 6.2. Khảo sát, báo giá và hợp đồng

| Mã | Mục đích và nội dung tối thiểu | Kiểm tra/xác nhận | Liên kết |
|---|---|---|---|
| DOC-007 | Ghi phạm vi khảo sát, hiện trạng, hạng mục, vật tư/nhân lực dự kiến, rủi ro và ảnh hiện trường | ROLE-SURVEY/nhân sự chuyên môn xác nhận nội dung; khách xác nhận việc khảo sát nếu cần | DOC-005, DOC-008, DOC-011 |
| DOC-008 | Ghi mã báo giá, version, phạm vi, đơn giá, thuế/phí nếu có căn cứ, điều khoản, thời hạn hiệu lực và tổng giá trị | Kiểm tra nội bộ theo Approval Matrix; chỉ phát hành version được duyệt | DOC-007, DOC-009, DOC-010, DOC-027 |
| DOC-009 | Lưu phương thức, người xác nhận, thời điểm, nội dung/version được chấp thuận hoặc từ chối và bằng chứng | Xác minh quyền đại diện; bằng chứng phải gắn với đúng version | DOC-008, DOC-010, DOC-011 |
| DOC-010 | Lưu các bên, phạm vi, giá trị, thời hạn, điều khoản thanh toán, nghiệm thu, bảo hành, thay đổi và chữ ký/xác nhận hợp lệ | Người có thẩm quyền ký/duyệt theo cơ cấu; pháp chế rà soát mẫu khi cần | DOC-008, DOC-011, DOC-031, DOC-034 |

### 6.3. Work Order, điều phối và thực hiện

| Mã | Mục đích và nội dung tối thiểu | Kiểm tra/xác nhận | Liên kết |
|---|---|---|---|
| DOC-011 | Mã Work Order, căn cứ báo giá/hợp đồng, khách, địa điểm, phạm vi, lịch dự kiến, trạng thái và đầu mối | ROLE-DISPATCH kiểm tra căn cứ được chấp thuận trước khi phân công thực hiện | DOC-005, DOC-008, DOC-010, DOC-012 |
| DOC-012 | Thành viên, trưởng đội, thời gian, địa điểm, vai trò và thay đổi phân công | ROLE-DISPATCH kiểm tra lịch/kỹ năng; lưu lịch sử thay đổi | DOC-011, DOC-015 |
| DOC-013 | Checklist dụng cụ, vật tư, điều kiện hiện trường, PPE/an toàn và điều kiện dừng việc | ROLE-TEAM-LEAD xác nhận trước khi thực hiện; chi tiết theo loại dịch vụ | DOC-011, DOC-016, DOC-023 |
| DOC-014 | Thời điểm bắt đầu/kết thúc, hạng mục đã làm, tình trạng, ảnh, vấn đề, phát sinh và ghi chú | ROLE-TEAM-LEAD kiểm tra; kỹ thuật viên chịu trách nhiệm ghi nhận đúng thực tế | DOC-011, DOC-027, DOC-028 |
| DOC-015 | Nhân viên, Work Order, thời gian thực tế, giờ chờ/di chuyển nếu policy có, lý do chênh lệch và người xác nhận | ROLE-TEAM-LEAD xác nhận dữ liệu; xử lý lương theo quy trình HR/FIN riêng | DOC-011, DOC-012, DOC-014, DOC-039 |

### 6.4. Mua hàng và kho

| Mã | Mục đích và nội dung tối thiểu | Kiểm tra/xác nhận | Liên kết |
|---|---|---|---|
| DOC-016 | Work Order, mã vật tư, số lượng, đơn vị tính, thời điểm cần và lý do | Kho kiểm tra tồn/giữ chỗ trước khi đề xuất mua | DOC-011, DOC-023 |
| DOC-017 | Lý do mua, mã vật tư, số lượng, yêu cầu thời gian, kho nhận và Work Order liên quan | Người có thẩm quyền duyệt theo hạn mức; không tự đặt ngưỡng | DOC-016, DOC-018, DOC-019 |
| DOC-018 | Yêu cầu báo giá, nhà cung cấp, giá/điều kiện giao hàng, thuế/phí và bảng so sánh | ROLE-PROC kiểm tra; người duyệt lựa chọn theo policy | DOC-017, DOC-019 |
| DOC-019 | Nhà cung cấp, mã hàng, số lượng, đơn giá, điều khoản giao/nhận/thanh toán và tham chiếu phê duyệt | Người có thẩm quyền duyệt PO; người mua không tự phê duyệt giao dịch của mình | DOC-017, DOC-018, DOC-020 |
| DOC-020 | Thông tin giao hàng, thời điểm, nhà cung cấp, số lượng bàn giao và người giao/nhận | Người nhận xác nhận thực tế, chưa đồng nghĩa hàng đạt chất lượng | DOC-019, DOC-021 |
| DOC-021 | Số lượng đạt/thiếu/sai/hỏng, tiêu chí kiểm tra, ảnh và kết luận | Người kiểm nhận độc lập phù hợp; hàng lỗi phải được cách ly | DOC-019, DOC-020, DOC-022 |
| DOC-022 | Kho, mã hàng, số lượng thực nhận đạt, đơn vị tính, vị trí và tham chiếu PO/kiểm nhận | ROLE-WH ghi nhận sau khi xác minh hàng thực nhận; không nhập hàng lỗi vào tồn khả dụng | DOC-019 đến DOC-021 |
| DOC-023 | Kho xuất/nhận, mã hàng, số lượng, Work Order, người giao và mục đích xuất | Người duyệt theo policy; người nhận xác nhận giao nhận | DOC-011, DOC-016, DOC-024 |
| DOC-024 | Người nhận, thời điểm, mã hàng, số lượng, tình trạng và Work Order | Kỹ thuật viên xác nhận nhận thực tế; sai lệch phải lập ngoại lệ | DOC-023, DOC-025 |
| DOC-025 | Số lượng đã dùng, còn dư, hoàn trả, hỏng/mất và lý do theo từng Work Order | ROLE-TEAM-LEAD kiểm tra; kho xác nhận hoàn trả thực nhận | DOC-011, DOC-024, DOC-026 |
| DOC-026 | Phạm vi kiểm kê, số liệu sổ, số thực tế, chênh lệch, nguyên nhân, người kiểm kê và đề nghị điều chỉnh | Người có thẩm quyền độc lập phê duyệt điều chỉnh; không tự động quy trách nhiệm/khấu trừ lương | DOC-022 đến DOC-025, DOC-040 |

### 6.5. Nghiệm thu, khiếu nại và bảo hành

| Mã | Mục đích và nội dung tối thiểu | Kiểm tra/xác nhận | Liên kết |
|---|---|---|---|
| DOC-027 | Nội dung thay đổi, nguyên nhân, tác động vật tư/nhân lực/thời gian/giá và version báo giá bổ sung | Duyệt nội bộ và khách chấp thuận trước khi thực hiện phần phát sinh | DOC-008, DOC-011, DOC-014 |
| DOC-028 | Hạng mục, tiêu chí, kết quả đạt/chưa đạt, phần nghiệm thu một phần, ý kiến khách và bằng chứng | Khách/người đại diện xác nhận theo phương thức hợp lệ; không tự coi im lặng là nghiệm thu | DOC-011, DOC-014, DOC-027, DOC-031 |
| DOC-029 | Nội dung phản ánh, thời điểm, khách, Work Order gốc, hiện trạng và mức độ khẩn cấp | ROLE-QA-WARRANTY phân loại, không kết luận nguyên nhân khi chưa xác minh | DOC-004, DOC-011, DOC-028 |
| DOC-030 | Kết quả kiểm tra, nguyên nhân đã xác minh/chưa xác minh, phương án, người duyệt, công việc khắc phục và kết quả | Người có thẩm quyền duyệt phương án ảnh hưởng chi phí/trách nhiệm | DOC-029, DOC-011, DOC-038 |

### 6.6. Tài chính và công nợ

| Mã | Mục đích và nội dung tối thiểu | Kiểm tra/xác nhận | Liên kết |
|---|---|---|---|
| DOC-031 | Căn cứ phải thu, mốc thanh toán, số tiền, số đã trả trước, số còn phải thu và hạn thanh toán | ROLE-ACCOUNTANT đối chiếu báo giá/hợp đồng/nghiệm thu | DOC-008, DOC-010, DOC-028, DOC-032 |
| DOC-032 | Người nộp, người nhận, số tiền, phương thức, thời điểm, tham chiếu khoản phải thu và trạng thái xác nhận | Tiền mặt xác nhận theo quy trình thu; chuyển khoản giữ chờ xác minh tới khi có căn cứ | DOC-031, DOC-033, DOC-034 |
| DOC-033 | Ca/khu vực, người giao/nhận, số tiền theo từng khoản, thời điểm, chênh lệch và xác nhận hai bên | Người đối soát phù hợp; không để người thu tự xác nhận độc lập toàn bộ | DOC-032, DOC-040 |
| DOC-034 | Số dư đầu kỳ, phát sinh phải thu, các lần thu, điều chỉnh, số dư cuối và xác nhận hai bên | ROLE-ACCOUNTANT đối chiếu chứng từ; tranh chấp phải ghi riêng phần đang tranh chấp | DOC-010, DOC-031, DOC-032 |
| DOC-035 | Người đề nghị, mục đích, số tiền, Work Order/đối tượng, thời hạn và người duyệt | Người có thẩm quyền duyệt; người nhận xác nhận đã nhận tiền | DOC-011, DOC-036 |
| DOC-036 | Số tiền đã nhận, khoản chi, chứng từ đính kèm, tiền hoàn, khoản đề nghị thanh toán thêm và giải trình | ROLE-ACCOUNTANT kiểm tra; người duyệt quyết định khoản thiếu chứng từ/ngoại lệ | DOC-035, DOC-037 |
| DOC-037 | PO, nhà cung cấp, hóa đơn/chứng từ, phiếu nhận hàng, khoản phải trả, lịch thanh toán và bằng chứng chi | Đối chiếu PO–nhận hàng–chứng từ NCC; người có thẩm quyền duyệt thanh toán | DOC-019 đến DOC-022 |
| DOC-038 | Giao dịch gốc, lý do, số tiền đề nghị, người đề nghị, người duyệt và bằng chứng hoàn/điều chỉnh | Phải có phê duyệt và liên kết giao dịch gốc; trạng thái thực chi/điều chỉnh riêng | DOC-032, DOC-034, DOC-029, DOC-030 |
| DOC-039 | Tổng hợp doanh thu/giá trị theo căn cứ, giờ công, vật tư đã dùng, chi phí trực tiếp/chung, khoản thu, công nợ và trạng thái đối soát | ROLE-ACCOUNTANT kiểm tra; công thức costing phải theo policy đã duyệt | DOC-011, DOC-015, DOC-025, DOC-028, DOC-031 đến DOC-038 |

### 6.7. Quản trị và kiểm soát

| Mã | Mục đích và nội dung tối thiểu | Kiểm tra/xác nhận | Liên kết |
|---|---|---|---|
| DOC-040 | Loại ngoại lệ, mức rủi ro, thời điểm, người phát hiện, mô tả, bằng chứng, người chủ trì, phương án và kết quả | Người có thẩm quyền quyết định theo mức rủi ro; không đóng khi thiếu căn cứ | Bất kỳ DOC nào liên quan, EXC-001 đến EXC-021 |
| DOC-041 | Nội dung cần duyệt, người đề xuất, người duyệt, quyết định, lý do, phạm vi, ngày hiệu lực và thời hạn ủy quyền | Kiểm tra thẩm quyền và SoD; phê duyệt gắn với đúng version/giao dịch | Báo giá, PO, điều chỉnh kho, thanh toán, hoàn tiền và ngoại lệ |
| DOC-042 | Người thao tác, thời điểm, hành động, đối tượng, giá trị trước/sau, nguồn truy cập và lý do | Bảo vệ khỏi sửa/xóa trái phép; quyền truy cập log phải được giới hạn | Tất cả hồ sơ/giao dịch hệ thống |

## 7. Luồng chứng từ theo quy trình

### 7.1. BP-01 — Tiếp nhận khách hàng và yêu cầu dịch vụ

1. Tạo/tra cứu DOC-001 — Hồ sơ khách hàng.
2. Ghi nhận DOC-002 — Người liên hệ và phạm vi đại diện.
3. Ghi nhận DOC-003 — Địa điểm và DOC-004 — Thiết bị nếu có.
4. Tạo DOC-005 — Phiếu tiếp nhận yêu cầu.
5. Lưu DOC-006 — Lịch sử trao đổi và tệp liên quan.
6. Chuyển hồ sơ đủ điều kiện sang khảo sát/báo giá; thiếu thông tin thì giữ trạng thái chờ bổ sung.

### 7.2. BP-02 — Khảo sát và báo giá

1. Nhận DOC-005 và hồ sơ khách/địa điểm.
2. Lập DOC-007 — Phiếu khảo sát/biên bản hiện trạng.
3. Lập DOC-008 — Báo giá version đầu.
4. Trình duyệt nội bộ theo thẩm quyền.
5. Phát hành cho khách và lưu DOC-009 — Bằng chứng chấp thuận/từ chối.
6. Nếu thay đổi phạm vi/giá, tạo version mới; không ghi đè version đã gửi/chấp thuận.
7. Nếu khách từ chối, xử lý theo EXC-003 và điều kiện phí kiểm tra đã được thông báo, khách đồng ý.

### 7.3. BP-03 — Xác nhận hợp đồng và tạo Work Order

1. Kiểm tra DOC-009 và quyền đại diện của người xác nhận.
2. Lập DOC-010 — Hợp đồng/phụ lục khi nghiệp vụ yêu cầu.
3. Tạo DOC-011 — Work Order tham chiếu đúng báo giá/hợp đồng/version được chấp thuận.
4. Xác định khoản thu trước nếu có bằng DOC-031/DOC-032.
5. Chỉ chuyển điều phối khi căn cứ thực hiện và trạng thái đã đủ điều kiện.

### 7.4. BP-04 — Lập lịch và điều phối kỹ thuật viên

1. Nhận DOC-011.
2. Tạo DOC-012 — Phiếu phân công/lịch.
3. Kiểm tra kỹ năng, lịch, địa điểm và điều kiện công việc.
4. Hoàn tất DOC-013 — Checklist chuẩn bị/an toàn.
5. Nếu thiếu người/không đủ kỹ năng, tạo DOC-040 và xử lý theo EXC-004/EXC-005.

### 7.5. BP-05 — Mua hàng, nhận hàng và cấp phát vật tư

1. Lập DOC-016 — Yêu cầu vật tư theo Work Order.
2. Kho kiểm tra tồn và khả năng điều chuyển.
3. Nếu thiếu, lập DOC-017 — Đề nghị mua hàng.
4. Mua hàng thực hiện DOC-018 — Yêu cầu báo giá/bảng so sánh.
5. Lập DOC-019 — PO sau khi được duyệt.
6. Khi hàng tới, lập DOC-020 — Phiếu giao/nhận và DOC-021 — Biên bản kiểm nhận.
7. Hàng đạt được ghi DOC-022 — Phiếu nhập kho; hàng sai/hỏng được cách ly và tạo DOC-040 khi cần.
8. Lập DOC-023 — Phiếu xuất/cấp phát.
9. Kỹ thuật viên xác nhận DOC-024 — Đã nhận vật tư.
10. Trong/sau công việc, cập nhật DOC-025 — Sử dụng/hoàn trả/hỏng.
11. Chênh lệch được kiểm kê và xử lý bằng DOC-026, không tự động coi xuất kho là tiêu hao.

### 7.6. BP-06 — Thực hiện dịch vụ và ghi nhận giờ công

1. Kỹ thuật viên nhận DOC-011, DOC-012, DOC-013 và vật tư theo DOC-024.
2. Ghi DOC-014 — Nhật ký công việc trong quá trình thực hiện.
3. Ghi DOC-015 — Giờ công thực tế theo từng nhân viên và Work Order.
4. Cập nhật DOC-025 — Vật tư sử dụng/hoàn trả/hỏng.
5. Nếu có phát sinh, lập DOC-027 và chờ phê duyệt nội bộ/khách trước khi thực hiện phần bổ sung.
6. Nếu có rủi ro an toàn, dừng phần việc nguy hiểm và lập DOC-040 theo EXC-010.

### 7.7. BP-07 — Nghiệm thu và xử lý phát sinh

1. Trưởng đội kiểm tra DOC-014 và hồ sơ vật tư/giờ công.
2. Lập DOC-028 — Checklist/biên bản nghiệm thu.
3. Ghi rõ từng hạng mục đạt, chưa đạt, nghiệm thu một phần hoặc khách chưa xác nhận.
4. Phát sinh phải có DOC-027 và bằng chứng khách chấp thuận.
5. Từ chối nghiệm thu/khiếu nại được liên kết DOC-040 hoặc DOC-029.
6. Chuyển giá trị cuối cùng được xác nhận sang BP-08.

### 7.8. BP-08 — Thu tiền, công nợ và quyết toán

1. Lập DOC-031 từ hợp đồng/báo giá/biên bản nghiệm thu.
2. Mỗi lần nhận tiền tạo DOC-032 riêng và liên kết khoản phải thu.
3. Tiền mặt thu tại hiện trường phải có DOC-033 để bàn giao/đối soát.
4. Theo dõi DOC-034 — Công nợ và xác nhận đối chiếu.
5. Tạm ứng dùng DOC-035; quyết toán bằng DOC-036.
6. Thanh toán nhà cung cấp dùng DOC-037.
7. Hoàn tiền/điều chỉnh dùng DOC-038 và phải tham chiếu giao dịch gốc.
8. Tổng hợp DOC-039 — Quyết toán Work Order khi dữ liệu đủ và được duyệt.
9. Khoản chờ xác nhận, tranh chấp hoặc thiếu chứng từ phải giữ trạng thái riêng, không đóng giả định.

### 7.9. BP-09 — Bảo hành và khiếu nại

1. Tiếp nhận DOC-029, liên kết Work Order gốc.
2. Xác minh điều khoản, bằng chứng và hiện trạng.
3. Lập DOC-030 — Biên bản xác minh/khắc phục/làm lại.
4. Nếu có hoàn tiền/giảm giá, chuyển DOC-038 và BP-08.
5. Lưu kết quả, phản hồi khách và điều kiện đóng hồ sơ.

## 8. Quan hệ liên kết hồ sơ

| Hồ sơ gốc | Hồ sơ con/liên quan | Nguyên tắc liên kết |
|---|---|---|
| Khách hàng DOC-001 | DOC-002 đến DOC-006; các hợp đồng/Work Order | Một khách có nhiều người liên hệ, địa điểm và yêu cầu |
| Địa điểm DOC-003 | DOC-004, DOC-005, DOC-007, DOC-011 | Một địa điểm có thể có nhiều thiết bị và nhiều lần dịch vụ |
| Yêu cầu DOC-005 | DOC-007, DOC-008, DOC-009 | Một yêu cầu có thể có nhiều lần khảo sát/báo giá |
| Báo giá DOC-008 | DOC-009, DOC-010, DOC-011, DOC-027 | Mọi xác nhận phải trỏ đúng version |
| Hợp đồng DOC-010 | DOC-011, DOC-031, DOC-034 | Một hợp đồng có thể có nhiều Work Order và mốc thanh toán |
| Work Order DOC-011 | DOC-012 đến DOC-028, DOC-031, DOC-039, DOC-040 | Work Order là điểm tập hợp hoạt động và chi phí |
| PO DOC-019 | DOC-020 đến DOC-022, DOC-037 | Đối chiếu đặt hàng, thực nhận, kiểm nhận, nhập kho và thanh toán |
| Phiếu xuất DOC-023 | DOC-024, DOC-025, DOC-026 | Tách xuất, nhận, dùng, hoàn trả và hỏng |
| Khoản phải thu DOC-031 | DOC-032, DOC-034, DOC-038 | Một khoản phải thu có thể được thanh toán nhiều lần và điều chỉnh có lịch sử |
| Tạm ứng DOC-035 | DOC-036, DOC-037 | Theo dõi tiền nhận, chứng từ chi, hoàn tiền dư và thanh toán thêm |
| Khiếu nại DOC-029 | DOC-030, DOC-038, DOC-040 | Hồ sơ khiếu nại riêng nhưng liên kết dịch vụ gốc |
| Ngoại lệ DOC-040 | Bất kỳ hồ sơ liên quan | Ngoại lệ không thay thế chứng từ nghiệp vụ gốc |

## 9. Quy tắc phiên bản, thay thế và hủy chứng từ

- Báo giá: mỗi lần thay đổi phạm vi/giá/điều khoản trọng yếu tạo version mới. Version cũ vẫn truy xuất được; DOC-009 phải chỉ rõ version khách chấp thuận.
- Hợp đồng/phụ lục: thay đổi nội dung phải có phụ lục hoặc hồ sơ sửa đổi phù hợp; người ký phải đúng thẩm quyền.
- Work Order: thay đổi lịch, nhân sự hoặc trạng thái phải lưu lịch sử; thay đổi phạm vi cần tham chiếu báo giá/phê duyệt tương ứng.
- Chứng từ kho: sai sót sau khi đã xác nhận phải xử lý bằng chứng từ điều chỉnh/đảo có căn cứ, không sửa âm thầm số lượng cũ.
- Chứng từ tài chính: phiếu thu/chi, khoản phải thu/phải trả và hoàn tiền phải liên kết giao dịch gốc; không xóa giao dịch đã ghi nhận.
- Chứng từ bị hủy: phải lưu mã, lý do, người yêu cầu, người duyệt, thời điểm và chứng từ thay thế nếu có.
- Tệp đính kèm: lưu metadata, phiên bản, người tải, thời điểm, đối tượng liên kết và quyền truy cập.
- Chứng từ điện tử: phương thức tạo, ký, xác nhận, lưu trữ và khả năng truy xuất phải được rà soát theo quy định áp dụng.

## 10. Kiểm soát chứng từ và phân tách nhiệm vụ

| Điểm kiểm soát | Nguyên tắc | Tham chiếu |
|---|---|---|
| Phát hành báo giá | Người lập không tự duyệt vượt thẩm quyền; version được duyệt mới gửi khách | BR-013 đến BR-019 |
| Xác nhận hợp đồng | Xác minh người ký/đại diện và lưu đúng bản được xác nhận | BR-006, BR-015, BR-020 |
| Tạo Work Order | Có căn cứ được chấp thuận và tham chiếu đúng version | BR-020 đến BR-023 |
| Mua hàng | Tách đề nghị, duyệt, đặt mua, nhận hàng và thanh toán phù hợp SoD | BR-036 đến BR-039, BR-083 |
| Nhận hàng | Đối chiếu PO, giao hàng và kiểm nhận; hàng lỗi không nhập tồn khả dụng | BR-036 đến BR-039 |
| Cấp phát vật tư | Có phiếu xuất và xác nhận người nhận; theo dõi dùng/hoàn trả/hỏng | BR-030 đến BR-035 |
| Giờ công | Có dữ liệu thực tế theo nhân viên/Work Order và người xác nhận | BR-040 đến BR-049 |
| Nghiệm thu | Ghi nhận ý kiến khách và từng hạng mục; không tự giả định nghiệm thu | BR-070 đến BR-073 |
| Thu tiền | Mỗi khoản thu có người nhận, phương thức và căn cứ; chuyển khoản chờ xác nhận | BR-050 đến BR-058 |
| Bàn giao tiền mặt | Người thu và người đối soát không mặc nhiên là một người duy nhất | BR-056 đến BR-058, BR-082 |
| Tạm ứng | Có đề nghị, phê duyệt, chứng từ chi và hoàn ứng/quyết toán | BR-059, BR-060 |
| Hoàn tiền | Có lý do, phê duyệt và tham chiếu khoản thu gốc | BR-061, BR-067, BR-077 |
| Điều chỉnh kho/tài chính | Có chứng từ gốc, lý do, người duyệt và audit trail | BR-080 đến BR-086 |
| Lưu trữ dữ liệu | Phân quyền và retention theo loại hồ sơ, mục đích và quy định | BR-089, BR-096, BR-098 |

## 11. Danh sách vấn đề cần doanh nghiệp xác nhận

| Mã | Vấn đề | Đầu ra cần quyết định |
|---|---|---|
| OPEN-DOC-001 | Mẫu phiếu tiếp nhận, trường thông tin bắt buộc theo ngành dịch vụ | Bộ mẫu CRM |
| OPEN-DOC-002 | Cách xác minh người đại diện và bằng chứng ủy quyền được chấp nhận | Quy trình ủy quyền |
| OPEN-DOC-003 | Mẫu khảo sát, checklist hiện trạng và yêu cầu ảnh | Bộ mẫu khảo sát |
| OPEN-DOC-004 | Mẫu báo giá, version, chữ ký/xác nhận và điều khoản | Bộ mẫu báo giá |
| OPEN-DOC-005 | Trường hợp bắt buộc hợp đồng/phụ lục và người ký | Quy chế hợp đồng |
| OPEN-DOC-006 | Mã số, quy tắc đánh số và phạm vi duy nhất của từng chứng từ | Document Numbering Policy |
| OPEN-DOC-007 | Chứng từ nào cần chữ ký tay, chữ ký điện tử hoặc xác nhận khác | Legal/Accounting Review |
| OPEN-DOC-008 | Mẫu Work Order và các loại lệnh công việc | Bộ mẫu WO |
| OPEN-DOC-009 | Mẫu chấm công, giờ chờ, di chuyển, tăng ca và xác nhận | Quy chế HR/LAB |
| OPEN-DOC-010 | Mẫu yêu cầu mua, so sánh báo giá, PO và kiểm nhận | Quy chế mua hàng |
| OPEN-DOC-011 | Mẫu nhập/xuất/điều chuyển/cấp phát/hoàn trả/kiểm kê | Quy chế kho |
| OPEN-DOC-012 | Chứng từ mua hàng và hóa đơn đầu vào cần đối chiếu theo quy định | Kế toán rà soát |
| OPEN-DOC-013 | Mẫu nghiệm thu, nghiệm thu một phần và cách xác nhận từ xa | Bộ mẫu nghiệm thu |
| OPEN-DOC-014 | Mẫu phiếu thu, bàn giao tiền mặt và đối soát | Quy chế thu tiền |
| OPEN-DOC-015 | Mẫu công nợ, thông báo thanh toán và xác nhận đối chiếu | Quy trình công nợ |
| OPEN-DOC-016 | Mẫu tạm ứng, thanh toán tạm ứng và chứng từ hợp lệ | Quy chế tạm ứng |
| OPEN-DOC-017 | Chứng từ thanh toán nhà cung cấp và đối chiếu PO–nhận hàng | Quy trình thanh toán NCC |
| OPEN-DOC-018 | Mẫu hoàn tiền, giảm giá và điều chỉnh | Approval Matrix tài chính |
| OPEN-DOC-019 | Mẫu khiếu nại, bảo hành, xác minh và làm lại | Quy trình QA/Warranty |
| OPEN-DOC-020 | Mẫu hồ sơ ngoại lệ và cấp phê duyệt | Quy trình Exception Management |
| OPEN-DOC-021 | Thời hạn lưu, nơi lưu, quyền truy cập và quy trình hủy theo từng loại hồ sơ | Retention/Data Policy |
| OPEN-DOC-022 | Cơ chế lưu bản gốc, bản scan và chứng từ điện tử | Document Management Policy |
| OPEN-DOC-023 | Quy trình khóa sổ, chứng từ điều chỉnh và xử lý chứng từ lập sai | Kế toán rà soát |

## 12. Tiêu chí chấp nhận BA-06

BA-06 chỉ được xem là baseline khi:
- Mỗi quy trình BP-01 đến BP-09 có danh mục chứng từ đầu vào, đầu ra và bằng chứng lưu.
- Mỗi chứng từ có mục đích, người lập, người kiểm tra/duyệt, dữ liệu tối thiểu và hồ sơ liên kết.
- Báo giá, hợp đồng và Work Order truy vết đúng version được chấp thuận.
- Kho phân biệt yêu cầu, đặt mua, nhận, kiểm nhận, nhập, xuất, giao nhận, sử dụng, hoàn trả, hỏng và kiểm kê.
- Tài chính phân biệt phải thu, thu trước, lần thu, tiền bàn giao, công nợ, tạm ứng, chi phí, hoàn tiền và quyết toán.
- Chứng từ nghiệm thu, khiếu nại, bảo hành và làm lại liên kết được Work Order gốc.
- Quy tắc phát hành, thay thế, hủy và điều chỉnh không làm mất lịch sử.
- Các nội dung pháp lý/kế toán về chứng từ, hóa đơn, chữ ký, lưu trữ được người có chuyên môn rà soát.
- Các OPEN-DOC được quyết định hoặc được chấp nhận để lại ở trạng thái chưa xác nhận.

## 13. Hướng dẫn sử dụng trong các tài liệu tiếp theo

- BA-07 xác định người lập/kiểm tra/duyệt/nhận, RACI và Approval Matrix cho từng loại chứng từ.
- BA-08 chuyển yêu cầu tạo, xem, phát hành, ký/xác nhận, đính kèm, version, tìm kiếm và lưu trữ thành yêu cầu hệ thống.
- BA-09 liên kết DOC với BP, BR, EXC, FR/NFR và test case.
- Thiết kế database chỉ bắt đầu khi danh mục chứng từ, quan hệ và chính sách vòng đời được rà soát.
- Không coi mã DOC trong tài liệu này là số chứng từ kế toán hoặc mã pháp định.

## 14. Tài liệu liên quan

- [BA-01 — Business Scope và Business Context](01-business-scope-context.md)
- [BA-02 — Actor, Role và Responsibility](02-actors-roles-responsibilities.md)
- [BA-03 — Business Process Flow](03-business-process-flow.md)
- [BA-04 — Business Rules Catalogue](04-business-rules-catalogue.md)
- [BA-05 — Exception Handling Catalogue](05-exception-handling-catalogue.md)
- [README dự án](../README.md)
- [SYSTEM_MAP](../SYSTEM_MAP.md)

## 15. Lịch sử phiên bản

| Phiên bản | Ngày | Nội dung |
|---|---|---|
| 0.1 | 24/12/2026 | Chuẩn hóa danh mục 42 loại hồ sơ/chứng từ, luồng theo 9 quy trình, quan hệ liên kết, kiểm soát phát hành/điều chỉnh và các vấn đề cần doanh nghiệp xác nhận |
