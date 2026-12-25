# SYSTEM_MAP — Bản đồ tài liệu và hệ thống ServiceFlow

- Phiên bản: 2.3
- Cập nhật: 25/12/2026
- Trạng thái repository: Đang xây dựng bộ tài liệu nghiệp vụ; chưa có source code ứng dụng.

## 1. Mục đích

Đây là điểm tra cứu đầu tiên trước khi sửa đổi hoặc bổ sung bất kỳ chức năng nào của ServiceFlow. Tài liệu ghi nhận vị trí tài liệu nghiệp vụ, module dự kiến, quan hệ giữa các luồng và những file cần đọc để giới hạn phạm vi tìm hiểu.

Khi source code được tạo, phải cập nhật bản đồ này cùng mỗi thay đổi làm phát sinh hoặc thay đổi cấu trúc module, luồng nghiệp vụ, API, dữ liệu hoặc điểm tích hợp.

## 2. Tài liệu gốc

| Nội dung | Đường dẫn | Khi nào cần đọc |
|---|---|---|
| Tổng quan dự án và trạng thái BA | `README.md` | Bắt đầu phiên làm việc hoặc xem tiến độ |
| Business Scope và Business Context | `docs/01-business-scope-context.md` | Thay đổi phạm vi, mô hình vận hành hoặc ranh giới hệ thống |
| Actor, Role và Responsibility | `docs/02-actors-roles-responsibilities.md` | Xác định người thực hiện, trách nhiệm, phạm vi dữ liệu và SoD |
| Business Process Flow | `docs/03-business-process-flow.md` | Tra cứu luồng xử lý, điều kiện bắt đầu/kết thúc, trạng thái, chứng từ và ngoại lệ |
| Business Rules Catalogue | `docs/04-business-rules-catalogue.md` | Tra cứu mã BR, mức xác nhận, điều kiện áp dụng, kiểm soát và vấn đề cần quyết định |
| Exception Handling Catalogue | `docs/05-exception-handling-catalogue.md` | Tra cứu tình huống ngoại lệ, phân tuyến, bước xử lý, chứng từ, điều kiện đóng và điểm cần chuyển cấp |
| Document Flow và hồ sơ chứng từ | `docs/06-document-flow-and-records.md` | Tra cứu mã DOC, người lập/kiểm tra, nội dung tối thiểu, luồng phát hành, liên kết hồ sơ và kiểm soát chứng từ |
| RACI Matrix và Approval Matrix | `docs/07-raci-and-approval-matrix.md` | Tra cứu R/A/C/I theo quy trình, điểm phê duyệt, SoD, ủy quyền và vấn đề hạn mức cần xác nhận |
| Functional Requirements và Non-functional Requirements | `docs/08-functional-and-non-functional-requirements.md` | Tra cứu FR/NFR, ưu tiên, trạng thái xác nhận, điều kiện chấp nhận và chỉ tiêu chất lượng cần xác nhận |
| Requirements Traceability Matrix | `docs/09-requirements-traceability-matrix.md` | Truy vết FR/NFR đến BP, BR, EXC, DOC, Role, Approval và test case dự kiến; phân tích tác động thay đổi |
| Rà soát tính nhất quán BA | `docs/10-document-consistency-audit.md` | Kiểm tra mã định danh, truy vết, trạng thái xác nhận và điều kiện trước BA-10 |
| Open Decisions Register | `docs/open-decisions-register.md` | Tập trung 153 mục OPEN từ BA-01 đến BA-09, theo dõi quyết định, người xác nhận, phạm vi và tài liệu cần cập nhật |
| Decision Workshop Plan | `docs/decision-workshop-plan.md` | Phân tuyến 153 quyết định thành 8 phiên xác nhận, bằng chứng cần thu thập, mẫu biên bản và cổng trước BA-10 |
| GOV-02 — Discovery Kit | `docs/11-as-is-to-be-discovery-kit.md` | Bộ câu hỏi 8 workshop, process walk-through AS-IS, mẫu TO-BE, Evidence Register, Decision Log và ma trận truy vết 153 mã OPEN đến QID; 22 RSH-OPEN theo dõi riêng |
| GOV-03 — Field Pilot Validation | `docs/12-field-pilot-validation-plan.md` | Kế hoạch pilot, phạm vi/mẫu, data dictionary, activity code, đo thời gian, đối soát vật tư, giá vốn/lãi góp, chất lượng dữ liệu, cổng G0–G5 và mẫu báo cáo; chưa triển khai pilot |
| QA-BA-02 — Pilot Readiness Audit | `docs/13-pilot-readiness-audit.md` | Rà soát cấu trúc và nhất quán GOV-03, liệt kê PILOT-001–PILOT-010, blocker và điều kiện trước pilot; chưa có dữ liệu pilot thực tế |
| Nghiên cứu ngành và thị trường | `docs/research/01-vietnam-field-service-market-and-operating-model.md` | Bằng chứng công khai về mô hình vận hành, tuyển dụng/lương đăng tuyển, benchmark FSM, kho vật tư, dòng tiền, giá vốn/chi phí Work Order, định giá/báo giá, điều phối/SLA, tài sản khách hàng/chất lượng dịch vụ, KPI/tích hợp/an toàn thông tin, đối tác/hoa hồng/nhà thầu phụ, benchmark thị trường/giá dịch vụ, mô hình cạnh tranh và căn cứ pháp lý-kế toán; phân biệt quan sát với đề xuất và khoảng trống |
| Bản đồ hệ thống | `SYSTEM_MAP.md` | Bắt đầu mọi công việc sửa chức năng hoặc cập nhật kiến trúc |

