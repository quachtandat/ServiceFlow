# ServiceFlow

ServiceFlow là hệ thống quản lý hoạt động cung cấp dịch vụ kỹ thuật theo mô hình doanh nghiệp trực tiếp quản lý đội kỹ thuật viên.

## Mô hình vận hành nền tảng

- Doanh nghiệp trực tiếp tiếp nhận khách hàng, quản lý kỹ thuật viên, điều phối công việc và chịu trách nhiệm chất lượng dịch vụ.
- Đối tác giới thiệu khách, đội thuê ngoài và nhà thầu phụ là các luồng mở rộng, không phải mô hình vận hành cốt lõi.
- Nghiệp vụ dịch vụ, nhân sự, vật tư, tài chính, bảo hành và kiểm soát nội bộ phải được đặc tả trước khi thiết kế cơ sở dữ liệu hoặc kiến trúc kỹ thuật.

## Tài liệu Business Analysis

| Thứ tự | Tài liệu | Trạng thái |
|---|---|---|
| 01 | [Business Scope và Business Context](docs/01-business-scope-context.md) | Bản nháp cơ sở, cần rà soát |
| 02 | [Danh mục Actor, Role và Responsibility](docs/02-actors-roles-responsibilities.md) | Bản nháp đề xuất, cần rà soát |
| 03 | [Business Process Flow](docs/03-business-process-flow.md) | Bản nháp đề xuất 9 quy trình, cần rà soát |
| 04 | [Business Rules Catalogue](docs/04-business-rules-catalogue.md) | Bản nháp 99 quy tắc BR-001–BR-099, cần rà soát |
| 05 | [Exception Handling Catalogue](docs/05-exception-handling-catalogue.md) | Bản nháp 21 tình huống EXC-001–EXC-021, cần rà soát |
| 06 | [Document Flow và hồ sơ chứng từ](docs/06-document-flow-and-records.md) | Bản nháp 42 loại hồ sơ/chứng từ, luồng 9 quy trình; cần rà soát |
| 07 | [RACI Matrix và Approval Matrix](docs/07-raci-and-approval-matrix.md) | Bản nháp RACI, 28 điểm phê duyệt và 13 nhóm SoD; hạn mức chờ xác nhận |
| 08 | [Functional Requirements và Non-functional Requirements](docs/08-functional-and-non-functional-requirements.md) | Bản nháp 62 FR và 25 NFR; các policy/chỉ tiêu còn chờ xác nhận |
| 09 | [Requirements Traceability Matrix](docs/09-requirements-traceability-matrix.md) | Bản nháp truy vết 62 FR, 25 NFR và test case dự kiến; chưa có test thực thi |
| 10 | [Rà soát tính nhất quán bộ tài liệu BA](docs/10-document-consistency-audit.md) | Rà soát cấu trúc và truy vết; chưa phải xác nhận nghiệp vụ |
| 11 | [GOV-02 — Bộ công cụ khảo sát AS-IS/TO-BE và xác nhận nghiệp vụ](docs/11-as-is-to-be-discovery-kit.md) | Bộ câu hỏi 8 workshop, biểu mẫu khảo sát và ma trận truy vết đủ 153 mã OPEN; chưa có kết quả phỏng vấn |
| 12 | [GOV-03 — Kế hoạch khảo sát thực địa và Pilot Validation](docs/12-field-pilot-validation-plan.md) | Kế hoạch đo dữ liệu WO, thời gian, vật tư, giá vốn, lãi góp, chất lượng và cổng đánh giá; chưa có pilot thực tế |
| 13 | [QA-BA-02 — Rà soát mức sẵn sàng pilot](docs/13-pilot-readiness-audit.md) | Rà soát cấu trúc GOV-03, tính nhất quán, blocker và điều kiện trước pilot; chưa phải kết quả pilot |
| 14 | [GOV-04 — Bộ biểu mẫu ghi nhận dữ liệu vận hành và tài chính](docs/14-operational-and-financial-data-capture-forms.md) | Biểu mẫu thu thập WO, thời gian, vật tư, thu tiền, bàn giao tiền, ngân hàng, tạm ứng, mua hàng, công nợ, giá vốn và bằng chứng; chưa được doanh nghiệp ban hành |
| 15 | [QA-BA-03 — Rà soát bộ biểu mẫu GOV-04](docs/15-data-capture-forms-audit.md) | Rà soát cấu trúc, nhóm biểu mẫu, nguyên tắc kiểm soát và điều kiện sử dụng; chưa có kiểm thử người dùng hoặc dữ liệu thực tế |
| 16 | [GOV-05 — Quy trình thực hiện khảo sát và ghi nhận hiện trường](docs/16-field-discovery-execution-runbook.md) | Runbook chuẩn bị phiên, quan sát AS-IS/WO, đối soát dữ liệu, xử lý ngoại lệ và đóng đợt; chưa có khảo sát thực tế |
| 17 | [GOV-06 — Phương pháp tổng hợp bằng chứng, xác nhận quyết định và truy vết tác động](docs/17-evidence-decision-traceability-method.md) | Chuỗi Evidence → Finding → Decision → BA/FR/NFR → Test; chuẩn hóa trạng thái quyết định; chưa có quyết định khảo sát thực tế |
| 18 | [QA-BA-04 — Rà soát phương pháp bằng chứng và truy vết quyết định](docs/18-evidence-decision-traceability-audit.md) | Kiểm tra 153 OPEN, 22 RSH-OPEN, 87 test dự kiến và trạng thái quyết định; chưa phải xác nhận nghiệp vụ |
| 19 | [QA-BA-05 — Rà soát công thức giá vốn, phân bổ chi phí và lãi góp](docs/19-costing-and-contribution-formula-audit.md) | Rà soát logic đơn giá lao động, vật tư, chi phí chung, chi phí hậu mãi, VAT và điểm hòa vốn; chưa có dữ liệu pilot/kế toán duyệt |
| 20 | [QA-BA-06 — Kiểm toán truy vết toàn bộ bộ tài liệu BA](docs/20-full-ba-traceability-audit.md) | Kiểm tra 99 BR, 21 EXC, 42 DOC, 28 APR, 13 SoD, 62 FR, 25 NFR và 87 test dự kiến; đã sửa trạng thái 5 FR, còn finding truy vết chi tiết |
| BA-10 | Mô hình dữ liệu và thiết kế kỹ thuật | Chưa bắt đầu; chỉ thực hiện sau khi rà soát các tài liệu nghiệp vụ |

