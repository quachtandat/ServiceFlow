# GOV-03 — Kế hoạch khảo sát thực địa và Pilot Validation

- Mã tài liệu: GOV-03
- Phiên bản: 0.1
- Ngày lập: 25/12/2026
- Trạng thái: Kế hoạch và biểu mẫu đề xuất; chưa có pilot thực tế được triển khai
- Phạm vi: Kiểm chứng quy trình vận hành, dữ liệu Work Order, năng suất, giá vốn, lãi góp và khả năng kiểm soát
- Phụ thuộc: GOV-01, GOV-02, BA-01 đến BA-09, RSH-01 phiên bản 1.9, QA-BA-01
- Mô hình nền tảng: Doanh nghiệp trực tiếp quản lý đội kỹ thuật viên

## 1. Mục tiêu

GOV-03 xác định cách thu thập và kiểm chứng dữ liệu thực tế trước khi chốt yêu cầu hệ thống hoặc thiết kế BA-10. Mục tiêu gồm:

1. Quan sát một quy trình dịch vụ từ tiếp nhận đến quyết toán và hậu mãi.
2. Kiểm tra dữ liệu tối thiểu cần có để quản lý Work Order (WO), khách hàng, địa điểm, thiết bị, lịch, nhân sự, vật tư, thu chi và bảo hành.
3. Đo thời gian thực tế theo từng thành viên và từng loại hoạt động, không suy diễn năng suất từ số WO đơn thuần.
4. Tính giá vốn và lãi góp theo WO bằng dữ liệu có thể truy nguyên.
5. Phân biệt hiệu quả WO, hiệu quả đội/khu vực và hiệu quả doanh nghiệp.
6. Kiểm chứng tính khả thi của các kiểm soát: phê duyệt, bàn giao tiền, vật tư, nghiệm thu, thay đổi phạm vi và nhật ký.
7. Xác định dữ liệu thiếu, sai lệch và quyết định OPEN cần được đưa trở lại workshop.

Pilot không nhằm chứng minh phần mềm đã hoạt động, không thay thế kiểm toán kế toán/pháp lý và không tự động xác lập KPI, lương, định mức, giá bán hoặc policy.

## 2. Nguyên tắc thiết kế pilot

- Quan sát hoạt động thực tế trước; không yêu cầu nhân viên thay đổi cách làm chỉ để tạo dữ liệu đẹp.
- Không tạo giao dịch giả, không sửa chứng từ gốc và không ghi nhận dữ liệu ước lượng như dữ liệu đo được.
- Phân biệt dữ liệu gốc, dữ liệu được tính toán, giả định, dữ liệu thiếu và ý kiến phỏng vấn.
- Ghi nhận cả WO thuận lợi, WO phát sinh, WO phải chờ, hủy, làm lại và bảo hành nếu các trường hợp đó thực sự xảy ra trong phạm vi pilot.
- Không chọn mẫu chỉ gồm các WO hoàn thành thuận lợi.
- Không dùng benchmark quốc tế hoặc tin tuyển dụng để đặt KPI trực tiếp cho đội pilot.
- Không đánh giá cá nhân chỉ từ số WO, thời gian hoàn thành hoặc chênh lệch định mức; phải xem độ phức tạp, di chuyển, chờ, vật tư, thay đổi yêu cầu và chất lượng.
- Không tự đặt số lượng mẫu, thời lượng pilot, ngưỡng đạt, ngân sách hoặc tiêu chí go/no-go. Các giá trị đó phải được người có thẩm quyền phê duyệt trước khi bắt đầu.
- Ghi nhận ảnh hưởng của mùa vụ, địa bàn, loại dịch vụ, nhóm khách, ca làm và năng lực đội; không suy rộng kết quả ngoài phạm vi quan sát.

## 3. Phạm vi và lựa chọn pilot

### 3.1. Đơn vị phân tích

| Đơn vị | Ý nghĩa | Câu hỏi kiểm chứng |
|---|---|---|
| Work Order | Một lần thực hiện công việc có phạm vi và kết quả xác định | Một WO có đủ dữ liệu để tái dựng doanh thu, thời gian, vật tư, nghiệm thu và chi phí không? |
| Work Order Line / hạng mục | Một công việc hoặc vật tư cụ thể trong WO | Có phân biệt công việc, linh kiện, vật tư, dịch vụ phụ và phát sinh không? |
| Nhân viên tham gia | Một người có thời gian/hoạt động ghi nhận trên WO | Có truy được actual time và vai trò của từng người không? |
| Đội / ca / khu vực | Nhóm tổ chức vận hành | Có xác định được năng lực, thời gian sẵn sàng, điều phối và chi phí chung không? |
| Khách hàng / địa điểm / thiết bị | Đối tượng nhận dịch vụ | Có liên kết được lịch sử sửa chữa, bảo trì, bảo hành và khiếu nại không? |
| Giao dịch tài chính | Khoản thu, chi, hoàn, tạm ứng, công nợ hoặc thanh toán | Có đối soát được giao dịch với WO và chứng từ gốc không? |

### 3.2. Phiếu xác định phạm vi