## 3. Tài liệu BA theo thứ tự phụ thuộc

| Mã | Tài liệu | Trạng thái |
|---|---|---|
| BA-01 | `docs/01-business-scope-context.md` | Bản nháp cơ sở, cần rà soát |
| BA-02 | `docs/02-actors-roles-responsibilities.md` | Bản nháp đề xuất, cần rà soát |
| BA-03 | `docs/03-business-process-flow.md` | Bản nháp đề xuất 9 quy trình, cần rà soát |
| BA-04 | `docs/04-business-rules-catalogue.md` | Bản nháp 99 quy tắc BR-001–BR-099, cần rà soát |
| BA-05 | `docs/05-exception-handling-catalogue.md` | Bản nháp 21 tình huống EXC-001–EXC-021, cần rà soát |
| BA-06 | `docs/06-document-flow-and-records.md` | Bản nháp 42 loại hồ sơ/chứng từ, luồng theo BP-01 đến BP-09; cần rà soát |
| BA-07 | `docs/07-raci-and-approval-matrix.md` | Bản nháp RACI, 28 điểm phê duyệt và 13 nhóm SoD; hạn mức chờ xác nhận |
| BA-08 | `docs/08-functional-and-non-functional-requirements.md` | Bản nháp 62 FR và 25 NFR; policy/chỉ tiêu còn chờ xác nhận |
| BA-09 | `docs/09-requirements-traceability-matrix.md` | Bản nháp truy vết 62 FR, 25 NFR và test case dự kiến; chưa có test thực thi |
| BA-10 | Mô hình dữ liệu và thiết kế kỹ thuật | Chưa bắt đầu; chỉ thực hiện sau khi rà soát nghiệp vụ |

## 4. Quy tắc nghiệp vụ trọng yếu

BA-04 là catalogue tham chiếu quy tắc cho các quy trình và phân hệ. Mỗi quy tắc có mã BR ổn định, mức xác nhận (CONFIRMED/PROPOSED/PENDING/LEGAL-REVIEW), phạm vi, quy trình liên quan, điều kiện áp dụng, kiểm soát, ngoại lệ và điểm cần xác nhận.

| Nhóm | Dải mã | Phân hệ chịu ảnh hưởng |
|---|---|---|
| Khách hàng/yêu cầu | BR-001–BR-009 | CRM |
| Khảo sát/báo giá | BR-010–BR-019 | CRM, SRV |
| Work Order/điều phối | BR-020–BR-029 | WO, HR |
| Vật tư/mua hàng | BR-030–BR-039 | INV, FIN |
| Giờ công/nhân sự | BR-040–BR-049 | HR, LAB, FIN |
| Thu chi/công nợ | BR-050–BR-069 | FIN, INV |
| Nghiệm thu/bảo hành | BR-070–BR-079 | WO, WAR, FIN |
| Phân quyền/kiểm soát | BR-080–BR-089 | GOV |
| Dữ liệu/tích hợp | BR-090–BR-099 | GOV, các phân hệ tích hợp |

