# 09. Requirements Traceability Matrix

- Mã tài liệu: BA-09
- Tên hệ thống: ServiceFlow
- Phiên bản: 0.1
- Trạng thái: Bản nháp ma trận truy vết; cần rà soát cùng chủ sở hữu nghiệp vụ
- Ngày lập: 24/12/2026
- Phụ thuộc: BA-01 đến BA-08
- Mô hình vận hành: Doanh nghiệp trực tiếp quản lý đội kỹ thuật viên

## 1. Mục đích

BA-09 liên kết yêu cầu hệ thống với nguồn gốc nghiệp vụ và cách xác minh để:
- Bảo đảm mỗi yêu cầu có căn cứ từ phạm vi, Actor/Role, quy trình, quy tắc, ngoại lệ hoặc chứng từ.
- Truy xuất yêu cầu tới nhóm chức năng, vai trò, tài liệu và test case dự kiến.
- Phát hiện yêu cầu không có nguồn, nguồn chưa được xác nhận hoặc chưa có cách kiểm thử.
- Đánh giá tác động khi quy trình, BR, EXC, DOC, role hoặc yêu cầu thay đổi.
- Làm cơ sở lập kế hoạch kiểm thử và kiểm soát phạm vi triển khai.

Ma trận này là kế hoạch truy vết, không phải bằng chứng test đã chạy. Các mã TC/NTC là mã test case dự kiến; trạng thái mặc định là NOT RUN cho tới khi có môi trường, dữ liệu và kết quả kiểm thử thực tế.

## 2. Quy ước truy vết

### 2.1. Loại liên kết

| Ký hiệu | Ý nghĩa |
|---|---|
| Source | Tài liệu/định danh nghiệp vụ làm căn cứ cho yêu cầu |
| FR | Functional Requirement |
| NFR | Non-functional Requirement |
| TC | Test Case chức năng dự kiến |
| NTC | Non-functional Test Case/Verification dự kiến |
| Owner | Role/chủ sở hữu nghiệp vụ cần xác nhận |
| Status | Mức xác nhận của yêu cầu và tình trạng kiểm thử |

### 2.2. Trạng thái test

| Trạng thái | Ý nghĩa |
|---|---|
| NOT RUN | Chưa chạy |
| PASS | Đã chạy và đạt với bằng chứng |
| FAIL | Đã chạy và không đạt; cần ghi BUG |
| BLOCKED | Không thể chạy do thiếu môi trường/dữ liệu/phụ thuộc |
| NOT APPLICABLE | Không áp dụng, phải có lý do được chấp nhận |

Không thay NOT RUN thành PASS nếu chưa có kết quả thực tế. Không gộp nhiều lần chạy thành một kết quả không có lịch sử.

### 2.3. Nguyên tắc

1. Mỗi FR phải truy về ít nhất một nguồn nghiệp vụ và một test case dự kiến.
2. Mỗi NFR phải có phương pháp xác minh và bằng chứng dự kiến.
3. Source có trạng thái PROPOSED/PENDING/LEGAL-REVIEW phải giữ nguyên mức xác nhận khi truy vết.
4. Một test case có thể xác minh nhiều yêu cầu nếu điều kiện và kết quả được ghi riêng cho từng yêu cầu.
5. Khi thay đổi mã/định nghĩa FR/NFR, không tái sử dụng mã cho nội dung khác; tạo mã mới và lưu lịch sử.
6. Quan hệ một-nhiều giữa tài liệu và yêu cầu phải được thể hiện rõ; không suy luận rằng một BR bao phủ toàn bộ FR trong cùng module.

## 3. Ma trận truy vết Functional Requirements

Các mã TC trong bảng là test case dự kiến, chưa chạy.

