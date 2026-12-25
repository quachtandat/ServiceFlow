# GOV-04 — Bộ biểu mẫu ghi nhận dữ liệu vận hành và tài chính

- Mã tài liệu: GOV-04
- Phiên bản: 0.1
- Ngày lập: 25/12/2026
- Trạng thái: Bộ biểu mẫu đề xuất để khảo sát; chưa được doanh nghiệp phê duyệt hoặc sử dụng trong giao dịch thật
- Phạm vi: Work Order, thời gian nhân sự, vật tư, thu tiền, bàn giao tiền, chuyển khoản, tạm ứng, mua hàng, công nợ và giá vốn
- Phụ thuộc: GOV-01, GOV-02, GOV-03, BA-02 đến BA-09, RSH-01, QA-BA-01 và QA-BA-02
- Mô hình vận hành: Doanh nghiệp trực tiếp quản lý đội kỹ thuật viên

## 1. Mục tiêu và nguyên tắc sử dụng

GOV-04 cung cấp các biểu mẫu có cấu trúc để người khảo sát ghi nhận giao dịch và bằng chứng trong quá trình tìm hiểu AS-IS hoặc pilot. Biểu mẫu giúp chuẩn hóa cách ghi nhận, không thay thế chứng từ kế toán, phiếu kho, hợp đồng, bảng lương, biên bản nghiệm thu hay biểu mẫu pháp định của doanh nghiệp.

Nguyên tắc bắt buộc:

1. Ghi đúng dữ liệu quan sát được; không điền giả định thành dữ liệu thật.
2. Mỗi dòng giao dịch phải có mã tham chiếu và Evidence ID hoặc lý do chưa có bằng chứng.
3. Phân biệt ngày phát sinh, ngày ghi nhận, ngày phê duyệt và ngày đối soát.
4. Không ghi đè bản ghi gốc; sửa sai bằng correction log có lý do và người xác nhận.
5. Phân biệt khoản phải thu, khoản đã thu, tiền đang giữ, tiền đã bàn giao và tiền đã được đối soát.
6. Phân biệt vật tư xuất kho, nhân viên xác nhận nhận, sử dụng, hoàn trả và hỏng.
7. Phân biệt giờ làm thực tế, giờ trực tiếp trên WO, di chuyển, chờ, nghỉ, đào tạo và hoạt động chung.
8. Không tự đặt định khoản, thời điểm ghi nhận doanh thu, thuế, tỷ lệ phân bổ hoặc cách tính lương. Các nội dung đó do người có chuyên môn và thẩm quyền xác nhận.
9. Chỉ thu thập dữ liệu tối thiểu cần thiết; dùng mã giả danh trong bản phân tích.
10. Không đưa dữ liệu cá nhân, bảng lương định danh, số tài khoản, hợp đồng mật hoặc chứng từ gốc chưa được phép lên repository.

## 2. Quy ước mã và trạng thái

### 2.1. Mã tham chiếu đề xuất

| Đối tượng | Tiền tố đề xuất | Ví dụ |
|---|---|---|
| Đợt khảo sát/pilot | PIL | PIL-001 |
| Work Order giả danh | WO | WO-P001 |
| Khách hàng giả danh | CUS | CUS-P001 |
| Địa điểm giả danh | LOC | LOC-P001 |
| Thiết bị giả danh | AST | AST-P001 |
| Nhân viên giả danh | EMP | EMP-P001 |
| Giao dịch thu | REC | REC-P001 |
| Bàn giao tiền mặt | CSH | CSH-P001 |
| Giao dịch ngân hàng | BNK | BNK-P001 |
| Tạm ứng/hoàn ứng | ADV | ADV-P001 |
| Yêu cầu mua hàng | PR | PR-P001 |
| Đơn mua hàng | PO | PO-P001 |
| Phiếu nhận hàng | GRN | GRN-P001 |
| Giao dịch vật tư | MAT | MAT-P001 |
| Bằng chứng | EVD | EVD-P001 |
| Điều chỉnh dữ liệu | COR | COR-P001 |

