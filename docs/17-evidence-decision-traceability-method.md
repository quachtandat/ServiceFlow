# GOV-06 — Phương pháp tổng hợp bằng chứng, xác nhận quyết định và truy vết tác động

- Mã tài liệu: GOV-06
- Phiên bản: 0.1
- Ngày lập: 25/12/2026
- Trạng thái: Phương pháp quản trị đề xuất; chưa được doanh nghiệp phê duyệt
- Phạm vi: Từ dữ liệu khảo sát đến phát hiện, quyết định nghiệp vụ, cập nhật tài liệu BA và truy vết kiểm thử
- Phụ thuộc: GOV-01 đến GOV-05; BA-01 đến BA-09; Open Decisions Register; RSH-01
- Nguyên tắc: Không biến lời kể thành policy; không đóng quyết định khi thiếu thẩm quyền/bằng chứng; không suy diễn test đã chạy

## 1. Mục tiêu

GOV-06 quy định cách chuyển thông tin thu được từ phỏng vấn, quan sát, chứng từ và dữ liệu vận hành thành kết quả phân tích có thể kiểm tra lại. Tài liệu thiết lập chuỗi truy vết:

**Nguồn/bằng chứng → Quan sát hoặc phát hiện → Vấn đề/câu hỏi → Quyết định được xác nhận → Tài liệu nghiệp vụ bị ảnh hưởng → Yêu cầu FR/NFR → Test case dự kiến hoặc kết quả kiểm thử.**

Mục tiêu là bảo đảm mỗi quyết định có nguồn gốc, phạm vi, người có thẩm quyền, ngày hiệu lực, tác động và lịch sử thay đổi; đồng thời không nhầm lẫn giữa dữ liệu đã quan sát, ý kiến cá nhân, giả thuyết, đề xuất BA và quyết định chính thức.

GOV-06 không tự quyết định thay doanh nghiệp, không phê duyệt chính sách tài chính/nhân sự/kế toán/pháp lý, không tạo baseline kỹ thuật và không thay thế ý kiến của chuyên gia có thẩm quyền.

## 2. Hiện trạng tài liệu đầu vào đã đối chiếu

Các con số dưới đây là kết quả kiểm tra cấu trúc repository tại ngày lập, không phải kết quả khảo sát doanh nghiệp:

| Thành phần | Hiện trạng được kiểm tra | Ý nghĩa |
|---|---:|---|
| Open Decisions Register BA-01 đến BA-09 | 153 mã duy nhất | Các quyết định còn mở trong sổ |
| Nhóm OPEN tổng quát | 15 | Bối cảnh/phạm vi |
| OPEN-ROLE | 12 | Actor/Role |
| OPEN-BP | 19 | Quy trình |
| OPEN-BR | 23 | Quy tắc nghiệp vụ |
| OPEN-EXC | 21 | Ngoại lệ |
| OPEN-DOC | 23 | Chứng từ |
| OPEN-APR | 17 | Phê duyệt |
| OPEN-NFR | 13 | Yêu cầu phi chức năng |
| OPEN-TRACE | 10 | Truy vết |
| RSH-OPEN | 22 mã duy nhất | Câu hỏi nghiên cứu ngành/chi phí, theo dõi riêng, không cộng vào 153 |
| Functional test case dự kiến | TC-001 đến TC-062 | 62 mã, chưa chạy |
| Non-functional test case dự kiến | NTC-001 đến NTC-025 | 25 mã, chưa chạy |
| Workshop question ID | 80 mã WS-QID duy nhất trong GOV-02 | Bộ câu hỏi dẫn khảo sát; không phải số quyết định |

Không được cộng 22 RSH-OPEN vào tổng 153 quyết định BA. Không được gọi 87 test case là test đã thực hiện. Mọi số lượng phải được cập nhật lại khi tài liệu nguồn thay đổi.

## 3. Phân loại thông tin và mức độ bằng chứng

### 3.1. Loại thông tin

