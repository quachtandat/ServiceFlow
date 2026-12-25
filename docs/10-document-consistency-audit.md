# 10. Rà soát tính nhất quán bộ tài liệu BA

- Mã tài liệu: QA-BA-01
- Tên hệ thống: ServiceFlow
- Phiên bản: 0.1
- Ngày rà soát: 25/12/2026
- Trạng thái: Rà soát cấu trúc và truy vết tài liệu; chưa phải xác nhận nghiệp vụ của doanh nghiệp
- Phạm vi: BA-01 đến BA-09, Open Decisions Register, GOV-01 và RSH-01 phiên bản 1.9
- Phương pháp: Đọc nội dung repository trên nhánh main, kiểm tra mã định danh, số lượng, tham chiếu chéo, trạng thái và các tuyên bố về kiểm thử

## 1. Mục đích

Tài liệu ghi nhận kết quả rà soát tính nhất quán giữa các tài liệu nghiệp vụ ServiceFlow trước khi xem xét baseline và chuyển sang BA-10. Đây là kiểm tra tài liệu, không phải kiểm toán độc lập, xác nhận của doanh nghiệp hoặc kiểm thử phần mềm.

## 2. Kết quả kiểm tra cấu trúc và mã định danh

| Nhóm | Số lượng đã ghi nhận | Kết quả rà soát |
|---|---:|---|
| Business Process | 9 quy trình | Phù hợp danh mục BP-01 đến BP-09 trong bộ tài liệu |
| Business Rules | 99 quy tắc | Danh mục BR-001 đến BR-099 |
| Exception Handling | 21 tình huống | Danh mục EXC-001 đến EXC-021 |
| Document Catalogue | 42 loại hồ sơ/chứng từ | Danh mục DOC-001 đến DOC-042 |
| Approval Matrix | 28 điểm | Danh mục APR-001 đến APR-028 |
| Separation of Duties | 13 nhóm | Danh mục SOD-001 đến SOD-013 |
| Functional Requirements | 62 yêu cầu | FR-001 đến FR-062 |
| Non-functional Requirements | 25 yêu cầu | NFR-001 đến NFR-025 |
| Open Decisions Register | 153 mục BA-01 đến BA-09 | 15 mục OPEN chung và 138 mục theo nhóm ROLE/BP/BR/EXC/DOC/APR/NFR/TRACE |
| Test case dự kiến | 87 yêu cầu được truy vết | Trạng thái thực thi vẫn NOT RUN; chưa có ứng dụng để kiểm thử |

Các mã tài liệu là mã định danh trong dự án. Mã DOC không tự biến biểu mẫu thành chứng từ pháp định; tính bắt buộc, hình thức, chữ ký, lưu trữ và thời điểm lập phải được chuyên môn phù hợp xác nhận.

## 3. Kết quả truy vết

### 3.1. Yêu cầu chức năng và phi chức năng

- BA-08 có 62 FR và 25 NFR.
- BA-09 có dòng truy vết tương ứng cho toàn bộ 62 FR và 25 NFR.
- Các liên kết từ yêu cầu đến BP, BR, EXC, DOC, Role và APR cần tiếp tục được rà soát khi từng policy được doanh nghiệp xác nhận.
- Mã test trong BA-09 là kế hoạch kiểm thử, không phải kết quả test.

### 3.2. Quy tắc, ngoại lệ và chứng từ

- BA-04 chia 99 BR thành các nhóm nghiệp vụ từ khách hàng/báo giá đến dữ liệu/tích hợp.
- BA-05 mô tả 21 ngoại lệ và liên kết tới quy trình liên quan.
- BA-06 có 42 loại hồ sơ/chứng từ; cùng một loại hồ sơ có thể xuất hiện ở nhiều bước quy trình, do đó số lần xuất hiện trong bảng luồng không đồng nghĩa số loại DOC duy nhất.
- Không phát hiện tham chiếu mã nguồn bị thiếu trong lượt kiểm tra liên kết chéo đã thực hiện. Đây chưa phải kiểm tra ngữ nghĩa đầy đủ từng câu.

### 3.3. RACI, Approval và SoD

- BA-07 có 28 điểm phê duyệt và 13 nhóm SoD.
- Tài liệu đã nêu hạn mức, quyền ký và ủy quyền là nội dung chờ doanh nghiệp xác nhận.
- Cần kiểm tra lại RACI theo cơ cấu tổ chức thực tế, đặc biệt trường hợp một người kiêm nhiều vai trò và quy trình xử lý khi không thể phân tách nhiệm vụ.

## 4. Phân loại trạng thái xác nhận

Không được hiểu rằng tài liệu đã được rà soát cấu trúc đồng nghĩa toàn bộ nghiệp vụ đã được doanh nghiệp phê duyệt.

- CONFIRMED trong catalogue phản ánh quyết định đã chốt trong phạm vi phân tích; vẫn cần người có thẩm quyền của doanh nghiệp xác nhận chính thức nếu áp dụng thành policy.
- PROPOSED là biện pháp hoặc yêu cầu đề xuất.
- PENDING phụ thuộc thông tin và quyết định vận hành chưa được cung cấp.
- LEGAL-REVIEW cần chuyên gia phù hợp rà soát pháp lý/kế toán/nhân sự/dữ liệu.
- OPEN trong sổ quyết định chỉ được đóng khi có nội dung quyết định, người xác nhận, ngày xác nhận, phạm vi, ngày hiệu lực và bằng chứng.