Đây là mã phục vụ khảo sát, không phải mã chứng từ pháp định hoặc mã bắt buộc của phần mềm tương lai. Mã thật của doanh nghiệp được lưu trong hệ thống dữ liệu gốc có kiểm soát; bản khảo sát dùng mã giả danh và bảng ánh xạ riêng, hạn chế truy cập.

### 2.2. Trạng thái ghi nhận

| Trạng thái | Ý nghĩa |
|---|---|
| DRAFT | Đang nhập, chưa được rà soát |
| RECORDED | Đã ghi nhận từ nguồn được nêu |
| EVIDENCE_PENDING | Chưa có bằng chứng hỗ trợ |
| REVIEW_REQUIRED | Có mâu thuẫn hoặc cần xác minh |
| VERIFIED | Đã được vai trò phù hợp xác nhận |
| REJECTED | Bản ghi không được chấp nhận; giữ lại lý do và dấu vết |
| SUPERSEDED | Có bản ghi thay thế; không xóa bản cũ |

VERIFIED chỉ có nghĩa dữ liệu đã được xác minh trong phạm vi khảo sát; không đồng nghĩa giao dịch được hạch toán hoặc phê duyệt pháp lý.

## 3. Evidence Register — Sổ đăng ký bằng chứng

Dùng một dòng cho mỗi file, chứng từ, bản ghi hệ thống, quan sát hoặc xác nhận phỏng vấn. Không nhúng file nhạy cảm vào repository.

| Evidence ID | Loại nguồn | Mã tham chiếu gốc/giả danh | Ngày chứng từ/sự kiện | Phiên bản | Nguồn cung cấp theo role | Người kiểm tra theo role | Phạm vi sử dụng được phép | Vị trí lưu bảo mật | Trạng thái |
|---|---|---|---|---|---|---|---|---|---|
| EVD-P001 | Chưa điền | Chưa điền | Chưa điền | Chưa điền | Chưa điền | Chưa điền | Chưa điền | Chưa điền | DRAFT |

### 3.1. Phân loại bằng chứng

- DOC: chứng từ hoặc tài liệu có sẵn.
- SYS: dữ liệu trích xuất từ phần mềm/hệ thống.
- OBS: quan sát trực tiếp quy trình.
- INT: phỏng vấn/xác nhận của người tham gia.
- CALC: kết quả tính từ dữ liệu nguồn, phải lưu công thức và input.
- EXT: nguồn bên ngoài, ghi rõ tổ chức, URL, ngày truy cập và giới hạn.

### 3.2. Quy tắc đánh giá

- Bằng chứng gốc có thể xác nhận một phần dữ liệu nhưng không tự chứng minh toàn bộ quy trình.
- Phỏng vấn là bằng chứng về lời trình bày, không mặc nhiên thay thế chứng từ giao dịch.
- Ảnh chụp màn hình cần ghi hệ thống, thời điểm, bộ lọc và người trích xuất.
- Bản xuất Excel cần giữ tên báo cáo, kỳ dữ liệu, điều kiện lọc và thời điểm xuất.
- Nếu hai nguồn mâu thuẫn, giữ cả hai Evidence ID và tạo discrepancy record; không tự chọn nguồn thuận tiện.
- Ghi rõ bằng chứng có bị che, thiếu trang, thiếu chữ ký hoặc chưa thể xác thực hay không.

## 4. Biểu mẫu hồ sơ Work Order và thay đổi phạm vi

### 4.1. Work Order Header

| Trường | Giá trị |
|---|---|
| Pilot ID | Chưa điền |
| WO ID giả danh | Chưa điền |
| Customer ID giả danh | Chưa điền |
| Location ID giả danh | Chưa điền |
| Asset ID giả danh | Chưa điền |
| Nhóm dịch vụ | Chưa điền |
| Nguồn tiếp nhận | Chưa điền |
| Ngày/giờ tiếp nhận | Chưa điền |
| Ngày/giờ hẹn | Chưa điền |
| Ngày/giờ phân công | Chưa điền |
| Đội và nhân viên giả danh | Chưa điền |
| Mức độ/độ phức tạp theo cách phân loại hiện tại | Chưa điền |
| Trạng thái hiện tại | Chưa điền |
| Ngày/giờ hoàn tất | Chưa điền |
| Kết quả nghiệm thu | Chưa điền |
| Evidence IDs | Chưa điền |
| Dữ liệu thiếu/ghi chú | Chưa điền |