| Trường | Nội dung cần doanh nghiệp xác nhận |
|---|---|
| Đơn vị/địa bàn pilot | Chưa xác định |
| Nhóm dịch vụ | Chưa xác định |
| Nhóm khách hàng | Chưa xác định |
| Đội/ca tham gia | Chưa xác định |
| Thời gian bắt đầu/kết thúc | Chưa xác định |
| Số WO dự kiến hoặc cách chọn mẫu | Chưa xác định |
| Các trường hợp cần bao gồm | Chưa xác định |
| Các trường hợp loại trừ và lý do | Chưa xác định |
| Người bảo trợ và người phê duyệt | Do doanh nghiệp chỉ định |
| Người điều phối và người ghi nhận | Do doanh nghiệp chỉ định |
| Người xác nhận dữ liệu tài chính/kế toán | Do doanh nghiệp chỉ định |
| Quyền xem và nơi lưu dữ liệu | Chưa xác định |
| Tiêu chí dừng pilot | Phải được phê duyệt trước |
| Tiêu chí đánh giá cuối kỳ | Phải được phê duyệt trước |

### 3.3. Nguyên tắc chọn mẫu

Nên lập danh sách toàn bộ WO phát sinh trong phạm vi pilot rồi chọn mẫu theo nhóm để tránh thiên lệch. Các chiều phân tầng cần xem xét:

- Loại dịch vụ và độ phức tạp.
- Khách B2C/B2B hoặc loại hợp đồng.
- Địa bàn, khoảng cách và điều kiện tiếp cận.
- WO hoàn thành ngay, cần quay lại, phát sinh hoặc bị hoãn.
- WO có/không dùng vật tư.
- WO có/không thu tiền tại hiện trường.
- WO có bảo hành/làm lại/khiếu nại nếu phát sinh.
- Số lượng kỹ thuật viên và cấp bậc tham gia.

Không ấn định số mẫu tối thiểu khi chưa biết quy mô và biến thiên của hoạt động. Người phụ trách pilot cần ghi rõ tổng thể, cách chọn, số quan sát thực tế, số bị loại và lý do. Nếu mẫu thuận tiện, phải ghi rõ đây không phải mẫu đại diện thống kê.

## 4. Cấu trúc dữ liệu cần thu thập

### 4.1. Danh mục dữ liệu cốt lõi

| Nhóm | Trường dữ liệu tối thiểu | Nguồn ưu tiên | Kiểm soát |
|---|---|---|---|
| Nhận diện WO | Mã WO, trạng thái, ngày tạo, nguồn yêu cầu | Sổ WO/hệ thống hiện tại | Mã duy nhất; không dùng tên khách làm khóa |
| Khách và địa điểm | Mã khách, mã địa điểm, loại khách, khu vực | CRM/hồ sơ khách | Dùng mã giả danh trong bộ dữ liệu phân tích |
| Thiết bị/tài sản | Mã thiết bị, loại, hãng/model nếu cần, lịch sử | Hồ sơ thiết bị | Chỉ thu trường cần thiết |
| Phạm vi | Mô tả yêu cầu, khảo sát, báo giá, phiên bản được chấp thuận | Phiếu tiếp nhận/báo giá | Giữ lịch sử thay đổi, không ghi đè |
| Lịch và điều phối | Thời gian hẹn, thời gian phân công, người/đội, lần đổi lịch | Lịch điều phối | Ghi thời điểm và lý do thay đổi |
| Thời gian | Bắt đầu/kết thúc từng hoạt động, người thực hiện | Nhật ký/phiếu công việc | Tách actual time theo người và loại hoạt động |
| Vật tư | Mã vật tư, lượng yêu cầu, cấp, nhận, dùng, hoàn, hỏng | Phiếu kho/phiếu WO | Không đồng nhất xuất kho với tiêu hao |
| Nghiệm thu | Kết quả, hạng mục đạt/chưa đạt, xác nhận | Checklist/biên bản | Gắn bằng chứng được phép lưu |
| Tài chính | Giá trị báo giá, giá trị được duyệt, khoản thu/chi, công nợ | Chứng từ và sổ kế toán | Đối chiếu chứng từ gốc; phân biệt tiền thu và doanh thu |
| Chất lượng | Quay lại, làm lại, bảo hành, khiếu nại, nguyên nhân | Hồ sơ hậu mãi | Không tự quy lỗi cho cá nhân |
| Nguồn dữ liệu | Evidence ID, người cung cấp theo vai trò, thời điểm trích xuất | Evidence Register | Có dấu vết và quyền sử dụng |

### 4.2. Từ điển sự kiện thời gian

Ghi nhận theo từng người tham gia; không gộp tất cả vào một con số “thời gian làm WO”.

| Mã hoạt động đề xuất | Nội dung | Bắt đầu/kết thúc cần ghi | Lưu ý |
|---|---|---|---|
| TRAVEL | Di chuyển | Rời điểm xuất phát/đến địa điểm hoặc mốc thực tế doanh nghiệp thống nhất | Tách di chuyển đi và về nếu có dữ liệu |
| WAIT | Chờ khách, chờ điều phối, chờ vật tư hoặc chờ tiếp cận | Bắt đầu/kết thúc chờ | Bắt buộc có lý do; không tự coi là lỗi nhân viên |
| INSPECT | Kiểm tra/khảo sát/chẩn đoán | Bắt đầu/kết thúc | Có thể là WO khảo sát riêng hoặc bước trong WO |
| WORK | Thực hiện công việc kỹ thuật | Bắt đầu/kết thúc | Tách theo hạng mục nếu khả thi |
| TEST | Chạy thử/đo kiểm | Bắt đầu/kết thúc | Ghi kết quả và điều kiện đo nếu cần |
| CUSTOMER_CONFIRM | Giải thích, bàn giao, nghiệm thu | Bắt đầu/kết thúc | Gắn xác nhận khách hàng |
| BREAK | Nghỉ theo quy định | Bắt đầu/kết thúc | Không tính vào thời gian lao động trực tiếp của WO |
| ADMIN | Hoạt động quản trị liên quan | Bắt đầu/kết thúc | Xác định có phân bổ vào WO hay chi phí chung |
| TRAINING | Đào tạo/họp/huấn luyện | Bắt đầu/kết thúc | Không tự phân bổ vào WO khách hàng |
| REWORK | Làm lại | Bắt đầu/kết thúc | Liên kết WO gốc và nguyên nhân đã xác minh |