| FR | Phân hệ | Quy trình | BR/DEC | EXC | DOC | Role/Approval | Test dự kiến | Trạng thái |
|---|---|---|---|---|---|---|---|---|
| FR-001 | CRM | BP-01 | BR-001, BR-004 | — | DOC-001 | ROLE-CRM | TC-001 | PROPOSED / NOT RUN |
| FR-002 | CRM/GOV | BP-01 đến BP-08 | BR-001, BR-006 | EXC-002 | DOC-002 | ROLE-CRM, ACT-EXT-02 | TC-002 | PROPOSED / NOT RUN |
| FR-003 | CRM | BP-01, BP-03 | BR-002 | — | DOC-003 | ROLE-CRM, ROLE-DISPATCH | TC-003 | PROPOSED / NOT RUN |
| FR-004 | CRM | BP-01, BP-06, BP-09 | BR-003 | EXC-016 | DOC-004 | ROLE-CRM, ROLE-TEAM-LEAD | TC-004 | PROPOSED / NOT RUN |
| FR-005 | CRM | BP-01 | BR-004 | — | DOC-001 | ROLE-CRM | TC-005 | PROPOSED / NOT RUN |
| FR-006 | CRM | BP-01 | BR-005 | EXC-020 | DOC-005 | ROLE-CRM | TC-006 | PROPOSED / NOT RUN |
| FR-007 | CRM | BP-01 đến BP-09 | BR-007, BR-096 | EXC-020 | DOC-006 | ROLE-CRM, các role được phân quyền | TC-007 | PROPOSED / NOT RUN |
| FR-008 | CRM | BP-01 | BR-005, BR-007 | EXC-002, EXC-003 | DOC-005, DOC-040 | ROLE-CRM, ROLE-OPS-MGR | TC-008 | PROPOSED / NOT RUN |
| FR-009 | SRV | BP-02 | BR-010 | EXC-010 | DOC-007 | ROLE-SURVEY | TC-009 | PROPOSED / NOT RUN |
| FR-010 | SRV | BP-02 | BR-013 | — | DOC-008 | ROLE-SURVEY, APR-002 | TC-010 | PROPOSED / NOT RUN |
| FR-011 | SRV | BP-02, BP-07 | BR-013 đến BR-019, DEC-011 | EXC-009 | DOC-008, DOC-009 | ROLE-SURVEY, ROLE-CRM | TC-011 | CONFIRMED / NOT RUN |
| FR-012 | SRV/GOV | BP-02 | BR-080, BR-085 | — | DOC-008, DOC-041 | APR-002, APR-003 | TC-012 | PROPOSED / NOT RUN |
| FR-013 | SRV/GOV | BP-02, BP-03 | BR-006, BR-015 | EXC-002, EXC-003 | DOC-009 | ROLE-CRM, ROLE-SURVEY | TC-013 | PROPOSED / NOT RUN |
| FR-014 | SRV | BP-03 | BR-015, BR-020 | EXC-002 | DOC-010 | APR-005, ROLE-OWNER/đại diện được ủy quyền | TC-014 | PENDING / NOT RUN |
| FR-015 | SRV/FIN | BP-02, BP-08 | BR-011, BR-012, DEC-001 | EXC-003 | DOC-007, DOC-009, DOC-031 | ROLE-SURVEY, ROLE-CRM, ROLE-ACCOUNTANT | TC-015 | CONFIRMED / NOT RUN |
| FR-016 | SRV/WO | BP-06, BP-07 | BR-014 đến BR-019, DEC-011 | EXC-009 | DOC-027 | APR-006, ROLE-SURVEY, ROLE-TEAM-LEAD | TC-016 | CONFIRMED / NOT RUN |
| FR-017 | WO | BP-03 | BR-020 đến BR-023 | EXC-002 | DOC-005, DOC-008 đến DOC-011 | ROLE-DISPATCH, APR-007 | TC-017 | PROPOSED / NOT RUN |
| FR-018 | WO | BP-03 đến BP-07 | BR-020 đến BR-029, BR-086 | EXC-001, EXC-009, EXC-011 | DOC-011, DOC-040 | ROLE-OPS-MGR, ROLE-DISPATCH | TC-018 | PROPOSED / NOT RUN |
| FR-019 | WO/HR | BP-04 | BR-024 đến BR-029 | EXC-004, EXC-005 | DOC-011, DOC-012 | ROLE-DISPATCH, ROLE-TEAM-LEAD | TC-019 | PROPOSED / NOT RUN |
| FR-020 | WO/HR | BP-04, BP-06 | BR-024, BR-025 | EXC-005 | DOC-012, DOC-013 | ROLE-DISPATCH, ROLE-TEAM-LEAD | TC-020 | PENDING / NOT RUN |
| FR-021 | WO | BP-01, BP-04 | BR-024 đến BR-029 | EXC-001, EXC-004 | DOC-006, DOC-012 | ROLE-DISPATCH, APR-008 | TC-021 | PROPOSED / NOT RUN |
| FR-022 | WO/QA | BP-04, BP-06 | BR-020, BR-027 | EXC-010 | DOC-013 | ROLE-TEAM-LEAD, ROLE-QA-WARRANTY | TC-022 | PENDING / NOT RUN |
| FR-023 | WO | BP-06 | BR-086, BR-096 | EXC-020 | DOC-014 | ROLE-TECH, ROLE-TEAM-LEAD | TC-023 | PROPOSED / NOT RUN |
| FR-024 | WO/GOV | BP-06, BP-07 | BR-014 đến BR-019, BR-085 | EXC-009, EXC-010 | DOC-027, DOC-040 | APR-006, ROLE-OPS-MGR | TC-024 | CONFIRMED / NOT RUN |
| FR-025 | HR | BP-04, BP-06 | BR-024, BR-025, BR-087 | EXC-004, EXC-005 | DOC-012, DOC-015 | ROLE-OPS-MGR, ROLE-TEAM-LEAD | TC-025 | PENDING / NOT RUN |
| FR-026 | LAB | BP-06, BP-08 | BR-040, DEC-005 | EXC-004, EXC-017 | DOC-015 | ROLE-TECH, ROLE-TEAM-LEAD | TC-026 | CONFIRMED / NOT RUN |
| FR-027 | LAB/RPT | BP-06, BP-08 | BR-041, BR-043, DEC-005 | EXC-017 | DOC-015, DOC-039 | ROLE-ACCOUNTANT, ROLE-TEAM-LEAD | TC-027 | CONFIRMED / NOT RUN |
| FR-028 | LAB | BP-06 | BR-043, DEC-005 | EXC-004, EXC-017 | DOC-015, DOC-040 | ROLE-TECH, ROLE-TEAM-LEAD | TC-028 | PROPOSED / NOT RUN |
| FR-029 | LAB/GOV | BP-06, BP-08 | BR-040 đến BR-049 | EXC-004 | DOC-015, DOC-041 | APR-015, ROLE-TEAM-LEAD, ROLE-OPS-MGR | TC-029 | PROPOSED / NOT RUN |
| FR-030 | LAB/FIN | BP-06, BP-08 | BR-042, BR-048, DEC-004 | EXC-017 | DOC-015, DOC-039 | ROLE-ACCOUNTANT, APR-015 | TC-030 | PENDING / NOT RUN |
| FR-031 | INV | BP-05 | BR-030, BR-091, BR-092 | EXC-020 | DOC-016, DOC-022 | ROLE-WH | TC-031 | PROPOSED / NOT RUN |
| FR-032 | INV/WO | BP-05 | BR-030 đến BR-035 | EXC-006 | DOC-011, DOC-016 | ROLE-TEAM-LEAD, ROLE-WH | TC-032 | PROPOSED / NOT RUN |
| FR-033 | INV | BP-05 | BR-030 đến BR-035 | EXC-006, EXC-008 | DOC-016, DOC-022, DOC-023 | ROLE-WH, ROLE-DISPATCH | TC-033 | PROPOSED / NOT RUN |
| FR-034 | INV | BP-05 | BR-036 đến BR-039, BR-083 | EXC-007 | DOC-017, DOC-018, DOC-019 | ROLE-PROC, APR-009, APR-010 | TC-034 | PROPOSED / NOT RUN |
| FR-035 | INV | BP-05 | BR-036 đến BR-039 | EXC-007 | DOC-019, DOC-020, DOC-021, DOC-022 | ROLE-WH, ROLE-PROC, APR-012 | TC-035 | PROPOSED / NOT RUN |
| FR-036 | INV/WO | BP-05, BP-06 | BR-032 đến BR-035, DEC-006 | EXC-008 | DOC-023, DOC-024 | ROLE-WH, ROLE-TECH | TC-036 | CONFIRMED / NOT RUN |
| FR-037 | INV/WO | BP-06 | BR-032 đến BR-035, DEC-006 | EXC-008 | DOC-024, DOC-025 | ROLE-TECH, ROLE-TEAM-LEAD, ROLE-WH | TC-037 | CONFIRMED / NOT RUN |
| FR-038 | INV/GOV | BP-05 | BR-034, BR-080 đến BR-086 | EXC-008 | DOC-026, DOC-040 | APR-014, ROLE-WH, ROLE-OPS-MGR | TC-038 | PROPOSED / NOT RUN |
| FR-039 | INV | BP-05 | BR-036 đến BR-039 | EXC-007 | DOC-018 đến DOC-022 | ROLE-PROC, ROLE-WH | TC-039 | PROPOSED / NOT RUN |
| FR-040 | FIN | BP-08 | BR-050 đến BR-055 | EXC-014 | DOC-008, DOC-010, DOC-028, DOC-031 | ROLE-ACCOUNTANT | TC-040 | PROPOSED / NOT RUN |
| FR-041 | FIN | BP-03, BP-08 | BR-050 đến BR-054, DEC-002 | EXC-014 | DOC-031, DOC-032 | ROLE-ACCOUNTANT, ROLE-CASHIER | TC-041 | CONFIRMED / NOT RUN |
| FR-042 | FIN | BP-08 | BR-051, BR-066, DEC-008 | — | DOC-031, DOC-032, DOC-034 | ROLE-ACCOUNTANT | TC-042 | CONFIRMED / NOT RUN |
| FR-043 | FIN | BP-08 | BR-050 đến BR-058 | EXC-013, EXC-019 | DOC-032, DOC-033 | ROLE-CASHIER, ROLE-ACCOUNTANT | TC-043 | PROPOSED / NOT RUN |
| FR-044 | FIN | BP-08 | BR-056 đến BR-058, DEC-003 | EXC-013 | DOC-032, DOC-033 | ROLE-TECH, ROLE-CASHIER, APR-023 | TC-044 | CONFIRMED / NOT RUN |
| FR-045 | FIN | BP-08 | BR-052 đến BR-055 | EXC-014 | DOC-031, DOC-034 | ROLE-ACCOUNTANT, APR-022 | TC-045 | PROPOSED / NOT RUN |
| FR-046 | FIN | BP-08 | BR-059, BR-060 | EXC-015 | DOC-035, DOC-036 | ROLE-ACCOUNTANT, ROLE-CASHIER, APR-019, APR-020 | TC-046 | PROPOSED / NOT RUN |
| FR-047 | FIN/INV | BP-05, BP-08 | BR-036 đến BR-039 | EXC-007 | DOC-019 đến DOC-022, DOC-037 | ROLE-PROC, ROLE-WH, ROLE-ACCOUNTANT, APR-021 | TC-047 | PROPOSED / NOT RUN |
| FR-048 | FIN | BP-08, BP-09 | BR-061, BR-067, BR-077 | EXC-012, EXC-016 | DOC-032, DOC-038 | ROLE-ACCOUNTANT, APR-018 | TC-048 | PROPOSED / NOT RUN |
| FR-049 | FIN/LAB/INV | BP-08 | BR-040 đến BR-049, BR-064, DEC-004 | EXC-017 | DOC-015, DOC-025, DOC-039 | ROLE-ACCOUNTANT | TC-049 | PENDING / NOT RUN |
| FR-050 | WO/QA | BP-07 | BR-070 đến BR-073 | EXC-011 | DOC-028 | ROLE-TEAM-LEAD, ROLE-QA-WARRANTY, khách/đại diện | TC-050 | PROPOSED / NOT RUN |
| FR-051 | WO/QA | BP-07 | BR-070 đến BR-073 | EXC-011 | DOC-028, DOC-040 | ROLE-TEAM-LEAD, ROLE-OPS-MGR, khách/đại diện | TC-051 | PROPOSED / NOT RUN |
| FR-052 | QA/WAR | BP-09 | BR-074 đến BR-079 | EXC-012, EXC-016 | DOC-029 | ROLE-QA-WARRANTY, ROLE-CRM | TC-052 | PROPOSED / NOT RUN |
| FR-053 | QA/WAR/WO | BP-07, BP-09 | BR-070 đến BR-079 | EXC-012, EXC-016, EXC-017 | DOC-029, DOC-030 | ROLE-QA-WARRANTY, ROLE-TEAM-LEAD, APR-016 | TC-053 | PROPOSED / NOT RUN |
| FR-054 | WAR | BP-09 | BR-074 đến BR-079 | EXC-016 | DOC-029, DOC-030 | ROLE-QA-WARRANTY, APR-025 | TC-054 | PENDING / NOT RUN |
| FR-055 | GOV | Tất cả | BR-080 đến BR-089 | EXC-021 | DOC-041, DOC-042 | ROLE-SYSADMIN, ROLE-OWNER | TC-055 | PROPOSED / NOT RUN |
| FR-056 | GOV | Tất cả | BR-080, BR-085, BR-099 | EXC-021 | DOC-041, DOC-042 | BA-07, APR-001 đến APR-028 | TC-056 | PROPOSED / NOT RUN |
| FR-057 | GOV | Tất cả | BR-086 | EXC-020, EXC-021 | DOC-042 | ROLE-SYSADMIN, ROLE-OWNER | TC-057 | PROPOSED / NOT RUN |
| FR-058 | GOV | Tất cả | BR-090, BR-096, BR-098, BR-099 | EXC-020 | DOC-001 đến DOC-042 | Các role theo Data Scope | TC-058 | PROPOSED / NOT RUN |
| FR-059 | GOV | Tất cả | BR-080 đến BR-086 | EXC-001 đến EXC-021 | DOC-040 | ROLE-OPS-MGR, chủ trì ngoại lệ, APR-028 | TC-059 | PROPOSED / NOT RUN |
| FR-060 | RPT | BP-01 đến BP-09 | BR-043, BR-097 | EXC-020 | DOC-015, DOC-025, DOC-028, DOC-031, DOC-039 | ROLE-OWNER, ROLE-OPS-MGR, ROLE-ACCOUNTANT | TC-060 | PENDING / NOT RUN |
| FR-061 | GOV/Integration | BP-05, BP-08 | BR-093, BR-094 | EXC-018, EXC-019, EXC-020 | DOC-032, DOC-037, DOC-042 | ROLE-SYSADMIN, chủ nghiệp vụ | TC-061 | PENDING / NOT RUN |
| FR-062 | GOV/Notification | Tất cả | BR-007, BR-085, BR-086, BR-089 | EXC-001 đến EXC-021 | DOC-006, DOC-040, DOC-041 | ROLE-CRM, ROLE-DISPATCH, ROLE-OPS-MGR | TC-062 | PENDING / NOT RUN |