| Mã | Loại | Ý nghĩa | Cách sử dụng |
|---|---|---|---|
| OBS | Observation | Điều được quan sát trực tiếp tại thời điểm/phạm vi cụ thể | Mô tả điều đã thấy, không suy diễn nguyên nhân |
| INT | Interview statement | Điều người tham gia trình bày | Ghi người nói theo role, bối cảnh và thẩm quyền |
| DOC | Documentary evidence | Chứng từ, quy chế, hợp đồng, biểu mẫu, dữ liệu hệ thống | Ghi phiên bản, nguồn, ngày, phạm vi và quyền sử dụng |
| DAT | Operational data | Dữ liệu giao dịch, thời gian, vật tư, thu chi, chất lượng | Kiểm tra kỳ, đơn vị, tính đầy đủ và khả năng đối soát |
| CALC | Calculation | Kết quả tính từ dữ liệu đầu vào | Lưu công thức, đơn vị, nguồn input và phiên bản |
| HYP | Hypothesis | Giả thuyết giải thích một hiện tượng | Phải có kế hoạch kiểm chứng; không đưa vào policy |
| REC | Recommendation | Đề xuất của BA/nhóm dự án | Cần người có thẩm quyền xem xét |
| DEC | Approved decision | Quyết định đã được người có thẩm quyền xác nhận | Có thể làm nguồn cập nhật baseline trong phạm vi đã duyệt |

### 3.2. Phân loại chất lượng bằng chứng

| Mức | Tiêu chí | Giới hạn |
|---|---|---|
| E1 — Trực tiếp, có truy nguyên | Chứng từ gốc hoặc bản trích xuất được phép sử dụng, quan sát trực tiếp, có ID/thời điểm/phạm vi | Vẫn phải kiểm tra tính đầy đủ, phiên bản và tính xác thực |
| E2 — Đối chiếu được | Nhiều nguồn độc lập phù hợp nhau, có thể truy về nguồn gốc | Không mặc định nguồn độc lập nếu cùng lấy từ một hệ thống |
| E3 — Một nguồn có thể truy nguyên | Một chứng từ hoặc một người cung cấp có vai trò liên quan | Cần đánh dấu giới hạn, có thể yêu cầu xác minh thêm |
| E4 — Chỉ lời kể/ước lượng | Phỏng vấn, hồi tưởng hoặc ước lượng chưa có bằng chứng hỗ trợ | Chỉ dùng làm câu hỏi/giả thuyết |
| E5 — Chưa xác minh/mâu thuẫn | Thiếu nguồn, nguồn xung đột hoặc không rõ thẩm quyền | Không dùng làm căn cứ xác nhận policy |

Mức E1–E5 là thang phân loại bằng chứng đề xuất của dự án, không phải chuẩn pháp lý hoặc chuẩn kiểm toán. Không dùng điểm số tổng hợp để tự động quyết định một nội dung là đúng.

### 3.3. Quy tắc đánh giá nguồn

Mỗi Evidence ID cần có tối thiểu:
- Nguồn và loại nguồn.
- Thời điểm phát sinh và thời điểm thu thập.
- Phiên bản, kỳ dữ liệu và phạm vi áp dụng.
- Actor role cung cấp và actor role xác minh.
- Quyền truy cập/sử dụng và vị trí lưu an toàn.
- Đối tượng nghiệp vụ liên quan bằng mã giả danh.
- Trạng thái: chưa xem, đã xem, đã đối chiếu, bị giới hạn, bị thay thế.
- Lý do không thể thu thập hoặc không được phép sử dụng nếu có.

Không đưa dữ liệu khách hàng, nhân viên, lương, tài khoản ngân hàng, địa chỉ riêng, hợp đồng mật hoặc dữ liệu định danh lên repository công khai. Chỉ lưu ID giả danh và mô tả đã được phép chia sẻ.

## 4. Quy trình tổng hợp phát hiện

### 4.1. Trình tự

