# SYSTEM_MAP — Bản đồ tài liệu và hệ thống ServiceFlow

- Phiên bản: 0.2
- Cập nhật: 24/12/2026
- Trạng thái repository: Khởi tạo tài liệu nghiệp vụ; chưa có source code ứng dụng.

## 1. Mục đích

Đây là điểm tra cứu đầu tiên trước khi sửa đổi hoặc bổ sung bất kỳ chức năng nào của ServiceFlow. Tài liệu ghi nhận vị trí tài liệu nghiệp vụ, module dự kiến, quan hệ giữa các luồng và những file cần đọc để giới hạn phạm vi tìm hiểu.

Khi source code được tạo, phải cập nhật bản đồ này cùng mỗi thay đổi làm phát sinh hoặc thay đổi cấu trúc module, luồng nghiệp vụ, API, dữ liệu hoặc điểm tích hợp.

## 2. Tài liệu gốc

| Nội dung | Đường dẫn | Khi nào cần đọc |
|---|---|---|
| Tổng quan dự án và trạng thái BA | `README.md` | Bắt đầu một phiên làm việc hoặc cần xem tiến độ tài liệu |
| Business Scope và Business Context | `docs/01-business-scope-context.md` | Mọi thay đổi ảnh hưởng phạm vi, mô hình vận hành hoặc ranh giới hệ thống |
| Danh mục Actor, Role và Responsibility | `docs/02-actors-roles-responsibilities.md` | Xác định người thực hiện, quyền nghiệp vụ, phạm vi dữ liệu và phân tách nhiệm vụ trước khi thiết kế quy trình/phân quyền |\n| Bản đồ hệ thống | `SYSTEM_MAP.md` | Bắt đầu mọi công việc sửa chức năng hoặc cập nhật kiến trúc |

## 3. Tài liệu BA theo thứ tự phụ thuộc\n\n| Mã | Tài liệu | Trạng thái |\n|---|---|---|\n| BA-01 | `docs/01-business-scope-context.md` | Bản nháp cơ sở, cần rà soát |\n| BA-02 | `docs/02-actors-roles-responsibilities.md` | Bản nháp đề xuất, cần rà soát |\n| BA-03 trở đi | Quy trình, quy tắc, ngoại lệ, chứng từ, ma trận trách nhiệm, yêu cầu và truy vết | Chưa hoàn thiện |\n\n## 4. Ánh xạ nghiệp vụ sang module dự kiến

Các tên dưới đây là mã phân hệ nghiệp vụ, chưa khẳng định tên thư mục hoặc source file triển khai.

| Mã phân hệ | Chức năng | Tài liệu nghiệp vụ cần đọc trước khi triển khai |
|---|---|---|
| CRM | Khách hàng, người liên hệ, địa điểm, thiết bị | BA-01, Actor/Role, Process CRM, Rules CRM |
| SRV | Tiếp nhận, khảo sát, báo giá, hợp đồng | BA-01, Process SRV, Rules SRV, Exception SRV |
| WO | Lệnh công việc, lịch và điều phối | BA-01, Actor/Role, Process WO, Rules WO |
| HR | Nhân viên, đội, kỹ năng, ca và lịch | BA-01, Actor/Role, Process HR |
| LAB | Chấm công, thời gian thực tế, định mức và chi phí nhân công | BA-01, Process LAB, Rules LAB |
| INV | Kho, vật tư, mua hàng, cấp phát, hoàn trả | BA-01, Process INV, Rules INV, Document Flow |
| FIN | Thu chi, công nợ, tạm ứng, thanh toán, quyết toán | BA-01, Process FIN, Rules FIN, Approval Matrix |
| WAR | Bảo hành, khiếu nại, làm lại và chất lượng | BA-01, Process WAR, Rules WAR, Exception Catalogue |
| GOV | Tài khoản, phân quyền, phê duyệt, nhật ký | BA-01, Actor/Role, RACI, Approval Matrix |
| RPT | Báo cáo vận hành, nhân sự, kho, tài chính, chất lượng | BA-01, FR/NFR, Traceability Matrix |

## 5. Các luồng liên phân hệ

### 4.1. Luồng dịch vụ

CRM → SRV → WO → thực hiện dịch vụ → nghiệm thu → FIN → WAR.

### 4.2. Luồng nhân lực

HR → lập lịch/ca → WO phân công → ghi nhận thời gian → LAB → FIN.

### 4.3. Luồng vật tư

WO xác định nhu cầu → INV kiểm tra tồn → mua hàng/nhận hàng → cấp phát → kỹ thuật viên nhận → sử dụng/hoàn trả → đối soát giá vốn.

### 4.4. Luồng kiểm soát

GOV áp dụng xuyên suốt các phân hệ: xác thực người thao tác, phân quyền theo vai trò và phạm vi dữ liệu, phê duyệt, nhật ký và kiểm tra.

## 6. Quy tắc truy tìm source file khi triển khai

Khi một chức năng được yêu cầu sửa:
1. Đọc mục chức năng tương ứng trong SYSTEM_MAP.
2. Đọc tài liệu BA được liệt kê ở mục 3.
3. Tìm entry point của màn hình/API/job liên quan.
4. Lần theo service/use case, repository/data access và schema liên quan.
5. Kiểm tra quyền, validation, trạng thái, side effect và tích hợp.
6. Chỉ đọc module phụ thuộc trực tiếp; mở rộng phạm vi khi có bằng chứng phụ thuộc.
7. Sau khi sửa, cập nhật đường dẫn source file, luồng và kiểm thử trong SYSTEM_MAP.

Không đoán đường dẫn source file. Chỉ ghi đường dẫn sau khi file thực sự tồn tại trong repository.

## 7. Vị trí source code hiện tại

Chưa có source code ứng dụng trong repository tại thời điểm lập bản đồ này. Các đường dẫn module ở mục 3 chỉ là phân hệ nghiệp vụ, không phải đường dẫn code đã tồn tại.

Khi khởi tạo source code, cập nhật bảng sau:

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

## 8. Tài liệu kiểm thử

Các tài liệu kiểm thử sẽ được bổ sung khi bắt đầu triển khai:
- `docs/qa/TEST_STRATEGY.md`: chiến lược, loại kiểm thử, môi trường và tiêu chí.
- `docs/qa/TEST_REPORT.md`: kết quả từng lần chạy, dữ liệu, số user và số lần lặp.
- `docs/qa/BUG_TRACKING.md`: lỗi, bước tái hiện, bằng chứng, vòng sửa và trạng thái.

Không ghi kết quả kiểm thử chưa thực sự chạy. Không ghi tải đồng thời hoặc số user vượt quá thực tế đã thử.

## 9. Quy tắc cập nhật bản đồ

Phải cập nhật SYSTEM_MAP khi:
- Thêm, xóa hoặc đổi tên module/source file.
- Thay đổi entry point, API, service/use case hoặc data access.
- Thay đổi luồng liên phân hệ.
- Thay đổi quyền, trạng thái nghiệp vụ hoặc tích hợp.
- Thêm hoặc di chuyển test liên quan đến chức năng.

Mỗi mục ánh xạ phải trỏ đến file tồn tại và mô tả đúng trách nhiệm hiện tại. Nếu chưa xác minh, ghi rõ "Chưa xác minh" thay vì suy đoán.