Danh mục trên là taxonomy thu thập đề xuất. Doanh nghiệp cần rà soát để phù hợp chấm công, quy chế lao động và cách tính giá thành. Không tự dùng sự kiện WAIT hoặc REWORK để khấu trừ lương.

## 5. Phương pháp đo lường

### 5.1. Thời gian và năng lực

Actual labor hours của một WO:

**Actual Labor Hours(WO) = Tổng thời lượng WORK/INSPECT/TEST và hoạt động trực tiếp được kế toán, vận hành thống nhất phân loại cho mọi nhân viên tham gia**

Công thức triển khai phải giữ dữ liệu từng nhân viên trước khi cộng tổng. TRAVEL, WAIT, ADMIN và CUSTOMER_CONFIRM được báo cáo riêng; chỉ đưa vào giá vốn theo chính sách phân bổ được duyệt. Không tự cộng toàn bộ thời gian hiện diện thành giờ công trực tiếp.

Các chỉ số quan sát:

- Thời gian từ tiếp nhận đến phân công.
- Thời gian từ phân công đến bắt đầu phục vụ.
- Thời gian di chuyển.
- Thời gian chờ theo nguyên nhân.
- Thời gian làm kỹ thuật trực tiếp.
- Thời gian kiểm thử và nghiệm thu.
- Thời gian hoàn tất hồ sơ.
- Tỷ lệ WO phải đổi lịch, quay lại hoặc làm lại.
- Thời gian sẵn sàng có thể phân công và thời gian không sẵn sàng theo nguyên nhân.

Cần báo cáo median, phân vị và phân bố khi số quan sát cho phép; luôn kèm số quan sát và phạm vi. Không chỉ dùng trung bình vì một số WO rất dài có thể làm lệch kết quả. Không đặt mục tiêu năng suất trước khi có baseline và phê duyệt.

### 5.2. Vật tư

Theo từng mã vật tư và WO, tách:

- Nhu cầu/đề nghị.
- Được duyệt.
- Xuất kho.
- Kỹ thuật viên xác nhận nhận.
- Sử dụng thực tế.
- Hoàn trả còn tốt.
- Hỏng/không sử dụng.
- Thu hồi từ thiết bị/khách.
- Chênh lệch cần điều tra.

Giá trị vật tư tiêu hao trên WO chỉ lấy lượng được xác nhận đã sử dụng hoặc được xử lý theo quy tắc kế toán đã phê duyệt. Không lấy toàn bộ giá trị phiếu xuất kho làm chi phí tiêu hao nếu còn hàng hoàn trả hoặc tồn kho trên xe/đội.

### 5.3. Chi phí nhân công

Công thức tham khảo để thiết kế phép đo:

**Chi phí nhân công trực tiếp WO = Tổng (Actual Direct Hours của từng nhân viên × Đơn giá chi phí lao động/giờ tương ứng)**

Đơn giá chi phí lao động/giờ phải do HR/kế toán xác định trên cơ sở khoản chi phí được phép tính vào giá thành, kỳ tính, thời gian làm việc hữu ích và cách xử lý nghỉ phép/đào tạo/thời gian chung. Không lấy lương gross chia một số giờ tùy ý. Không cộng phần đóng góp của người lao động vào chi phí doanh nghiệp; cần phân biệt phần doanh nghiệp và phần người lao động theo quy định hiện hành và tình trạng áp dụng.

Báo cáo riêng:
- Chi phí nhân công trực tiếp.
- Chi phí di chuyển/công tác.
- Phụ cấp/hoàn chi phí liên quan.
- Chi phí làm thêm nếu phát sinh và được xác nhận.
- Chi phí nhân sự gián tiếp/đội và chi phí năng lực nhàn rỗi.

Không tự động gán mọi khoản lương tháng vào từng WO; cần phương pháp phân bổ thống nhất và được kế toán chấp thuận.

### 5.4. Chi phí WO và lãi góp

Khung công thức quản trị tham khảo:

**Doanh thu thuần quản trị của WO = Giá trị dịch vụ được xác nhận sau giảm giá/điều chỉnh, chưa bao gồm khoản thu hộ hoặc khoản không phải doanh thu**

**Chi phí trực tiếp WO = Nhân công trực tiếp + Vật tư thực dùng + Chi phí trực tiếp khác có chứng từ**

**Lãi góp WO = Doanh thu thuần quản trị WO - Chi phí trực tiếp WO**

**Tỷ lệ lãi góp = Lãi góp WO / Doanh thu thuần quản trị WO**

Nếu doanh thu thuần bằng 0 hoặc âm, không tính tỷ lệ; báo cáo giá trị và lý do riêng. Cách xác định doanh thu, thuế, thời điểm hóa đơn, giảm trừ, khoản thu hộ và chi phí được vốn hóa/ghi nhận phải do kế toán xác nhận. Đây là chỉ tiêu quản trị để kiểm chứng, không thay thế báo cáo tài chính hoặc kết luận thuế.

### 5.5. Ba cấp độ hiệu quả