1. Thu nhận Evidence ID từ GOV-02/GOV-04/GOV-05.
2. Kiểm tra quyền sử dụng, phạm vi và chất lượng nguồn.
3. Chuẩn hóa thuật ngữ, đơn vị, thời gian và mã đối tượng.
4. Tách Observation, Interview, Documentary Evidence, Calculation, Hypothesis và Recommendation.
5. Đối chiếu tối thiểu với quy trình/BR/DOC/Role/Approval hiện có.
6. Ghi nhận điểm trùng khớp, mâu thuẫn, thiếu dữ liệu và ngoại lệ.
7. Tạo Finding ID; liên kết Evidence ID và OPEN ID/QID bị ảnh hưởng.
8. Đánh giá tác động, mức độ trọng yếu và nhu cầu chuyên gia.
9. Đưa câu hỏi vào workshop/Decision Log để người có thẩm quyền quyết định.
10. Chỉ cập nhật tài liệu BA sau khi quyết định đã qua cổng xác nhận.

### 4.2. Finding Register

| Trường | Nội dung |
|---|---|
| Finding ID | FIND-<mã duy nhất> |
| Tiêu đề | Mô tả ngắn, trung tính |
| Loại | OBS / INT / DOC / DAT / CALC / HYP / REC |
| Mô tả sự kiện | Điều đã thấy/được cung cấp, không thêm kết luận |
| Evidence IDs | Các nguồn hỗ trợ và nguồn phản biện |
| OPEN ID/QID | Câu hỏi/quyết định liên quan |
| Quy trình/đơn vị | BP, khu vực, loại dịch vụ, kỳ áp dụng |
| Mức bằng chứng | E1–E5 |
| Mâu thuẫn/giới hạn | Nguồn thiếu, khác biệt, sai lệch mẫu |
| Tác động tiềm tàng | BR/EXC/DOC/Role/Approval/FR/NFR |
| Chuyên môn cần tham vấn | Kế toán, HR, pháp lý, bảo mật, vận hành… |
| Trạng thái | DRAFT / NEEDS_VALIDATION / READY_FOR_DECISION / ACCEPTED / REJECTED / SUPERSEDED |
| Người rà soát role | Do doanh nghiệp chỉ định |
| Ngày rà soát | Ngày thực tế |
| Hành động tiếp theo | Bổ sung nguồn, workshop, chuyên gia hoặc cập nhật tài liệu |

Không dùng trạng thái ACCEPTED cho một quyết định nghiệp vụ chính thức; trạng thái này chỉ thể hiện phát hiện đã được nhóm phân tích rà soát. Quyết định vẫn phải đi qua Decision Register.

## 5. Xử lý mâu thuẫn và dữ liệu thiếu

### 5.1. Quy tắc ưu tiên kiểm tra

Không có thứ tự ưu tiên tuyệt đối áp dụng cho mọi trường hợp. Khi nguồn mâu thuẫn, đánh giá theo:
- Nguồn có đúng đối tượng, kỳ, phiên bản và phạm vi không?
- Ai tạo/lưu/duyệt nguồn và có thẩm quyền không?
- Đây là chứng từ gốc, bản sao, bản trích xuất hay bản nhập lại?
- Nguồn phản ánh chính sách chính thức hay cách làm thực tế?
- Có thay đổi chính sách theo thời gian hoặc khác biệt theo đơn vị không?
- Có thể đối chiếu với nguồn độc lập khác không?
- Có dấu hiệu dữ liệu thiếu, nhập trễ, điều chỉnh hoặc lỗi đồng bộ không?

Không mặc định hệ thống điện tử luôn đúng hơn chứng từ ký, hoặc lời quản lý luôn đúng hơn người trực tiếp làm. Phải xác định câu hỏi cần trả lời: “quy định là gì”, “thực tế đang làm gì”, hay “giao dịch đã xảy ra thế nào”.

### 5.2. Discrepancy workflow