Không chuyển quy tắc PROPOSED hoặc PENDING thành validation cứng trước khi được phê duyệt. Quy tắc LEGAL-REVIEW cần được kiểm tra theo quy định hiện hành trước khi áp dụng.

## 5. Ngoại lệ và kiểm soát xử lý

BA-05 là catalogue tham chiếu các tình huống ngoại lệ EXC-001–EXC-021. Tài liệu phân loại rủi ro, điều kiện phát sinh, cách phát hiện, đầu mối tiếp nhận, người chủ trì, cấp quyết định, các bước xử lý, chứng từ, kết quả đóng và vấn đề cần doanh nghiệp xác nhận.

| Nhóm | Dải mã | Phân hệ chịu ảnh hưởng |
|---|---|---|
| Khách hàng đổi lịch/hủy/từ chối | EXC-001–EXC-003 | CRM, SRV, WO, FIN |
| Nhân sự/điều phối | EXC-004–EXC-005 | HR, WO, LAB |
| Vật tư/mua hàng | EXC-006–EXC-008 | INV, WO, FIN |
| Phát sinh/an toàn | EXC-009–EXC-010 | SRV, WO, GOV |
| Nghiệm thu/khiếu nại | EXC-011–EXC-012 | WO, WAR, CRM, FIN |
| Tiền mặt/công nợ/tạm ứng | EXC-013–EXC-015 | FIN, GOV |
| Bảo hành/làm lại | EXC-016–EXC-017 | WAR, WO, FIN, LAB |
| Mất kết nối/đồng bộ/dữ liệu | EXC-018–EXC-020 | GOV, FIN, INV, các phân hệ tích hợp |
| Gian lận/vượt quyền | EXC-021 | GOV, tất cả phân hệ |

Nguyên tắc kiểm soát:
- Rủi ro an toàn, gian lận, thiếu chứng từ, vượt quyền hoặc giao dịch tài chính/kho chưa rõ trạng thái phải được tạm dừng ở bước có rủi ro và chuyển cấp.
- Không tự động ghi nhận giao dịch, điều chỉnh kho/công nợ, khấu trừ lương hoặc kết luận trách nhiệm khi chưa đủ căn cứ.
- Lưu hồ sơ, chứng từ và audit trail; không xóa/ghi đè giao dịch đã xác nhận.
- Các trạng thái và phân tuyến trong BA-05 là đề xuất cho tới khi được doanh nghiệp phê duyệt.
- BA-07 phải chuẩn hóa RACI, quyền quyết định, hạn mức và cơ chế kiêm nhiệm.

## 6. Document Flow và hồ sơ chứng từ

BA-06 là catalogue tham chiếu 42 loại hồ sơ/chứng từ DOC-001–DOC-042. Tài liệu mô tả mục đích, dữ liệu tối thiểu, vai trò lập/kiểm tra, liên kết hồ sơ, luồng chứng từ theo 9 quy trình, version, hủy/điều chỉnh và các vấn đề cần doanh nghiệp xác nhận.

| Nhóm chứng từ | Dải mã | Phân hệ chịu ảnh hưởng |
|---|---|---|
| Khách hàng/tiếp nhận | DOC-001–DOC-006 | CRM |
| Khảo sát/báo giá/hợp đồng | DOC-007–DOC-010 | CRM, SRV, GOV |
| Work Order/điều phối/thực hiện | DOC-011–DOC-015 | WO, HR, LAB |
| Mua hàng/kho | DOC-016–DOC-026 | INV, WO, FIN, GOV |
| Phát sinh/nghiệm thu/chất lượng | DOC-027–DOC-030 | SRV, WO, QA, WAR |
| Tài chính/công nợ | DOC-031–DOC-039 | FIN, INV, LAB |
| Quản trị/kiểm soát | DOC-040–DOC-042 | GOV, tất cả phân hệ |

Các mã DOC là mã tham chiếu tài liệu trong dự án, không phải số chứng từ kế toán hoặc mã pháp định. Mẫu chính thức, chữ ký, hóa đơn, thời hạn lưu và giá trị pháp lý phải được doanh nghiệp/kế toán/pháp chế rà soát.