| Cấp độ | Bao gồm | Không được kết luận chỉ từ |
|---|---|---|
| WO | Doanh thu/giá trị dịch vụ, chi phí trực tiếp, lãi góp, chất lượng WO | Tiền khách đã chuyển hoặc phiếu xuất kho riêng lẻ |
| Đội/khu vực | Lãi góp WO tổng hợp, lương/chi phí chung, di chuyển, thời gian sẵn sàng, năng lực và điều phối | Cộng lãi góp mà bỏ qua chi phí đội |
| Doanh nghiệp | Kết quả đội/khu vực, quản lý, văn phòng, bán hàng, công nghệ, tài chính, thuế và chi phí chung khác | Tổng lãi góp WO |

Không gọi lãi góp WO là lợi nhuận ròng hoặc lợi nhuận doanh nghiệp.

### 5.6. Đơn giá chi phí lao động và mẫu số phân bổ

Không dùng một phép chia tùy ý giữa lương tháng và số giờ của một Work Order. Trước khi tính, HR/kế toán phải xác định:
- Cost pool: khoản chi phí lao động do doanh nghiệp thực chịu và được phép đưa vào mô hình quản trị/giá thành theo chính sách đã duyệt.
- Thành phần bị loại: khoản khấu trừ từ người lao động, khoản thu hộ/khấu trừ hộ hoặc khoản đã nằm trong một cost pool khác; tránh cộng trùng.
- Kỳ tính: tháng/kỳ lương hoặc kỳ phù hợp với dữ liệu.
- Mẫu số: giờ năng lực bình thường/giờ có thể phân công theo phương pháp được duyệt, có xử lý nghỉ, đào tạo, họp, công việc nội bộ và biến động công suất.
- Cách tính riêng cho lương cố định, khoản biến đổi, phụ cấp, làm thêm giờ và nhóm chức danh/cấp bậc nếu cấu trúc chi phí khác nhau.

Công thức khung:

**Đơn giá chi phí lao động trực tiếp/giờ = Cost pool lao động được phân bổ / Giờ năng lực phân bổ theo phương pháp đã duyệt.**

**Chi phí lao động trực tiếp WO = Tổng theo từng nhân viên (giờ trực tiếp được duyệt × đơn giá tương ứng).**

Nếu dùng công suất bình thường làm mẫu số, phần chi phí năng lực không sử dụng phải được theo dõi riêng ở cấp đội/kỳ theo chính sách kế toán/quản trị; không tự dồn toàn bộ vào một số WO ít ỏi. Kế toán phải xác định cost pool và mẫu số phù hợp với chế độ kế toán áp dụng. Không dùng công thức này để tính lương phải trả cho nhân viên.

### 5.7. Quy ước giờ-người và mã hoạt động

- Giờ-người là tổng thời lượng của từng nhân viên tham gia, không phải thời gian đồng hồ của WO. Hai người cùng làm 2 giờ tạo ra 4 giờ-người.
- Mỗi nhân viên chỉ được ghi nhận một hoạt động tại một khoảng thời gian, trừ trường hợp có cách ghi nhận được giải thích và duyệt.
- WORK, INSPECT, TEST và hoạt động kỹ thuật trực tiếp khác chỉ được xếp vào direct hours khi danh mục activity code đã được vận hành/kế toán phê duyệt.
- TRAVEL, WAIT, ADMIN, TRAINING, BREAK, CUSTOMER_CONFIRM và các mã khác phải lưu riêng; việc đưa vào chi phí trực tiếp, chi phí đội hoặc chi phí kỳ cần policy được duyệt.
- Không bỏ mất thời gian chờ hoặc di chuyển khỏi nhật ký chỉ vì chưa đưa vào giá vốn trực tiếp.
- Phân biệt thời gian làm việc được trả lương, thời gian có thể phân công và giờ kỹ thuật trực tiếp; ba khái niệm có mẫu số khác nhau.

### 5.8. Định giá vật tư và đối soát tiêu hao

**Chi phí vật tư WO = Tổng (Số lượng thực dùng được xác nhận × Đơn giá xuất kho theo phương pháp kế toán doanh nghiệp áp dụng) + khoản xử lý vật tư trực tiếp được duyệt.**

Phải đối chiếu số lượng đề nghị, duyệt, xuất, nhận, dùng, hoàn tốt, hỏng và thu hồi. Hàng hoàn trả hợp lệ giảm lượng tiêu hao của WO; vật tư hỏng/mất hoặc thu hồi phải có chứng từ và cách xử lý riêng. Phương pháp xác định đơn giá tồn kho không được tự chọn trong phần mềm; kế toán xác nhận phương pháp, thời điểm và cách xử lý điều chỉnh.

### 5.9. Phân bổ chi phí di chuyển và chi phí dùng chung

- Chi phí xác định trực tiếp cho một WO có chứng từ có thể ghi trực tiếp theo policy.
- Chi phí một chuyến phục vụ nhiều WO phải tạo cost pool chuyến và phân bổ theo tiêu thức được duyệt, ví dụ km, thời gian, số điểm dừng hoặc kết hợp; lưu cả tổng chi phí, danh sách WO, tiêu thức và phiên bản phân bổ.
- Không tính toàn bộ chi phí chuyến cho từng WO rồi lặp lại ở cấp đội.
- Chi phí điều phối, kho, quản lý đội, phương tiện dùng chung, công cụ dùng chung và năng lực nhàn rỗi phải được tập hợp riêng theo kỳ/cost pool.
- Mỗi cost pool cần có nguồn, kỳ, tiêu thức, mẫu số, người duyệt và cách xử lý phần chưa phân bổ.
- Không phân bổ toàn bộ chi phí cố định kỳ vào một số WO thấp bất thường để kết luận từng WO không hiệu quả; báo cáo riêng chi phí năng lực chưa sử dụng và kết quả đội/kỳ.
- Kế toán quyết định phần chi phí được tập hợp vào giá thành dịch vụ và phần phải ghi nhận trong kỳ theo chế độ kế toán.

