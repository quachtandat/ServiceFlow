# GOV-05 — Quy trình thực hiện khảo sát và ghi nhận hiện trường

- Mã tài liệu: GOV-05
- Phiên bản: 0.1
- Ngày lập: 25/12/2026
- Trạng thái: Runbook đề xuất; chưa có đợt khảo sát/pilot thực tế
- Phạm vi: Chuẩn bị, quan sát quy trình, ghi nhận giao dịch, đối soát hằng ngày, xử lý sai lệch và đóng đợt khảo sát
- Phụ thuộc: GOV-01 đến GOV-04, BA-02 đến BA-09, QA-BA-01 đến QA-BA-03
- Nguyên tắc: Không tự thay đổi quy trình doanh nghiệp; không tạo giao dịch giả; không thu thập dữ liệu ngoài phạm vi được duyệt

## 1. Mục tiêu

GOV-05 chuyển các kế hoạch và biểu mẫu GOV-01 đến GOV-04 thành một trình tự thực hiện nhất quán để người khảo sát biết phải chuẩn bị gì, quan sát ai, ghi nhận bằng chứng nào, đối soát ra sao và khi nào phải dừng để xin xác nhận.

GOV-05 không phải lịch triển khai. Ngày khảo sát, thời lượng, số người, số WO, khu vực và người phụ trách phải do doanh nghiệp chỉ định và phê duyệt.

## 2. Bộ tài liệu phải dùng cùng nhau

| Tài liệu | Vai trò khi khảo sát |
|---|---|
| GOV-01 | Xác định workshop, vai trò tham gia và cổng xác nhận |
| GOV-02 | Câu hỏi phỏng vấn, AS-IS, TO-BE, Decision Log, Evidence Register |
| GOV-03 | Thiết kế pilot, đơn vị phân tích, cách đo, KPI và cổng G0–G5 |
| GOV-04 | Biểu mẫu ghi nhận WO, thời gian, vật tư, thu chi, costing và sai lệch |
| GOV-05 | Trình tự chuẩn bị, quan sát, đối soát, escalations và đóng đợt |
| BA-01–BA-09 | Danh mục nghiệp vụ hiện có để đối chiếu, không mặc nhiên là quy trình đã được doanh nghiệp xác nhận |
| Open Decisions Register | Theo dõi câu hỏi và quyết định chưa đóng |
| RSH-01 | Bối cảnh thị trường/benchmark; không thay thế bằng chứng nội bộ |

## 3. Điều kiện G0 — trước khi tiếp cận hiện trường

Không bắt đầu thu thập dữ liệu vận hành cho đến khi có các thông tin sau:

| Điều kiện | Bằng chứng/đầu ra | Trạng thái ban đầu |
|---|---|---|
| Phạm vi khảo sát được duyệt | Pilot Charter/Discovery Scope | Chưa xác nhận |
| Đơn vị, dịch vụ, địa bàn và kỳ khảo sát | Phạm vi có version | Chưa xác nhận |
| Vai trò người bảo trợ, điều phối, cấp dữ liệu, xác nhận | Danh sách role được doanh nghiệp chỉ định | Chưa xác nhận |
| Quyền truy cập dữ liệu | Chấp thuận/phân quyền | Chưa xác nhận |
| Quy tắc giả danh và lưu trữ | Data handling plan | Chưa xác nhận |
| Biểu mẫu được phép sử dụng | GOV-04 phiên bản được duyệt | Chưa xác nhận |
| Phương pháp thời gian và costing | Xác nhận HR/kế toán/vận hành | Chưa xác nhận |
| Tiêu chí dừng và xử lý sự cố | Quyết định của người có thẩm quyền | Chưa xác nhận |
| Thông báo cho người tham gia | Nội dung, mục đích, phạm vi và đầu mối | Chưa xác nhận |

Nếu một điều kiện bắt buộc chưa được duyệt, ghi blocker và không tự ý tiếp tục truy cập dữ liệu.

## 4. Chuẩn bị trước mỗi phiên/ca khảo sát