## Sổ quyết định và kế hoạch xác nhận

[Open Decisions Register](docs/open-decisions-register.md) tổng hợp 153 mục còn mở từ BA-01 đến BA-09. Các mục chưa có người chịu trách nhiệm hoặc thời hạn cho tới khi doanh nghiệp chỉ định; không tự gán giá trị hay chính sách.

[Kế hoạch xác nhận nghiệp vụ và Decision Workshop](docs/decision-workshop-plan.md) phân tuyến các quyết định thành 8 phiên theo thứ tự phụ thuộc, liệt kê vai trò cần tham gia, bằng chứng cần thu thập, mẫu ghi nhận quyết định và cổng kiểm soát trước BA-10. Đây là kế hoạch đề xuất, chưa phải lịch họp hoặc xác nhận của doanh nghiệp.

[GOV-02 — Bộ công cụ khảo sát AS-IS/TO-BE và xác nhận nghiệp vụ](docs/11-as-is-to-be-discovery-kit.md) cung cấp câu hỏi theo 8 phiên, mẫu process walk-through, TO-BE, Evidence Register, Decision Log và ma trận gán đủ 153 mã OPEN BA-01–BA-09 vào câu hỏi/phỏng vấn. 22 mã RSH-OPEN được giữ riêng; tài liệu chưa ghi nhận workshop hoặc quyết định thực tế.

[GOV-03 — Kế hoạch khảo sát thực địa và Pilot Validation](docs/12-field-pilot-validation-plan.md) quy định đơn vị phân tích, cách chọn mẫu, từ điển sự kiện thời gian, dữ liệu WO, đối soát vật tư, phương pháp tính giá vốn/lãi góp, kiểm soát chất lượng dữ liệu và các cổng quyết định G0–G5. Đây là kế hoạch chuẩn bị; chưa có pilot, số liệu thực tế hoặc ngưỡng đánh giá được doanh nghiệp phê duyệt.

[QA-BA-02 — Rà soát mức sẵn sàng pilot](docs/13-pilot-readiness-audit.md) xác nhận GOV-03 đủ cấu trúc để chuẩn bị, nhưng chưa đủ điều kiện triển khai thực tế do chưa có phạm vi/phê duyệt, dữ liệu, phương pháp costing và tiêu chí pilot được duyệt. AUD-010 vẫn là blocker trước BA-10.

[GOV-04 — Bộ biểu mẫu ghi nhận dữ liệu vận hành và tài chính](docs/14-operational-and-financial-data-capture-forms.md) cung cấp Evidence Register, hồ sơ WO, version báo giá, nhật ký thời gian, vòng đời vật tư, khoản phải thu/thu tiền, bàn giao tiền mặt, đối soát ngân hàng, tạm ứng, mua hàng, công nợ NCC, costing, bảo hành, sai lệch và correction log. Đây là mẫu khảo sát đề xuất, không thay thế chứng từ hoặc quy trình nội bộ và chưa được doanh nghiệp phê duyệt.