## 7. Phân công trách nhiệm và phê duyệt

BA-07 xác định RACI theo hoạt động BP-01 đến BP-09, 28 điểm phê duyệt tham chiếu APR-001–APR-028 và 13 nhóm xung đột SoD SOD-001–SOD-013. Tài liệu không đặt hạn mức tiền hoặc tên người duyệt; các thẩm quyền phải được doanh nghiệp ban hành và cấu hình.

| Nhóm | Phạm vi | Tài liệu tham chiếu |
|---|---|---|
| RACI | Tiếp nhận, báo giá, Work Order, điều phối, kho, giờ công, nghiệm thu, tài chính, bảo hành | BA-02, BA-03, BA-07 |
| Approval Matrix | Báo giá, giảm giá, hợp đồng, mua hàng, kho, giờ công, hoàn tiền, tạm ứng, công nợ, ngoại lệ | BA-04, BA-05, BA-06, BA-07 |
| SoD | Phân tách tạo, kiểm tra, duyệt, nhận, chi, đối soát và quản trị hệ thống | BA-02, BA-04, BA-07 |

Không triển khai quyền duyệt hoặc hạn mức theo các dòng tham chiếu nếu chưa có quyết định chính thức. Người có trách nhiệm cuối cùng (A) không mặc nhiên là người có thẩm quyền ký/duyệt giao dịch.

## 8. Yêu cầu chức năng và phi chức năng

BA-08 chuyển phạm vi và tài liệu nghiệp vụ thành 62 yêu cầu chức năng FR-001–FR-062 và 25 yêu cầu phi chức năng NFR-001–NFR-025. Mỗi FR có ưu tiên, trạng thái, nguồn và điều kiện chấp nhận; NFR có cách xác minh và các chỉ tiêu cần doanh nghiệp xác nhận.

| Nhóm yêu cầu | Phạm vi | Phân hệ chính |
|---|---|---|
| FR-001–FR-008 | Khách hàng, liên hệ, địa điểm, thiết bị và tiếp nhận | CRM |
| FR-009–FR-016 | Khảo sát, báo giá, hợp đồng, phát sinh | SRV, CRM, GOV |
| FR-017–FR-024 | Work Order, điều phối, nhật ký và phát sinh | WO, SRV |
| FR-025–FR-030 | Nhân sự, giờ công và chi phí nhân công | HR, LAB, FIN |
| FR-031–FR-039 | Vật tư, mua hàng, kho và kiểm kê | INV, WO, FIN |
| FR-040–FR-049 | Thu chi, công nợ, tạm ứng và quyết toán | FIN, INV, LAB |
| FR-050–FR-054 | Nghiệm thu, khiếu nại và bảo hành | WO, QA, WAR |
| FR-055–FR-062 | Phân quyền, phê duyệt, chứng từ, ngoại lệ, báo cáo và tích hợp | GOV, RPT, các phân hệ |
| NFR-001–NFR-025 | Bảo mật, audit, toàn vẹn, khả dụng, hiệu năng, sao lưu, tương thích và vận hành | Xuyên suốt |

Không chuyển yêu cầu PROPOSED/PENDING thành validation cứng. Không tự đặt chỉ tiêu số cho hiệu năng, tải, sẵn sàng, RPO/RTO hoặc thời gian phục hồi khi chưa có dữ liệu và quyết định của doanh nghiệp.

## 9. Requirements Traceability Matrix

BA-09 liên kết FR-001–FR-062 và NFR-001–NFR-025 với BP-01–BP-09, BR-001–BR-099, EXC-001–EXC-021, DOC-001–DOC-042, Role, APR/SOD và test case dự kiến TC/NTC. Các mã test là kế hoạch, trạng thái mặc định NOT RUN; không phải bằng chứng kiểm thử.

| Ma trận | Phạm vi | Mục đích |
|---|---|---|
| FR Traceability | 62 FR | Nguồn nghiệp vụ, quy trình, quy tắc, ngoại lệ, chứng từ, role/approval và TC |
| NFR Traceability | 25 NFR | FR liên quan, policy nguồn, phương pháp xác minh và NTC |
| Process Coverage | BP-01 đến BP-09 | Nhìn yêu cầu theo từng quy trình |
| Change Impact | BP/BR/EXC/DOC/Role/APR/FR/NFR | Xác định yêu cầu và test bị ảnh hưởng khi thay đổi |