### 4.1. Checklist điều phối

- [ ] Xác định mục tiêu phiên: quy trình, quyết định OPEN hoặc câu hỏi pilot cần kiểm chứng.
- [ ] Xác định phạm vi và cohort, không mở rộng ngoài phê duyệt.
- [ ] Xác định người tham gia theo vai trò, không tự gán cá nhân.
- [ ] Chuẩn bị câu hỏi GOV-02 tương ứng và mã OPEN liên quan.
- [ ] Chuẩn bị GOV-04 phiên bản được duyệt.
- [ ] Kiểm tra quyền truy cập nguồn và nơi lưu.
- [ ] Tạo Pilot ID/session ID và mã giả danh cần thiết.
- [ ] Thông báo mục đích quan sát, cách ghi nhận và quyền từ chối theo quy định doanh nghiệp.
- [ ] Chuẩn bị phương án ghi nhận khi không được chụp ảnh/ghi âm.
- [ ] Xác nhận tiêu chí dừng khi có rủi ro an toàn, dữ liệu hoặc giao dịch.

### 4.2. Phiếu mở phiên

| Trường | Giá trị |
|---|---|
| Session ID | Chưa điền |
| Pilot/Discovery ID | Chưa điền |
| Ngày/giờ | Chưa điền |
| Địa điểm/đơn vị | Chưa điền |
| Mục tiêu | Chưa điền |
| Quy trình BP | Chưa điền |
| Workshop WS | Chưa điền |
| OPEN ID/QID | Chưa điền |
| Vai trò tham gia | Chưa điền |
| Người điều phối role | Chưa điền |
| Người ghi nhận role | Chưa điền |
| Quyền dữ liệu đã xác minh | Chưa điền |
| Biểu mẫu/version | Chưa điền |
| Phạm vi được duyệt | Chưa điền |
| Điều kiện dừng | Chưa điền |

## 5. Quan sát quy trình AS-IS

### 5.1. Quy tắc quan sát

1. Yêu cầu người thực hiện mô tả một trường hợp thật, gần đây và thuộc phạm vi.
2. Quan sát trình tự công việc, điểm bàn giao, hệ thống, giấy tờ, bảng tính và trao đổi cần thiết.
3. Ghi nhận hành động thực tế, không chỉ quy trình được mô tả là chuẩn.
4. Hỏi về ngoại lệ và cách xử lý; không yêu cầu nhân viên tạo lỗi hoặc giao dịch giả.
5. Ghi thời điểm quan sát và vai trò người tham gia; không ghi thông tin cá nhân không cần thiết.
6. Phân biệt người nói, người thực hiện, người kiểm tra và người có quyền quyết định.
7. Ghi rõ bước nào không được quan sát trực tiếp mà chỉ nghe mô tả.
8. Không can thiệp vào giao dịch hoặc quyết định dịch vụ của doanh nghiệp.

### 5.2. Observation Log

| Observation ID | Session ID | BP/Step | Thời điểm | Actor role | Hành động quan sát | Hệ thống/chứng từ | Input | Output | Điểm bàn giao/kiểm soát | Evidence ID | Trực tiếp hay phỏng vấn |
|---|---|---|---|---|---|---|---|---|---|---|---|
| OBS-P001 | Chưa điền | Chưa điền | | | | | | | | | |

### 5.3. Process Walk-through

| Bước | Ai thực hiện? | Điều kiện bắt đầu | Thao tác thực tế | Công cụ/chứng từ | Ai kiểm tra/duyệt? | Trạng thái sau bước | Ngoại lệ | Evidence ID |
|---|---|---|---|---|---|---|---|---|
| 1 | Chưa điền | | | | | | | |

### 5.4. Ghi nhận chênh lệch giữa quy trình nói và làm

| Gap ID | Quy trình được mô tả | Quy trình quan sát | Khác biệt | Lý do được giải thích | Bằng chứng | Rủi ro/tác động | Cần xác nhận bởi role |
|---|---|---|---|---|---|---|---|
| GAP-P001 | Chưa điền | | | | | | |