### 5.10. Tách lãi góp, giá vốn quản trị và chi phí hậu mãi

Báo cáo cần giữ các lớp riêng:

1. **Lãi góp trước chi phí chung** = Doanh thu thuần quản trị được xác nhận − Chi phí trực tiếp WO.
2. **Kết quả sau phân bổ chi phí chung** = Lãi góp trước chi phí chung − Chi phí chung được phân bổ theo chính sách.
3. **Chi phí bảo hành/làm lại vòng đời** = chi phí thực tế phát sinh sau bán được liên kết về WO gốc, trình bày riêng để phân tích chất lượng và hiệu quả vòng đời.

Không gọi lãi góp trước chi phí chung là lợi nhuận ròng hoặc giá vốn đầy đủ. Nếu báo cáo giá vốn quản trị đã gồm chi phí chung, phải hiển thị riêng cấu phần và phương pháp phân bổ.

Chi phí bảo hành/làm lại có thể được phân tích ở WO gốc hoặc cấp nhóm dịch vụ/kỳ. Nếu một lần xử lý được tạo thành WO hậu mãi riêng, cần liên kết WO gốc và tránh tính cùng khoản chi phí vừa ở WO hậu mãi vừa ở WO gốc. Kế toán xác định cách ghi nhận chính thức; hệ thống giữ dữ liệu nguồn và quan hệ liên kết.

Doanh thu quản trị phải được tính trên cùng cơ sở VAT/thuế với chi phí khi so sánh. Không lấy giá đã gồm VAT trừ chi phí chưa VAT hoặc ngược lại nếu chưa điều chỉnh theo hướng dẫn kế toán. Khoản khách trả trước, tiền thu hộ và công nợ không tự thay thế doanh thu.

## 6. Chỉ số pilot và định nghĩa đo

| Nhóm | Chỉ số | Công thức/định nghĩa | Nguồn |
|---|---|---|---|
| Tiếp nhận | Lead-to-WO conversion | Số yêu cầu đủ điều kiện chuyển thành WO / tổng yêu cầu đủ điều kiện trong cùng cohort | CRM/phiếu tiếp nhận |
| Điều phối | Assignment lead time | Thời điểm phân công trừ thời điểm yêu cầu đủ điều kiện | Timestamp |
| Đúng hẹn | On-time arrival | Số lượt đến trong cửa sổ hẹn đã xác nhận / số lượt có dữ liệu hẹn và đến | Lịch hẹn/nhật ký |
| Hoàn tất lần đầu | First-time completion | WO hoàn thành không cần quay lại do phần việc thuộc phạm vi ban đầu / WO đủ điều kiện đo | WO/hồ sơ hậu mãi |
| Nghiệm thu | Acceptance rate | WO được nghiệm thu / WO được đưa vào nghiệm thu trong cohort | Biên bản |
| Làm lại | Rework rate | WO phát sinh làm lại được xác minh / WO đủ điều kiện theo dõi | Hồ sơ rework |
| Vật tư | Material variance | Chênh lệch giữa lượng cấp, nhận, dùng, hoàn, hỏng theo đơn vị tính | Chứng từ kho |
| Thu tiền | Collection reconciliation rate | Giao dịch thu đã đối chiếu được với chứng từ/WO / tổng giao dịch thu trong phạm vi | Phiếu thu/sao kê |
| Hồ sơ | Record completeness | Số WO có đủ trường bắt buộc theo checklist / số WO trong mẫu | Checklist dữ liệu |
| Tài chính | Contribution per WO | Doanh thu thuần quản trị trừ chi phí trực tiếp theo phương pháp đã duyệt | Kế toán/WO |
| Năng lực | Direct-time share | Direct hours / giờ làm việc được trả lương trong cùng phạm vi, nhân viên và kỳ đo | Chấm công/nhật ký |
| Năng lực | Assignable-capacity utilization | Direct hours / giờ có thể phân công sau khi trừ các khoảng không khả dụng đã được duyệt | Lịch ca/nhật ký hoạt động |

Các công thức cần chốt định nghĩa mẫu số, điều kiện đủ dữ liệu, cohort và ngoại lệ trước khi tính. Không so sánh các đội nếu khác dịch vụ, địa bàn, ca, cơ cấu khách hoặc cách ghi nhận.

## 7. Mẫu ghi nhận một Work Order

| Trường | Giá trị |
|---|---|
| Pilot ID | Chưa điền |
| WO ID giả danh | Chưa điền |
| Nhóm dịch vụ/độ phức tạp | Chưa điền |
| Loại khách/địa bàn | Chưa điền |
| Mã thiết bị giả danh | Chưa điền |
| Ngày tiếp nhận / hẹn / phân công | Chưa điền |
| Thành viên tham gia theo mã giả danh | Chưa điền |
| Thời gian theo từng activity code | Chưa điền |
| Báo giá/phiên bản được khách chấp thuận | Chưa điền |
| Công việc phát sinh và xác nhận | Chưa điền |
| Vật tư đề nghị/xuất/nhận/dùng/hoàn/hỏng | Chưa điền |
| Kết quả kiểm thử/nghiệm thu | Chưa điền |
| Khoản phải thu / khoản đã thu / còn nợ | Chưa điền |
| Chi phí trực tiếp và căn cứ | Chưa điền |
| Bảo hành/làm lại/khiếu nại | Chưa điền |
| Evidence IDs | Chưa điền |
| Dữ liệu thiếu và lý do | Chưa điền |
| Người rà soát theo vai trò | Chưa điền |