| Bước | Hành động | Đầu ra |
|---|---|---|
| 1 | Ghi nguyên trạng hai/multiple nguồn | Discrepancy ID |
| 2 | Ghi phạm vi và thời điểm khác biệt | Scope/time |
| 3 | Xác định loại mâu thuẫn: chính sách, quy trình, số liệu, thời gian, quyền hạn, phiên bản | Discrepancy category |
| 4 | Xác định dữ liệu nào có thể kiểm tra thêm | Verification plan |
| 5 | Chỉ định role có chuyên môn/thẩm quyền do doanh nghiệp quyết định | Review owner |
| 6 | Ghi kết quả và bằng chứng mới | Resolution evidence |
| 7 | Nếu chưa thể kết luận, giữ OPEN/IN_REVIEW và ghi ảnh hưởng | Unresolved issue |
| 8 | Nếu cần, mở hoặc cập nhật Decision ID | Decision Log |

Không sửa hoặc ghi đè nguồn gốc để làm mất dấu vết mâu thuẫn. Correction Log phải giữ giá trị trước/sau, lý do, người thực hiện, người duyệt và Evidence ID.

### 5.3. Dữ liệu thiếu

Dùng trạng thái:
- NOT_COLLECTED: chưa thu thập.
- NOT_AVAILABLE: nguồn không có dữ liệu.
- NOT_PERMITTED: không được phép truy cập/sử dụng.
- NOT_APPLICABLE: không áp dụng, có lý do.
- PENDING_VALIDATION: đã có nhưng chưa xác minh.
- CONFLICTED: có nguồn mâu thuẫn.
- VERIFIED: đã kiểm tra trong phạm vi đã nêu.

Không thay giá trị thiếu bằng 0, giá trị trung bình hoặc ước lượng nếu chưa có phương pháp được duyệt. Khi tính chỉ số, công bố mẫu số, tỷ lệ thiếu, loại bản ghi bị loại và ảnh hưởng.

## 6. Quy trình xác nhận quyết định nghiệp vụ

### 6.1. Chuỗi quyết định

| Cổng | Điều kiện | Trạng thái/đầu ra |
|---|---|---|
| D0 — Logged | Có mã OPEN hoặc câu hỏi cần quyết định | OPEN |
| D1 — Assigned | Doanh nghiệp chỉ định role/đơn vị chịu trách nhiệm | ASSIGNED |
| D2 — Investigating | Đã có kế hoạch khảo sát/ý kiến chuyên môn | IN_REVIEW |
| D3 — Evidence ready | Có AS-IS, phương án, bằng chứng, tác động và điểm chưa rõ | Hồ sơ sẵn sàng trình quyết định; chưa phải quyết định |
| D4 — Authority decision | Người có thẩm quyền quyết định, ghi nội dung/phạm vi/ngày hiệu lực | DECIDED, DEFERRED hoặc REJECTED |
| D5 — Baseline updated | Cập nhật tài liệu BA, Open Decisions Register, BA-09 và lịch sử | Đã cập nhật baseline có kiểm soát |
| D6 — Impact verified | Kiểm tra các liên kết và test case dự kiến/thực tế bị ảnh hưởng | Impact review hoàn tất |

Không được bỏ qua D4. Nhóm BA không tự chuyển một mục sang DECIDED chỉ vì đã phỏng vấn hoặc có nhiều bằng chứng.

### 6.2. Điều kiện tối thiểu để chuyển DECIDED

- Câu hỏi được diễn đạt đủ cụ thể, không gộp nhiều quyết định.
- Nội dung quyết định rõ ràng, không chỉ ghi “đồng ý” hoặc “theo thực tế”.
- Có phạm vi áp dụng: toàn doanh nghiệp, đơn vị, khu vực, dịch vụ, hợp đồng hoặc thời gian.
- Có người xác nhận, chức danh/role và căn cứ thẩm quyền.
- Có ngày xác nhận và ngày hiệu lực nếu khác nhau.
- Có biên bản, quy chế, chứng từ hoặc bằng chứng hỗ trợ; ghi rõ nguồn nào là bằng chứng chính thức.
- Đã đánh giá tác động đến quy trình, BR, EXC, DOC, Role, Approval, FR, NFR và dữ liệu.
- Các ý kiến kế toán/HR/pháp lý/bảo mật cần thiết đã được rà soát hoặc ghi rõ giới hạn và phạm vi không được đưa vào baseline.
- Có hành động cập nhật tài liệu và người chịu trách nhiệm được chỉ định.