GOV-01 là kế hoạch workshop đề xuất, không phải biên bản họp. Chưa có bằng chứng trong repository cho thấy các workshop đã diễn ra hoặc các quyết định OPEN đã được doanh nghiệp xác nhận.

## 5. Các điểm cần xử lý trước BA-10

| Mã | Vấn đề | Điều kiện cần có |
|---|---|---|
| AUD-001 | Chưa xác định chính xác ngành dịch vụ và danh mục dịch vụ kinh doanh | Danh mục dịch vụ thực tế, phạm vi kỹ thuật, đơn vị tính và loại khách hàng |
| AUD-002 | Chưa xác nhận cơ cấu và quy mô vận hành | Chi nhánh/khu vực, số đội, số kỹ thuật viên, ca làm, vai trò kiêm nhiệm |
| AUD-003 | Chưa baseline chính sách giá và báo giá | Bảng giá, cấu phần giá, phí khảo sát/di chuyển, miễn giảm, thẩm quyền |
| AUD-004 | Chưa baseline nhân sự và lương | Cách tính lương, phụ cấp, thưởng, làm thêm, chấm công, phê duyệt |
| AUD-005 | Chưa baseline kho và mua hàng | Cấu trúc kho, danh mục vật tư, cấp phát, hoàn trả, kiểm kê, hạn mức |
| AUD-006 | Chưa baseline thu chi và kế toán | Thu trước/thu sau, tiền mặt theo ca/khu vực, đối soát, công nợ, tạm ứng, hóa đơn |
| AUD-007 | Chưa baseline bảo hành và chất lượng | Thời hạn, phạm vi, điều kiện loại trừ, xử lý làm lại, trách nhiệm và chi phí |
| AUD-008 | Chưa xác nhận quyền hạn thực tế | Người ký, người duyệt, hạn mức, ủy quyền và quy tắc SoD |
| AUD-009 | Chưa xác nhận tích hợp và NFR | Hệ thống ngoài, quy mô dữ liệu/người dùng, offline, bảo mật, lưu trữ, backup/restore |
| AUD-010 | Chưa có dữ liệu pilot để hiệu chỉnh KPI và unit economics | Work Order thực tế, thời gian, chi phí, vật tư, di chuyển, thu tiền, bảo hành và làm lại |

Các vấn đề trên không được tự giải quyết bằng giả định kỹ thuật hoặc tự đặt giá trị mặc định.

## 6. Điều kiện kiểm soát trước khi chuyển BA-10

Chỉ bắt đầu thiết kế mô hình dữ liệu và kỹ thuật sau khi:

1. Chủ sở hữu nghiệp vụ xác nhận phạm vi và danh mục dịch vụ.
2. Các quyết định trọng yếu về vận hành, nhân sự, kho, tài chính, giá, bảo hành và phân quyền có người xác nhận và bằng chứng.
3. Các nội dung pháp lý/kế toán/nhân sự/dữ liệu được chuyên môn phù hợp rà soát.
4. BA-01 đến BA-09 được cập nhật theo các quyết định đã chốt.
5. BA-09 truy vết đầy đủ thay đổi và test case cần thiết.
6. Open Decisions Register phản ánh đúng các mục OPEN, IN REVIEW, CONFIRMED, DEFERRED hoặc REJECTED cùng lịch sử.
7. Có tiêu chí baseline được chủ sở hữu nghiệp vụ chấp thuận.

## 7. Giới hạn của lượt rà soát

- Đã đọc các tài liệu trong phạm vi nêu ở đầu tài liệu trên nhánh main.
- Đã kiểm tra các mã và số lượng danh mục theo nội dung repository.
- Chưa có dữ liệu vận hành thực tế, biên bản workshop, quy chế nội bộ hoặc xác nhận chính thức của doanh nghiệp.
- Chưa chạy test phần mềm vì repository chưa có source code ứng dụng.
- Chưa thực hiện kiểm tra pháp lý độc lập toàn bộ 122 nguồn trong RSH-01.
- Chưa xác minh từng đường dẫn nguồn còn truy cập được tại thời điểm sử dụng.
- Không thể kết luận thiết kế nghiệp vụ đã sẵn sàng triển khai chỉ từ kết quả kiểm tra cấu trúc tài liệu.

## 8. Kết luận

Bộ tài liệu đã có cấu trúc BA tương đối đầy đủ để tổ chức workshop xác nhận nghiệp vụ và truy vết thay đổi. Tuy nhiên, trạng thái hiện tại vẫn là bộ tài liệu phân tích/đề xuất. Các chính sách doanh nghiệp, quyền phê duyệt, cấu hình tài chính, nhân sự, kho, bảo hành và NFR chưa được xác nhận đầy đủ.

**Kết luận kiểm soát: Chưa đủ điều kiện bắt đầu BA-10.** Bước tiếp theo là tổ chức các phiên GOV-01, thu thập bằng chứng AS-IS, thống nhất TO-BE và cập nhật tài liệu theo từng quyết định có thẩm quyền.

## 9. Lịch sử phiên bản

| Phiên bản | Ngày | Nội dung |
|---|---|---|
| 0.1 | 25/12/2026 | Tạo báo cáo rà soát cấu trúc, mã định danh, truy vết, trạng thái xác nhận và điều kiện trước BA-10 |