Không tự kết luận người thực hiện vi phạm quy trình. Có thể quy trình trên giấy đã lỗi thời, quy định chưa phổ biến, hệ thống không hỗ trợ hoặc có ngoại lệ được chấp thuận.

## 6. Thực hiện quan sát Work Order

Với từng WO thuộc mẫu đã được duyệt:

1. Xác nhận WO nằm trong cohort/phạm vi được phép.
2. Tạo mã giả danh cho WO, khách, địa điểm, thiết bị và nhân viên.
3. Ghi nhận trạng thái, phạm vi ban đầu, version báo giá và thời điểm chấp thuận.
4. Theo dõi phân công, thay đổi lịch và lý do.
5. Ghi sự kiện thời gian theo từng nhân viên và activity code.
6. Ghi vật tư theo vòng đời yêu cầu, duyệt, xuất, nhận, dùng, hoàn và hỏng.
7. Ghi phát sinh và bằng chứng chấp thuận trước khi thực hiện nếu có.
8. Ghi kiểm thử, nghiệm thu, bàn giao và khoản phải thu.
9. Theo dõi từng lần thu, bàn giao tiền, đối soát ngân hàng hoặc công nợ nếu thuộc phạm vi.
10. Ghi bảo hành/làm lại/khiếu nại nếu xảy ra trong thời gian theo dõi.
11. Kiểm tra các Evidence ID đã gắn; đánh dấu dữ liệu thiếu.
12. Không can thiệp hoặc làm chậm công việc thực tế chỉ để hoàn thành biểu mẫu.

### 6.1. WO Observation Checklist

- [ ] WO thuộc phạm vi đã duyệt.
- [ ] Mã giả danh không trùng.
- [ ] Có nguồn xác nhận tiếp nhận và phạm vi.
- [ ] Có version báo giá/điều khoản phù hợp nếu áp dụng.
- [ ] Có lịch và phân công.
- [ ] Có nhật ký hoạt động theo nhân viên.
- [ ] Có dữ liệu vật tư theo vòng đời.
- [ ] Có ghi nhận phát sinh/phê duyệt nếu có.
- [ ] Có kết quả nghiệm thu hoặc trạng thái chưa nghiệm thu.
- [ ] Có khoản phải thu và từng lần thu nếu phát sinh.
- [ ] Có đối soát tiền/vật tư nếu thuộc phạm vi.
- [ ] Có hậu mãi/làm lại nếu phát sinh.
- [ ] Có Evidence ID hoặc lý do thiếu ở các trường trọng yếu.

## 7. Đối soát cuối ngày/phiên

### 7.1. Checklist dữ liệu

- [ ] Các bản ghi có Pilot ID, Session ID và mã đối tượng.
- [ ] Không trùng mã giao dịch.
- [ ] Timestamp và múi giờ nhất quán.
- [ ] Sự kiện chồng lấn được ghi chú.
- [ ] Đơn vị tính vật tư thống nhất.
- [ ] Tổng tiền theo bảng kê đối chiếu với chứng từ nguồn.
- [ ] Khoản chuyển khoản chưa xác nhận vẫn ở trạng thái chờ.
- [ ] Tiền mặt đã bàn giao tách khỏi tiền thủ quỹ xác nhận nhận.
- [ ] Thu trước được tách khỏi doanh thu kế toán.
- [ ] Khoản hoàn tiền liên kết giao dịch gốc.
- [ ] Dữ liệu thiếu/mâu thuẫn có mã theo dõi.
- [ ] Bản ghi chỉnh sửa có Correction ID.
- [ ] Không có dữ liệu nhạy cảm ngoài phạm vi lưu trữ được duyệt.

### 7.2. Daily Reconciliation Summary

| Ngày/Session | WO trong mẫu | WO có đủ hồ sơ | WO thiếu dữ liệu | Giao dịch thu | Tiền mặt đã bàn giao | Chuyển khoản đã khớp | Vật tư có chênh lệch | Discrepancy mở | Người rà soát role |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| Chưa điền | | | | | | | | | |

