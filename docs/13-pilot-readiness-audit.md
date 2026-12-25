# QA-BA-02 — Rà soát mức sẵn sàng của GOV-03

- Mã tài liệu: QA-BA-02
- Phiên bản: 0.1
- Ngày rà soát: 25/12/2026
- Trạng thái: Đã rà soát cấu trúc và tính nhất quán tài liệu; chưa có pilot thực tế
- Phạm vi: GOV-03, GOV-02, GOV-01, RSH-01 phiên bản 1.9, BA-08, BA-09, Open Decisions Register, README và SYSTEM_MAP
- Phương pháp: Fetch tài liệu trên nhánh main; kiểm tra cấu trúc, liên kết, công thức/định nghĩa, trường dữ liệu và tuyên bố về trạng thái thực hiện

## 1. Mục đích và giới hạn

QA-BA-02 kiểm tra GOV-03 có đủ cấu trúc để làm kế hoạch chuẩn bị pilot hay không, đồng thời xác định điều kiện còn thiếu trước khi triển khai. Đây không phải kết quả pilot, kiểm toán tài chính, kiểm toán pháp lý, xác nhận của doanh nghiệp hoặc kiểm thử phần mềm.

## 2. Kết quả kiểm tra cấu trúc

| Hạng mục | Kết quả |
|---|---|
| File GOV-03 | docs/12-field-pilot-validation-plan.md |
| Phiên bản | 0.1 |
| Dung lượng | 428 dòng |
| Heading | 34 heading cấp 1–3 |
| Các mục chính | Đủ 20 mục từ mục tiêu đến lịch sử phiên bản |
| Dòng bảng Markdown không đóng bằng dấu `|` | 0 trong lượt kiểm tra cấu trúc |
| Liên kết README | Có |
| Liên kết SYSTEM_MAP | Có |
| Trạng thái pilot | Ghi rõ chưa triển khai, chưa có số liệu thực tế |
| Tiêu chí số | Không tự đặt cỡ mẫu, thời lượng, ngưỡng KPI hoặc ngưỡng go/no-go |

## 3. Nội dung đã có trong GOV-03

- Đơn vị phân tích: WO, hạng mục, nhân viên, đội/ca/khu vực, khách/địa điểm/thiết bị và giao dịch tài chính.
- Phiếu xác định phạm vi, nhóm tham gia, người phê duyệt, quyền dữ liệu và tiêu chí dừng.
- Nguyên tắc chọn mẫu có phân tầng và ghi nhận thiên lệch.
- Danh mục dữ liệu cốt lõi và từ điển hoạt động TRAVEL, WAIT, INSPECT, WORK, TEST, CUSTOMER_CONFIRM, BREAK, ADMIN, TRAINING, REWORK.
- Phương pháp đo thời gian, vật tư, chi phí nhân công, chi phí trực tiếp, doanh thu thuần quản trị và lãi góp.
- Phân biệt hiệu quả WO, đội/khu vực và doanh nghiệp.
- Chỉ số pilot có định nghĩa, mẫu số và nguồn dữ liệu cần chốt.
- Mẫu ghi nhận WO, nhật ký thời gian, đối soát vật tư và bảng tính giá vốn.
- Kiểm tra chất lượng dữ liệu, đối chiếu độc lập và phân tích sai lệch.
- Cổng G0–G5, phiếu phê duyệt tiêu chí, rủi ro, bảo mật và mẫu báo cáo kết quả.

## 4. Kiểm tra tính nhất quán nghiệp vụ

| Chủ đề | Đối chiếu | Kết quả/giới hạn |
|---|---|---|
| Mô hình đội nội bộ | Mô hình nền tảng ServiceFlow và RSH-01 | Phù hợp; nhà thầu/đối tác không bị đưa thành mô hình mặc định |
| Thời gian thực tế và định mức | Quy tắc BR-023 và nghiên cứu RSH-01 | Có tách actual/standard; không dùng chênh lệch tự động phạt nhân viên |
| Vật tư | BA-03, BA-04, BA-06 và RSH-01 | Có phân biệt xuất, nhận, dùng, hoàn, hỏng; không đồng nhất xuất kho với tiêu hao |
| Thu trước và doanh thu | Business Rules và RSH-01 phần tài chính | Có cảnh báo tách tiền thu, doanh thu, khoản thu hộ; cần kế toán xác nhận từng tình huống |
| Nhân công trực tiếp | RSH-01 về unit economics | Có công thức tham khảo; đơn giá lao động/giờ và phân bổ chi phí chung vẫn cần kế toán/HR phê duyệt |
| Lãi góp | RSH-01 và mô hình chi phí WO | Tách lãi góp khỏi lợi nhuận doanh nghiệp |
| Bảo hành/làm lại | BA-05, BA-06, BA-08 | Có liên kết WO gốc, nguyên nhân và chi phí; chưa có policy doanh nghiệp |
| NFR, bảo mật và dữ liệu | BA-08, GOV-02 | Có yêu cầu tối thiểu hóa/giả danh và nơi lưu được duyệt; chưa có data owner/retention được xác nhận |

## 5. Điểm cần làm rõ trước khi áp dụng