## 4. Ma trận truy vết Non-functional Requirements

Các mã NTC là hoạt động kiểm chứng dự kiến, chưa chạy.

| NFR | Nhóm | FR liên quan | Nguồn/policy | Xác minh dự kiến | Trạng thái |
|---|---|---|---|---|---|
| NFR-001 | Xác thực | FR-055, FR-056 | BR-080 đến BR-089 | NTC-001: kiểm thử truy cập chưa đăng nhập, phiên hết hạn và đăng xuất | PROPOSED / NOT RUN |
| NFR-002 | Phân quyền | FR-055, FR-056, FR-060 | BA-02, Data Scope, BR-080 đến BR-089 | NTC-002: kiểm thử chéo user/đội/khu vực và quyền thao tác | PROPOSED / NOT RUN |
| NFR-003 | Tách quyền quản trị | FR-055 đến FR-057 | BR-084, SOD-012 | NTC-003: kiểm thử SYSADMIN không tự có quyền duyệt nghiệp vụ | PROPOSED / NOT RUN |
| NFR-004 | Dữ liệu nhạy cảm | FR-001, FR-002, FR-025, FR-055, FR-060 | BR-089, Data Classification, Legal Review | NTC-004: rà soát quyền xem/tải/masking và log | LEGAL-REVIEW / NOT RUN |
| NFR-005 | Bảo vệ dữ liệu truyền/lưu | FR-055, FR-061, FR-062 | Security Policy | NTC-005: rà soát cấu hình truyền, bí mật và log nhạy cảm | PROPOSED / NOT RUN |
| NFR-006 | Audit trail | FR-018, FR-056 đến FR-059 | BR-086, DOC-042 | NTC-006: kiểm thử log tạo/sửa/duyệt/hủy và quyền sửa log | PROPOSED / NOT RUN |
| NFR-007 | Idempotency | FR-034, FR-035, FR-043, FR-047, FR-061 | BR-093, BR-094, EXC-019 | NTC-007: gửi lặp cùng sự kiện và xác minh không tạo giao dịch trùng | PROPOSED / NOT RUN |
| NFR-008 | Xung đột đồng thời | FR-001, FR-010, FR-018, FR-033, FR-040, FR-058 | BR-090, BR-095, EXC-020 | NTC-008: hai người cập nhật cùng hồ sơ, kiểm tra phát hiện xung đột | PROPOSED / NOT RUN |
| NFR-009 | Điều chỉnh có lịch sử | FR-011, FR-018, FR-038, FR-048, FR-056 đến FR-058 | BR-086, BR-099 | NTC-009: sửa/hủy chứng từ đã xác nhận và truy xuất bản gốc | PROPOSED / NOT RUN |
| NFR-010 | Trạng thái thao tác | FR-006, FR-017, FR-023, FR-032, FR-043, FR-061 | EXC-018, EXC-019 | NTC-010: timeout/mất mạng; trạng thái không xác định không báo thành công | PROPOSED / NOT RUN |
| NFR-011 | Offline | FR-006, FR-021, FR-023, FR-026, FR-036, FR-037 | EXC-018, Offline Policy | NTC-011: chỉ chạy sau khi phạm vi offline được phê duyệt | PENDING / NOT RUN |
| NFR-012 | Hiệu năng giao dịch | Các FR MUST | Capacity Baseline, Performance Targets | NTC-012: đo thời gian phản hồi theo workload được doanh nghiệp duyệt | PENDING / NOT RUN |
| NFR-013 | Hiệu năng báo cáo/tìm kiếm | FR-005, FR-045, FR-060 | Capacity Baseline, KPI Dictionary | NTC-013: kiểm thử dữ liệu đại diện và tiêu chí thời gian được duyệt | PENDING / NOT RUN |
| NFR-014 | Mở rộng | FR-003, FR-019, FR-031, FR-055, FR-060 | Organization/Data Scope Matrix | NTC-014: kiểm thử nhiều đơn vị/khu vực/kho theo cấu hình được duyệt | PROPOSED / NOT RUN |
| NFR-015 | Sao lưu/khôi phục | Tất cả dữ liệu nghiệp vụ trọng yếu | Backup/Recovery Policy | NTC-015: diễn tập khôi phục và đo RPO/RTO đã phê duyệt | PENDING / NOT RUN |
| NFR-016 | Tương thích | FR-001 đến FR-062 theo kênh sử dụng | Compatibility Matrix | NTC-016: kiểm thử ma trận thiết bị/trình duyệt được duyệt | PENDING / NOT RUN |
| NFR-017 | Khả năng sử dụng | FR-001 đến FR-062 | UX Criteria, User Environment | NTC-017: kiểm thử tác vụ với nhóm người dùng đại diện | PROPOSED / NOT RUN |
| NFR-018 | Khả năng truy cập | FR-001 đến FR-062 | Accessibility Criteria | NTC-018: kiểm tra nhãn, tương phản, bàn phím và trạng thái không phụ thuộc màu | PROPOSED / NOT RUN |
| NFR-019 | Bảo vệ dữ liệu cá nhân | FR-001, FR-002, FR-025, FR-055, FR-058, FR-060 | BR-089, BR-098, Legal Review | NTC-019: rà soát mục đích, quyền, retention và quy trình chủ thể dữ liệu | LEGAL-REVIEW / NOT RUN |
| NFR-020 | Tích hợp | FR-034, FR-035, FR-043, FR-047, FR-061, FR-062 | BR-093, BR-094, Integration Register | NTC-020: kiểm thử xác thực, timeout, retry, trùng và đối soát | PENDING / NOT RUN |
| NFR-021 | Quan sát/vận hành | FR-018, FR-023, FR-043, FR-055 đến FR-061 | BR-086, DOC-042, Logging Policy | NTC-021: kiểm tra log/metric theo mã tương quan, che dữ liệu nhạy cảm | PROPOSED / NOT RUN |
| NFR-022 | Bảo trì/cấu hình | FR-011, FR-012, FR-054 đến FR-059 | BR-099, DOC-041 | NTC-022: thay đổi policy/version và kiểm tra giao dịch cũ | PROPOSED / NOT RUN |
| NFR-023 | Lưu trữ/truy xuất | FR-001 đến FR-060 | BR-096, BR-098, Retention Policy | NTC-023: tìm kiếm/xuất hồ sơ theo quyền và thời hạn lưu đã duyệt | PENDING / NOT RUN |
| NFR-024 | Thời gian/múi giờ | FR-006, FR-018, FR-021, FR-026, FR-043, FR-057 | BR-095 | NTC-024: kiểm thử thời điểm sự kiện, thời điểm nhập và múi giờ | PROPOSED / NOT RUN |
| NFR-025 | Định danh duy nhất | FR-001, FR-005, FR-017, FR-031, FR-040, FR-058, FR-061 | BR-090, BR-091, BR-094 | NTC-025: kiểm thử tạo đồng thời, nhập ngoài và trùng mã | PROPOSED / NOT RUN |

