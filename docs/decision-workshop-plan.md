# Kế hoạch xác nhận nghiệp vụ và Decision Workshop

- Mã tài liệu: GOV-01
- Tên hệ thống: ServiceFlow
- Phiên bản: 0.1
- Ngày lập: 25/12/2026
- Trạng thái: Kế hoạch đề xuất; chưa phải lịch họp hoặc quyết định được doanh nghiệp phê duyệt
- Phạm vi: 153 mục OPEN trong `docs/open-decisions-register.md`
- Phụ thuộc: BA-01 đến BA-09

## 1. Mục đích

Tài liệu chuyển sổ 153 quyết định đang mở thành kế hoạch xác nhận nghiệp vụ có thứ tự phụ thuộc. Mục tiêu là thu thập bằng chứng vận hành, xác định đúng người có thẩm quyền trả lời và ghi nhận quyết định đủ rõ để cập nhật tài liệu BA.

Đây không phải kết quả khảo sát doanh nghiệp. Chưa có biên bản phỏng vấn, quy chế nội bộ, dữ liệu giao dịch hoặc xác nhận chính thức được cung cấp kèm repository. Vì vậy, không mục nào trong tài liệu này được tự chuyển sang DECIDED nếu chưa có người có thẩm quyền và bằng chứng phù hợp.

## 2. Nguyên tắc tổ chức

1. Xác nhận cách doanh nghiệp đang vận hành thực tế trước khi đề xuất cách vận hành tương lai.
2. Tách ba lớp thông tin: AS-IS (đang làm), TO-BE (được đồng ý thay đổi), và SYSTEM (hệ thống cần hỗ trợ).
3. Mọi câu trả lời phải có người xác nhận, vai trò/thẩm quyền, ngày xác nhận và bằng chứng hoặc lý do không có bằng chứng.
4. Không dùng một câu trả lời chung để đóng nhiều quyết định có bản chất khác nhau.
5. Các quyết định tài chính, kế toán, nhân sự, pháp lý và dữ liệu cá nhân phải được đúng chuyên môn rà soát.
6. Nếu chưa quyết định, ghi rõ lý do, tác động, người chịu trách nhiệm theo chỉ định của doanh nghiệp và thời điểm xem xét lại. Không tự gán owner hoặc deadline.
7. Khi một quyết định thay đổi, cập nhật tài liệu BA nguồn, BA-09 và các tài liệu phụ thuộc; lưu lịch sử, không xóa dấu vết.

## 3. Kế hoạch workshop theo thứ tự phụ thuộc

Các nhóm dưới đây là phiên làm việc đề xuất. Không hàm ý tất cả phải họp cùng một ngày hoặc cùng một nhóm người.