## 8. Mẫu nhật ký sự kiện và thời gian

| Event ID | WO giả danh | Nhân viên giả danh | Activity code | Bắt đầu | Kết thúc | Phút | Lý do chờ/phát sinh | Nguồn xác nhận |
|---|---|---|---|---|---|---:|---|---|
| EVT-001 | Chưa điền | Chưa điền | Chưa điền | Chưa điền | Chưa điền | Chưa tính | Chưa điền | Chưa điền |

Quy tắc tính phút: thời điểm kết thúc trừ thời điểm bắt đầu theo cùng múi giờ; kiểm tra trường hợp qua ngày, thời gian chồng lấn và sự kiện bị thiếu. Không tự sửa timestamp; ghi correction log riêng với lý do, người sửa và bằng chứng.

## 9. Mẫu đối soát vật tư theo WO

| WO giả danh | Mã vật tư | ĐVT | Đề nghị | Duyệt | Xuất | Nhận | Dùng | Hoàn tốt | Hỏng | Chênh lệch | Evidence |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| Chưa điền | Chưa điền | Chưa điền | | | | | | | | | |

Đơn vị tính phải thống nhất. Chênh lệch không tự động quy trách nhiệm cá nhân; cần kiểm tra luân chuyển, hao hụt hợp lý, vật tư thu hồi, sai đơn vị tính, chứng từ chậm và sai sót nhập liệu.

## 10. Mẫu bảng tính giá vốn và lãi góp WO

| Khoản mục | Giá trị | Nguồn/chứng từ | Trạng thái xác minh |
|---|---:|---|---|
| Giá trị dịch vụ được xác nhận | | Báo giá/biên bản nghiệm thu | Chưa xác minh |
| Giảm giá/điều chỉnh | | Phê duyệt/chứng từ | Chưa xác minh |
| Doanh thu thuần quản trị | | Căn cứ kế toán xác nhận | Chưa xác minh |
| Nhân công trực tiếp | | Actual hours × đơn giá lao động/giờ được duyệt | Chưa xác minh |
| Vật tư thực dùng | | Đối soát kho và WO | Chưa xác minh |
| Chi phí trực tiếp khác | | Chứng từ | Chưa xác minh |
| Tổng chi phí trực tiếp | | Phép tính | Chưa xác minh |
| Lãi góp WO | | Doanh thu thuần - chi phí trực tiếp | Chưa xác minh |
| Tỷ lệ lãi góp | | Lãi góp / doanh thu thuần nếu mẫu số dương | Chưa xác minh |

Không điền giá trị giả để làm mẫu có vẻ hoàn chỉnh. Khi thiếu dữ liệu, để trống và ghi lý do; nếu cần minh họa phép tính, tạo dataset giả lập riêng, gắn nhãn SYNTHETIC và không trộn với dữ liệu pilot.

## 11. Thiết kế kiểm chứng và kiểm soát chất lượng dữ liệu

### 11.1. Kiểm tra hợp lệ

- Mỗi WO có mã duy nhất trong phạm vi pilot.
- Timestamp có thứ tự hợp lý; sự kiện chồng lấn cần được giải thích.
- Một người không thể có hai hoạt động trực tiếp đồng thời nếu không có giải thích.
- Số lượng vật tư dùng/hoàn/hỏng không vượt lượng có thể truy nguyên từ tồn đầu, nhận, điều chuyển và cấp phát nếu không có chứng từ bổ sung.
- Giá trị báo giá, phát sinh, nghiệm thu và khoản thu phải liên kết đúng phiên bản/chứng từ.
- Giao dịch hoàn tiền phải liên kết khoản thu gốc và phê duyệt.
- WO làm lại/bảo hành phải truy về WO gốc hoặc ghi lý do không thể liên kết.
- Không tính chỉ số nếu mẫu số, cohort hoặc nguồn dữ liệu chưa được xác định.
- Dữ liệu chỉnh sửa phải có correction log; không xóa dấu vết gốc.

### 11.2. Đối chiếu độc lập

- Vận hành xác nhận trạng thái WO và phân công.
- Trưởng đội/nhân viên xác nhận thời gian, hoạt động và nguyên nhân chờ.
- Kho xác nhận xuất, nhận, dùng, hoàn và chênh lệch.
- Kế toán xác nhận cách phân loại doanh thu, khoản thu trước, công nợ, chi phí và phương pháp đơn giá lao động.
- Người phụ trách chất lượng xác nhận nghiệm thu, bảo hành và làm lại.
- Người có thẩm quyền xác nhận policy và quyết định TO-BE.

Một người cung cấp dữ liệu không mặc nhiên là người độc lập xác nhận dữ liệu đó. Phân tách vai trò cần căn cứ RACI/SoD và thực tế tổ chức.

## 12. Phân tích sai lệch và nguyên nhân

Khi thời gian hoặc chi phí lệch khỏi dự kiến, phân loại để điều tra thay vì gắn ngay với năng suất cá nhân:

- Phạm vi công việc thay đổi hoặc khách yêu cầu thêm.
- Thiết bị/hiện trường khác thông tin ban đầu.
- Thiếu vật tư, cấp sai, chờ nhà cung cấp.
- Chờ khách, chờ tiếp cận hoặc chờ phê duyệt.
- Di chuyển, giao thông, địa bàn.
- Phối hợp nhiều người hoặc cần chuyên môn khác.
- Hỏng hóc phát sinh trong quá trình xử lý.
- Chất lượng đầu vào, công cụ hoặc thiết bị đo.
- Làm lại/bảo hành và nguyên nhân đã xác minh.
- Lỗi ghi nhận dữ liệu hoặc chứng từ trễ.
- Nguyên nhân khác, ghi mô tả và bằng chứng.

Phân biệt nguyên nhân đã xác minh, nguyên nhân nghi ngờ và chưa rõ. Không dùng chênh lệch actual-standard làm căn cứ phạt hoặc khấu trừ lương tự động.

## 13. Tiêu chí đánh giá pilot và cổng quyết định

Trước khi chạy pilot, doanh nghiệp phải xác nhận ngưỡng và người có thẩm quyền cho từng tiêu chí. GOV-03 không tự đặt số mục tiêu.

| Cổng | Câu hỏi đánh giá | Bằng chứng cần có | Quyết định có thể ghi |
|---|---|---|---|
| G0 — Readiness | Phạm vi, người tham gia, quyền dữ liệu, tiêu chí và cách dừng đã được duyệt chưa? | Pilot charter, phân quyền, danh sách dữ liệu | Cho phép bắt đầu / chưa cho phép |
| G1 — Data readiness | Có thể thu thập dữ liệu nhất quán và truy nguyên không? | Data dictionary, mẫu WO, chứng từ | Tiếp tục đo / điều chỉnh biểu mẫu |
| G2 — Process validation | Luồng AS-IS và ngoại lệ có phản ánh thực tế không? | Walk-through, hồ sơ trường hợp | Xác nhận / cần khảo sát thêm |
| G3 — Unit economics | Có đủ dữ liệu đáng tin cậy để tính giá vốn và lãi góp không? | Bảng tính có nguồn, xác nhận kế toán | Đủ căn cứ / chưa đủ căn cứ |
| G4 — Control validation | Phê duyệt, SoD, tiền, kho và audit trail có khả thi không? | Evidence, kiểm tra đối soát, ngoại lệ | Chấp nhận / cần kiểm soát bổ sung |
| G5 — Scale decision | Kết quả có thể mở rộng sang phạm vi khác không? | Báo cáo giới hạn mẫu, độ biến thiên, rủi ro | Mở rộng có điều kiện / pilot thêm / dừng |

Không tự gán kết quả “đạt” khi chưa có ngưỡng. Mỗi cổng cần có người quyết định, ngày, căn cứ và phạm vi. Nếu dữ liệu không đủ, kết luận phải là “chưa đủ bằng chứng”, không phải “đạt”.

### 13.1. Phiếu phê duyệt tiêu chí

| Tiêu chí | Định nghĩa/mẫu số | Ngưỡng được duyệt | Người phê duyệt theo role | Ngày hiệu lực | Nguồn/căn cứ |
|---|---|---|---|---|---|
| Tính đầy đủ dữ liệu | Chưa xác định | Chưa xác định | Chưa chỉ định | Chưa xác định | Chưa có |
| Độ tin cậy dữ liệu thời gian | Chưa xác định | Chưa xác định | Chưa chỉ định | Chưa xác định | Chưa có |
| Đối soát vật tư | Chưa xác định | Chưa xác định | Chưa chỉ định | Chưa xác định | Chưa có |
| Đối soát thu tiền | Chưa xác định | Chưa xác định | Chưa chỉ định | Chưa xác định | Chưa có |
| Căn cứ tính giá vốn | Chưa xác định | Chưa xác định | Chưa chỉ định | Chưa xác định | Chưa có |
| Chất lượng/nghiệm thu | Chưa xác định | Chưa xác định | Chưa chỉ định | Chưa xác định | Chưa có |
| An toàn và tuân thủ | Theo yêu cầu áp dụng đã xác minh | Chưa xác định | Chưa chỉ định | Chưa xác định | Chuyên môn cần rà soát |

## 14. Rủi ro pilot và biện pháp

| Rủi ro | Hệ quả | Kiểm soát |
|---|---|---|
| Chọn toàn WO dễ | Đánh giá quá lạc quan | Ghi tổng thể, phân tầng, nêu thiên lệch chọn mẫu |
| Nhân viên thay đổi hành vi do bị quan sát | Dữ liệu không phản ánh bình thường | Thông báo mục tiêu, không dùng pilot làm xếp hạng cá nhân |
| Thiếu timestamp | Không tính được thời gian đáng tin cậy | Ghi mức thiếu, thử phương pháp ghi nhận phù hợp, không tự nội suy |
| Vật tư xuất nhưng chưa dùng | Tăng sai giá vốn | Đối soát nhận/dùng/hoàn/hỏng |
| Thu tiền bị coi nhầm là doanh thu | Sai phân tích tài chính | Đối chiếu hợp đồng, hóa đơn và xác nhận kế toán |
| Chi phí chung bị bỏ qua | Nhầm lãi góp thành lợi nhuận | Báo cáo riêng WO, đội/khu vực, doanh nghiệp |
| Dữ liệu cá nhân lộ | Rủi ro pháp lý và niềm tin | Giả danh, tối thiểu hóa, phân quyền, lưu đúng nơi |
| Mẫu quá nhỏ/khác biệt | Suy rộng sai | Báo cáo số quan sát, cohort, phạm vi và giới hạn |
| Người tạo tự xác nhận | Thiếu kiểm soát | Phân tách người lập, kiểm tra, duyệt và đối soát |
| Policy thay đổi giữa pilot | Không so sánh được | Ghi version và ngày hiệu lực của từng policy |

