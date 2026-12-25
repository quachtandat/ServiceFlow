# QA-BA-05 — Rà soát công thức giá vốn, phân bổ chi phí và lãi góp

- Mã tài liệu: QA-BA-05
- Phiên bản: 0.1
- Ngày rà soát: 25/12/2026
- Phạm vi: GOV-03, RSH-01 phiên bản 1.9, BR-040–BR-049, BR-050–BR-069, FR-026–FR-030, FR-040–FR-049 và BA-09
- Trạng thái: Đã rà soát logic công thức ở mức tài liệu; chưa có dữ liệu pilot hoặc xác nhận phương pháp kế toán doanh nghiệp
- Phương pháp: Đối chiếu định nghĩa, đơn vị, mẫu số, lớp chi phí, rủi ro trùng lặp và liên kết yêu cầu; cập nhật GOV-03/RSH-01; fetch kiểm tra lại

## 1. Mục tiêu và giới hạn

Rà soát nhằm xác định công thức có phân biệt đúng:
- Thời gian-người với thời gian đồng hồ.
- Chi phí lao động trực tiếp với chi phí nhân sự chung/năng lực nhàn rỗi.
- Vật tư xuất kho với vật tư thực dùng.
- Chi phí trực tiếp với chi phí chung phân bổ.
- Lãi góp với kết quả sau phân bổ và lợi nhuận doanh nghiệp.
- Doanh thu với tiền thu, khoản trả trước, công nợ và VAT.
- Chi phí WO gốc với chi phí bảo hành/làm lại phát sinh sau đó.

Đây là rà soát phương pháp và tính nhất quán của tài liệu. Không phải ý kiến kế toán, kiểm toán hoặc thuế; không xác nhận chính sách giá thành, tài khoản kế toán, phương pháp định giá tồn kho hay cách phân bổ chính thức của doanh nghiệp.

## 2. Tài liệu đã đối chiếu

| Tài liệu | Nội dung |
|---|---|
| GOV-03 | Đo thời gian, vật tư, nhân công, giá vốn, lãi góp và chỉ số pilot |
| RSH-01 §13 | Cấu trúc chi phí, lao động, vật tư, di chuyển, chi phí chung, hậu mãi và chỉ số |
| RSH-01 §22 | Chi phí đội kỹ thuật, năng lực, đơn giá lao động và phân bổ chi phí nhàn rỗi |
| RSH-01 §23 | Lãi góp WO, điểm hòa vốn, cơ cấu dịch vụ và unit economics |
| BA-04 | BR-040–BR-049 về giờ công, định mức, chi phí lao động và kiểm soát nhân sự |
| BA-04 | BR-050–BR-069 về thu trước/sau, phải thu, thu tiền, tạm ứng, hoàn tiền và công nợ |
| BA-08 | FR-026–FR-030 và FR-040–FR-049 |
| BA-09 | Các liên kết yêu cầu và test case dự kiến; chưa chạy |

## 3. Các công thức nền được giữ lại

### 3.1. Chi phí lao động trực tiếp

`Chi phí lao động trực tiếp WO = Σ (Giờ trực tiếp được duyệt của từng nhân viên × Đơn giá chi phí lao động/giờ tương ứng)`

Đội nhiều người phải tính theo giờ-người. Hai nhân viên cùng làm 2 giờ là 4 giờ-người. Đơn giá không phải lương gross chia tùy ý; cost pool, khoản được tính, mẫu số và kỳ tính do HR/kế toán xác định.

### 3.2. Chi phí vật tư

`Chi phí vật tư WO = Σ (Số lượng thực dùng được xác nhận × Đơn giá xuất kho theo phương pháp kế toán áp dụng)`

Vật tư hoàn trả hợp lệ giảm lượng tiêu hao. Vật tư hỏng, mất, thu hồi hoặc khách hàng cung cấp phải được theo dõi riêng.

### 3.3. Lãi góp

`Lãi góp trước chi phí chung = Doanh thu thuần quản trị được xác nhận − Chi phí trực tiếp WO`

`Tỷ lệ lãi góp = Lãi góp / Doanh thu thuần quản trị`