[QA-BA-03 — Rà soát bộ biểu mẫu GOV-04](docs/15-data-capture-forms-audit.md) xác nhận tài liệu đủ cấu trúc ở mức chuẩn bị khảo sát; chưa được doanh nghiệp phê duyệt, chưa thử với người dùng và chưa có dữ liệu thực tế để kiểm chứng.

[GOV-05 — Quy trình thực hiện khảo sát và ghi nhận hiện trường](docs/16-field-discovery-execution-runbook.md) quy định cổng G0, chuẩn bị phiên, quan sát AS-IS/WO, đối soát cuối ngày, xử lý ngoại lệ, phỏng vấn xác minh và đóng đợt. Đây là runbook đề xuất; chưa có khảo sát/pilot thực tế và không thay thế phê duyệt của doanh nghiệp.

[GOV-06 — Phương pháp tổng hợp bằng chứng, xác nhận quyết định và truy vết tác động](docs/17-evidence-decision-traceability-method.md) chuẩn hóa chuỗi bằng chứng → phát hiện → quyết định → tài liệu BA → FR/NFR → test. Quy ước trạng thái được thống nhất với Open Decisions Register; nội dung nghiệp vụ vẫn cần người có thẩm quyền của doanh nghiệp xác nhận.

[QA-BA-04 — Rà soát phương pháp bằng chứng và truy vết quyết định](docs/18-evidence-decision-traceability-audit.md) ghi nhận 153/153 mã OPEN được phân tuyến trong GOV-02, 22 RSH-OPEN theo dõi riêng và 87 test case dự kiến chưa chạy. Điểm không thống nhất trạng thái GOV-01 đã được sửa ở cấp tài liệu.

[QA-BA-05 — Rà soát công thức giá vốn, phân bổ chi phí và lãi góp](docs/19-costing-and-contribution-formula-audit.md) ghi nhận các điểm cần làm rõ về đơn giá lao động, mẫu số công suất, giờ-người, định giá vật tư, phân bổ chuyến dùng chung, chi phí hậu mãi và cơ sở VAT. GOV-03 và RSH-01 đã được cập nhật ở mức phương pháp; chưa có dữ liệu pilot và chưa có xác nhận kế toán/HR của doanh nghiệp.

[QA-BA-06 — Kiểm toán truy vết toàn bộ bộ tài liệu BA](docs/20-full-ba-traceability-audit.md) kiểm tra tính duy nhất của mã, liên kết BP/BR/EXC/DOC/APR/SoD/FR/NFR và test case. Đã sửa tham chiếu DEC-011 không tồn tại và hạ trạng thái 5 FR chưa đủ bằng chứng; còn 11 BR, 9 APR và 13 SoD cần truy vết chi tiết hơn. Kết luận: chưa đủ điều kiện baseline để bắt đầu BA-10; không có kiểm thử ứng dụng thực tế.

## Nguyên tắc phát triển

- Commit message và nội dung commit bằng tiếng Việt.
- Code rõ ràng, dễ bảo trì; không viết comment trong source code.
- Duy trì [SYSTEM_MAP.md](SYSTEM_MAP.md) để tra cứu vị trí tài liệu, module và source file theo chức năng.
- Mỗi chức năng phải được kiểm thử; lỗi phải có kịch bản tái hiện, số lần tái hiện, môi trường và số người dùng/tải đã thử.
- Quy trình xử lý lỗi tối đa 3 vòng sửa và kiểm thử lại. Lỗi chưa giải quyết phải được ghi nhận minh bạch.
- Không tự suy đoán quyết định nghiệp vụ, hạn mức, chính sách hoặc quy định pháp lý. Nội dung chưa xác nhận phải được đánh dấu rõ.

## Nghiên cứu ngành và thị trường

[RSH-01 — Nghiên cứu thị trường và mô hình vận hành dịch vụ kỹ thuật tại Việt Nam](docs/research/01-vietnam-field-service-market-and-operating-model.md) là bản nghiên cứu bước đầu về ba nhóm vận hành, ví dụ tuyển dụng/lương đăng tuyển, benchmark Field Service, kho vật tư và căn cứ lao động. Đây chưa phải khảo sát đại diện toàn ngành; các khoảng trống và nội dung cần xác minh được ghi rõ trong tài liệu.

## Trạng thái repository

Repository đang được khởi tạo từ bộ tài liệu nghiệp vụ. Chưa có source code ứng dụng ở thời điểm tạo tài liệu này.