### 6.3. Quyết định hoãn/từ chối/thay thế

- DEFERRED: phải ghi lý do, tác động, phạm vi chưa triển khai, người chấp thuận và điều kiện xem xét lại. Không xem là đã giải quyết.
- REJECTED: ghi phương án bị từ chối, người có thẩm quyền, lý do và tác động; không xóa câu hỏi gốc.
- SUPERSEDED: liên kết mã thay thế, ngày hiệu lực và nội dung cũ; giữ lịch sử.
- ASSIGNED/IN_REVIEW: không được tính là đã đóng.
- Không tự đặt deadline hoặc người duyệt nếu doanh nghiệp chưa chỉ định.

## 7. Chuẩn hóa trạng thái giữa các tài liệu

Đối chiếu hiện trạng:
- Open Decisions Register dùng OPEN, ASSIGNED, IN_REVIEW, DECIDED, DEFERRED, REJECTED, SUPERSEDED.
- GOV-01 mẫu quyết định đang dùng OPEN / IN REVIEW / CONFIRMED / DEFERRED / REJECTED.
- Đây là khác biệt thuật ngữ cần xử lý để tránh báo cáo trạng thái không nhất quán.

Quy ước thống nhất đề xuất cho repository:
- Dùng bộ trạng thái chuẩn của Open Decisions Register: OPEN, ASSIGNED, IN_REVIEW, DECIDED, DEFERRED, REJECTED, SUPERSEDED.
- DECIDED là trạng thái của mục quyết định đã được người có thẩm quyền xác nhận; không dùng CONFIRMED làm trạng thái song song.
- “CONFIRMED” chỉ được dùng như mô tả mức xác nhận của một quy tắc/yêu cầu trong tài liệu BA, hoặc một cờ chất lượng riêng nếu có định nghĩa rõ; không thay thế trạng thái quản lý OPEN.
- ACCEPTED trong Finding Register chỉ là nhóm phân tích chấp nhận phát hiện; không đồng nghĩa DECIDED.
- Chuyển trạng thái phải có lịch sử, người thực hiện, thời điểm, lý do và Evidence ID.

Đây là đề xuất chuẩn hóa tài liệu dự án, chưa phải quyết định chính sách của doanh nghiệp. Trước khi ban hành chính thức, người quản trị BA/đại diện doanh nghiệp cần duyệt quy ước.

## 8. Ma trận truy vết tác động

Mỗi quyết định phải được đánh giá theo chuỗi sau:

| Tầng | Câu hỏi | Mã liên kết |
|---|---|---|
| Nguồn | Bằng chứng nào hỗ trợ/phản biện? | EVD-ID |
| Phát hiện | Điều gì đã quan sát/xác minh? | FIND-ID |
| Câu hỏi | Câu hỏi hoặc quyết định gốc nào? | OPEN-ID / RSH-OPEN-ID |
| Workshop | Phiên và câu hỏi dẫn nào? | WS-ID / QID |
| Quy trình | Bước vận hành nào bị ảnh hưởng? | BP-ID |
| Quy tắc/ngoại lệ | Quy tắc hoặc tình huống nào thay đổi? | BR-ID / EXC-ID |
| Hồ sơ | Chứng từ nào tạo/đọc/duyệt? | DOC-ID |
| Trách nhiệm | Actor/Role/Approval nào thay đổi? | ACT-ID / ROLE-ID / APR-ID / SOD-ID |
| Yêu cầu | Chức năng/phi chức năng nào bị ảnh hưởng? | FR-ID / NFR-ID |
| Kiểm thử | Test case dự kiến nào cần thêm/sửa/chạy lại? | TC-ID / NTC-ID |
| Baseline | File nào được cập nhật và phiên bản nào? | Path / commit / version |