## 5. Truy vết quy trình sang yêu cầu

| Quy trình | FR chính | EXC liên quan | DOC chính |
|---|---|---|---|
| BP-01 Tiếp nhận | FR-001 đến FR-008 | EXC-001 đến EXC-003, EXC-020 | DOC-001 đến DOC-006 |
| BP-02 Khảo sát/báo giá | FR-009 đến FR-016 | EXC-003, EXC-009, EXC-010 | DOC-007 đến DOC-010, DOC-027 |
| BP-03 Hợp đồng/Work Order | FR-014, FR-017, FR-018 | EXC-002, EXC-009 | DOC-008 đến DOC-011 |
| BP-04 Điều phối | FR-019 đến FR-022, FR-025 | EXC-001, EXC-004, EXC-005, EXC-010 | DOC-012, DOC-013 |
| BP-05 Mua hàng/kho | FR-031 đến FR-039, FR-047 | EXC-006 đến EXC-008, EXC-019, EXC-020 | DOC-016 đến DOC-026, DOC-037 |
| BP-06 Thực hiện/giờ công | FR-023 đến FR-030, FR-036, FR-037 | EXC-004 đến EXC-010, EXC-017 | DOC-013 đến DOC-015, DOC-024, DOC-025, DOC-027 |
| BP-07 Nghiệm thu/phát sinh | FR-016, FR-024, FR-050, FR-051 | EXC-009, EXC-011, EXC-012 | DOC-027, DOC-028, DOC-030 |
| BP-08 Tài chính | FR-030, FR-040 đến FR-049 | EXC-013 đến EXC-015, EXC-019 | DOC-031 đến DOC-039 |
| BP-09 Bảo hành/khiếu nại | FR-004, FR-048, FR-052 đến FR-054 | EXC-016, EXC-017 | DOC-004, DOC-029, DOC-030, DOC-038 |