Chỉ tính tỷ lệ khi doanh thu thuần dương. Nếu doanh thu bằng 0 hoặc âm, báo cáo số tuyệt đối và nguyên nhân.

### 3.4. Kết quả sau phân bổ

`Kết quả quản trị sau phân bổ = Lãi góp trước chi phí chung − Chi phí chung được phân bổ theo chính sách`

Đây không phải lợi nhuận ròng hoặc lợi nhuận sau thuế.

### 3.5. Điểm hòa vốn

Với một nhóm dịch vụ tương đối đồng nhất:

`Số WO hòa vốn = Chi phí cố định kỳ / Lãi góp bình quân mỗi WO`

Nếu nhiều nhóm dịch vụ, phải dùng cơ cấu dịch vụ và lãi góp có trọng số phù hợp. Công thức không có ý nghĩa khi lãi góp bình quân không dương hoặc cơ cấu mẫu không đại diện.

## 4. Phát hiện và hành động đã xử lý

| Mã | Phát hiện khi rà soát | Rủi ro | Hành động cập nhật |
|---|---|---|---|
| COST-01 | Đơn giá giờ lao động chưa nêu rõ mẫu số và cách xử lý công suất nhàn rỗi ở mức hướng dẫn pilot | Dồn chi phí cố định vào ít WO làm méo chi phí đơn vị | GOV-03 §5.6 thêm cost pool, kỳ, mẫu số, giờ năng lực bình thường và theo dõi năng lực chưa sử dụng riêng |
| COST-02 | Cần phân biệt giờ-người, giờ trực tiếp, giờ trả lương và giờ có thể phân công | Dùng sai mẫu số khi tính năng suất/đơn giá | GOV-03 §5.7 bổ sung quy ước giờ-người và mã hoạt động |
| COST-03 | Giá trị vật tư dùng trong WO chưa nhấn mạnh phương pháp định giá xuất kho | Sai lệch giá vốn khi có nhiều lô/giá nhập hoặc điều chỉnh | GOV-03 §5.8 yêu cầu kế toán xác nhận phương pháp và giữ riêng vòng đời vật tư |
| COST-04 | Chi phí một chuyến phục vụ nhiều WO có thể bị tính trùng nếu ghi toàn bộ cho từng WO | Phóng đại chi phí trực tiếp | GOV-03 §5.9 thêm cost pool chuyến, tiêu thức phân bổ, phiên bản và quy tắc không tính trùng |
| COST-05 | Có nguy cơ gộp lãi góp, giá vốn đầy đủ và chi phí hậu mãi vào cùng một chỉ tiêu | Hiểu nhầm lãi góp là lợi nhuận hoặc tính hai lần bảo hành | GOV-03 §5.10 và RSH-01 §22.9 tách lãi góp, kết quả sau phân bổ và chi phí hậu mãi vòng đời |
| COST-06 | Mẫu số Productive direct-time share chưa tách giờ trả lương với giờ có thể phân công | KPI sử dụng năng lực thiếu nhất quán | GOV-03 §6 tách Direct-time share và Assignable-capacity utilization |
| COST-07 | Doanh thu và chi phí có thể ở cơ sở VAT khác nhau; khoản trả trước không phải doanh thu | Biên lãi sai hoặc nhầm dòng tiền với doanh thu | GOV-03 §5.10 yêu cầu cùng cơ sở VAT và tách khoản trả trước/thu hộ |
| COST-08 | Định nghĩa chi phí bảo hành cần tránh tính trùng giữa WO gốc và WO hậu mãi | Tăng chi phí giả tạo hoặc mất liên kết chất lượng | GOV-03 §5.10 yêu cầu liên kết WO gốc và quy tắc tránh ghi nhận hai lần |

Các cập nhật này làm rõ cách đo và cấu trúc dữ liệu. Chúng không tự chọn chính sách kế toán, phương pháp phân bổ hoặc giá thành chính thức.

## 5. Kiểm tra nhất quán theo tầng

