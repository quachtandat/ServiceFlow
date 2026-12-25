# QA-BA-06 — Kiểm toán truy vết toàn bộ bộ tài liệu BA

- Mã tài liệu: QA-BA-06
- Phiên bản: 0.1
- Ngày kiểm tra: 25/12/2026
- Repository: `quachtandat/ServiceFlow`
- Branch: `main`
- Phạm vi: BA-03 đến BA-09, đối chiếu BA-02, Open Decisions Register, GOV-01/GOV-02/GOV-06 và SYSTEM_MAP
- Trạng thái: Đã kiểm tra cấu trúc và truy vết; còn finding cần xử lý trước baseline
- Giới hạn: Đây là kiểm toán tài liệu và tham chiếu, không phải kiểm thử ứng dụng hoặc phê duyệt nghiệp vụ của doanh nghiệp.

## 1. Mục tiêu

Kiểm tra tính đầy đủ, duy nhất và nhất quán của các mã nghiệp vụ; khả năng truy vết từ quy trình, quy tắc, ngoại lệ, chứng từ, phân quyền và phê duyệt tới yêu cầu chức năng/phi chức năng; phát hiện tham chiếu không tồn tại, liên kết chỉ ở mức tổng quát và trạng thái xác nhận vượt quá bằng chứng quyết định.

## 2. Phương pháp

1. Fetch trực tiếp các tài liệu hiện hành trên nhánh `main`.
2. Trích xuất mã định danh và kiểm tra tính duy nhất, dải mã liên tục, số lượng.
3. Mở rộng các biểu thức dải mã như `BR-010 đến BR-019` trước khi so sánh tham chiếu.
4. Kiểm tra từng dòng FR/NFR trong BA-09 với catalogue nguồn; kiểm tra số test case và trường bắt buộc.
5. Kiểm tra từng ngoại lệ có điều kiện phát sinh, cách phát hiện, tiếp nhận, chủ trì, phê duyệt, bước xử lý, chứng từ, điều kiện đóng, BR liên quan và nội dung chờ xác nhận.
6. Kiểm tra RACI, Approval Matrix và SoD; phân biệt liên kết chi tiết với câu tổng hợp bao phủ toàn dải.
7. Sửa các sai lệch trạng thái tài liệu rõ ràng theo hướng thận trọng; không tự quyết định policy còn mở.

## 3. Kết quả kiểm kê mã

| Nhóm | Số lượng | Kết quả |
|---|---:|---|
| BP-01 đến BP-09 | 9 | Đủ, duy nhất, liên tục |
| BR-001 đến BR-099 | 99 | Đủ, duy nhất, liên tục |
| EXC-001 đến EXC-021 | 21 | Đủ, duy nhất, liên tục |
| DOC-001 đến DOC-042 | 42 | Đủ, duy nhất, liên tục |
| APR-001 đến APR-028 | 28 | Đủ, duy nhất, liên tục |
| SOD-001 đến SOD-013 | 13 | Đủ, duy nhất, liên tục |
| FR-001 đến FR-062 | 62 | Đủ, duy nhất, liên tục |
| NFR-001 đến NFR-025 | 25 | Đủ, duy nhất, liên tục |
| TC-001 đến TC-062 | 62 | Đủ, duy nhất, liên tục |
| NTC-001 đến NTC-025 | 25 | Đủ, duy nhất, liên tục |

Không phát hiện mã trùng trong các dải kiểm kê nêu trên. Không phát hiện tham chiếu BP/BR/EXC/DOC/APR/SOD/FR/NFR không tồn tại sau khi mở rộng dải mã, ngoại trừ mã quyết định DEC-011 được nêu tại AUD-011.

## 4. Kết quả kiểm tra theo tài liệu

### 4.1. BA-03 — Business Process Flow