Khi một nguồn thay đổi, phải rà soát các yêu cầu tham chiếu nguồn đó, cập nhật tài liệu liên quan và đánh giá kiểm thử hồi quy.

## 10.2. Nghiên cứu ngành và thị trường

`docs/research/01-vietnam-field-service-market-and-operating-model.md` (RSH-01) lưu kết quả nghiên cứu bước đầu về mô hình dịch vụ tại nhà, đội kỹ thuật nội bộ và bảo trì hệ thống/công trình. Tài liệu có danh mục nguồn, giới hạn bằng chứng, ví dụ lương đăng tuyển, benchmark phần mềm, quản lý vật tư, thu tiền/công nợ, giá vốn và lợi nhuận theo Work Order, định giá/báo giá, lập lịch/điều phối/SLA, hồ sơ tài sản, lịch sử thiết bị, chất lượng/nghiệm thu, KPI, tích hợp hệ thống, an toàn thông tin, luồng đối tác giới thiệu khách/đối soát hoa hồng và nhà thầu phụ (nhánh mở rộng), bảo vệ dữ liệu cá nhân, benchmark giá công khai, dữ liệu lương 2026, so sánh mô hình đội nội bộ/partner/trung tâm ủy quyền/hợp đồng B2B, phân khúc khách hàng hộ gia đình/căn hộ/cửa hàng/văn phòng/tòa nhà/nhà xưởng, khác biệt B2C-B2B, mùa vụ và kế hoạch khảo sát pilot; chi phí lao động toàn phần, bảo hiểm, lương tối thiểu 2027, OT, phương tiện/PPE, năng lực đội, benchmark năng suất HVAC quốc tế có giới hạn áp dụng, giá vốn Work Order, lợi nhuận theo nhóm dịch vụ, lãi góp, điểm hòa vốn và kế hoạch pilot đo unit economics. Đây không phải khảo sát đại diện toàn ngành; phải đọc phần khoảng trống trước khi dùng làm cơ sở quyết định nghiệp vụ.

## 10. Sổ quyết định cần xác nhận

`docs/open-decisions-register.md` tập trung 153 mục còn mở từ BA-01 đến BA-09. Sổ giữ nguyên mã nguồn, không tự gán owner/deadline/hạn mức. Khi một mục được quyết định, phải cập nhật tài liệu BA gốc, BA-09 và SYSTEM_MAP nếu phạm vi/chức năng thay đổi.

## 10.1. Kế hoạch xác nhận nghiệp vụ

`docs/decision-workshop-plan.md` (GOV-01) tổ chức 153 mục OPEN thành 8 phiên workshop theo thứ tự phụ thuộc. Đây là kế hoạch đề xuất; chưa có lịch họp, người phụ trách hoặc quyết định nào được xác nhận chỉ bằng việc tạo tài liệu. Khi quyết định được chấp thuận, cập nhật Open Decisions Register, tài liệu BA nguồn và BA-09 trước khi xem xét BA-10.

## 10.2. GOV-04 — Bộ biểu mẫu ghi nhận dữ liệu vận hành và tài chính

`docs/14-operational-and-financial-data-capture-forms.md` cung cấp biểu mẫu thu thập Evidence Register, Work Order, phạm vi/version báo giá, nhật ký thời gian, vật tư, phải thu/thu tiền, bàn giao tiền mặt, đối soát ngân hàng, tạm ứng/hoàn ứng, mua hàng/nhận hàng/công nợ nhà cung cấp, giá vốn WO, bảo hành/làm lại, discrepancy và correction log. Đây là biểu mẫu khảo sát đề xuất; không thay thế chứng từ kế toán hoặc quy trình nội bộ và chưa được doanh nghiệp phê duyệt. Đọc cùng GOV-02 và GOV-03 trước khi sử dụng.

## 10.3. QA-BA-03 — Rà soát bộ biểu mẫu GOV-04

`docs/15-data-capture-forms-audit.md` ghi nhận kiểm tra cấu trúc và nhóm biểu mẫu GOV-04: Evidence, Work Order, thời gian, vật tư, thu tiền, tiền mặt, ngân hàng, tạm ứng, mua hàng, công nợ, costing, hậu mãi và data quality. Báo cáo chỉ xác nhận nội dung tài liệu; chưa có kiểm thử người dùng, dữ liệu pilot hoặc phê duyệt của doanh nghiệp.