## 6. Phân tích độ bao phủ

### 6.1. Bao phủ nguồn

| Loại nguồn | Dải/mã | Mục đích |
|---|---|---|
| Business Scope | BA-01, SCOPE-CRM đến SCOPE-RPT | Xác định phạm vi và ranh giới |
| Actor/Role | BA-02, ROLE-OWNER đến ROLE-SYSADMIN | Xác định người dùng và quyền |
| Business Process | BP-01 đến BP-09 | Xác định luồng nghiệp vụ |
| Business Rules | BR-001 đến BR-099 | Xác định điều kiện và kiểm soát |
| Exception | EXC-001 đến EXC-021 | Xác định tình huống bất thường |
| Document | DOC-001 đến DOC-042 | Xác định hồ sơ/bằng chứng |
| Approval | APR-001 đến APR-028; SOD-001 đến SOD-013 | Xác định trách nhiệm và kiểm soát |
| Requirements | FR-001 đến FR-062; NFR-001 đến NFR-025 | Xác định hành vi/chất lượng hệ thống |

### 6.2. Kiểm tra độ bao phủ cần duy trì

- Không có FR nào thiếu nguồn nghiệp vụ.
- Không có FR nào thiếu test case dự kiến.
- Không có NFR nào thiếu phương pháp xác minh.
- Các BR/EXC/DOC có ảnh hưởng đến hệ thống phải được liên kết ít nhất một FR/NFR hoặc được ghi rõ lý do không triển khai.
- Các yêu cầu PENDING/LEGAL-REVIEW phải có OPEN item và người chịu trách nhiệm ra quyết định.
- Mọi test case phải có trạng thái thực tế, ngày chạy, môi trường, dữ liệu và bằng chứng khi được thực hiện.