- Có đủ 9 quy trình BP-01 đến BP-09.
- Các quy trình có mục tiêu, điều kiện bắt đầu, đầu vào, vai trò, bước xử lý, trạng thái, chứng từ và ngoại lệ.
- Các trạng thái được ghi là đề xuất; không tìm thấy căn cứ để coi toàn bộ trạng thái là policy đã được doanh nghiệp phê duyệt.
- Kết quả: Đạt kiểm tra cấu trúc; chưa xác nhận AS-IS thực tế.

### 4.2. BA-04 — Business Rules Catalogue

- Có đủ 99 quy tắc BR-001 đến BR-099.
- Ma trận quy tắc theo quy trình bao phủ 99/99 mã BR sau khi mở rộng các dải mã.
- Các nhóm quy tắc có phân loại trạng thái và các vấn đề cần doanh nghiệp quyết định.
- Phát hiện một trường trạng thái hỗn hợp tại BR-012: xác nhận nguyên tắc có policy nhưng cách áp dụng còn pending. Cần tách rõ phần đã xác nhận và phần chờ xác nhận để không hiểu nhầm đây là một trạng thái đơn.
- Kết quả: Đạt kiểm tra số lượng và ma trận quy trình; còn điểm chuẩn hóa trạng thái tại AUD-016.

### 4.3. BA-05 — Exception Handling Catalogue

- Có đủ 21 ngoại lệ EXC-001 đến EXC-021.
- Từng ngoại lệ có đủ các trường xử lý cốt lõi: điều kiện phát sinh, cách phát hiện, đầu mối tiếp nhận, người chịu trách nhiệm, quyết định/phê duyệt, các bước, chứng từ/dữ liệu, kết quả/đóng, BR liên quan và chờ xác nhận.
- Các ngoại lệ có liên kết BR hợp lệ.
- EXC-018 và EXC-020 áp dụng phạm vi “Tất cả” thay vì liệt kê từng BP trong phần chi tiết; đây là phạm vi xuyên suốt, không phải tham chiếu mã BP bị thiếu.
- Kết quả: Đạt kiểm tra cấu trúc và liên kết.

### 4.4. BA-06 — Document Flow và hồ sơ chứng từ

- Có đủ 42 DOC duy nhất, DOC-001 đến DOC-042.
- Danh mục phân biệt hồ sơ khách hàng, báo giá/hợp đồng, Work Order, nhân sự/giờ công, mua hàng/kho, nghiệm thu/chất lượng, tài chính và quản trị.
- 42/42 DOC đều được tham chiếu trong các dòng FR cụ thể của BA-09; không tính việc chỉ xuất hiện trong câu tổng hợp bao phủ toàn bộ tài liệu.
- Các mã DOC được xác định là mã tham chiếu nội bộ dự án, không phải số chứng từ pháp định.
- Kết quả: Đạt kiểm tra cấu trúc và liên kết FR.

### 4.5. BA-07 — RACI, Approval Matrix và SoD

- Có 48 hoạt động RACI; mỗi hoạt động có đúng một ô Accountable (A). Không phát hiện hoạt động có nhiều hơn một A hoặc không có A trong các dòng RACI được kiểm tra.
- Có đủ 28 điểm phê duyệt APR-001 đến APR-028.
- Có đủ 13 nhóm SoD SOD-001 đến SOD-013.
- Tài liệu vẫn ghi rõ hạn mức, người ký, quyền ủy quyền và kiêm nhiệm thực tế phải do doanh nghiệp xác nhận.
- BA-09 có liên kết trực tiếp từ FR tới 19/28 APR. 9 APR còn lại chưa được gắn rõ với một FR cụ thể; chúng hiện được bao phủ chủ yếu qua mô tả chung về Approval Framework hoặc Exception Management.
- BA-09 chưa có cột SoD trong ma trận FR. 13 mã SOD chỉ được nêu trong dòng tổng hợp; NFR-003 có tham chiếu trực tiếp SOD-012. Chưa có truy vết từng SoD tới FR/hoạt động RACI/điểm phê duyệt và kiểm thử tương ứng.
- Kết quả: Đạt kiểm tra số lượng và RACI; chưa đạt mức truy vết chi tiết cho APR/SoD.