## 10.4. GOV-05 — Quy trình thực hiện khảo sát và ghi nhận hiện trường

`docs/16-field-discovery-execution-runbook.md` mô tả cổng G0, checklist chuẩn bị, Observation Log, Process Walk-through, gap giữa quy trình mô tả và thực tế, checklist WO, đối soát cuối phiên, escalation, session close-out và final close-out. Dùng cùng GOV-01–GOV-04; chưa có đợt khảo sát thực tế và không tự đặt lịch, cỡ mẫu hoặc người phụ trách.

## 10.5. GOV-06 — Phương pháp tổng hợp bằng chứng và truy vết quyết định

`docs/17-evidence-decision-traceability-method.md` định nghĩa phân loại Evidence, Finding Register, xử lý mâu thuẫn/dữ liệu thiếu, cổng quyết định D0–D6, Decision Evidence Pack, Impact Assessment và cách cập nhật BA-08/BA-09. Quy ước trạng thái quản trị dùng OPEN, ASSIGNED, IN_REVIEW, DECIDED, DEFERRED, REJECTED, SUPERSEDED.

## 10.6. QA-BA-04 — Rà soát bằng chứng và truy vết quyết định

`docs/18-evidence-decision-traceability-audit.md` ghi nhận 153 mã OPEN duy nhất được phân tuyến 153/153 trong GOV-02 qua 8 workshop; 22 RSH-OPEN được theo dõi riêng; BA-09 có 62 TC và 25 NTC dự kiến, chưa chạy. Phát hiện khác biệt CONFIRMED/DECIDED giữa GOV-01 và Open Decisions Register đã được khắc phục ở cấp tài liệu.

## 10.7. QA-BA-05 — Rà soát công thức giá vốn và lãi góp

`docs/19-costing-and-contribution-formula-audit.md` ghi nhận 8 điểm rà soát COST-01–COST-08. GOV-03 §5.6–§5.10 đã làm rõ cost pool lao động, mẫu số, giờ-người, định giá vật tư, phân bổ chi phí chuyến, chi phí chung, lãi góp và chi phí hậu mãi; GOV-03 §6 tách direct-time share khỏi assignable-capacity utilization. RSH-01 §22.9 đã đồng bộ cách trình bày chi phí hậu mãi. Các công thức chưa được chạy trên dữ liệu pilot và cần kế toán/HR doanh nghiệp phê duyệt phương pháp.

## 10.8. QA-BA-06 — Kiểm toán truy vết toàn bộ bộ tài liệu BA

`docs/20-full-ba-traceability-audit.md` kiểm tra tính duy nhất và liên kết của 9 BP, 99 BR, 21 EXC, 42 DOC, 28 APR, 13 SOD, 62 FR, 25 NFR và 87 test case dự kiến. Đã chuẩn hóa trạng thái FR-011, FR-016, FR-027, FR-041 và FR-044; bỏ tham chiếu DEC-011 không tồn tại. Còn finding về 11 BR, 9 APR chưa có liên kết FR cụ thể, 13 SoD chưa được truy vết chi tiết và trạng thái một phần của BR-012. Kết luận: chưa đủ điều kiện baseline để bắt đầu BA-10; không có kiểm thử ứng dụng thực tế.

## 11. Ánh xạ quy trình sang phân hệ

Tên dưới đây là mã phân hệ nghiệp vụ, chưa khẳng định tên thư mục hoặc source file triển khai.