Bảng này là tiêu chí quản lý truy vết. Không tuyên bố độ bao phủ đã hoàn tất chỉ từ việc có mã tham chiếu; cần rà soát nội dung liên kết và kết quả test.

## 7. Quản lý thay đổi và phân tích tác động

Khi một nguồn thay đổi:
1. Xác định mã nguồn thay đổi: BP, BR, EXC, DOC, Role, APR/SOD, FR hoặc NFR.
2. Tìm tất cả hàng trong BA-09 tham chiếu mã đó.
3. Xác định FR/NFR, test case, phân hệ và tài liệu bị ảnh hưởng.
4. Kiểm tra có thay đổi quyền, trạng thái, chứng từ, dữ liệu, tài chính hoặc tích hợp không.
5. Cập nhật tài liệu gốc và BA-09 trong cùng đợt thay đổi.
6. Tạo phiên bản test mới hoặc đánh giá hồi quy; không ghi đè kết quả test cũ.
7. Cập nhật SYSTEM_MAP và lịch sử commit.

Không đổi mã định danh đã phát hành sang một nội dung khác. Nếu phạm vi yêu cầu thay đổi lớn, tạo mã mới và đánh dấu mã cũ superseded/retired có tham chiếu.

## 8. Danh sách vấn đề cần giải quyết trước baseline