## 15. Liên kết GOV-02 và Open Decisions

Sau pilot, mọi phát hiện phải liên kết với:
- Decision ID trong Open Decisions Register.
- QID và workshop liên quan trong GOV-02.
- Evidence ID trong Evidence Register.
- BP/BR/EXC/DOC/Role/APR/FR/NFR bị ảnh hưởng.
- Người xác nhận và trạng thái quyết định.

Không đóng OPEN chỉ vì có số liệu pilot. Dữ liệu chỉ là bằng chứng; quyết định vẫn cần người có thẩm quyền và rà soát chuyên môn.

## 16. Mẫu báo cáo kết quả pilot

1. Phạm vi thực tế và sai khác so với charter.
2. Tổng thể WO và phương pháp chọn mẫu.
3. Số WO quan sát, hoàn tất, loại khỏi phân tích và lý do.
4. Chất lượng dữ liệu: đầy đủ, thiếu, sửa đổi, mâu thuẫn.
5. Kết quả thời gian theo activity code và cohort.
6. Vật tư: cấp phát, nhận, dùng, hoàn, hỏng, chênh lệch.
7. Chi phí nhân công, chi phí trực tiếp và phương pháp tính.
8. Doanh thu thuần quản trị, lãi góp WO và giới hạn kế toán.
9. Chất lượng, nghiệm thu, bảo hành, khiếu nại, làm lại.
10. Kiểm soát tiền, kho, phê duyệt và SoD.
11. Khác biệt giữa nhóm/địa bàn/dịch vụ và yếu tố gây nhiễu.
12. Những kết luận có bằng chứng, giả thuyết và nội dung chưa xác minh.
13. Các quyết định OPEN được đề xuất cập nhật, kèm Evidence ID.
14. Khuyến nghị tiếp tục, điều chỉnh, mở rộng có điều kiện hoặc dừng; nêu người phê duyệt và căn cứ.

## 17. Bảo mật, lưu trữ và quyền truy cập

- Chỉ thu thập dữ liệu cần thiết và đã được cho phép.
- Dataset phân tích dùng mã giả danh cho khách, nhân viên, địa chỉ và thiết bị.
- Không đưa bảng lương định danh, số điện thoại, địa chỉ nhà, số tài khoản, giấy tờ cá nhân, ảnh nhận diện hoặc hợp đồng mật lên repository.
- Không lưu access token, mật khẩu, OTP hoặc API key trong biểu mẫu.
- Dữ liệu gốc lưu ở nơi doanh nghiệp phê duyệt; repository chỉ lưu tài liệu phương pháp và kết quả đã ẩn danh, được phép chia sẻ.
- Ghi rõ người sở hữu dữ liệu, mục đích, người truy cập, thời hạn lưu và quy trình hủy.
- Nếu quyền xử lý/chia sẻ chưa rõ, không thu thập bản dữ liệu đó; chuyển đầu mối bảo vệ dữ liệu/pháp chế.

## 18. Đầu ra và tiêu chí hoàn tất GOV-03

GOV-03 chỉ được coi là hoàn tất về mặt chuẩn bị khi:
- Có Pilot Charter được doanh nghiệp phê duyệt.
- Có phạm vi, đơn vị phân tích, cách chọn mẫu và tiêu chí dừng rõ ràng.
- Có người chịu trách nhiệm theo vai trò và người phê duyệt.
- Có data dictionary, biểu mẫu và nơi lưu dữ liệu được duyệt.
- Có phương pháp tính thời gian, vật tư, chi phí và lãi góp được vận hành/kế toán chấp thuận.
- Có tiêu chí đánh giá được phê duyệt trước khi chạy.
- Có cơ chế bảo mật và xử lý dữ liệu.
- Có báo cáo pilot dựa trên quan sát thực tế và bằng chứng truy nguyên.

Hiện tại các điều kiện trên chưa được xác nhận. Tài liệu này là kế hoạch và biểu mẫu, không phải báo cáo pilot đã thực hiện.

## 19. Tài liệu liên quan

- [GOV-01 — Kế hoạch xác nhận nghiệp vụ](decision-workshop-plan.md)
- [GOV-02 — Bộ công cụ khảo sát AS-IS/TO-BE](11-as-is-to-be-discovery-kit.md)
- [Open Decisions Register](open-decisions-register.md)
- [BA-08 — Functional và Non-functional Requirements](08-functional-and-non-functional-requirements.md)
- [BA-09 — Requirements Traceability Matrix](09-requirements-traceability-matrix.md)
- [RSH-01 — Nghiên cứu thị trường và mô hình vận hành](research/01-vietnam-field-service-market-and-operating-model.md)
- [QA-BA-01 — Rà soát tính nhất quán](10-document-consistency-audit.md)
- [SYSTEM_MAP](../SYSTEM_MAP.md)

## 20. Lịch sử phiên bản

| Phiên bản | Ngày | Nội dung |
|---|---|---|
| 0.1 | 25/12/2026 | Tạo kế hoạch khảo sát thực địa, phương pháp đo unit economics, biểu mẫu dữ liệu và cổng đánh giá pilot |
