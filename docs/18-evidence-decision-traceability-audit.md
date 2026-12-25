# QA-BA-04 — Rà soát phương pháp bằng chứng và truy vết quyết định GOV-06

- Mã tài liệu: QA-BA-04
- Phiên bản: 0.1
- Ngày rà soát: 25/12/2026
- Phạm vi: GOV-01, GOV-02, GOV-06, Open Decisions Register và BA-09
- Trạng thái: Đã kiểm tra cấu trúc và độ bao phủ mã; còn điểm không nhất quán thuật ngữ cần chuẩn hóa
- Phương pháp: Fetch các tài liệu trên nhánh main; trích xuất mã định danh; đối chiếu tập mã và cấu trúc bảng

## 1. Mục tiêu và giới hạn

QA-BA-04 kiểm tra các số liệu cấu trúc được GOV-06 sử dụng, độ bao phủ 153 quyết định trong ma trận workshop GOV-02, danh sách test case dự kiến trong BA-09 và sự thống nhất trạng thái giữa GOV-01 với Open Decisions Register.

Đây là kiểm tra tài liệu. Không phải kiểm toán pháp lý/kế toán, không xác minh tính đúng đắn của policy doanh nghiệp, không xác nhận doanh nghiệp đã ra quyết định và không phải kiểm thử ứng dụng.

## 2. Kết quả kiểm tra số lượng

| Hạng mục | Kết quả fetch/đếm | Kết luận |
|---|---:|---|
| OPEN ID trong Open Decisions Register | 153 dòng | Đủ dữ liệu để đối chiếu |
| OPEN ID duy nhất | 153 | Không trùng |
| OPEN ID trong ma trận GOV-02 | 153 dòng | Đã ánh xạ |
| OPEN ID duy nhất trong GOV-02 | 153 | Không trùng |
| OPEN ID thiếu ánh xạ | 0 | Đủ độ bao phủ theo mã |
| OPEN ID dư ngoài register | 0 | Không phát hiện |
| Workshop được sử dụng | WS-01 đến WS-08 | Đủ 8 phiên |
| QID khác nhau trong ma trận 153 OPEN | 64 | Một QID có thể dẫn nhiều quyết định |
| RSH-OPEN ID | 22 mã duy nhất | Theo dõi riêng, không cộng vào 153 |
| Functional test ID | TC-001 đến TC-062 | 62 mã |
| Non-functional test ID | NTC-001 đến NTC-025 | 25 mã |
| Tổng test case dự kiến | 87 | Chưa chạy |

Kết quả 153/153 chỉ chứng minh mỗi mã OPEN có một dòng phân tuyến trong ma trận GOV-02. Nó không chứng minh đã phỏng vấn, có bằng chứng, đã ra quyết định hoặc mọi OPEN đã được liên kết trực tiếp với một test case.

## 3. Kiểm tra trạng thái quyết định

| Tài liệu | Trạng thái được dùng |
|---|---|
| Open Decisions Register | OPEN, ASSIGNED, IN_REVIEW, DECIDED, DEFERRED, REJECTED, SUPERSEDED |
| GOV-01 mẫu quyết định (sau chuẩn hóa) | OPEN, ASSIGNED, IN_REVIEW, DECIDED, DEFERRED, REJECTED, SUPERSEDED |
| GOV-06 đề xuất | Dùng bộ trạng thái của Open Decisions Register; DECIDED là trạng thái quyết định đã được xác nhận |

**Phát hiện QA-04-01 — Không thống nhất thuật ngữ trạng thái: ĐÃ KHẮC PHỤC.**

Tại lần kiểm tra ban đầu, GOV-01 dùng CONFIRMED trong khi Open Decisions Register dùng DECIDED. GOV-01 đã được chuẩn hóa theo bộ trạng thái của Open Decisions Register trong commit `8ad29a2b7e581db76a5e3ab4a9cdedbe42034aec`. GOV-06 cũng đã được cập nhật để phản ánh quy ước thống nhất trong commit `27f4f4abe64b52968a5150cdc4ac2327b371b357`.