### 8.1. Impact Assessment

| Trường | Nội dung |
|---|---|
| Impact ID | IMP-<mã duy nhất> |
| Decision ID | OPEN ID gốc |
| Change summary | Tóm tắt nội dung quyết định |
| Evidence/Findings | EVD/FIND liên quan |
| Process impact | BP và bước bị ảnh hưởng |
| Rule/Exception impact | BR/EXC |
| Document impact | DOC |
| Responsibility impact | ACT/ROLE/APR/SOD |
| Requirement impact | FR/NFR |
| Test impact | TC/NTC cần tạo/sửa/chạy lại |
| Data/report impact | Trường dữ liệu, công thức, chỉ số, báo cáo |
| Security/legal impact | Phân loại dữ liệu, quyền, lưu trữ, rà soát chuyên môn |
| Decision scope | Phạm vi áp dụng |
| Reviewer/authority | Role do doanh nghiệp chỉ định |
| Status | DRAFT / REVIEWED / APPROVED_FOR_BASELINE |

Không tự tạo mã FR/NFR hoặc TC chỉ để lấp ma trận. Nếu chưa có liên kết, ghi GAP-TO-ANALYZE và nêu lý do.

## 9. Quy tắc cập nhật BA-08 và BA-09

Khi quyết định ảnh hưởng yêu cầu:

1. Xác định FR/NFR hiện tại có còn đúng không.
2. Xác định thay đổi là thêm, sửa, loại bỏ, chia nhỏ hay hợp nhất yêu cầu.
3. Không tái sử dụng mã cũ cho nội dung khác; giữ lịch sử và tạo mã mới theo quy ước quản trị khi cần.
4. Cập nhật nguồn nghiệp vụ và điều kiện chấp nhận của FR/NFR.
5. Cập nhật liên kết BR/EXC/DOC/Role/Approval.
6. Cập nhật BA-09: nguồn, quy trình, quy tắc, chứng từ, role, test dự kiến và trạng thái.
7. Đánh giá test case có cần thêm, sửa, bỏ hoặc chạy hồi quy.
8. Giữ trạng thái NOT RUN cho test chưa thực hiện.
9. Chỉ ghi PASS/FAIL/BLOCKED khi có kết quả chạy thực tế, môi trường, phiên bản, dữ liệu và bằng chứng.
10. Nếu không có ứng dụng để test, ghi “test dự kiến/chưa chạy”, không chuyển trạng thái vì tài liệu đã được duyệt.

### 9.1. Phân biệt trạng thái tài liệu và kiểm thử

| Trạng thái yêu cầu/quy tắc | Trạng thái test | Diễn giải |
|---|---|---|
| PROPOSED | NOT RUN | Đề xuất, chưa kiểm thử |
| PENDING | NOT RUN | Chờ xác nhận, chưa kiểm thử |
| CONFIRMED | NOT RUN | Nội dung đã được xác nhận theo thẩm quyền; phần mềm chưa kiểm thử |
| LEGAL-REVIEW | NOT RUN | Cần rà soát chuyên môn/pháp lý; chưa kiểm thử |
| Baseline approved | NOT RUN | Tài liệu được duyệt không có nghĩa ứng dụng đã đạt |
| Bất kỳ trạng thái nào | PASS/FAIL/BLOCKED | Chỉ sau khi có lần chạy test thực tế và bằng chứng |

## 10. Mẫu Decision Evidence Pack

Mỗi mục trình duyệt quyết định cần một gói hồ sơ:

| Thành phần | Bắt buộc | Nội dung |
|---|---|---|
| Decision ID | Có | Giữ mã OPEN gốc |
| Decision question | Có | Một câu hỏi rõ |
| Business context | Có | Lý do và quy trình liên quan |
| AS-IS | Có | Quy trình thực tế, nguồn và giới hạn |
| Options | Có | Các phương án và đánh đổi |
| Recommendation | Có nếu có | Đề xuất BA, không giả làm quyết định |
| Evidence index | Có | EVD-ID, loại, chất lượng, vị trí lưu |
| Conflicts/gaps | Có | Mâu thuẫn và dữ liệu thiếu |
| Impact assessment | Có | BP/BR/EXC/DOC/Role/APR/FR/NFR/TC |
| Specialist review | Khi cần | Ý kiến chuyên môn và phạm vi |
| Decision statement | Có khi quyết định | Nội dung chấp thuận/hoãn/từ chối |
| Authority | Có khi quyết định | Người/role và căn cứ thẩm quyền |
| Effective scope/date | Có khi quyết định | Phạm vi và ngày hiệu lực |
| Approval evidence | Có khi quyết định | Biên bản/chữ ký/quy chế được phép lưu |
| Update log | Có | File, version, commit và người cập nhật |

### 10.1. Mẫu câu ghi quyết định

“[Role có thẩm quyền] xác nhận [nội dung quyết định] áp dụng cho [phạm vi], kể từ [ngày hiệu lực]. Căn cứ [Evidence ID/biên bản/quy chế]. Các trường hợp không thuộc phạm vi: [nêu rõ]. Người/đơn vị chịu trách nhiệm triển khai: [do doanh nghiệp chỉ định].”

Không sử dụng mẫu này nếu chưa xác định được thẩm quyền hoặc chưa có xác nhận thực tế.

## 11. Cổng kiểm soát trước BA-10

BA-10 chỉ được đề xuất khi:
- Các quy trình cốt lõi và đối tượng nghiệp vụ đã được doanh nghiệp xác nhận.
- Các quyết định ảnh hưởng toàn vẹn giao dịch, tiền, kho, nhân sự, quyền hạn và dữ liệu đã có trạng thái rõ.
- Mục còn mở được phân loại blocker hoặc deferred có phê duyệt; không có blocker trọng yếu bị bỏ qua.
- Quy tắc và chứng từ có thể truy nguyên đến quy trình và vai trò.
- Yêu cầu FR/NFR có nguồn và điều kiện chấp nhận phù hợp.
- Các khoảng trống test được ghi nhận; không giả định test đã chạy.
- Ý kiến pháp lý/kế toán/HR/bảo mật đã được xử lý hoặc giới hạn rõ phạm vi thiết kế.
- Có biên bản xác nhận baseline nghiệp vụ và người phê duyệt.

Không yêu cầu đóng mọi OPEN bằng mọi giá. Một mục chỉ được hoãn nếu có lý do, phạm vi ảnh hưởng, rủi ro, người chấp thuận và thời điểm/điều kiện xem xét lại. Các quyết định ảnh hưởng đến tiền, kho, phân quyền, dữ liệu cá nhân và nghĩa vụ pháp lý không được tự động xếp vào nhóm có thể hoãn.

## 12. Chỉ số theo dõi quản trị quyết định

Các chỉ số dưới đây là công thức theo dõi, chưa đặt mục tiêu:

| Chỉ số | Công thức/định nghĩa | Cảnh báo diễn giải |
|---|---|---|
| Decision coverage | Số OPEN có Finding/Evidence hợp lệ ÷ tổng OPEN trong phạm vi | Không có nghĩa quyết định đã đóng |
| Decision closure rate | Số DECIDED/REJECTED/SUPERSEDED ÷ tổng OPEN trong phạm vi | DEFERRED báo riêng, không gộp đóng nếu chưa được quy định |
| Evidence completeness | Số Decision Pack đủ trường bắt buộc ÷ số Pack đã trình | Đủ trường không chứng minh nguồn đúng |
| Conflict rate | Số Finding có mâu thuẫn chưa giải quyết ÷ tổng Finding | Phải đọc cùng mức độ trọng yếu |
| Traceability coverage | Số quyết định có Impact Assessment đủ tầng ÷ số quyết định đã quyết | Không tự tạo link không có căn cứ |
| Requirement impact closure | Số FR/NFR bị ảnh hưởng đã cập nhật BA-09 ÷ tổng FR/NFR bị ảnh hưởng | Không đồng nghĩa test pass |
| Test readiness | Số test case có điều kiện/dữ liệu/môi trường rõ ÷ tổng test case cần kiểm chứng | Không phải tỷ lệ test đã chạy |
| Baseline integrity | Số thay đổi có lịch sử, người duyệt, nguồn và phiên bản ÷ tổng thay đổi | Dựa trên audit trail thực tế |