### 4.2. Phạm vi công việc và version báo giá

| WO ID | Version | Ngày tạo | Hạng mục/mô tả | Giá trị | Trạng thái khách chấp thuận | Thời điểm chấp thuận | Người xác nhận theo role | Evidence ID |
|---|---|---|---|---:|---|---|---|---|
| Chưa điền | V1 | Chưa điền | Chưa điền | | Chưa xác minh | | | |

Không ghi đè version báo giá cũ. Mỗi phát sinh phải chỉ ra hạng mục thay đổi, lý do, ảnh hưởng giá/thời gian/vật tư và bằng chứng khách đã chấp thuận trước khi thực hiện theo quy trình áp dụng.

### 4.3. Lịch sử trạng thái WO

| Event ID | WO ID | Trạng thái trước | Trạng thái sau | Thời điểm | Người thực hiện theo role | Lý do | Evidence ID |
|---|---|---|---|---|---|---|---|
| Chưa điền | Chưa điền | | | | | | |

## 5. Biểu mẫu thời gian và hoạt động nhân sự

### 5.1. Nhật ký hoạt động theo nhân viên

| Event ID | WO ID | Employee ID giả danh | Activity code | Bắt đầu | Kết thúc | Phút | Ca/ngày làm | Lý do chờ/phát sinh | Nguồn xác nhận | Evidence ID |
|---|---|---|---|---|---|---:|---|---|---|---|
| Chưa điền | Chưa điền | Chưa điền | Chưa điền | | | | | | | |

Activity code tham chiếu GOV-03: TRAVEL, WAIT, INSPECT, WORK, TEST, CUSTOMER_CONFIRM, BREAK, ADMIN, TRAINING, REWORK. Nếu doanh nghiệp có cách phân loại khác, ghi cả mã gốc và mã mapping; không tự đổi ý nghĩa.

### 5.2. Tổng hợp thời gian theo WO/người

| WO ID | Employee ID | TRAVEL phút | WAIT phút | INSPECT phút | WORK phút | TEST phút | CUSTOMER_CONFIRM phút | REWORK phút | Tổng thời gian có dữ liệu | Thiếu dữ liệu |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| Chưa điền | Chưa điền | | | | | | | | | |

Không mặc định tổng thời gian hiện diện là giờ trực tiếp. Việc phân loại hoạt động vào thời gian tính lương, làm thêm, giá vốn hoặc chi phí chung phải được HR/kế toán xác nhận.

### 5.3. Nhật ký chấm công/ca làm ở mức cần thiết

| Employee ID giả danh | Ngày | Ca theo lịch | Giờ bắt đầu thực tế | Giờ kết thúc thực tế | Nghỉ | Làm thêm được ghi nhận | Điều chỉnh | Nguồn dữ liệu | Người xác nhận role |
|---|---|---|---|---|---:|---:|---|---|---|
| Chưa điền | | | | | | | | | |

Không thu bảng lương định danh nếu không cần cho mục tiêu khảo sát. Nếu cần tính đơn giá lao động, HR/kế toán cung cấp dữ liệu tổng hợp hoặc mã hóa phù hợp và xác nhận phương pháp.

## 6. Biểu mẫu vật tư và kho

### 6.1. Vòng đời vật tư theo WO

| MAT ID | WO ID | Mã vật tư giả danh | ĐVT | Yêu cầu | Duyệt | Xuất | Nhận | Dùng | Hoàn tốt | Hỏng | Thu hồi | Chênh lệch | Evidence IDs |
|---|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|
| Chưa điền | Chưa điền | Chưa điền | | | | | | | | | | | |

### 6.2. Bàn giao kho/xe/đội