| Phiên | Chủ đề | Mã quyết định nguồn | Người cần tham gia theo vai trò | Đầu ra cần xác nhận |
|---|---|---|---|---|
| WS-01 | Mô hình doanh nghiệp và phạm vi dịch vụ | OPEN-001–OPEN-003, OPEN-ROLE-001–OPEN-ROLE-012 | Chủ doanh nghiệp/ban giám đốc, quản lý vận hành, nhân sự | Ngành dịch vụ, danh mục dịch vụ, đơn vị/khu vực, quy mô, cơ cấu đội, vai trò và phạm vi quản lý |
| WS-02 | Khách hàng, tiếp nhận, khảo sát, báo giá và hợp đồng | OPEN-004–OPEN-006, OPEN-010–OPEN-015, OPEN-BP-001–OPEN-BP-006, OPEN-BR-001–OPEN-BR-010, OPEN-EXC-001–OPEN-EXC-003, OPEN-DOC-001–OPEN-DOC-008 | Kinh doanh/CRM, khảo sát, điều phối, vận hành, kế toán; pháp chế khi cần | Quy trình AS-IS/TO-BE, chính sách giá/phí, xác nhận khách, version báo giá, hợp đồng, phát sinh và chứng từ |
| WS-03 | Nhân sự, đội kỹ thuật, ca và giá vốn nhân công | OPEN-003–OPEN-005, OPEN-BP-007–OPEN-BP-009, OPEN-BR-011–OPEN-BR-015, OPEN-EXC-004–OPEN-EXC-005, OPEN-DOC-009 | Nhân sự, quản lý vận hành, trưởng đội, kế toán tiền lương | Danh mục chức danh/kỹ năng, ca/lịch, chấm công, công thức lương, phụ cấp, thưởng, giờ thực tế/định mức và phân bổ chi phí |
| WS-04 | Mua hàng, kho, vật tư và cấp phát | OPEN-008–OPEN-009, OPEN-BP-010–OPEN-BP-012, OPEN-BR-016–OPEN-BR-018, OPEN-EXC-006–OPEN-EXC-008, OPEN-DOC-010–OPEN-DOC-012 | Mua hàng, thủ kho, trưởng đội, quản lý vận hành, kế toán | Sơ đồ kho, danh mục vật tư/đơn vị tính, yêu cầu mua, phê duyệt, nhận hàng, kiểm nhận, xuất, sử dụng, hoàn trả, kiểm kê |
| WS-05 | Thu chi, công nợ, tạm ứng và quyết toán | OPEN-007, OPEN-009–OPEN-010, OPEN-BP-013–OPEN-BP-015, OPEN-BR-019–OPEN-BR-023, OPEN-EXC-013–OPEN-EXC-015, OPEN-DOC-014–OPEN-DOC-018 | Kế toán, thủ quỹ/tài chính, quản lý vận hành, người thu tiền; ngân hàng/nhà cung cấp phần mềm nếu liên quan | Chính sách thu trước/thu sau, tiền mặt theo ca/khu vực, bàn giao, đối soát, công nợ, tạm ứng, thanh toán và hoàn tiền |
| WS-06 | Nghiệm thu, bảo hành, khiếu nại và kiểm soát | OPEN-011, OPEN-BP-016–OPEN-BP-019, OPEN-EXC-009–OPEN-EXC-012, OPEN-EXC-016–OPEN-EXC-017, OPEN-DOC-013, OPEN-DOC-019–OPEN-DOC-020 | Quản lý vận hành, QA/bảo hành, trưởng đội, kinh doanh/CRM, kế toán; pháp chế khi cần | Tiêu chí nghiệm thu, từ chối nghiệm thu, bảo hành, loại trừ, làm lại, tranh chấp, trách nhiệm và chứng từ |
| WS-07 | Quyền hạn, phê duyệt, chứng từ và pháp lý | OPEN-APR-001–OPEN-APR-017, OPEN-EXC-021, OPEN-DOC-006–OPEN-DOC-007, OPEN-DOC-021–OPEN-DOC-023, OPEN-TRACE-001–OPEN-TRACE-005 | Ban giám đốc, quản lý vận hành, kế toán trưởng/phụ trách kế toán, nhân sự, pháp chế, quản trị hệ thống | RACI thực tế, người có thẩm quyền, hạn mức, ủy quyền, SoD, mẫu chứng từ, chữ ký, lưu trữ và các điểm cần ý kiến chuyên môn |
| WS-08 | Dữ liệu, tích hợp, offline và NFR | OPEN-NFR-001–OPEN-NFR-013, OPEN-EXC-018–OPEN-EXC-020, OPEN-TRACE-006–OPEN-TRACE-010, OPEN-012 | Chủ sở hữu nghiệp vụ/dữ liệu, IT, nhà cung cấp hệ thống liên quan, người dùng đại diện | Quy mô người dùng/dữ liệu, hệ thống ngoài, tích hợp, phạm vi offline, xung đột dữ liệu, bảo mật, lưu trữ, backup/restore và môi trường test |

Lưu ý: dải mã ở bảng là nhóm gợi ý theo nội dung. Trước mỗi phiên, người điều phối phải đối chiếu từng dòng trong Open Decisions Register để không bỏ sót hoặc hiểu sai mã. DOC-001–DOC-023 đã được phân tuyến theo chủ đề tại WS-02 đến WS-07. Mỗi mã chỉ được đóng khi có quyết định và bằng chứng phù hợp.

## 4. Bộ bằng chứng cần thu thập

Ưu tiên xin bản mẫu đã được phép chia sẻ hoặc bản đã ẩn thông tin nhạy cảm:

- Sơ đồ tổ chức, danh sách chức danh, mô tả công việc và phân cấp quản lý.
- Danh mục dịch vụ, bảng giá, phụ phí, định mức thời gian và vật tư.
- Phiếu tiếp nhận, phiếu khảo sát, báo giá, hợp đồng, phụ lục và xác nhận thay đổi.
- Lịch làm, phân công đội, bảng chấm công, bảng lương mẫu đã ẩn dữ liệu cá nhân.
- Danh mục kho/vật tư, phiếu nhập-xuất-điều chuyển-cấp phát-hoàn trả, biên bản kiểm kê.
- Đề nghị mua, báo giá nhà cung cấp, đơn mua hàng, biên bản nhận và hóa đơn.
- Phiếu thu/chi, sao kê hoặc mẫu đối soát đã che thông tin tài khoản, sổ công nợ, hồ sơ tạm ứng/quyết toán.
- Biên bản nghiệm thu, bảo hành, khiếu nại, làm lại và hoàn tiền.
- Quy chế phê duyệt, hạn mức, ủy quyền, quy trình bàn giao tiền và quy định lưu trữ.
- Danh sách phần mềm đang dùng, sơ đồ tích hợp, mẫu dữ liệu trao đổi, quy mô sử dụng và quy trình xử lý khi mất mạng.

Không đưa dữ liệu cá nhân, thông tin tài khoản, bí mật kinh doanh hoặc hồ sơ khách hàng chưa được phép vào repository. Nếu cần dùng mẫu, phải ẩn danh và chỉ lưu phần dữ liệu tối thiểu.

## 5. Mẫu ghi nhận một quyết định

Mỗi quyết định được ghi nhận tối thiểu theo mẫu:

| Trường | Nội dung |
|---|---|
| Decision ID | Giữ nguyên mã OPEN hiện có |
| Câu hỏi cần quyết định | Một câu hỏi cụ thể, không gộp nhiều vấn đề |
| AS-IS | Cách đang vận hành và bằng chứng |
| TO-BE | Cách vận hành được đề xuất/chấp thuận |
| Phương án đã cân nhắc | Các phương án thực tế và đánh đổi |
| Quyết định | Nội dung được chấp thuận hoặc lý do hoãn |
| Người xác nhận | Họ tên/chức danh do doanh nghiệp cung cấp |
| Thẩm quyền | Căn cứ cho thấy người xác nhận có quyền quyết định |
| Ngày và bằng chứng | Ngày, biên bản, quy chế, biểu mẫu hoặc dữ liệu đã ẩn danh |
| Tác động | BA/BP/BR/EXC/DOC/Role/FR/NFR bị ảnh hưởng |
| Trạng thái | OPEN / ASSIGNED / IN_REVIEW / DECIDED / DEFERRED / REJECTED / SUPERSEDED |
| Hành động cập nhật | File cần sửa, người thực hiện do doanh nghiệp chỉ định |

DECIDED chỉ dùng khi nội dung, người có thẩm quyền và bằng chứng/biên bản đã đủ. ASSIGNED và IN_REVIEW chưa phải quyết định đã đóng. DEFERRED phải có lý do và tác động; không coi DEFERRED là đã giải quyết. REJECTED và SUPERSEDED phải giữ lý do, người quyết định và liên kết lịch sử.

## 6. Cổng kiểm soát trước BA-10

Chỉ bắt đầu mô hình dữ liệu chi tiết khi đạt các điều kiện sau:

- Có danh mục dịch vụ và đối tượng vận hành cốt lõi được doanh nghiệp xác nhận.
- Vòng đời khách hàng, báo giá, hợp đồng, Work Order, phát sinh, nghiệm thu, thu tiền và bảo hành đã thống nhất.
- Cấu trúc nhân sự/đội, kho, vật tư, giờ công và các giao dịch tài chính đã có quy tắc đủ rõ.
- Quyền tạo/sửa/duyệt/thực hiện/đối soát và phạm vi dữ liệu đã được phê duyệt.
- Các chứng từ cốt lõi và liên kết giữa chúng đã được xác nhận.
- Các vấn đề pháp lý/kế toán/nhân sự/dữ liệu cá nhân đã có ý kiến đúng chuyên môn hoặc được đánh dấu rõ để loại khỏi phạm vi thiết kế hiện tại.
- Mọi mục OPEN còn lại được phân loại thành rủi ro chấp nhận được, deferred có phê duyệt, hoặc blocker. Không tự bỏ qua blocker.

Không yêu cầu đóng toàn bộ 153 mục bằng mọi giá; chỉ được hoãn mục có lý do, tác động và người chấp thuận rõ ràng. Những quyết định ảnh hưởng tới tính toàn vẹn giao dịch, phân quyền, nghĩa vụ pháp lý hoặc tiền/kho không được mặc định hoãn.

## 7. Quản lý thay đổi và cập nhật truy vết

Khi quyết định được xác nhận:

1. Cập nhật trạng thái và nội dung tại đúng mã trong `docs/open-decisions-register.md`.
2. Cập nhật tài liệu BA nguồn, giữ lịch sử phiên bản.
3. Cập nhật các BR/EXC/DOC/Role/APR/FR/NFR bị ảnh hưởng.
4. Cập nhật BA-09 và kiểm tra lại các liên kết truy vết.
5. Cập nhật README và SYSTEM_MAP nếu thay đổi phạm vi hoặc cấu trúc tài liệu.
6. Ghi rõ bằng chứng và người xác nhận; không sửa nội dung lịch sử để làm như quyết định đã có từ trước.

## 8. Tài liệu liên quan

- [Open Decisions Register](open-decisions-register.md)
- [BA-01 Business Scope và Business Context](01-business-scope-context.md)
- [BA-02 Actor, Role và Responsibility](02-actors-roles-responsibilities.md)
- [BA-03 Business Process Flow](03-business-process-flow.md)
- [BA-04 Business Rules Catalogue](04-business-rules-catalogue.md)
- [BA-05 Exception Handling Catalogue](05-exception-handling-catalogue.md)
- [BA-06 Document Flow và hồ sơ chứng từ](06-document-flow-and-records.md)
- [BA-07 RACI Matrix và Approval Matrix](07-raci-and-approval-matrix.md)
- [BA-08 Functional và Non-functional Requirements](08-functional-and-non-functional-requirements.md)
- [BA-09 Requirements Traceability Matrix](09-requirements-traceability-matrix.md)

## 9. Lịch sử phiên bản

| Phiên bản | Ngày | Nội dung |
|---|---|---|
| 0.1 | 25/12/2026 | Tạo kế hoạch workshop để xác nhận 153 mục OPEN trước khi thiết kế dữ liệu |