Luôn báo cáo cả tử số, mẫu số, phạm vi và thời điểm chốt. Không đặt ngưỡng đạt/chưa đạt khi chưa được phê duyệt.

## 13. Checklist kết thúc một Decision Workshop

- [ ] Danh sách OPEN/QID trong phạm vi đã được rà soát.
- [ ] Mỗi ý kiến được gắn role phát biểu và mức thẩm quyền.
- [ ] Evidence ID được ghi nhận và quyền sử dụng được xác minh.
- [ ] AS-IS được tách khỏi TO-BE.
- [ ] Mâu thuẫn và dữ liệu thiếu có Discrepancy ID.
- [ ] Finding ID có loại và mức bằng chứng.
- [ ] Các phương án và đánh đổi được ghi nhận.
- [ ] Người có thẩm quyền đã quyết định hoặc ghi rõ chưa quyết định.
- [ ] DEFERRED có lý do và người chấp thuận.
- [ ] Impact Assessment đã xác định BP/BR/EXC/DOC/Role/APR/FR/NFR/TC.
- [ ] Cần rà soát chuyên môn đã được chuyển đúng đầu mối.
- [ ] Open Decisions Register và Decision Log được cập nhật lịch sử.
- [ ] BA-09 và SYSTEM_MAP được cập nhật khi có thay đổi tài liệu.
- [ ] Không có test chưa chạy bị ghi thành PASS.

## 14. Giới hạn và trạng thái triển khai

- GOV-06 là phương pháp đề xuất, chưa được doanh nghiệp phê duyệt.
- Chưa có workshop/decision pack thực tế được cung cấp để đánh giá hiệu quả.
- Chưa có bằng chứng doanh nghiệp chỉ định người có thẩm quyền cho từng nhóm quyết định.
- 153 OPEN và 22 RSH-OPEN là số lượng cấu trúc trong repository tại ngày lập, không phản ánh tiến độ khảo sát.
- 62 TC và 25 NTC là test case dự kiến; chưa chạy.
- Chưa có dữ liệu pilot để đo Decision Coverage, Evidence Completeness hoặc Traceability Coverage.
- Chuẩn hóa trạng thái trong GOV-06 là đề xuất; cần phê duyệt và cập nhật GOV-01 trước khi áp dụng thống nhất.

## 15. Tài liệu liên quan

- [GOV-01 — Kế hoạch xác nhận nghiệp vụ và Decision Workshop](decision-workshop-plan.md)
- [GOV-02 — Bộ công cụ khảo sát AS-IS/TO-BE](11-as-is-to-be-discovery-kit.md)
- [GOV-03 — Kế hoạch khảo sát thực địa và Pilot Validation](12-field-pilot-validation-plan.md)
- [GOV-04 — Bộ biểu mẫu ghi nhận dữ liệu vận hành và tài chính](14-operational-and-financial-data-capture-forms.md)
- [GOV-05 — Quy trình thực hiện khảo sát và ghi nhận hiện trường](16-field-discovery-execution-runbook.md)
- [Open Decisions Register](open-decisions-register.md)
- [BA-08 — Functional và Non-functional Requirements](08-functional-and-non-functional-requirements.md)
- [BA-09 — Requirements Traceability Matrix](09-requirements-traceability-matrix.md)

## 16. Lịch sử phiên bản

| Phiên bản | Ngày | Nội dung |
|---|---|---|
| 0.1 | 25/12/2026 | Tạo phương pháp tổng hợp bằng chứng, xác nhận quyết định và truy vết tác động |