| Quy trình | Phân hệ liên quan | Tài liệu cần đọc |
|---|---|---|
| BP-01 Tiếp nhận khách hàng/yêu cầu | CRM | BA-01, BA-02, BA-03, BA-04, BA-05, BA-06, BA-07, BA-08, BA-09 |
| BP-02 Khảo sát/báo giá | CRM, SRV, GOV | BA-01, BA-02, BA-03, BA-04, BA-05, BA-06, BA-07, BA-08, BA-09 |
| BP-03 Hợp đồng/Work Order | CRM, SRV, WO, GOV | BA-01, BA-02, BA-03, BA-04, BA-05, BA-06, BA-07, BA-08, BA-09 |
| BP-04 Lịch/điều phối | WO, HR, LAB | BA-01, BA-02, BA-03, BA-04, BA-05, BA-06, BA-07, BA-08, BA-09 |
| BP-05 Mua hàng/kho/cấp phát | INV, WO, FIN, GOV | BA-01, BA-02, BA-03, BA-04, BA-05, BA-06, BA-07, BA-08, BA-09 |
| BP-06 Thực hiện/giờ công | WO, HR, LAB, INV | BA-01, BA-02, BA-03, BA-04, BA-05, BA-06, BA-07, BA-08, BA-09 |
| BP-07 Nghiệm thu/phát sinh | WO, SRV, WAR, FIN | BA-01, BA-02, BA-03, BA-04, BA-05, BA-06, BA-07, BA-08, BA-09 |
| BP-08 Thu tiền/công nợ/quyết toán | FIN, INV, LAB, GOV | BA-01, BA-02, BA-03, BA-04, BA-05, BA-06, BA-07, BA-08, BA-09 |
| BP-09 Bảo hành/khiếu nại | WAR, WO, CRM, FIN, GOV | BA-01, BA-02, BA-03, BA-04, BA-05, BA-06, BA-07, BA-08, BA-09 |

## 12. Ánh xạ nghiệp vụ sang module dự kiến

| Mã phân hệ | Chức năng | Tài liệu nghiệp vụ cần đọc trước khi triển khai |
|---|---|---|
| CRM | Khách hàng, người liên hệ, địa điểm, thiết bị | BA-01, BA-02, BA-03, BA-04, BA-05, BA-06, BA-07, BA-08, BA-09 |
| SRV | Tiếp nhận, khảo sát, báo giá, hợp đồng | BA-01, BA-02, BA-03, BA-04, BA-05, BA-06, BA-07, BA-08, BA-09 |
| WO | Lệnh công việc, lịch và điều phối | BA-01, BA-02, BA-03, BA-04, BA-05, BA-06, BA-07, BA-08, BA-09 |
| HR | Nhân viên, đội, kỹ năng, ca và lịch | BA-01, BA-02, BA-03, BA-04, BA-05, BA-06, BA-07, BA-08, BA-09 |
| LAB | Chấm công, thời gian thực tế, định mức và chi phí nhân công | BA-01, BA-02, BA-03, BA-04, BA-05, BA-06, BA-07, BA-08, BA-09 |
| INV | Kho, vật tư, mua hàng, cấp phát, hoàn trả | BA-01, BA-02, BA-03, BA-04, BA-05, BA-06, BA-07, BA-08, BA-09 |
| FIN | Thu chi, công nợ, tạm ứng, thanh toán, quyết toán | BA-01, BA-02, BA-03, BA-04, BA-05, BA-06, BA-07, BA-08, BA-09 |
| WAR | Bảo hành, khiếu nại, làm lại và chất lượng | BA-01, BA-02, BA-03, BA-04, BA-05, BA-06, BA-07, BA-08, BA-09 |
| GOV | Tài khoản, phân quyền, phê duyệt, nhật ký | BA-01, BA-02, BA-03, BA-04, BA-05, BA-06, BA-07, BA-08, BA-09 |
| RPT | Báo cáo vận hành, nhân sự, kho, tài chính, chất lượng | BA-01, BA-02, BA-03, BA-04, BA-05, BA-06, BA-07, BA-08, BA-09 |

## 13. Các luồng liên phân hệ

### 13.1. Luồng dịch vụ

CRM → SRV → WO → thực hiện dịch vụ → nghiệm thu → FIN → WAR.

### 13.2. Luồng nhân lực

HR → lập lịch/ca → WO phân công → ghi nhận thời gian → LAB → FIN.

### 13.3. Luồng vật tư

WO xác định nhu cầu → INV kiểm tra tồn → mua hàng/nhận hàng → cấp phát → kỹ thuật viên nhận → sử dụng/hoàn trả → đối soát giá vốn.

### 13.4. Luồng kiểm soát

GOV áp dụng xuyên suốt các phân hệ: xác thực người thao tác, phân quyền theo vai trò và phạm vi dữ liệu, phê duyệt, nhật ký và kiểm tra.

### 13.5. Luồng ngoại lệ