### 4.6. BA-08 — Functional và Non-functional Requirements

- Có 62 FR và 25 NFR; các dòng yêu cầu có đủ trường cấu trúc.
- Các FR có ưu tiên, trạng thái, nguồn và điều kiện chấp nhận.
- Các NFR có phương pháp xác minh; các chỉ tiêu cần dữ liệu/policy vẫn để pending.
- Đã đối chiếu trạng thái FR với BA-09; sau cập nhật, trạng thái xác nhận ở hai tài liệu đồng nhất.
- Kết quả: Đạt kiểm tra cấu trúc; một số trạng thái đã được điều chỉnh theo AUD-011 và AUD-012.

### 4.7. BA-09 — Requirements Traceability Matrix

- Có đủ 62 dòng FR và 25 dòng NFR.
- Có đủ 62 TC và 25 NTC; mỗi FR có một TC, mỗi NFR có một NTC.
- Không phát hiện ô bắt buộc bị bỏ trống trong các dòng FR/NFR đã kiểm tra.
- Không phát hiện mã BP/BR/EXC/DOC/APR/SOD/FR/NFR không hợp lệ sau khi mở rộng dải mã, ngoại trừ DEC-011.
- 21/21 EXC và 42/42 DOC được liên kết trực tiếp trong các dòng FR cụ thể.
- 88/99 BR được liên kết từ các dòng FR cụ thể. 11 BR còn lại chưa có liên kết FR cụ thể; chúng chỉ xuất hiện trong liên kết tổng quát hoặc nhóm yêu cầu bao trùm: BR-008, BR-009, BR-062, BR-063, BR-065, BR-068, BR-069, BR-090, BR-095, BR-098, BR-099.
- 19/28 APR có liên kết cụ thể trong dòng FR; 9 APR cần được rà soát để xác định FR hoặc hoạt động phù hợp.
- 0/13 SOD có liên kết SoD riêng trong một dòng FR; việc nêu dải mã ở dòng tổng hợp chưa đủ để truy vết kiểm thử.
- Toàn bộ TC/NTC vẫn là NOT RUN. Đây là kế hoạch kiểm thử, không phải kết quả test.

## 5. Findings

### AUD-011 — Tham chiếu DEC-011 không tồn tại và trạng thái FR-011/FR-016 vượt bằng chứng

- Mức độ: HIGH
- Vị trí: BA-08 FR-011, FR-016; BA-09 FR-011, FR-016.
- Bằng chứng: Danh mục quyết định trong BA-04 chỉ có DEC-001 đến DEC-008. Open Decisions Register không có DEC-011. Hai dòng FR-011 và FR-016 lại tham chiếu DEC-011 và được đánh dấu CONFIRMED trong khi các BR-013 đến BR-019 liên quan còn PROPOSED/PENDING.
- Ảnh hưởng: Có thể khiến đội triển khai hiểu sai rằng version báo giá và toàn bộ cơ chế xử lý phát sinh đã được doanh nghiệp xác nhận.
- Xử lý: Đã bỏ tham chiếu DEC-011; chuyển FR-011 và FR-016 về PROPOSED trong cả BA-08 và BA-09.
- Trạng thái: FIXED — đã cập nhật hai tài liệu nguồn.

### AUD-012 — Ba FR có phạm vi chi tiết vượt quá quyết định đã xác nhận

- Mức độ: HIGH
- Vị trí: BA-08/BA-09 FR-027, FR-041, FR-044.
- Bằng chứng:
  - FR-027 tham chiếu DEC-005 nhưng đồng thời bao gồm yêu cầu ghi lý do chênh lệch; phần ghi lý do đang gắn với BR-043 ở trạng thái PROPOSED.
  - FR-041 tham chiếu DEC-002 về hai trường hợp thu trước và thu sau nghiệm thu, nhưng còn bao gồm nhiều lần thu và các chi tiết BR-052 đến BR-054 chưa được xác nhận đầy đủ.
  - FR-044 tham chiếu DEC-003 về quản lý tiền mặt theo khu vực/ca, nhưng còn bao gồm quy trình bàn giao/đối soát chi tiết ở BR-057 và BR-058 đang PROPOSED.