| Mã | Nội dung | Điều kiện cần xử lý |
|---|---|---|
| PILOT-001 | Activity code và quy ước tính giờ trực tiếp | HR, vận hành và kế toán thống nhất hoạt động nào tính trực tiếp, hoạt động nào phân bổ riêng |
| PILOT-002 | Đơn giá chi phí lao động/giờ | Kế toán/HR phê duyệt kỳ tính, thành phần chi phí, giờ hữu ích và phương pháp phân bổ |
| PILOT-003 | Tuyến đi phục vụ nhiều WO | Kế toán xác nhận cách phân bổ chi phí tuyến, không phân bổ tùy ý |
| PILOT-004 | Định nghĩa cohort và mẫu số KPI | Chủ sở hữu nghiệp vụ chốt điều kiện đủ dữ liệu, ngoại lệ và kỳ đo trước khi báo cáo |
| PILOT-005 | Tiêu chí nghiệm thu và first-time completion | Chủ sở hữu chất lượng/vận hành xác nhận tiêu chí và trường hợp loại trừ |
| PILOT-006 | Dữ liệu tài chính | Kế toán xác nhận doanh thu quản trị, thu trước, giảm trừ, thu hộ, hóa đơn và chi phí |
| PILOT-007 | Chọn mẫu và cỡ mẫu | Người phụ trách phương pháp thống kê/đơn vị vận hành chọn theo tổng thể và biến thiên thực tế |
| PILOT-008 | Quyền xử lý và lưu dữ liệu | Doanh nghiệp chỉ định data owner, mục đích, quyền truy cập, nơi lưu và retention |
| PILOT-009 | Ngưỡng đánh giá G0–G5 | Chủ sở hữu/ban có thẩm quyền phê duyệt trước khi pilot |
| PILOT-010 | Ảnh hưởng đến đánh giá nhân viên | Có văn bản nêu mục đích đo cải tiến quy trình, không dùng số liệu pilot đơn lẻ để xếp hạng/khấu trừ |

## 6. Liên kết với quyết định đang mở

GOV-03 cung cấp phương pháp và biểu mẫu, không đóng các mục OPEN. Các nhóm quyết định phụ thuộc dữ liệu pilot gồm:

- RSH-OPEN-008: phân loại giờ trực tiếp, di chuyển, chờ, đào tạo và làm thêm.
- RSH-OPEN-009: định mức thời gian và công suất bình thường.
- RSH-OPEN-010: phân bổ chi phí tuyến đi nhiều WO.
- RSH-OPEN-011 và RSH-OPEN-018: chi phí chung và năng lực nhàn rỗi.
- RSH-OPEN-012 và RSH-OPEN-021: chi phí bảo hành/làm lại.
- RSH-OPEN-019: ngưỡng lãi góp, điểm hòa vốn và tiêu chí nhận/từ chối việc.
- RSH-OPEN-022: cỡ mẫu, thời gian pilot và tiêu chí mở rộng.

Các mục trên vẫn OPEN cho tới khi có dữ liệu, người có thẩm quyền, căn cứ và quyết định. GOV-03 không thay thế bằng chứng pilot.

## 7. Blocker và điều kiện trước khi chạy pilot

Chưa đủ điều kiện chạy pilot chính thức vì chưa có bằng chứng về:

1. Phạm vi, đơn vị/địa bàn, dịch vụ, nhóm khách, đội và thời gian pilot đã được phê duyệt.
2. Người bảo trợ, điều phối, người cung cấp dữ liệu, người xác nhận và người phê duyệt.
3. Quyền xử lý dữ liệu và nơi lưu được doanh nghiệp chấp thuận.
4. Quy tắc thời gian, đơn giá nhân công/giờ và phân bổ chi phí được HR/kế toán thống nhất.
5. Định nghĩa KPI, mẫu số, tiêu chí chọn mẫu và ngưỡng G0–G5 được duyệt.
6. Bộ chứng từ/dữ liệu thực tế đủ để đối chiếu WO, vật tư, thu chi, nghiệm thu và hậu mãi.

Các blocker này tương ứng với AUD-010 trong QA-BA-01 và các OPEN liên quan. Không thể khắc phục bằng cách tự điền dữ liệu giả hoặc tự đặt KPI.

## 8. Kết luận

GOV-03 **đủ cấu trúc ở mức kế hoạch chuẩn bị pilot**: đã có đơn vị phân tích, phương pháp đo, biểu mẫu, kiểm soát dữ liệu và cổng quyết định. Tuy nhiên, **chưa đủ điều kiện triển khai pilot thực tế** do chưa có phạm vi và phê duyệt của doanh nghiệp, dữ liệu vận hành, phương pháp costing được xác nhận và tiêu chí đánh giá được duyệt.

Kết luận này không làm thay đổi trạng thái QA-BA-01: ServiceFlow vẫn chưa đủ điều kiện bắt đầu BA-10. Cần tổ chức GOV-01/GOV-02, thu thập dữ liệu thực tế và giải quyết các blocker trước.

## 9. Lịch sử phiên bản

| Phiên bản | Ngày | Nội dung |
|---|---|---|
| 0.1 | 25/12/2026 | Rà soát cấu trúc GOV-03, đối chiếu nghiệp vụ, ghi nhận blocker và điều kiện trước pilot |