| Handover ID | Ngày giờ | Kho giao | Người giao role/ID | Người nhận role/ID | Mã vật tư | Số lượng | Tình trạng | WO hoặc kho đích | Xác nhận hai bên | Evidence ID |
|---|---|---|---|---|---|---:|---|---|---|---|
| Chưa điền | | | | | | | | | | |

### 6.3. Kiểm kê và chênh lệch

| Count ID | Kho/xe/đội giả danh | Mã vật tư | Tồn sổ | Tồn thực tế | Chênh lệch | Đơn vị tính | Nguyên nhân sơ bộ | Nguyên nhân xác minh | Người kiểm đếm | Người duyệt theo role | Evidence ID |
|---|---|---|---:|---:|---:|---|---|---|---|---|---|
| Chưa điền | | | | | | | | | | | |

Không ghi nhận chênh lệch là lỗi cá nhân khi chưa điều tra luân chuyển, hàng đang đi đường, cấp phát chưa cập nhật, sai đơn vị tính, vật tư thu hồi hoặc sai sót chứng từ. Không tự động trừ lương.

## 7. Biểu mẫu thu tiền khách hàng

### 7.1. Khoản phải thu và lịch sử thu

| Receivable ID | WO ID | Customer ID | Căn cứ khoản phải thu | Số tiền được duyệt | Ngày đến hạn | Trạng thái | Evidence ID |
|---|---|---|---|---:|---|---|---|
| Chưa điền | Chưa điền | Chưa điền | | | | | |

| Receipt ID | Receivable ID | WO ID | Ngày giờ thu | Số tiền | Phương thức | Người thu role/ID | Người nộp/đối tác thanh toán giả danh | Mã giao dịch tham chiếu | Trạng thái xác nhận | Evidence ID |
|---|---|---|---|---:|---|---|---|---|---|---|
| Chưa điền | | | | | | | | | | |

Một khoản phải thu có thể được thanh toán nhiều lần. Không ghi đè số tiền phải thu ban đầu; ghi từng lần thu, giảm trừ, hoàn tiền và số dư theo từng sự kiện.

### 7.2. Phân biệt tiền thu trước và tiền sau nghiệm thu

| Receipt ID | WO ID | Thu trước/trong/sau dịch vụ | Điều khoản/căn cứ | Đã có hóa đơn? | Tham chiếu hóa đơn | Trạng thái nghiệm thu | Phân loại kế toán do kế toán xác nhận | Evidence ID |
|---|---|---|---|---|---|---|---|---|
| Chưa điền | | | | | | | Chưa xác minh | |

Không kết luận mọi khoản thu trước đều là doanh thu hoặc đều là tiền đặt cọc được miễn lập hóa đơn. Ghi nhận thời điểm thu, bản chất khoản thu, loại dịch vụ, điều khoản và chuyển kế toán/đại lý thuế xác nhận quy định áp dụng.

## 8. Biểu mẫu bàn giao và đối soát tiền mặt

### 8.1. Phiếu ghi nhận tiền kỹ thuật viên đang giữ

| Cash Holding ID | Ngày giờ thu | Employee ID | WO ID | Receipt ID | Số tiền theo chứng từ | Số tiền thực đếm | Chênh lệch | Lý do/ghi chú | Evidence ID |
|---|---|---|---|---|---:|---:|---:|---|---|
| Chưa điền | | | | | | | | | |

### 8.2. Biên bản bàn giao tiền

| Handover ID | Ngày giờ bàn giao | Người giao role/ID | Người nhận role/ID | Khu vực/ca | Tổng theo bảng kê | Tiền thực đếm | Chênh lệch | Phương thức bàn giao | Trạng thái hai bên xác nhận | Evidence ID |
|---|---|---|---|---|---:|---:|---:|---|---|---|
| Chưa điền | | | | | | | | | | |

### 8.3. Theo dõi trạng thái tiền mặt

| Cash Holding ID | Số tiền | Nhân viên đang giữ | Đã bàn giao lúc | Người nhận | Thủ quỹ đã kiểm đếm nhận? | Đã ghi nhận quỹ? | Kế toán đã đối soát WO? | Ngoại lệ mở? |
|---|---:|---|---|---|---|---|---|---|
| Chưa điền | | | | | | | | |