| Mã | Vấn đề | Ảnh hưởng |
|---|---|---|
| OPEN-TRACE-001 | Chủ sở hữu nghiệp vụ xác nhận các FR PROPOSED/PENDING | Toàn bộ FR |
| OPEN-TRACE-002 | Chính sách và quyết định pháp lý/kế toán/nhân sự chưa hoàn tất | FR/NFR LEGAL-REVIEW |
| OPEN-TRACE-003 | Hạn mức và người duyệt thực tế chưa được chỉ định | APR, FR-012, FR-034, FR-038, FR-048, FR-056 |
| OPEN-TRACE-004 | Danh mục kỹ năng, dịch vụ, vật tư, kho và đơn vị tính chưa được cung cấp | FR-020, FR-031 đến FR-039 |
| OPEN-TRACE-005 | Policy giá, phí, hợp đồng, bảo hành, tạm ứng, công nợ chưa baseline | FR-014 đến FR-016, FR-040 đến FR-054 |
| OPEN-TRACE-006 | Quy mô người dùng/dữ liệu và mục tiêu NFR chưa xác định | NFR-012 đến NFR-016 |
| OPEN-TRACE-007 | Hệ thống ngoài và phạm vi tích hợp chưa lựa chọn | FR-061, NFR-020 |
| OPEN-TRACE-008 | Phạm vi offline và xử lý xung đột chưa được quyết định | NFR-010, NFR-011, EXC-018 |
| OPEN-TRACE-009 | Mẫu test data, môi trường và quyền truy cập test chưa chuẩn bị | Toàn bộ TC/NTC |
| OPEN-TRACE-010 | Chủ sở hữu dữ liệu và retention policy chưa xác nhận | NFR-004, NFR-019, NFR-023 |