Không tự điền tổng khi chưa có nguồn. Nếu chưa thể đối soát, ghi trạng thái NOT_RECONCILED và lý do.

## 8. Xử lý ngoại lệ và điều kiện dừng

Dừng phần thu thập liên quan và báo đầu mối được chỉ định nếu xảy ra:

- Không có quyền truy cập hoặc xuất dữ liệu.
- Phát hiện dữ liệu cá nhân vượt phạm vi hoặc nguy cơ lộ lọt.
- Có yêu cầu thay đổi chứng từ gốc hoặc tạo giao dịch giả.
- Quan sát có thể gây mất an toàn cho khách hàng/nhân viên.
- Có tranh chấp tiền, tài sản hoặc vật tư cần quy trình xử lý chính thức.
- Có dấu hiệu gian lận/nghiêm trọng; không tự điều tra vượt thẩm quyền.
- Có mâu thuẫn dữ liệu trọng yếu chưa thể xác minh.
- Phạm vi thực tế khác phê duyệt và việc tiếp tục sẽ vượt phạm vi.
- Người tham gia phản đối hoặc rút lại quyền tham gia theo quy định áp dụng.

### 8.1. Escalation Log

| Escalation ID | Thời điểm | Vấn đề | Phạm vi bị ảnh hưởng | Hành động dừng/giảm phạm vi | Người nhận role | Quyết định/hướng dẫn | Evidence ID | Trạng thái |
|---|---|---|---|---|---|---|---|---|
| ESC-P001 | | | | | | | | OPEN |

Không tự kết luận hành vi vi phạm pháp luật hoặc trách nhiệm cá nhân. Chuyển đến đúng đầu mối chuyên môn/được doanh nghiệp chỉ định.

## 9. Phỏng vấn xác minh sau quan sát

Sau khi quan sát một quy trình, dùng câu hỏi ngắn để xác minh:

- Vì sao bước này được thực hiện theo cách đang thấy?
- Đây là quy định chính thức hay cách làm theo kinh nghiệm?
- Có trường hợp nào làm khác không? Cho ví dụ gần nhất.
- Chứng từ/hệ thống nào là nguồn chính thức?
- Ai có quyền phê duyệt hoặc ngoại lệ?
- Khi dữ liệu sai, ai được phép sửa và lưu dấu vết thế nào?
- Có bước nào đang làm thủ công hoặc ghi trùng?
- Có rủi ro nào người thực hiện muốn nêu nhưng quy trình chưa phản ánh?
- Nội dung nào người được hỏi không có thẩm quyền xác nhận?

Ghi câu trả lời trong GOV-02 Decision Log hoặc Interview Note; không lưu bản ghi âm nếu chưa có sự cho phép cần thiết.

## 10. Kết thúc một phiên khảo sát

- [ ] Đọc lại các phát hiện quan trọng với người tham gia.
- [ ] Phân biệt nội dung được xác nhận và nội dung cần xác minh thêm.
- [ ] Xác nhận danh sách Evidence ID đã thu thập.
- [ ] Ghi các mã OPEN/QID bị ảnh hưởng.
- [ ] Ghi mâu thuẫn hoặc dữ liệu thiếu.
- [ ] Ghi hành động tiếp theo và role chịu trách nhiệm do doanh nghiệp chỉ định.
- [ ] Xác nhận không có dữ liệu ngoài phạm vi được đưa vào kho khảo sát.
- [ ] Đóng Session Log; không tự đóng quyết định nghiệp vụ.

### 10.1. Session Close-out

| Trường | Nội dung |
|---|---|
| Session ID | Chưa điền |
| Mục tiêu hoàn thành? | Chưa đánh giá |
| Quy trình đã quan sát | Chưa điền |
| Evidence IDs | Chưa điền |
| OPEN ID/QID liên quan | Chưa điền |
| Discrepancy IDs | Chưa điền |
| Escalation IDs | Chưa điền |
| Nội dung đã xác nhận | Chưa điền |
| Nội dung cần xác minh | Chưa điền |
| Người tham gia đã đọc lại? | Chưa xác nhận |
| Người điều phối role | Chưa điền |
| Trạng thái phiên | DRAFT |