Phải tách tối thiểu bốn trạng thái: nhân viên đang giữ; đã bàn giao cho người nhận; thủ quỹ kiểm đếm và xác nhận nhận vào quỹ; kế toán đối soát với giao dịch/WO. Một chữ ký bàn giao không tự chứng minh đã ghi sổ hoặc đã đối soát xong.

## 9. Biểu mẫu chuyển khoản và đối soát ngân hàng

| Bank Match ID | Ngày giờ giao dịch | Số tiền | Nội dung chuyển khoản | Mã tham chiếu ngân hàng | Tài khoản nhận giả danh | WO/Receivable nghi liên quan | Người kiểm tra role | Trạng thái khớp | Evidence ID |
|---|---|---:|---|---|---|---|---|---|---|
| Chưa điền | | | | | | | | PENDING | |

Trạng thái gợi ý: PENDING, MATCHED, PARTIAL_MATCH, UNMATCHED, REVERSED, REFUND_PENDING. Chỉ chuyển sang MATCHED sau khi người có trách nhiệm xác nhận căn cứ. Không ghi nhận đã thu chỉ từ ảnh chụp do khách gửi nếu chưa có xác nhận theo quy trình của doanh nghiệp.

## 10. Biểu mẫu tạm ứng và hoàn ứng

### 10.1. Đề nghị và phê duyệt tạm ứng

| Advance ID | Người đề nghị role/ID | Mục đích | WO/đơn vị liên quan | Số tiền | Ngày đề nghị | Người duyệt role | Căn cứ/phê duyệt | Ngày nhận tiền | Evidence ID |
|---|---|---|---|---:|---|---|---|---|---|
| Chưa điền | | | | | | | | | |

### 10.2. Quyết toán tạm ứng

| Advance ID | Ngày quyết toán | Tổng chi hợp lệ | Chứng từ chi | Số hoàn lại | Số đề nghị thanh toán thêm | Người kiểm tra | Người duyệt | Trạng thái | Evidence ID |
|---|---|---:|---|---:|---:|---|---|---|---|
| Chưa điền | | | | | | | | | |

Công thức đối chiếu số học: số dư tạm ứng = tiền đã nhận - khoản chi được duyệt - khoản đã hoàn lại. Nếu số dư âm, ghi nhận khoản đề nghị thanh toán thêm và chờ duyệt; không tự bù trừ với lương hoặc khoản thu khác.

## 11. Biểu mẫu mua hàng và công nợ nhà cung cấp

### 11.1. Từ nhu cầu đến đơn mua

| PR ID | WO/đơn vị yêu cầu | Mã vật tư | Số lượng | Tồn khả dụng được kiểm tra | Lý do mua | Người yêu cầu role | Người duyệt role | Evidence ID |
|---|---|---|---:|---:|---|---|---|---|
| Chưa điền | | | | | | | | |

| PO ID | PR ID | Supplier ID giả danh | Ngày đặt | Mã hàng | Số lượng | Đơn giá | Thuế/phí theo chứng từ | Ngày giao dự kiến | Người duyệt role | Evidence ID |
|---|---|---|---|---|---:|---:|---:|---|---|---|
| Chưa điền | | | | | | | | | | |

### 11.2. Nhận hàng và đối chiếu

| GRN ID | PO ID | Ngày nhận | Mã hàng | SL đặt | SL nhận | SL đạt | SL thiếu/hỏng | Người nhận role | Người kiểm tra độc lập role | Evidence ID |
|---|---|---|---|---:|---:|---:|---:|---|---|---|
| Chưa điền | | | | | | | | | | |

### 11.3. Công nợ nhà cung cấp

| AP ID | Supplier ID | PO/GRN/Invoice tham chiếu | Ngày hóa đơn | Giá trị | Ngày đến hạn | Đã thanh toán | Còn phải trả | Trạng thái đối chiếu | Evidence ID |
|---|---|---|---|---:|---|---:|---:|---|---|
| Chưa điền | | | | | | | | | |