Quy trình phát sinh → tạo hồ sơ EXC → phân loại rủi ro → phân công chủ trì → xác minh/chờ phê duyệt → thực hiện phương án → kiểm tra kết quả → đóng hồ sơ.

Ngoại lệ có thể liên kết nhiều Work Order/chứng từ nhưng không thay thế hoặc xóa hồ sơ giao dịch gốc.

## 14. Quy tắc truy tìm source file khi triển khai

Khi một chức năng được yêu cầu sửa:
1. Đọc mục chức năng tương ứng trong SYSTEM_MAP.
2. Đọc BA-01, BA-02 và quy trình BA-03 liên quan.
3. Đọc Business Rules, Exception Catalogue và chứng từ liên quan.
4. Tìm entry point của màn hình/API/job.
5. Lần theo service/use case, repository/data access và schema.
6. Kiểm tra quyền, validation, trạng thái, side effect và tích hợp.
7. Chỉ đọc module phụ thuộc trực tiếp; mở rộng phạm vi khi có bằng chứng phụ thuộc.
8. Sau khi sửa, cập nhật đường dẫn source file, luồng và kiểm thử trong SYSTEM_MAP.

Không đoán đường dẫn source file. Chỉ ghi đường dẫn sau khi file thực sự tồn tại trong repository.

## 15. Vị trí source code hiện tại

Chưa có source code ứng dụng trong repository. Các mã phân hệ ở trên là phân hệ nghiệp vụ, không phải đường dẫn code đã tồn tại.

| Phân hệ | Entry point / màn hình | API / route | Service / use case | Data model / repository | Kiểm thử |
|---|---|---|---|---|---|
| CRM | Chưa triển khai | Chưa triển khai | Chưa triển khai | Chưa triển khai | Chưa có |
| SRV | Chưa triển khai | Chưa triển khai | Chưa triển khai | Chưa triển khai | Chưa có |
| WO | Chưa triển khai | Chưa triển khai | Chưa triển khai | Chưa triển khai | Chưa có |
| HR | Chưa triển khai | Chưa triển khai | Chưa triển khai | Chưa triển khai | Chưa có |
| LAB | Chưa triển khai | Chưa triển khai | Chưa triển khai | Chưa triển khai | Chưa có |
| INV | Chưa triển khai | Chưa triển khai | Chưa triển khai | Chưa triển khai | Chưa có |
| FIN | Chưa triển khai | Chưa triển khai | Chưa triển khai | Chưa triển khai | Chưa có |
| WAR | Chưa triển khai | Chưa triển khai | Chưa triển khai | Chưa triển khai | Chưa có |
| GOV | Chưa triển khai | Chưa triển khai | Chưa triển khai | Chưa triển khai | Chưa có |
| RPT | Chưa triển khai | Chưa triển khai | Chưa triển khai | Chưa triển khai | Chưa có |

## 16. Tài liệu kiểm thử

Các tài liệu kiểm thử sẽ được bổ sung khi bắt đầu triển khai:
- `docs/qa/TEST_STRATEGY.md`: chiến lược, loại kiểm thử, môi trường và tiêu chí.
- `docs/qa/TEST_REPORT.md`: kết quả từng lần chạy, dữ liệu, số user và số lần lặp.
- `docs/qa/BUG_TRACKING.md`: lỗi, bước tái hiện, bằng chứng, vòng sửa và trạng thái.

Không ghi kết quả kiểm thử chưa thực sự chạy. Không ghi tải đồng thời hoặc số user vượt quá thực tế đã thử.

## 17. Quy tắc cập nhật bản đồ

Phải cập nhật SYSTEM_MAP khi:
- Thêm, xóa hoặc đổi tên module/source file.
- Thay đổi entry point, API, service/use case hoặc data access.
- Thay đổi luồng liên phân hệ.
- Thay đổi quyền, trạng thái nghiệp vụ hoặc tích hợp.
- Thêm hoặc di chuyển test liên quan đến chức năng.
- Thêm, sửa hoặc thay đổi quan hệ giữa các tài liệu BA.

Mỗi mục ánh xạ phải trỏ đến file tồn tại và mô tả đúng trách nhiệm hiện tại. Nếu chưa xác minh, ghi rõ "Chưa xác minh" thay vì suy đoán.