- Ảnh hưởng: Có nguy cơ triển khai các chi tiết chưa được doanh nghiệp chốt như yêu cầu bắt buộc.
- Xử lý: Đã chuyển FR-027, FR-041 và FR-044 từ CONFIRMED sang PENDING trong cả BA-08 và BA-09. Các nguyên tắc DEC-005, DEC-002 và DEC-003 vẫn được giữ nguyên.
- Trạng thái: FIXED — đã cập nhật hai tài liệu nguồn.

### AUD-013 — 11 BR chưa có liên kết FR cụ thể

- Mức độ: MEDIUM
- Vị trí: BA-09, ma trận FR Traceability.
- Bằng chứng: BR-008, BR-009, BR-062, BR-063, BR-065, BR-068, BR-069, BR-090, BR-095, BR-098 và BR-099 chưa được gắn vào một dòng FR cụ thể. Một số xuất hiện trong dòng NFR hoặc phần tổng hợp bao trùm, nhưng chưa đủ để truy ngược một chức năng cụ thể và tiêu chí chấp nhận.
- Ảnh hưởng: Khi thay đổi các quy tắc về dữ liệu cá nhân, lịch sử, công nợ, chứng từ thu chi, quyết toán, thanh toán nhà cung cấp, tranh chấp, định danh, thời gian, lưu trữ và version policy, khó xác định chính xác FR/TC cần rà soát.
- Đề xuất: Bổ sung liên kết vào FR phù hợp sau khi kiểm tra nội dung acceptance criteria; không tạo FR mới chỉ để lấp mã.
- Trạng thái: OPEN.

### AUD-014 — 9 APR chưa có liên kết FR cụ thể

- Mức độ: MEDIUM
- Vị trí: BA-07 và BA-09.
- Mã: APR-001, APR-004, APR-011, APR-013, APR-017, APR-024, APR-026, APR-027, APR-028.
- Bằng chứng: Các mã này tồn tại trong Approval Matrix và được bao phủ ở mức tổng quát bởi Approval Framework/Exception Management, nhưng chưa được gắn rõ với FR cụ thể.
- Ảnh hưởng: Khó xác định yêu cầu, điều kiện chấp nhận và test case nào chứng minh từng điểm phê duyệt hoạt động đúng.
- Đề xuất: Rà soát từng APR với FR hiện có; nếu một APR chỉ là cấu hình/kiểm soát dùng chung, ghi rõ quan hệ dùng chung thay vì ép gắn sai chức năng.
- Trạng thái: OPEN.

### AUD-015 — 13 SoD chưa được truy vết chi tiết tới FR và kiểm thử

- Mức độ: HIGH
- Vị trí: BA-07 và BA-09.
- Bằng chứng: BA-07 có 13 SoD; BA-09 chỉ nêu dải SOD-001 đến SOD-013 ở dòng tổng hợp. NFR-003 tham chiếu trực tiếp SOD-012, nhưng chưa có ma trận cho 12 SoD còn lại và chưa có test/verification tương ứng từng xung đột.
- Ảnh hưởng: Có thể bỏ sót kiểm soát phân tách nhiệm vụ khi triển khai RBAC, phê duyệt và quy trình đối soát.
- Đề xuất: Bổ sung cột/ma trận SoD Traceability: SOD → hoạt động RACI → APR/Role → FR/NFR → TC/NTC. Chỉ xác định kiểm soát bù sau khi cơ cấu nhân sự và việc kiêm nhiệm thực tế được doanh nghiệp xác nhận.
- Trạng thái: OPEN.