Không coi đơn mua, nhận hàng, hóa đơn và thanh toán là một sự kiện. Ghi riêng ngày và chứng từ của từng bước; các sai khác số lượng/giá/thuế phải chuyển người phụ trách xử lý.

## 12. Biểu mẫu chi phí và giá vốn Work Order

### 12.1. Chi phí nhân công

| WO ID | Employee ID | Kỳ đơn giá | Direct hours được duyệt | Đơn giá chi phí/giờ do kế toán xác nhận | Chi phí trực tiếp | Nguồn đơn giá | Người xác nhận role |
|---|---|---|---:|---:|---:|---|---|
| Chưa điền | | | | | | | |

Công thức tham khảo: chi phí nhân công trực tiếp WO = tổng theo từng nhân viên (direct hours được duyệt × đơn giá chi phí lao động/giờ được kế toán xác nhận). Không tự lấy lương tháng chia cho số giờ tùy ý; không gộp phần đóng góp của người lao động vào chi phí doanh nghiệp.

### 12.2. Chi phí vật tư và chi phí khác

| WO ID | Khoản mục | Số lượng/đơn vị | Đơn giá/căn cứ | Thành tiền | Chứng từ | Phân loại trực tiếp/chung | Người xác nhận role |
|---|---|---:|---:|---:|---|---|---|
| Chưa điền | | | | | | | |

### 12.3. Bảng tổng hợp lãi góp

| WO ID | Giá trị dịch vụ được xác nhận | Giảm giá/điều chỉnh | Doanh thu thuần quản trị do kế toán xác nhận | Nhân công trực tiếp | Vật tư thực dùng | Chi phí trực tiếp khác | Tổng chi phí trực tiếp | Lãi góp | Tỷ lệ lãi góp |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Chưa điền | | | | | | | | | |

Công thức quản trị:
- Doanh thu thuần quản trị = giá trị dịch vụ được xác nhận sau giảm giá/điều chỉnh theo phương pháp kế toán duyệt.
- Tổng chi phí trực tiếp = nhân công trực tiếp + vật tư thực dùng + chi phí trực tiếp khác có căn cứ.
- Lãi góp = doanh thu thuần quản trị - tổng chi phí trực tiếp.
- Tỷ lệ lãi góp = lãi góp / doanh thu thuần quản trị nếu mẫu số dương.

Bảng này không phải sổ kế toán, báo cáo tài chính hoặc kết luận thuế. Nếu chưa xác định được bản chất doanh thu/chi phí, để trống chỉ tiêu và ghi rõ nội dung cần kế toán xác nhận.

## 13. Biểu mẫu bảo hành, làm lại và khiếu nại

| Case ID | WO gốc | Ngày phát sinh | Loại: bảo hành/làm lại/khiếu nại | Mô tả | Phạm vi liên quan | Nguyên nhân sơ bộ | Nguyên nhân xác minh | Hành động xử lý | Chi phí | Người xác nhận role | Evidence ID |
|---|---|---|---|---|---|---|---|---|---:|---|---|
| Chưa điền | | | | | | | | | | | |

Không quy lỗi cho cá nhân khi chưa điều tra. Ghi rõ kết luận đã xác minh, nghi ngờ hay chưa rõ. Chi phí bảo hành/làm lại phải liên kết WO gốc và chứng từ; không tự động phân bổ vào lương nhân viên.

## 14. Discrepancy Register — Sổ sai lệch và mâu thuẫn

| Discrepancy ID | Đối tượng | Mô tả sai lệch | Nguồn 1/Evidence | Nguồn 2/Evidence | Mức ảnh hưởng | Người xử lý role | Cách xác minh | Kết luận | Trạng thái |
|---|---|---|---|---|---|---|---|---|---|
| DSP-P001 | Chưa điền | Chưa điền | | | | | | | OPEN |

Các nhóm sai lệch: số tiền, ngày giờ, trạng thái, số lượng vật tư, phạm vi WO, người chịu trách nhiệm, chữ ký/phê duyệt, thiếu chứng từ, dữ liệu hệ thống khác chứng từ và lời trình bày khác thực tế quan sát.