## 11. Đóng đợt khảo sát/pilot

Chỉ đóng đợt khi:

1. Đối chiếu phạm vi thực tế với charter được duyệt.
2. Có danh sách WO/đơn vị quan sát và lý do loại mẫu.
3. Evidence Register có trạng thái và quyền sử dụng rõ ràng.
4. Dữ liệu đã qua kiểm tra chất lượng và đối soát theo mục tiêu.
5. Mọi discrepancy trọng yếu có kết luận hoặc được ghi rõ còn mở.
6. Escalation có người nhận và hướng xử lý.
7. Kết quả tính toán truy nguyên được input, công thức, kỳ và phiên bản.
8. Có báo cáo giới hạn mẫu và điểm chưa xác minh.
9. Các đề xuất quyết định được đưa vào GOV-02/Decision Register, chưa tự động đóng OPEN.
10. Dữ liệu được lưu/hoàn trả/hủy theo thỏa thuận và quy định được xác nhận.

### 11.1. Final Close-out Checklist

| Hạng mục | Kết quả | Evidence/ghi chú |
|---|---|---|
| Scope compliance | Chưa đánh giá | |
| Sample disposition | Chưa đánh giá | |
| Evidence completeness | Chưa đánh giá | |
| Data quality | Chưa đánh giá | |
| Financial reconciliation | Chưa đánh giá | |
| Material reconciliation | Chưa đánh giá | |
| Labor/time validation | Chưa đánh giá | |
| Privacy and access review | Chưa đánh giá | |
| Open discrepancies | Chưa đánh giá | |
| Decisions referred to authority | Chưa đánh giá | |
| Data retention/disposal | Chưa đánh giá | |
| Final report approved | Chưa đánh giá | |

## 12. Phân biệt phát hiện, kết luận và quyết định

| Loại | Định nghĩa | Ví dụ cách ghi |
|---|---|---|
| Observation | Điều trực tiếp quan sát được | “Phiếu giao nhận có chữ ký hai vai trò tại thời điểm quan sát” |
| Interview statement | Nội dung người tham gia trình bày | “Người phụ trách kho cho biết…” |
| Evidence-backed finding | Phát hiện được hỗ trợ bởi nguồn có thể truy nguyên | “Số lượng trên phiếu nhận khác bảng PO; EVD-…” |
| Hypothesis | Giả thuyết cần kiểm chứng | “Có thể phát sinh nhập liệu trễ…” |
| Recommendation | Đề xuất của nhóm BA | “Đề xuất thêm bước đối soát độc lập…” |
| Approved decision | Quyết định do role có thẩm quyền xác nhận | Chỉ ghi khi có người duyệt, ngày, phạm vi và evidence |

Không dùng từ “đã xác nhận” cho nội dung mới chỉ được một người phỏng vấn nêu ra mà chưa rõ thẩm quyền hoặc bằng chứng.

## 13. Liên kết với tài liệu và đầu ra

| Đầu ra | Cập nhật vào |
|---|---|
| Câu trả lời phỏng vấn, AS-IS, TO-BE | GOV-02 |
| Evidence ID và nguồn | GOV-02 Evidence Register / GOV-04 |
| Giao dịch và dữ liệu pilot | GOV-04 |
| Sai lệch và điều chỉnh | GOV-04 Discrepancy/Correction Log |
| Chỉ số, phương pháp và giới hạn | GOV-03 Pilot Report |
| Quyết định được duyệt | Open Decisions Register và tài liệu BA gốc |
| Tác động FR/NFR | BA-08 và BA-09 |
| Thay đổi tài liệu/chức năng | SYSTEM_MAP và QA audit liên quan |

## 14. Lịch sử phiên bản

| Phiên bản | Ngày | Nội dung |
|---|---|---|
| 0.1 | 25/12/2026 | Tạo runbook chuẩn bị, quan sát, đối soát và đóng đợt khảo sát/pilot |