### AUD-016 — BR-012 dùng trạng thái hỗn hợp

- Mức độ: LOW
- Vị trí: BA-04 BR-012.
- Bằng chứng: Trường Mức đang ghi “CONFIRMED về nguyên tắc có policy; PENDING về cách áp dụng”, trong khi catalogue định nghĩa các trạng thái riêng.
- Ảnh hưởng: Công cụ tổng hợp trạng thái có thể hiểu sai hoặc không phân loại được.
- Đề xuất: Tách phần nguyên tắc đã xác nhận và phần cấu hình/chính sách áp dụng đang pending; không làm mất quyết định DEC-001.
- Trạng thái: OPEN.

## 6. Sửa đổi đã thực hiện

Đã cập nhật:

1. `docs/08-functional-and-non-functional-requirements.md`
   - FR-011: CONFIRMED → PROPOSED; bỏ DEC-011.
   - FR-016: CONFIRMED → PROPOSED; bỏ DEC-011.
   - FR-027: CONFIRMED → PENDING.
   - FR-041: CONFIRMED → PENDING.
   - FR-044: CONFIRMED → PENDING.

2. `docs/09-requirements-traceability-matrix.md`
   - Đồng bộ 5 trạng thái trên với BA-08.
   - Bỏ DEC-011 khỏi FR-011 và FR-016.

Việc điều chỉnh trạng thái không phủ nhận các quyết định đã chốt; chỉ ngăn các chi tiết chưa được xác nhận bị triển khai như policy bắt buộc.

## 7. Kết luận và điều kiện trước BA-10

- Bộ mã định danh và cấu trúc catalogue nhìn chung đầy đủ.
- Quy trình, ngoại lệ và chứng từ có độ bao phủ tốt.
- RACI và Approval Matrix có cấu trúc; RACI có đúng một A trên từng hoạt động.
- Traceability còn thiếu liên kết chi tiết cho 11 BR, 9 APR và toàn bộ 13 SoD.
- Trạng thái FR-011, FR-016, FR-027, FR-041 và FR-044 đã được điều chỉnh theo bằng chứng.
- BR-012 cần chuẩn hóa trạng thái một phần.
- Chưa có xác nhận thực địa, workshop, pilot, baseline NFR hoặc phê duyệt chính thức của doanh nghiệp.
- Chưa có source code ứng dụng; 87 test case vẫn NOT RUN.

**Kết luận: QA-BA-06 hoàn tất kiểm toán tài liệu ở mức cấu trúc và phát hiện; bộ tài liệu chưa đủ điều kiện baseline để bắt đầu BA-10.** Cần đóng hoặc được chủ thể có thẩm quyền chấp nhận các finding AUD-013 đến AUD-016, đồng thời giải quyết blocker AUD-010 đã được ghi nhận trong QA-BA-01/QA-BA-02.

## 8. Giới hạn xác minh

- Không thực hiện phỏng vấn doanh nghiệp hoặc xác minh quy trình AS-IS.
- Không có dữ liệu pilot để xác minh costing, năng suất hoặc luồng tiền/vật tư.
- Không chạy phần mềm, API, database, bảo mật, hiệu năng hoặc kiểm thử người dùng.
- Không tuyên bố TC/NTC đã chạy; không có số lượng người dùng hoặc số lần test thực tế.
- Không xác nhận tính hợp pháp của toàn bộ quy trình kế toán, nhân sự và dữ liệu; các nội dung cần chuyên gia vẫn phải được rà soát.

## 9. Lịch sử phiên bản

| Phiên bản | Ngày | Nội dung |
|---|---|---|
| 0.1 | 25/12/2026 | Kiểm toán truy vết BA-03 đến BA-09; kiểm tra mã, mapping, test plan, RACI/Approval/SoD; sửa tham chiếu DEC-011 và trạng thái 5 FR; ghi nhận AUD-013 đến AUD-016 |