Không xóa bản ghi mâu thuẫn sau khi xử lý. Ghi kết luận, căn cứ, người xác nhận và liên kết correction log nếu có sửa dữ liệu phân tích.

## 15. Correction Log — Nhật ký điều chỉnh dữ liệu khảo sát

| Correction ID | Record ID | Trường dữ liệu | Giá trị cũ | Giá trị mới | Lý do | Evidence ID | Người đề nghị role | Người xác nhận role | Thời điểm | Phiên bản |
|---|---|---|---|---|---|---|---|---|---|---|
| COR-P001 | Chưa điền | Chưa điền | | | | | | | | |

Không sửa/xóa chứng từ gốc của doanh nghiệp. Correction Log chỉ quản lý bản sao dữ liệu phục vụ khảo sát và phải giữ được giá trị gốc.

## 16. Data Quality Checklist — Kiểm tra chất lượng dữ liệu

| Kiểm tra | Câu hỏi | Kết quả | Evidence/ghi chú |
|---|---|---|---|
| Completeness | Có đủ trường bắt buộc cho mục tiêu phân tích không? | Chưa kiểm tra | |
| Uniqueness | Mã WO/giao dịch có trùng không? | Chưa kiểm tra | |
| Validity | Kiểu dữ liệu, đơn vị, trạng thái có hợp lệ không? | Chưa kiểm tra | |
| Consistency | Các nguồn có thống nhất về số tiền, thời gian, số lượng không? | Chưa kiểm tra | |
| Timeliness | Dữ liệu được ghi nhận gần thời điểm sự kiện hay nhập hồi tố? | Chưa kiểm tra | |
| Traceability | Có truy được về nguồn và người xác nhận không? | Chưa kiểm tra | |
| Reconciliation | Đã đối soát với nguồn độc lập phù hợp chưa? | Chưa kiểm tra | |
| Privacy | Có loại bỏ dữ liệu cá nhân không cần thiết không? | Chưa kiểm tra | |

Kết quả gợi ý: PASS, FAIL, NOT_APPLICABLE, NOT_CHECKED. Không chuyển NOT_CHECKED thành PASS.

## 17. Quy trình đóng một bộ hồ sơ khảo sát

1. Gán Pilot ID và phạm vi sử dụng.
2. Tạo mã giả danh cho WO, khách hàng, nhân viên, thiết bị và giao dịch.
3. Ghi nhận từng nguồn vào Evidence Register.
4. Nhập dữ liệu theo biểu mẫu chuyên biệt; giữ liên kết tới Evidence ID.
5. Kiểm tra tính đầy đủ, trùng lặp, đơn vị, timestamp và tính nhất quán.
6. Đối chiếu bởi vai trò phù hợp; người nhập không mặc nhiên là người xác nhận độc lập.
7. Ghi sai lệch vào Discrepancy Register.
8. Chỉ điều chỉnh bản dữ liệu khảo sát qua Correction Log.
9. Tính toán từ dữ liệu đã xác minh; lưu công thức, kỳ, phiên bản và input.
10. Tổng hợp kết quả và chuyển phát hiện thành Evidence ID/QID/Decision ID trong GOV-02.
11. Xin người có thẩm quyền xác nhận quyết định; dữ liệu không tự đóng mục OPEN.
12. Lưu hồ sơ ở nơi được doanh nghiệp phê duyệt và áp dụng retention đã được xác nhận.

## 18. Bảo mật và quyền truy cập

- Không lưu dữ liệu định danh khách hàng/nhân viên trong bản đưa lên GitHub.
- Không ghi số tài khoản, số thẻ, giấy tờ định danh, địa chỉ nhà cụ thể, số điện thoại hoặc thông tin sức khỏe nếu không thật sự cần và chưa được phê duyệt.
- Không tải dữ liệu ngân hàng, bảng lương, hóa đơn, hợp đồng hoặc ảnh hiện trường lên repository công khai.
- Tách bảng ánh xạ mã giả danh khỏi dataset phân tích; giới hạn người có quyền truy cập.
- Xác định mục đích, căn cứ xử lý, người kiểm soát dữ liệu, người xử lý, nơi lưu, thời hạn lưu và cách hủy trước khi thu thập.
- Nếu không rõ quyền sử dụng dữ liệu, dừng thu thập và hỏi đầu mối được doanh nghiệp chỉ định.
- Báo cáo chia sẻ chỉ sử dụng dữ liệu tổng hợp/ẩn danh đã được cho phép.