## 9. Tiêu chí chấp nhận BA-09

BA-09 chỉ được xem là baseline khi:
- Tất cả FR-001 đến FR-062 và NFR-001 đến NFR-025 có liên kết nguồn.
- Mỗi FR có ít nhất một test case dự kiến với điều kiện chấp nhận.
- Mỗi NFR có phương pháp xác minh, môi trường và tiêu chí đo phù hợp.
- Mã BR/EXC/DOC/Role/Approval được kiểm tra đúng nội dung và phiên bản.
- Các yêu cầu không có nguồn hoặc không có chủ sở hữu được ghi nhận và xử lý.
- Các điểm PENDING/LEGAL-REVIEW có người chịu trách nhiệm và quyết định rõ.
- Kết quả test thực tế được ghi tách biệt khỏi test case dự kiến.
- Phân tích tác động được thực hiện khi nguồn hoặc yêu cầu thay đổi.

## 10. Tài liệu liên quan

- [BA-01 — Business Scope và Business Context](01-business-scope-context.md)
- [BA-02 — Actor, Role và Responsibility](02-actors-roles-responsibilities.md)
- [BA-03 — Business Process Flow](03-business-process-flow.md)
- [BA-04 — Business Rules Catalogue](04-business-rules-catalogue.md)
- [BA-05 — Exception Handling Catalogue](05-exception-handling-catalogue.md)
- [BA-06 — Document Flow và hồ sơ chứng từ](06-document-flow-and-records.md)
- [BA-07 — RACI Matrix và Approval Matrix](07-raci-and-approval-matrix.md)
- [BA-08 — Functional Requirements và Non-functional Requirements](08-functional-and-non-functional-requirements.md)
- [README dự án](../README.md)
- [SYSTEM_MAP](../SYSTEM_MAP.md)

## 11. Lịch sử phiên bản

| Phiên bản | Ngày | Nội dung |
|---|---|---|
| 0.1 | 24/12/2026 | Khởi tạo ma trận truy vết cho 62 FR, 25 NFR, 9 quy trình, BR, EXC, DOC, Role, Approval và test case dự kiến |