Quy ước hiện tại: OPEN, ASSIGNED, IN_REVIEW, DECIDED, DEFERRED, REJECTED, SUPERSEDED. CONFIRMED không còn là trạng thái quản lý OPEN trong GOV-01. Việc này chỉ chuẩn hóa tài liệu dự án, không có nghĩa doanh nghiệp đã xác nhận 153 quyết định.

## 4. Kiểm tra cách diễn giải truy vết

- 153 OPEN được phân tuyến đến 8 workshop và 64 QID trong GOV-02.
- BA-09 có 62 TC và 25 NTC dự kiến.
- BA-09 truy vết FR/NFR tới quy trình, BR/EXC/DOC/Role/Approval và test dự kiến.
- Không được suy ra rằng 153 OPEN có 153 test tương ứng hoặc mỗi OPEN cần đúng một test.
- Một quyết định có thể ảnh hưởng nhiều FR/NFR và test; một test có thể kiểm chứng nhiều yêu cầu.
- Liên kết OPEN → FR/NFR → TC/NTC phải được đánh giá theo nội dung thực tế khi quyết định được xác nhận, không tạo link chỉ để đủ số lượng.

## 5. Các điểm đã đạt

| Mã | Hạng mục | Kết quả |
|---|---|---|
| QA-04-02 | Đối chiếu 153 OPEN ID | Đạt, 153/153, không thiếu/trùng |
| QA-04-03 | Đối chiếu 8 workshop | Đạt, WS-01 đến WS-08 |
| QA-04-04 | Đối chiếu test case dự kiến | Đạt cấu trúc mã 62 TC + 25 NTC |
| QA-04-05 | Phân biệt RSH-OPEN với OPEN BA | Đạt ở cấu trúc register; RSH-OPEN theo dõi riêng |
| QA-04-06 | Phân biệt truy vết tài liệu với kết quả kiểm thử | Được GOV-06 nêu rõ; chưa có test ứng dụng |

## 6. Hành động cần thực hiện

1. [Đã hoàn thành] Chuẩn hóa thuật ngữ trạng thái trong GOV-01 theo Open Decisions Register.
2. Khi có workshop thực tế, cập nhật Evidence Register và Decision Log bằng mã nguồn thật/đã giả danh.
3. Khi một OPEN được quyết định, tạo Impact Assessment và xác định các FR/NFR bị ảnh hưởng.
4. Cập nhật BA-08, BA-09 và tài liệu nguồn theo đúng thay đổi.
5. Chỉ ghi kết quả PASS/FAIL/BLOCKED khi test thực tế có môi trường, phiên bản, dữ liệu và bằng chứng.
6. Rà soát lại 22 RSH-OPEN riêng, không nhập vào tổng 153 nếu chưa có quyết định quản trị thay đổi.

## 7. Kết luận

GOV-06 đạt rà soát cấu trúc ở mức phương pháp quản trị bằng chứng và truy vết. Các số lượng 153 OPEN, 22 RSH-OPEN, 62 TC và 25 NTC được đối chiếu lại từ repository. Ma trận GOV-02 có đủ 153/153 mã OPEN và phân tuyến qua 8 workshop.

**QA-BA-04 chưa thể kết luận bộ quyết định đã sẵn sàng đóng hoặc BA-10 đã đủ điều kiện.** Điểm không nhất quán trạng thái GOV-01/Open Decisions Register đã được khắc phục ở cấp tài liệu. Chưa có dữ liệu khảo sát, decision pack được doanh nghiệp duyệt hoặc kiểm thử ứng dụng.

## 8. Lịch sử phiên bản

| Phiên bản | Ngày | Nội dung |
|---|---|---|
| 0.1 | 25/12/2026 | Rà soát số lượng OPEN, độ bao phủ workshop, test ID và trạng thái quyết định |