## 19. Mapping GOV-04 với GOV-03 và BA

| Biểu mẫu GOV-04 | Mục đích | GOV-03 liên quan | Tài liệu BA liên quan |
|---|---|---|---|
| Evidence Register | Truy nguyên bằng chứng | Mục 3, 11, 15 | BA-09, GOV-02 |
| WO Header và Scope Version | Ghi nhận công việc và phạm vi được duyệt | Mục 4, 7 | BA-03, BA-04, BA-06 |
| Nhật ký thời gian | Đo hoạt động từng nhân viên | Mục 4, 5 | BA-02, BA-03, BA-08 |
| Vòng đời vật tư | Đối soát cấp/nhận/dùng/hoàn | Mục 4, 5, 9 | BA-03, BA-04, BA-06 |
| Phải thu và Receipt | Theo dõi công nợ và các lần thu | Mục 4, 5, 7 | BA-03, BA-04, BA-06 |
| Cash Handover | Theo dõi tiền đang giữ/bàn giao/đối soát | Mục 4, 11 | BA-02, BA-04, BA-07 |
| Bank Match | Đối soát chuyển khoản | Mục 4, 11 | BA-03, BA-04, BA-06 |
| Advance/Settlement | Theo dõi tạm ứng/hoàn ứng | Mục 4, 5 | BA-03, BA-04, BA-06 |
| PR/PO/GRN/AP | Theo dõi mua hàng và công nợ NCC | Mục 4, 5, 9 | BA-03, BA-04, BA-06, BA-07 |
| WO Costing | Tính giá vốn/lãi góp | Mục 5, 10 | BA-04, BA-08, RSH-01 |
| Warranty/Rework | Theo dõi chất lượng và chi phí hậu mãi | Mục 4, 12 | BA-05, BA-06, BA-08 |
| Discrepancy/Correction | Giữ dấu vết sai lệch và điều chỉnh | Mục 11, 12 | BA-05, BA-07, BA-09 |

## 20. Điều kiện trước khi sử dụng

Trước khi dùng GOV-04 trong khảo sát thật, doanh nghiệp cần xác nhận:

- Biểu mẫu nào được phép sử dụng và ai sở hữu dữ liệu.
- Nguồn dữ liệu gốc, quyền truy cập, phạm vi trích xuất và nơi lưu.
- Cách giả danh và người được giữ bảng ánh xạ.
- Vai trò lập, kiểm tra, xác nhận và phê duyệt.
- Danh mục activity code và quy tắc thời gian.
- Cách xác nhận khoản phải thu, doanh thu, hóa đơn, chi phí và giá vốn.
- Quy trình bàn giao tiền mặt, đối soát chuyển khoản và xử lý chênh lệch.
- Quy trình kiểm kê, cấp phát, hoàn trả và xử lý vật tư hỏng.
- Thời hạn lưu, cách hủy và quy trình xử lý sự cố dữ liệu.

GOV-04 không có hiệu lực thay thế quy trình nội bộ, chứng từ kế toán hoặc biểu mẫu pháp định. Không dùng biểu mẫu này để thực hiện thu tiền, chi tiền, xuất kho, thanh toán hoặc phê duyệt giao dịch thật khi chưa được doanh nghiệp ban hành.

## 21. Lịch sử phiên bản

| Phiên bản | Ngày | Nội dung |
|---|---|---|
| 0.1 | 25/12/2026 | Tạo bộ biểu mẫu khảo sát vận hành, tài chính, thời gian, vật tư, tiền mặt, ngân hàng, tạm ứng, mua hàng và giá vốn WO |