| Tầng | Cách hiểu thống nhất | Trạng thái |
|---|---|---|
| Estimate | Dự toán trước khi làm, dùng báo giá/lập kế hoạch | Giữ riêng |
| Actual | Nguồn lực/chi phí thực tế đã phát sinh, còn có thể chờ xác minh | Giữ riêng |
| Approved/Posted | Khoản đã được kiểm tra và duyệt/ghi nhận theo thẩm quyền | Giữ riêng |
| Direct cost | Chi phí có căn cứ quy thuộc trực tiếp WO | Tách riêng |
| Shared cost pool | Chi phí dùng chung có tiêu thức và kỳ phân bổ | Tách riêng |
| Idle capacity | Năng lực sẵn sàng nhưng chưa sử dụng | Theo dõi riêng ở cấp đội/kỳ |
| Contribution | Doanh thu thuần quản trị trừ chi phí trực tiếp | Không gọi là lợi nhuận ròng |
| Result after allocation | Contribution trừ phần chi phí chung được phân bổ | Không gọi là lợi nhuận sau thuế |
| Warranty/rework lifecycle | Chi phí hậu mãi liên kết WO gốc, trình bày riêng | Tránh double count |

## 6. Các điều kiện phải có trước khi tính trên dữ liệu doanh nghiệp

1. HR/kế toán duyệt cost pool lao động và đơn giá giờ.
2. Xác định kỳ tính, mẫu số, giờ năng lực bình thường và cách xử lý thời gian nghỉ/đào tạo/điều phối.
3. Phê duyệt activity code và định nghĩa direct hours.
4. Kế toán xác nhận phương pháp định giá xuất kho và thời điểm ghi nhận tiêu hao.
5. Vận hành/kế toán xác nhận cách phân bổ chi phí tuyến dùng chung.
6. Kế toán xác nhận cost pool, tiêu thức và kỳ phân bổ chi phí chung.
7. Xác nhận cơ sở VAT/thuế và cách xác định doanh thu thuần quản trị.
8. Xác nhận cách theo dõi bảo hành/làm lại và liên kết WO gốc.
9. Xác nhận mẫu số, cohort, kỳ đo và quy tắc loại trừ của từng KPI.
10. Đối soát dữ liệu WO với payroll, kho, phương tiện và chứng từ kế toán.

## 7. Những điều không được suy diễn

- Không tự xác định đơn giá lao động hoặc mức lương.
- Không tự chọn FIFO/bình quân hoặc phương pháp định giá hàng tồn kho.
- Không tự chọn tiêu thức phân bổ chi phí chung.
- Không coi toàn bộ chi phí lương tháng là chi phí trực tiếp WO.
- Không coi giờ định mức là giờ thực tế.
- Không coi xuất kho là tiêu hao.
- Không coi tiền thu trước là doanh thu.
- Không coi lãi góp WO là lợi nhuận doanh nghiệp.
- Không tự trích lập dự phòng bảo hành hoặc kết luận tài khoản kế toán.
- Không tự đưa ngưỡng lãi góp, công suất, số WO/ngày hoặc điểm hòa vốn thành KPI.

## 8. Kết quả và giới hạn kiểm tra

- Đã rà soát logic công thức và bổ sung định nghĩa vào GOV-03.
- Đã đồng bộ cách trình bày lãi góp, chi phí chung và hậu mãi trong RSH-01.
- Chưa có dữ liệu pilot thật để chạy công thức.
- Chưa có xác nhận kế toán/HR của doanh nghiệp về cost pool, phương pháp định giá tồn kho, đơn giá lao động và tiêu thức phân bổ.
- Không có kiểm thử phần mềm; repository hiện chưa có ứng dụng để thực hiện test.
- Chưa thể kết luận giá vốn, biên lãi hoặc điểm hòa vốn thực tế của ServiceFlow.

## 9. Lịch sử phiên bản

| Phiên bản | Ngày | Nội dung |
|---|---|---|
| 0.1 | 25/12/2026 | Rà soát công thức giá vốn, phân bổ chi phí và lãi góp; ghi nhận các điểm đã làm rõ trong GOV-03/RSH-01 |
