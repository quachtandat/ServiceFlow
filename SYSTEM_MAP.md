# SYSTEM_MAP — Bản đồ tài liệu và hệ thống ServiceFlow

- Phiên bản: 0.3
- Cập nhật: 24/12/2026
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
| Bản đồ hệ thống | `SYSTEM_MAP.md` | Bắt đầu mọi công việc sửa chức năng hoặc cập nhật kiến trúc |

## 3. Tài liệu BA theo thứ tự phụ thuộc

| Mã | Tài liệu | Trạng thái |
|---|---|---|
| BA-01 | `docs/01-business-scope-context.md` | Bản nháp cơ sở, cần rà soát |
| BA-02 | `docs/02-actors-roles-responsibilities.md` | Bản nháp đề xuất, cần rà soát |
| BA-03 | `docs/03-business-process-flow.md` | Bản nháp đề xuất 9 quy trình, cần rà soát |
| BA-04 | Business Rules Catalogue | Đã có quy tắc nền tảng; chưa chuẩn hóa thành tài liệu |
| BA-05 | Exception Handling Catalogue | Chưa thực hiện |
| BA-06 | Document Flow và hồ sơ chứng từ | Có danh mục sơ bộ; chưa chuẩn hóa |
| BA-07 | RACI Matrix và Approval Matrix | Chưa thực hiện |
| BA-08 | Functional Requirements và Non-functional Requirements | Chưa thực hiện |
| BA-09 | Traceability Matrix | Chưa thực hiện |
| BA-10 | Mô hình dữ liệu và thiết kế kỹ thuật | Chưa bắt đầu; chỉ thực hiện sau khi rà soát nghiệp vụ |

## 4. Ánh xạ quy trình sang phân hệ

Tên dưới đây là mã phân hệ nghiệp vụ, chưa khẳng định tên thư mục hoặc source file triển khai.

| Quy trình | Phân hệ liên quan | Tài liệu cần đọc |
|---|---|---|
| BP-01 Tiếp nhận khách hàng/yêu cầu | CRM | BA-01, BA-02, BA-03 |
| BP-02 Khảo sát/báo giá | CRM, SRV, GOV | BA-01, BA-02, BA-03, BA-04 |
| BP-03 Hợp đồng/Work Order | CRM, SRV, WO, GOV | BA-01, BA-02, BA-03, BA-04 |
| BP-04 Lịch/điều phối | WO, HR, LAB | BA-02, BA-03, BA-04 |
| BP-05 Mua hàng/kho/cấp phát | INV, WO, FIN, GOV | BA-02, BA-03, BA-04, BA-06, BA-07 |
| BP-06 Thực hiện/giờ công | WO, HR, LAB, INV | BA-02, BA-03, BA-04 |
| BP-07 Nghiệm thu/phát sinh | WO, SRV, WAR, FIN | BA-02, BA-03, BA-04, BA-05, BA-06 |
| BP-08 Thu tiền/công nợ/quyết toán | FIN, INV, LAB, GOV | BA-02, BA-03, BA-04, BA-06, BA-07 |
| BP-09 Bảo hành/khiếu nại | WAR, WO, CRM, FIN, GOV | BA-02, BA-03, BA-04, BA-05, BA-06 |

## 5. Ánh xạ nghiệp vụ sang module dự kiến

| Mã phân hệ | Chức năng | Tài liệu nghiệp vụ cần đọc trước khi triển khai |
|---|---|---|
| CRM | Khách hàng, người liên hệ, địa điểm, thiết bị | BA-01, BA-02, BA-03, Process CRM, Rules CRM |
| SRV | Tiếp nhận, khảo sát, báo giá, hợp đồng | BA-01, BA-02, BA-03, Rules SRV, Exception SRV |
| WO | Lệnh công việc, lịch và điều phối | BA-01, BA-02, BA-03, Rules WO |
| HR | Nhân viên, đội, kỹ năng, ca và lịch | BA-01, BA-02, BA-03 |
| LAB | Chấm công, thời gian thực tế, định mức và chi phí nhân công | BA-01, BA-03, Rules LAB |
| INV | Kho, vật tư, mua hàng, cấp phát, hoàn trả | BA-01, BA-03, Rules INV, Document Flow |
| FIN | Thu chi, công nợ, tạm ứng, thanh toán, quyết toán | BA-01, BA-03, Rules FIN, Approval Matrix |
| WAR | Bảo hành, khiếu nại, làm lại và chất lượng | BA-01, BA-03, Exception Catalogue |
| GOV | Tài khoản, phân quyền, phê duyệt, nhật ký | BA-02, BA-03, RACI, Approval Matrix |
| RPT | Báo cáo vận hành, nhân sự, kho, tài chính, chất lượng | BA-01, BA-03, FR/NFR, Traceability Matrix |

## 6. Các luồng liên phân hệ

### 6.1. Luồng dịch vụ

CRM → SRV → WO → thực hiện dịch vụ → nghiệm thu → FIN → WAR.

### 6.2. Luồng nhân lực

HR → lập lịch/ca → WO phân công → ghi nhận thời gian → LAB → FIN.

### 6.3. Luồng vật tư

WO xác định nhu cầu → INV kiểm tra tồn → mua hàng/nhận hàng → cấp phát → kỹ thuật viên nhận → sử dụng/hoàn trả → đối soát giá vốn.

### 6.4. Luồng kiểm soát

GOV áp dụng xuyên suốt các phân hệ: xác thực người thao tác, phân quyền theo vai trò và phạm vi dữ liệu, phê duyệt, nhật ký và kiểm tra.

## 7. Quy tắc truy tìm source file khi triển khai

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

## 8. Vị trí source code hiện tại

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

## 9. Tài liệu kiểm thử

Các tài liệu kiểm thử sẽ được bổ sung khi bắt đầu triển khai:
- `docs/qa/TEST_STRATEGY.md`: chiến lược, loại kiểm thử, môi trường và tiêu chí.
- `docs/qa/TEST_REPORT.md`: kết quả từng lần chạy, dữ liệu, số user và số lần lặp.
- `docs/qa/BUG_TRACKING.md`: lỗi, bước tái hiện, bằng chứng, vòng sửa và trạng thái.

Không ghi kết quả kiểm thử chưa thực sự chạy. Không ghi tải đồng thời hoặc số user vượt quá thực tế đã thử.

## 10. Quy tắc cập nhật bản đồ

Phải cập nhật SYSTEM_MAP khi:
- Thêm, xóa hoặc đổi tên module/source file.
- Thay đổi entry point, API, service/use case hoặc data access.
- Thay đổi luồng liên phân hệ.
- Thay đổi quyền, trạng thái nghiệp vụ hoặc tích hợp.
- Thêm hoặc di chuyển test liên quan đến chức năng.
- Thêm, sửa hoặc thay đổi quan hệ giữa các tài liệu BA.

Mỗi mục ánh xạ phải trỏ đến file tồn tại và mô tả đúng trách nhiệm hiện tại. Nếu chưa xác minh, ghi rõ "Chưa xác minh" thay vì suy đoán.
