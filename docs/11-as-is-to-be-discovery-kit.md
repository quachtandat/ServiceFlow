# GOV-02 — Bộ công cụ khảo sát AS-IS/TO-BE và xác nhận nghiệp vụ

- Mã tài liệu: GOV-02
- Phiên bản: 0.2
- Ngày lập: 25/12/2026
- Trạng thái: Bộ công cụ chuẩn bị phỏng vấn; chưa phải kết quả khảo sát hoặc quyết định đã được doanh nghiệp xác nhận
- Phạm vi: 153 mã OPEN từ BA-01 đến BA-09; 22 câu hỏi bổ sung RSH-OPEN được theo dõi riêng
- Phụ thuộc: GOV-01, BA-01 đến BA-09, RSH-01

## 1. Mục tiêu và giới hạn

GOV-02 giúp người điều phối khảo sát cách doanh nghiệp đang vận hành (AS-IS), xác định vấn đề và phương án tương lai (TO-BE), sau đó ghi nhận quyết định có thẩm quyền cùng bằng chứng. Tài liệu được thiết kế để dùng khi phỏng vấn chủ doanh nghiệp/ban giám đốc, quản lý vận hành, kinh doanh/CRM, nhân sự, trưởng đội, kỹ thuật viên, mua hàng, kho, kế toán, thủ quỹ/tài chính, IT và chuyên gia pháp lý/kế toán khi cần.

Không coi câu hỏi, phương án gợi ý, benchmark RSH-01 hoặc quy trình trong tài liệu BA hiện tại là policy đã được doanh nghiệp chấp thuận. Không tự gán người, hạn mức, tỷ lệ, thời hạn, SLA, KPI, lịch họp hoặc câu trả lời. Người được phỏng vấn có thể không biết hoặc không có thẩm quyền quyết định; khi đó ghi nhận đúng vai trò và chuyển câu hỏi đến người phù hợp.

## 2. Cách sử dụng

1. Trước buổi làm việc, chọn phiên WS tương ứng và lọc các mã OPEN trong ma trận mục 5.
2. Xin phép ghi chép/ghi âm nếu cần; xác nhận phạm vi được phép xem tài liệu. Ưu tiên mẫu đã ẩn danh.
3. Với mỗi quy trình, yêu cầu người tham gia mô tả một giao dịch thực tế gần đây từ đầu đến cuối; không chỉ hỏi “quy trình chuẩn”.
4. Quan sát chứng từ, hệ thống, bảng tính và cách xử lý ngoại lệ. Ghi nguồn, ngày, phiên bản và người cung cấp.
5. Tách riêng AS-IS, vấn đề/rủi ro, TO-BE đề xuất và quyết định đã được phê duyệt.
6. Đọc lại nội dung với người tham gia; ghi phần họ xác nhận và phần cần người khác xác nhận.
7. Sau phiên, cập nhật Decision Log, Evidence Register, Open Decisions Register, tài liệu BA nguồn và BA-09 theo quy trình GOV-01.

## 3. Nguyên tắc phỏng vấn và process walk-through

- Bắt đầu bằng câu hỏi mở: “Anh/chị hãy mô tả lần gần nhất quy trình này diễn ra từ lúc phát sinh đến khi đóng”.
- Hỏi ai thực hiện từng bước, hệ thống/chứng từ nào được tạo, ai kiểm tra/duyệt, trạng thái thay đổi khi nào và điều gì xảy ra nếu bước đó thất bại.
- Xin xem một trường hợp bình thường và ít nhất một trường hợp ngoại lệ có thật nếu được phép.
- Phân biệt quy trình được quy định với cách nhân viên thực tế đang làm; ghi nhận chênh lệch thay vì tự kết luận.
- Không hỏi hoặc lưu mật khẩu, OTP, số tài khoản đầy đủ, dữ liệu sức khỏe/định danh khách hàng hoặc thông tin cá nhân không cần thiết.
- Không đưa dữ liệu thật chưa ẩn danh vào repository. Bản ghi phỏng vấn lưu ở nơi doanh nghiệp cho phép; repository chỉ lưu kết quả đã được phép công bố/ẩn danh.
- Khi hai người mô tả khác nhau, ghi hai quan sát độc lập và yêu cầu chứng từ/đầu mối có thẩm quyền làm rõ; không tự chọn lời kể nào là đúng.

### Mẫu process walk-through AS-IS

| Trường | Nội dung cần ghi |
|---|---|
| Process ID / tên quy trình | BP-xx hoặc tên quy trình thực tế |
| Trường hợp mẫu | Mã tham chiếu đã ẩn danh; ngày phát sinh |
| Điểm bắt đầu / điều kiện | Sự kiện kích hoạt và dữ liệu đầu vào |
| Bước xử lý | Số bước, hành động, hệ thống, người thực hiện |
| Vai trò thực hiện / kiểm tra / duyệt | Chức danh hoặc role; chưa gán tên nếu không cần |
| Chứng từ / dữ liệu | Tên, mã, phiên bản, nơi lưu |
| Trạng thái | Trước và sau mỗi bước |
| Thời gian / điểm chờ | Thời gian thực tế nếu có dữ liệu; không ước lượng thay |
| Ngoại lệ | Điều kiện, cách xử lý, người quyết định |
| Kiểm soát | Đối chiếu, phê duyệt, nhật ký, phân tách nhiệm vụ |
| Bằng chứng | Evidence ID và nguồn |
| Điểm chưa rõ / mâu thuẫn | Nội dung cần xác minh thêm |

### Mẫu TO-BE

| Trường | Nội dung cần ghi |
|---|---|
| Vấn đề AS-IS | Dữ kiện quan sát được, không phán đoán |
| Mục tiêu thay đổi | Kết quả mong muốn và lý do |
| Phương án | Các lựa chọn thực tế, ưu/nhược điểm |
| Quy trình TO-BE | Bước, role, trạng thái, chứng từ, ngoại lệ |
| Tác động | BP/BR/EXC/DOC/Role/APR/FR/NFR và dữ liệu |
| Kiểm soát/rủi ro | SoD, pháp lý, kế toán, nhân sự, dữ liệu, an toàn |
| Quyết định | Chỉ ghi sau khi đúng thẩm quyền xác nhận |
| Điều kiện/giới hạn | Đơn vị, khu vực, dịch vụ, loại giao dịch, thời hạn hiệu lực |
| Bằng chứng | Evidence ID, biên bản, policy hoặc văn bản |

## 4. Bộ câu hỏi theo 8 phiên workshop

## WS-01 — Mô hình doanh nghiệp, dịch vụ và tổ chức

| Mã câu hỏi | Câu hỏi phỏng vấn | Bằng chứng cần xin/quan sát |
|---|---|---|
| WS-01-Q01 | Doanh nghiệp đang cung cấp dịch vụ kỹ thuật nào? Hãy liệt kê theo nhóm, biến thể, địa bàn và mức độ ưu tiên; dịch vụ nào thực sự do đội nội bộ thực hiện? | Danh mục dịch vụ hiện hành; hợp đồng/mẫu báo giá đã ẩn danh; danh sách thiết bị và phạm vi kỹ thuật. |
| WS-01-Q02 | Đơn vị vận hành hiện được tổ chức theo chi nhánh, khu vực, tổ/đội và ca như thế nào? Phạm vi địa lý nào do mỗi đơn vị quản lý? | Sơ đồ tổ chức; danh sách đơn vị/đội; sơ đồ khu vực; lịch ca mẫu. |
| WS-01-Q03 | Quy mô hiện tại và dự kiến gồm bao nhiêu nhân sự, đội, quản lý và người dùng hệ thống? Dữ liệu nào có thể dùng làm căn cứ? | Danh sách nhân sự đã ẩn danh; bảng phân ca; thống kê số WO/tháng; số lượng khách/thiết bị. |
| WS-01-Q04 | Cơ cấu chức danh và trách nhiệm thực tế của từng bộ phận là gì? Có vị trí nào đang kiêm nhiệm? | Sơ đồ tổ chức; mô tả công việc; quyết định phân công; quy chế nội bộ. |
| WS-01-Q05 | Nhà thầu phụ, đội thuê ngoài hoặc đối tác giới thiệu khách có tham gia ngay giai đoạn đầu không? Phạm vi nào vẫn do công ty chịu trách nhiệm trực tiếp? | Hợp đồng mẫu; danh sách đối tác/nhà thầu đã ẩn danh; quy trình kiểm soát chất lượng. |
| WS-01-Q06 | Những mục tiêu vận hành nào doanh nghiệp đang theo dõi? Công thức và nguồn dữ liệu của từng chỉ tiêu là gì? | Báo cáo quản trị; bảng KPI; dữ liệu mẫu đã ẩn danh; định nghĩa chỉ tiêu hiện hành. |

## WS-02 — Khách hàng, tiếp nhận, khảo sát, báo giá và hợp đồng

| Mã câu hỏi | Câu hỏi phỏng vấn | Bằng chứng cần xin/quan sát |
|---|---|---|
| WS-02-Q01 | Khách hàng đến từ kênh nào? Kênh nào là chính thức, ai tiếp nhận và thông tin tối thiểu phải ghi nhận theo từng kênh? | Phiếu tiếp nhận; biểu mẫu website/app; nhật ký hotline/chat; kịch bản CSKH. |
| WS-02-Q02 | Một khách hàng có thể có những người liên hệ, địa điểm và thiết bị nào? Ai được quyền yêu cầu dịch vụ hoặc chấp thuận báo giá tại từng địa điểm? | Hồ sơ khách hàng mẫu đã ẩn danh; giấy ủy quyền/mẫu xác minh; danh mục địa điểm và thiết bị. |
| WS-02-Q03 | Trường hợp nào cần khảo sát tại chỗ? Phí kiểm tra/di chuyển được tính, thông báo, miễn hoặc khấu trừ theo quy tắc nào? | Checklist khảo sát; bảng giá/phụ phí; báo giá; bằng chứng khách chấp thuận. |
| WS-02-Q04 | Báo giá gồm những cấu phần nào, có thời hạn hiệu lực và phiên bản ra sao? Ai được tạo, kiểm tra, duyệt và gửi? | Báo giá thực tế đã ẩn danh; bảng giá; lịch sử phiên bản; quy định chiết khấu. |
| WS-02-Q05 | Khi nào cần hợp đồng/phụ lục? Ai có thẩm quyền ký hoặc xác nhận, và xác nhận điện tử nào đang được chấp nhận? | Hợp đồng/phụ lục mẫu; quy chế ký; hồ sơ xác nhận đã ẩn danh; ý kiến pháp chế. |
| WS-02-Q06 | Một hợp đồng được chuyển thành một hay nhiều Work Order theo tiêu chí nào? Khi nào được tạm dừng, đổi lịch, hủy hoặc đóng? | Hợp đồng bảo trì mẫu; WO mẫu; lịch dịch vụ; quy định đổi/hủy. |
| WS-02-Q07 | Khi phát sinh thêm việc hoặc vật tư, ai lập báo giá mới, ai duyệt và khách chấp thuận bằng hình thức nào trước khi làm? | Báo giá phát sinh; phụ lục; nhật ký trao đổi; biên bản xác nhận. |
| WS-02-Q08 | Khách không phản hồi, từ chối khảo sát hoặc từ chối sửa chữa thì quy trình thực tế và khoản phí (nếu có) xử lý thế nào? | Các hồ sơ tình huống đã ẩn danh; điều khoản báo giá; kịch bản CSKH. |
| WS-02-Q09 | Giá, chiết khấu B2B, điều kiện thanh toán và thời hạn công nợ được xác định theo yếu tố nào? | Bảng giá theo dịch vụ/địa bàn; hợp đồng B2B; chính sách giá/chiết khấu; hồ sơ công nợ. |
| WS-02-Q10 | Kênh giao tiếp và thông báo khách hàng nào được sử dụng? Nội dung nào phải lưu lại thành bằng chứng? | Mẫu tin nhắn/email; nhật ký cuộc gọi; quy định lưu bằng chứng; mẫu đồng ý của khách. |

## WS-03 — Nhân sự, đội kỹ thuật, ca và giá vốn nhân công

| Mã câu hỏi | Câu hỏi phỏng vấn | Bằng chứng cần xin/quan sát |
|---|---|---|
| WS-03-Q01 | Danh mục chức danh, cấp bậc, kỹ năng và chứng chỉ hiện có là gì? Ai xác nhận một nhân viên đủ năng lực cho từng loại việc? | Danh sách chức danh; mô tả công việc; hồ sơ năng lực/chứng chỉ đã ẩn danh. |
| WS-03-Q02 | Một nhân viên có thể kiêm nhiệm vai trò nào? Trường hợp nào cần kiểm soát bù để tránh tự tạo, tự duyệt hoặc tự đối soát? | Bảng phân công; quy chế nhân sự; ma trận phân quyền/SoD hiện hành. |
| WS-03-Q03 | Cách bố trí đội, số người tối thiểu, ca, lịch trực, ngày nghỉ và nhân sự dự phòng được xác định ra sao? | Lịch làm/ca; lịch trực; kế hoạch điều phối; hồ sơ vắng mặt đã ẩn danh. |
| WS-03-Q04 | Quy trình phân công WO xét kỹ năng, địa bàn, tải công việc, di chuyển và mức độ khẩn cấp như thế nào? | Lịch điều phối; WO mẫu; ma trận kỹ năng; dữ liệu thời gian di chuyển. |
| WS-03-Q05 | Chấm công ghi nhận giờ bắt đầu/kết thúc, di chuyển, chờ, nghỉ, đào tạo và làm thêm bằng cách nào? Ai xác nhận và sửa sai? | Bảng chấm công; bảng công theo WO; quy chế thời giờ làm việc; phiếu điều chỉnh. |
| WS-03-Q06 | Cấu trúc lương gồm lương cố định, phụ cấp, thưởng, làm thêm và khoản hoàn chi phí nào? Kỳ tính và kỳ trả ra sao? | Quy chế lương thưởng; bảng lương mẫu đã ẩn danh; thỏa thuận lao động; rà soát HR/kế toán. |
| WS-03-Q07 | Cách xác định chi phí lao động theo giờ và phân bổ vào WO hiện tại là gì? Phần nào trực tiếp, phần nào là chi phí chung? | Bảng tính giá thành; bảng lương đã ẩn danh; phương pháp costing; ví dụ WO. |
| WS-03-Q08 | Định mức thời gian được thiết lập, cập nhật và dùng cho lập lịch/đánh giá như thế nào? Chênh lệch actual-standard cần ghi nhận nguyên nhân gì? | Định mức dịch vụ; timestamp WO; báo cáo năng suất; hồ sơ phát sinh/chờ. |
| WS-03-Q09 | Xe công ty/xe cá nhân, nhiên liệu, công tác phí, công cụ, thiết bị đo và PPE được cấp, kiểm tra và hoàn trả ra sao? | Quy chế phương tiện; sổ cấp phát; danh mục công cụ/PPE; chứng từ hoàn chi. |
| WS-03-Q10 | Huấn luyện, chứng chỉ, kiểm định và hiệu chuẩn nào bắt buộc theo loại công việc/rủi ro? | Ma trận công việc-nguy cơ; hồ sơ huấn luyện; chứng chỉ; lịch kiểm định/hiệu chuẩn. |

## WS-04 — Mua hàng, kho, vật tư và cấp phát

| Mã câu hỏi | Câu hỏi phỏng vấn | Bằng chứng cần xin/quan sát |
|---|---|---|
| WS-04-Q01 | Doanh nghiệp có những kho nào (trung tâm, khu vực, xe/đội)? Ai quản lý từng kho và phạm vi tồn kho? | Sơ đồ kho; danh sách kho/vị trí; phân công thủ kho; danh mục vật tư. |
| WS-04-Q02 | Danh mục vật tư, linh kiện, công cụ, đơn vị tính, quy cách và mức tồn được quản lý thế nào? | Danh mục vật tư; thẻ kho; quy tắc mã hàng; định mức/tồn an toàn nếu có. |
| WS-04-Q03 | Nhu cầu vật tư được tạo từ WO như thế nào? Có giữ chỗ, thay thế vật tư hoặc cấp phát theo định mức không? | Phiếu đề nghị vật tư; WO mẫu; phiếu giữ chỗ/cấp phát; lịch sử thay thế. |
| WS-04-Q04 | Quy trình đề nghị mua, hỏi giá, so sánh nhà cung cấp, PO và mua khẩn cấp ra sao? Ai phê duyệt từng bước? | Đề nghị mua; báo giá NCC; bảng so sánh; PO; quy chế mua hàng. |
| WS-04-Q05 | Ai nhận hàng, kiểm số lượng/chất lượng, xử lý thiếu/sai/hỏng và xác nhận nhập kho? | Phiếu giao hàng; biên bản kiểm nhận; phiếu nhập; hồ sơ trả hàng. |
| WS-04-Q06 | Làm sao phân biệt hàng đã xuất, kỹ thuật viên đã nhận, đã sử dụng, còn dư, hoàn trả hoặc hỏng? | Phiếu xuất/cấp phát; xác nhận nhận; bảng sử dụng theo WO; phiếu hoàn trả. |
| WS-04-Q07 | Điều chuyển giữa kho và kho xe/đội được phê duyệt, vận chuyển và xác nhận hai đầu như thế nào? | Phiếu điều chuyển; biên bản giao nhận; sổ kho xe. |
| WS-04-Q08 | Kiểm kê theo chu kỳ hoặc đột xuất thế nào? Ai xác minh nguyên nhân và duyệt điều chỉnh chênh lệch? | Biên bản kiểm kê; báo cáo chênh lệch; biên bản điều chỉnh; quy trình điều tra. |
| WS-04-Q09 | Hóa đơn đầu vào, PO, nhận hàng và công nợ nhà cung cấp được đối chiếu thế nào? | Hóa đơn đã ẩn thông tin; PO; phiếu nhận; đối chiếu công nợ; ý kiến kế toán. |
| WS-04-Q10 | Vật tư khách giao, vật tư thu hồi từ thiết bị và vật tư bảo hành được nhận diện/lưu giữ ra sao? | Biên bản nhận tài sản/vật tư; hồ sơ thu hồi; quy trình bảo hành; nhãn trạng thái. |

## WS-05 — Thu chi, công nợ, tạm ứng và quyết toán

| Mã câu hỏi | Câu hỏi phỏng vấn | Bằng chứng cần xin/quan sát |
|---|---|---|
| WS-05-Q01 | Khách thanh toán trước, trong hay sau nghiệm thu? Mốc thu, điều kiện và số tiền được thể hiện ở đâu? | Báo giá/hợp đồng; lịch thanh toán; phiếu thu; đối soát WO. |
| WS-05-Q02 | Tiền mặt do kỹ thuật viên thu được ghi nhận, giữ, bàn giao và kiểm đếm theo ca/khu vực như thế nào? | Phiếu thu; biên bản bàn giao; sổ quỹ; quy định tiền mặt theo ca/khu vực. |
| WS-05-Q03 | Ai xác nhận tiền chuyển khoản đã vào tài khoản? Xử lý giao dịch chờ, sai nội dung hoặc hoàn/đảo giao dịch ra sao? | Sao kê đã che thông tin; thông báo ngân hàng; đối soát; quy trình xác nhận. |
| WS-05-Q04 | Khách trả trước được theo dõi riêng thế nào để không tự coi là doanh thu hoặc tự bù trừ sai WO? | Sổ tiền khách trả trước; phiếu thu; hợp đồng; đối chiếu công nợ. |
| WS-05-Q05 | Công nợ khách hàng có hạn thanh toán, tuổi nợ, gia hạn, nhắc nợ và xác nhận đối chiếu như thế nào? | Sổ công nợ; báo cáo tuổi nợ; thông báo thanh toán; biên bản xác nhận. |
| WS-05-Q06 | Tạm ứng cho nhân viên/đội được duyệt, sử dụng, nộp chứng từ, hoàn phần dư và quyết toán phần vượt ra sao? | Phiếu đề nghị tạm ứng; chứng từ chi; bảng quyết toán; phiếu hoàn tiền. |
| WS-05-Q07 | Thanh toán nhà cung cấp đối chiếu PO, nhận hàng, hóa đơn và phê duyệt như thế nào? Có khoản trả trước không? | PO; biên bản nhận; hóa đơn; đề nghị thanh toán; sao kê đã ẩn danh. |
| WS-05-Q08 | Hoàn tiền, giảm giá, điều chỉnh công nợ và bù trừ được khởi tạo, duyệt và liên kết giao dịch gốc thế nào? | Đề nghị hoàn/giảm; phê duyệt; chứng từ gốc; sổ công nợ điều chỉnh. |
| WS-05-Q09 | Kế toán ghi nhận doanh thu, tiền thu, khoản thu trước, công nợ và hóa đơn theo thời điểm/căn cứ nào? | Quy trình kế toán; sổ chi tiết; hóa đơn mẫu đã ẩn danh; ý kiến kế toán/đại lý thuế. |
| WS-05-Q10 | Chi phí trực tiếp, chi phí tuyến, chi phí chung và chi phí năng lực nhàn rỗi được phân bổ ra sao? | Chính sách costing; bảng phân bổ; dữ liệu giờ công/di chuyển; báo cáo giá thành. |
| WS-05-Q11 | Ai có quyền giữ tiền, duyệt chi, đối soát và xử lý ngoại lệ? Các bước kiểm soát độc lập hiện có là gì? | Quy chế quỹ; phân quyền ngân hàng; RACI; hồ sơ hậu kiểm. |
| WS-05-Q12 | Các chỉ số tài chính theo WO/đội/khu vực được tính thế nào và đối chiếu với sổ kế toán ra sao? | Báo cáo doanh thu/giá vốn/lãi góp; KPI dictionary; báo cáo kế toán. |

## WS-06 — Nghiệm thu, bảo hành, khiếu nại và kiểm soát chất lượng

| Mã câu hỏi | Câu hỏi phỏng vấn | Bằng chứng cần xin/quan sát |
|---|---|---|
| WS-06-Q01 | Tiêu chí nghiệm thu theo từng dịch vụ là gì? Có checklist, ảnh, chữ ký hoặc xác nhận từ xa không? | Checklist nghiệm thu; biên bản; ảnh đã ẩn danh; hợp đồng/tiêu chuẩn kỹ thuật. |
| WS-06-Q02 | Có nghiệm thu một phần không? Xử lý khách vắng mặt, từ chối ký hoặc tranh chấp kết quả thế nào? | Biên bản nghiệm thu một phần; hồ sơ từ chối; nhật ký trao đổi; quy trình khiếu nại. |
| WS-06-Q03 | Bảo hành áp dụng theo loại dịch vụ, hạng mục, thời hạn, điều kiện loại trừ và bằng chứng nào? | Chính sách bảo hành; phiếu bảo hành; điều khoản báo giá/hợp đồng. |
| WS-06-Q04 | Khi phát sinh khiếu nại, phân loại mức độ, tiếp nhận, xác minh, chuyển cấp và đóng hồ sơ ra sao? | Phiếu khiếu nại; nhật ký xử lý; phân cấp; biên bản đóng. |
| WS-06-Q05 | Làm lại do lỗi kỹ thuật, lỗi vật tư, thay đổi yêu cầu hay nguyên nhân khách quan được phân biệt thế nào? | Hồ sơ làm lại; phân tích nguyên nhân; chi phí; phê duyệt khắc phục. |
| WS-06-Q06 | Ai quyết định cung cấp lại, giảm giá, hoàn tiền, sửa chữa bổ sung hoặc biện pháp khắc phục khác? | Quy trình khắc phục; thẩm quyền; hồ sơ khách chấp thuận; chứng từ tài chính. |
| WS-06-Q07 | Sự cố an toàn tại hiện trường được dừng việc, báo cáo, bảo toàn bằng chứng và xử lý như thế nào? | Quy trình an toàn; biên bản sự cố; checklist rủi ro; hồ sơ huấn luyện. |
| WS-06-Q08 | Đổi lịch, hủy, vắng nhân viên, thiếu vật tư hoặc không đủ điều kiện thi công được xử lý và thông báo ra sao? | Quy trình đổi/hủy; lịch điều phối; thông báo khách; hồ sơ ngoại lệ. |
| WS-06-Q09 | Phí kiểm tra, chi phí làm lại và chi phí bảo hành được phân loại, duyệt và quy thuộc thế nào? | Báo giá; hồ sơ bảo hành; bảng giá thành; quy trình duyệt chi phí. |
| WS-06-Q10 | Các hồ sơ chất lượng, hình ảnh và trao đổi khách phải lưu ở đâu, ai được truy cập và trong bao lâu? | Quy định lưu hồ sơ; phân quyền; mẫu hồ sơ; ý kiến pháp chế/bảo vệ dữ liệu. |

## WS-07 — Quyền hạn, phê duyệt, chứng từ và pháp lý

| Mã câu hỏi | Câu hỏi phỏng vấn | Bằng chứng cần xin/quan sát |
|---|---|---|
| WS-07-Q01 | Ai có thẩm quyền cao nhất theo từng nhóm quyết định và ai thay thế khi vắng mặt? Căn cứ ủy quyền là gì? | Điều lệ/quy chế; quyết định bổ nhiệm; văn bản ủy quyền. |
| WS-07-Q02 | Ai được tạo, kiểm tra, duyệt, thực hiện và đối soát từng giao dịch? Vai trò nào không được kiêm nhiệm? | Sơ đồ tổ chức; RACI; Approval Matrix; ma trận SoD. |
| WS-07-Q03 | Hạn mức phê duyệt báo giá, giảm giá, mua hàng, chi phí, tạm ứng, thanh toán và hoàn tiền được ban hành ở đâu? | Quy chế tài chính/mua hàng; bảng hạn mức; quyết định phân cấp. |
| WS-07-Q04 | Các chứng từ hiện hành có mẫu, mã số, người lập/kiểm tra/ký và quy tắc sửa/hủy thế nào? | Bộ chứng từ thực tế; quy chế chứng từ; sổ đăng ký mẫu. |
| WS-07-Q05 | Giao dịch nào cần chữ ký tay, chữ ký điện tử, OTP, email hoặc hình thức xác nhận khác? | Mẫu giao dịch; hợp đồng; chính sách chữ ký; ý kiến pháp chế/kế toán. |
| WS-07-Q06 | Thời hạn lưu, nơi lưu, bản gốc/bản scan, quyền truy cập và hủy hồ sơ được quy định thế nào? | Retention schedule; quy chế văn thư; quy định kế toán/pháp lý. |
| WS-07-Q07 | Quy trình khóa sổ, lập chứng từ điều chỉnh và xử lý chứng từ sai được kiểm soát ra sao? | Quy trình khóa sổ; chứng từ điều chỉnh; biên bản sai sót; ý kiến kế toán. |
| WS-07-Q08 | Ai được khóa tài khoản/giao dịch khẩn cấp, điều tra vượt quyền và phê duyệt mở lại? | Quy trình sự cố; log; biên bản điều tra; ma trận quyền khẩn cấp. |
| WS-07-Q09 | Chu kỳ hậu kiểm, rà soát quyền, kiểm kê đột xuất và kiểm tra giao dịch bất thường là gì? | Kế hoạch kiểm soát nội bộ; báo cáo hậu kiểm; biên bản kiểm kê. |
| WS-07-Q10 | Các vấn đề pháp lý, thuế, kế toán, lao động hoặc dữ liệu cá nhân nào cần chuyên gia xác nhận trước khi cấu hình? | Danh sách vấn đề; ý kiến bằng văn bản; văn bản pháp luật áp dụng; biên bản rà soát. |

## WS-08 — Dữ liệu, tích hợp, offline và yêu cầu phi chức năng

| Mã câu hỏi | Câu hỏi phỏng vấn | Bằng chứng cần xin/quan sát |
|---|---|---|
| WS-08-Q01 | Số người dùng đồng thời, chi nhánh, đội, WO, khách hàng, thiết bị, tệp và tốc độ tăng trưởng dự kiến là bao nhiêu? | Thống kê vận hành; dữ liệu lịch sử; dự báo quy mô; phạm vi pilot. |
| WS-08-Q02 | Những thao tác nào cần thời gian phản hồi nhanh? Có số liệu đo hiện tại hoặc mục tiêu đã được duyệt không? | Danh sách use case; đo thời gian hiện tại; SLA/NFR đã duyệt. |
| WS-08-Q03 | Hệ thống cần hoạt động trong khung giờ nào? Mức gián đoạn chấp nhận được và hỗ trợ ngoài giờ ra sao? | Lịch hoạt động; quy chế hỗ trợ; hợp đồng dịch vụ IT. |
| WS-08-Q04 | RPO/RTO, lịch sao lưu, nơi lưu bản sao và người chịu trách nhiệm khôi phục đã được quyết định chưa? | Backup policy; biên bản restore drill; sơ đồ hạ tầng. |
| WS-08-Q05 | Thiết bị, hệ điều hành, trình duyệt, kết nối và điều kiện sử dụng tại hiện trường nào phải hỗ trợ? | Danh mục thiết bị; khảo sát người dùng; môi trường thực tế. |
| WS-08-Q06 | Khi mất mạng, người dùng được xem/tạo/sửa dữ liệu gì? Cách đồng bộ, chống trùng và giải quyết xung đột ra sao? | Quy trình offline hiện tại; tình huống mất mạng; mẫu dữ liệu đồng bộ. |
| WS-08-Q07 | Cơ chế đăng nhập, MFA/SSO, phiên, phân quyền và thu hồi truy cập hiện dùng hoặc yêu cầu là gì? | Chính sách IAM; cấu hình hệ thống; quy trình cấp/thu hồi tài khoản. |
| WS-08-Q08 | Hệ thống kế toán, hóa đơn, ngân hàng, CRM, bản đồ, nhắn tin hoặc dịch vụ ngoài nào cần tích hợp? | Danh sách ứng dụng; hợp đồng/API docs; mẫu dữ liệu; owner hệ thống. |
| WS-08-Q09 | Dữ liệu cá nhân/nhạy cảm nào được thu thập? Ai là chủ sở hữu, ai được xem, thời hạn lưu và cách đáp ứng yêu cầu chủ thể dữ liệu? | Data inventory; privacy notice; retention; quy trình xử lý yêu cầu; rà soát chuyên môn. |
| WS-08-Q10 | Log/audit cần ghi sự kiện nào, ai được xem, thời hạn lưu và cách bảo toàn khi điều tra? | Audit policy; mẫu log; quy trình điều tra; phân quyền. |
| WS-08-Q11 | Ngôn ngữ, múi giờ, ngày nghiệp vụ, xuất dữ liệu và định dạng hồ sơ cần hỗ trợ thế nào? | Quy trình nghiệp vụ; mẫu báo cáo; chính sách dữ liệu. |
| WS-08-Q12 | Môi trường test, dữ liệu mẫu, quyền truy cập và tiêu chí nghiệm thu hệ thống sẽ được chuẩn bị ra sao? | Test strategy; test data đã ẩn danh; môi trường; danh sách người nghiệm thu. |


## 5. Ma trận truy vết đủ 153 quyết định BA-01 đến BA-09

Mỗi mã dưới đây được gán theo nội dung cụ thể của quyết định tới câu hỏi phù hợp nhất và phiên làm việc tương ứng. Đây là phân tuyến khảo sát, không phải xác nhận nội dung. Câu hỏi liên quan có thể được dùng bổ sung ở phiên khác nếu phát hiện phụ thuộc.

| Mã OPEN gốc | Phiên | Câu hỏi dẫn | Nhóm bằng chứng cần đối chiếu |
|---|---|---|---|
| OPEN-001 | WS-01 | WS-01-Q01 | Tổ chức, danh mục dịch vụ, quy mô, phân vùng |
| OPEN-002 | WS-01 | WS-01-Q02 | Tổ chức, danh mục dịch vụ, quy mô, phân vùng |
| OPEN-003 | WS-01 | WS-01-Q03 | Tổ chức, danh mục dịch vụ, quy mô, phân vùng |
| OPEN-004 | WS-03 | WS-03-Q06 | Hồ sơ nhân sự, kỹ năng, ca, chấm công, payroll |
| OPEN-005 | WS-05 | WS-05-Q10 | Phiếu thu/chi, bàn giao tiền, công nợ, tạm ứng, kế toán |
| OPEN-006 | WS-02 | WS-02-Q09 | Hồ sơ khách, kênh tiếp nhận, khảo sát, báo giá, hợp đồng |
| OPEN-007 | WS-05 | WS-05-Q02 | Phiếu thu/chi, bàn giao tiền, công nợ, tạm ứng, kế toán |
| OPEN-008 | WS-04 | WS-04-Q01 | Danh mục kho/vật tư, mua hàng, nhận hàng, cấp phát, kiểm kê |
| OPEN-009 | WS-07 | WS-07-Q03 | Quy chế, phân quyền, phê duyệt, chứng từ, ý kiến chuyên môn |
| OPEN-010 | WS-05 | WS-05-Q01 | Phiếu thu/chi, bàn giao tiền, công nợ, tạm ứng, kế toán |
| OPEN-011 | WS-06 | WS-06-Q03 | Nghiệm thu, bảo hành, khiếu nại, an toàn, làm lại |
| OPEN-012 | WS-08 | WS-08-Q08 | Kiến trúc hiện trạng, dữ liệu, tích hợp, bảo mật, vận hành |
| OPEN-013 | WS-02 | WS-02-Q01 | Hồ sơ khách, kênh tiếp nhận, khảo sát, báo giá, hợp đồng |
| OPEN-014 | WS-01 | WS-01-Q06 | Tổ chức, danh mục dịch vụ, quy mô, phân vùng |
| OPEN-015 | WS-07 | WS-07-Q06 | Quy chế, phân quyền, phê duyệt, chứng từ, ý kiến chuyên môn |
| OPEN-ROLE-001 | WS-01 | WS-01-Q04 | Tổ chức, danh mục dịch vụ, quy mô, phân vùng |
| OPEN-ROLE-002 | WS-07 | WS-07-Q02 | Quy chế, phân quyền, phê duyệt, chứng từ, ý kiến chuyên môn |
| OPEN-ROLE-003 | WS-01 | WS-01-Q02 | Tổ chức, danh mục dịch vụ, quy mô, phân vùng |
| OPEN-ROLE-004 | WS-07 | WS-07-Q03 | Quy chế, phân quyền, phê duyệt, chứng từ, ý kiến chuyên môn |
| OPEN-ROLE-005 | WS-07 | WS-07-Q03 | Quy chế, phân quyền, phê duyệt, chứng từ, ý kiến chuyên môn |
| OPEN-ROLE-006 | WS-03 | WS-03-Q05 | Hồ sơ nhân sự, kỹ năng, ca, chấm công, payroll |
| OPEN-ROLE-007 | WS-05 | WS-05-Q02 | Phiếu thu/chi, bàn giao tiền, công nợ, tạm ứng, kế toán |
| OPEN-ROLE-008 | WS-08 | WS-08-Q07 | Kiến trúc hiện trạng, dữ liệu, tích hợp, bảo mật, vận hành |
| OPEN-ROLE-009 | WS-01 | WS-01-Q05 | Tổ chức, danh mục dịch vụ, quy mô, phân vùng |
| OPEN-ROLE-010 | WS-07 | WS-07-Q02 | Quy chế, phân quyền, phê duyệt, chứng từ, ý kiến chuyên môn |
| OPEN-ROLE-011 | WS-06 | WS-06-Q02 | Nghiệm thu, bảo hành, khiếu nại, an toàn, làm lại |
| OPEN-ROLE-012 | WS-07 | WS-07-Q01 | Quy chế, phân quyền, phê duyệt, chứng từ, ý kiến chuyên môn |
| OPEN-BP-001 | WS-01 | WS-01-Q01 | Tổ chức, danh mục dịch vụ, quy mô, phân vùng |
| OPEN-BP-002 | WS-02 | WS-02-Q01 | Hồ sơ khách, kênh tiếp nhận, khảo sát, báo giá, hợp đồng |
| OPEN-BP-003 | WS-02 | WS-02-Q03 | Hồ sơ khách, kênh tiếp nhận, khảo sát, báo giá, hợp đồng |
| OPEN-BP-004 | WS-02 | WS-02-Q04 | Hồ sơ khách, kênh tiếp nhận, khảo sát, báo giá, hợp đồng |
| OPEN-BP-005 | WS-02 | WS-02-Q05 | Hồ sơ khách, kênh tiếp nhận, khảo sát, báo giá, hợp đồng |
| OPEN-BP-006 | WS-02 | WS-02-Q06 | Hồ sơ khách, kênh tiếp nhận, khảo sát, báo giá, hợp đồng |
| OPEN-BP-007 | WS-03 | WS-03-Q04 | Hồ sơ nhân sự, kỹ năng, ca, chấm công, payroll |
| OPEN-BP-008 | WS-03 | WS-03-Q01 | Hồ sơ nhân sự, kỹ năng, ca, chấm công, payroll |
| OPEN-BP-009 | WS-04 | WS-04-Q01 | Danh mục kho/vật tư, mua hàng, nhận hàng, cấp phát, kiểm kê |
| OPEN-BP-010 | WS-04 | WS-04-Q04 | Danh mục kho/vật tư, mua hàng, nhận hàng, cấp phát, kiểm kê |
| OPEN-BP-011 | WS-04 | WS-04-Q05 | Danh mục kho/vật tư, mua hàng, nhận hàng, cấp phát, kiểm kê |
| OPEN-BP-012 | WS-03 | WS-03-Q05 | Hồ sơ nhân sự, kỹ năng, ca, chấm công, payroll |
| OPEN-BP-013 | WS-06 | WS-06-Q01 | Nghiệm thu, bảo hành, khiếu nại, an toàn, làm lại |
| OPEN-BP-014 | WS-05 | WS-05-Q01 | Phiếu thu/chi, bàn giao tiền, công nợ, tạm ứng, kế toán |
| OPEN-BP-015 | WS-05 | WS-05-Q02 | Phiếu thu/chi, bàn giao tiền, công nợ, tạm ứng, kế toán |
| OPEN-BP-016 | WS-05 | WS-05-Q10 | Phiếu thu/chi, bàn giao tiền, công nợ, tạm ứng, kế toán |
| OPEN-BP-017 | WS-06 | WS-06-Q03 | Nghiệm thu, bảo hành, khiếu nại, an toàn, làm lại |
| OPEN-BP-018 | WS-06 | WS-06-Q06 | Nghiệm thu, bảo hành, khiếu nại, an toàn, làm lại |
| OPEN-BP-019 | WS-07 | WS-07-Q06 | Quy chế, phân quyền, phê duyệt, chứng từ, ý kiến chuyên môn |
| OPEN-BR-001 | WS-01 | WS-01-Q01 | Tổ chức, danh mục dịch vụ, quy mô, phân vùng |
| OPEN-BR-002 | WS-02 | WS-02-Q01 | Hồ sơ khách, kênh tiếp nhận, khảo sát, báo giá, hợp đồng |
| OPEN-BR-003 | WS-02 | WS-02-Q02 | Hồ sơ khách, kênh tiếp nhận, khảo sát, báo giá, hợp đồng |
| OPEN-BR-004 | WS-02 | WS-02-Q03 | Hồ sơ khách, kênh tiếp nhận, khảo sát, báo giá, hợp đồng |
| OPEN-BR-005 | WS-02 | WS-02-Q04 | Hồ sơ khách, kênh tiếp nhận, khảo sát, báo giá, hợp đồng |
| OPEN-BR-006 | WS-02 | WS-02-Q05 | Hồ sơ khách, kênh tiếp nhận, khảo sát, báo giá, hợp đồng |
| OPEN-BR-007 | WS-02 | WS-02-Q06 | Hồ sơ khách, kênh tiếp nhận, khảo sát, báo giá, hợp đồng |
| OPEN-BR-008 | WS-01 | WS-01-Q02 | Tổ chức, danh mục dịch vụ, quy mô, phân vùng |
| OPEN-BR-009 | WS-03 | WS-03-Q01 | Hồ sơ nhân sự, kỹ năng, ca, chấm công, payroll |
| OPEN-BR-010 | WS-04 | WS-04-Q01 | Danh mục kho/vật tư, mua hàng, nhận hàng, cấp phát, kiểm kê |
| OPEN-BR-011 | WS-04 | WS-04-Q04 | Danh mục kho/vật tư, mua hàng, nhận hàng, cấp phát, kiểm kê |
| OPEN-BR-012 | WS-03 | WS-03-Q05 | Hồ sơ nhân sự, kỹ năng, ca, chấm công, payroll |
| OPEN-BR-013 | WS-05 | WS-05-Q10 | Phiếu thu/chi, bàn giao tiền, công nợ, tạm ứng, kế toán |
| OPEN-BR-014 | WS-05 | WS-05-Q01 | Phiếu thu/chi, bàn giao tiền, công nợ, tạm ứng, kế toán |
| OPEN-BR-015 | WS-05 | WS-05-Q02 | Phiếu thu/chi, bàn giao tiền, công nợ, tạm ứng, kế toán |
| OPEN-BR-016 | WS-05 | WS-05-Q06 | Phiếu thu/chi, bàn giao tiền, công nợ, tạm ứng, kế toán |
| OPEN-BR-017 | WS-05 | WS-05-Q08 | Phiếu thu/chi, bàn giao tiền, công nợ, tạm ứng, kế toán |
| OPEN-BR-018 | WS-06 | WS-06-Q01 | Nghiệm thu, bảo hành, khiếu nại, an toàn, làm lại |
| OPEN-BR-019 | WS-06 | WS-06-Q03 | Nghiệm thu, bảo hành, khiếu nại, an toàn, làm lại |
| OPEN-BR-020 | WS-07 | WS-07-Q02 | Quy chế, phân quyền, phê duyệt, chứng từ, ý kiến chuyên môn |
| OPEN-BR-021 | WS-08 | WS-08-Q08 | Kiến trúc hiện trạng, dữ liệu, tích hợp, bảo mật, vận hành |
| OPEN-BR-022 | WS-08 | WS-08-Q09 | Kiến trúc hiện trạng, dữ liệu, tích hợp, bảo mật, vận hành |
| OPEN-BR-023 | WS-01 | WS-01-Q06 | Tổ chức, danh mục dịch vụ, quy mô, phân vùng |
| OPEN-EXC-001 | WS-02 | WS-02-Q08 | Hồ sơ khách, kênh tiếp nhận, khảo sát, báo giá, hợp đồng |
| OPEN-EXC-002 | WS-02 | WS-02-Q08 | Hồ sơ khách, kênh tiếp nhận, khảo sát, báo giá, hợp đồng |
| OPEN-EXC-003 | WS-02 | WS-02-Q04 | Hồ sơ khách, kênh tiếp nhận, khảo sát, báo giá, hợp đồng |
| OPEN-EXC-004 | WS-03 | WS-03-Q03 | Hồ sơ nhân sự, kỹ năng, ca, chấm công, payroll |
| OPEN-EXC-005 | WS-03 | WS-03-Q01 | Hồ sơ nhân sự, kỹ năng, ca, chấm công, payroll |
| OPEN-EXC-006 | WS-04 | WS-04-Q04 | Danh mục kho/vật tư, mua hàng, nhận hàng, cấp phát, kiểm kê |
| OPEN-EXC-007 | WS-04 | WS-04-Q05 | Danh mục kho/vật tư, mua hàng, nhận hàng, cấp phát, kiểm kê |
| OPEN-EXC-008 | WS-04 | WS-04-Q08 | Danh mục kho/vật tư, mua hàng, nhận hàng, cấp phát, kiểm kê |
| OPEN-EXC-009 | WS-02 | WS-02-Q07 | Hồ sơ khách, kênh tiếp nhận, khảo sát, báo giá, hợp đồng |
| OPEN-EXC-010 | WS-06 | WS-06-Q07 | Nghiệm thu, bảo hành, khiếu nại, an toàn, làm lại |
| OPEN-EXC-011 | WS-06 | WS-06-Q02 | Nghiệm thu, bảo hành, khiếu nại, an toàn, làm lại |
| OPEN-EXC-012 | WS-06 | WS-06-Q04 | Nghiệm thu, bảo hành, khiếu nại, an toàn, làm lại |
| OPEN-EXC-013 | WS-05 | WS-05-Q02 | Phiếu thu/chi, bàn giao tiền, công nợ, tạm ứng, kế toán |
| OPEN-EXC-014 | WS-05 | WS-05-Q05 | Phiếu thu/chi, bàn giao tiền, công nợ, tạm ứng, kế toán |
| OPEN-EXC-015 | WS-05 | WS-05-Q06 | Phiếu thu/chi, bàn giao tiền, công nợ, tạm ứng, kế toán |
| OPEN-EXC-016 | WS-06 | WS-06-Q03 | Nghiệm thu, bảo hành, khiếu nại, an toàn, làm lại |
| OPEN-EXC-017 | WS-06 | WS-06-Q05 | Nghiệm thu, bảo hành, khiếu nại, an toàn, làm lại |
| OPEN-EXC-018 | WS-08 | WS-08-Q06 | Kiến trúc hiện trạng, dữ liệu, tích hợp, bảo mật, vận hành |
| OPEN-EXC-019 | WS-08 | WS-08-Q06 | Kiến trúc hiện trạng, dữ liệu, tích hợp, bảo mật, vận hành |
| OPEN-EXC-020 | WS-08 | WS-08-Q09 | Kiến trúc hiện trạng, dữ liệu, tích hợp, bảo mật, vận hành |
| OPEN-EXC-021 | WS-07 | WS-07-Q08 | Quy chế, phân quyền, phê duyệt, chứng từ, ý kiến chuyên môn |
| OPEN-DOC-001 | WS-02 | WS-02-Q01 | Hồ sơ khách, kênh tiếp nhận, khảo sát, báo giá, hợp đồng |
| OPEN-DOC-002 | WS-02 | WS-02-Q02 | Hồ sơ khách, kênh tiếp nhận, khảo sát, báo giá, hợp đồng |
| OPEN-DOC-003 | WS-02 | WS-02-Q03 | Hồ sơ khách, kênh tiếp nhận, khảo sát, báo giá, hợp đồng |
| OPEN-DOC-004 | WS-02 | WS-02-Q04 | Hồ sơ khách, kênh tiếp nhận, khảo sát, báo giá, hợp đồng |
| OPEN-DOC-005 | WS-02 | WS-02-Q05 | Hồ sơ khách, kênh tiếp nhận, khảo sát, báo giá, hợp đồng |
| OPEN-DOC-006 | WS-07 | WS-07-Q04 | Quy chế, phân quyền, phê duyệt, chứng từ, ý kiến chuyên môn |
| OPEN-DOC-007 | WS-07 | WS-07-Q05 | Quy chế, phân quyền, phê duyệt, chứng từ, ý kiến chuyên môn |
| OPEN-DOC-008 | WS-02 | WS-02-Q06 | Hồ sơ khách, kênh tiếp nhận, khảo sát, báo giá, hợp đồng |
| OPEN-DOC-009 | WS-03 | WS-03-Q05 | Hồ sơ nhân sự, kỹ năng, ca, chấm công, payroll |
| OPEN-DOC-010 | WS-04 | WS-04-Q04 | Danh mục kho/vật tư, mua hàng, nhận hàng, cấp phát, kiểm kê |
| OPEN-DOC-011 | WS-04 | WS-04-Q06 | Danh mục kho/vật tư, mua hàng, nhận hàng, cấp phát, kiểm kê |
| OPEN-DOC-012 | WS-04 | WS-04-Q09 | Danh mục kho/vật tư, mua hàng, nhận hàng, cấp phát, kiểm kê |
| OPEN-DOC-013 | WS-06 | WS-06-Q01 | Nghiệm thu, bảo hành, khiếu nại, an toàn, làm lại |
| OPEN-DOC-014 | WS-05 | WS-05-Q02 | Phiếu thu/chi, bàn giao tiền, công nợ, tạm ứng, kế toán |
| OPEN-DOC-015 | WS-05 | WS-05-Q05 | Phiếu thu/chi, bàn giao tiền, công nợ, tạm ứng, kế toán |
| OPEN-DOC-016 | WS-05 | WS-05-Q06 | Phiếu thu/chi, bàn giao tiền, công nợ, tạm ứng, kế toán |
| OPEN-DOC-017 | WS-05 | WS-05-Q07 | Phiếu thu/chi, bàn giao tiền, công nợ, tạm ứng, kế toán |
| OPEN-DOC-018 | WS-05 | WS-05-Q08 | Phiếu thu/chi, bàn giao tiền, công nợ, tạm ứng, kế toán |
| OPEN-DOC-019 | WS-06 | WS-06-Q04 | Nghiệm thu, bảo hành, khiếu nại, an toàn, làm lại |
| OPEN-DOC-020 | WS-07 | WS-07-Q08 | Quy chế, phân quyền, phê duyệt, chứng từ, ý kiến chuyên môn |
| OPEN-DOC-021 | WS-07 | WS-07-Q06 | Quy chế, phân quyền, phê duyệt, chứng từ, ý kiến chuyên môn |
| OPEN-DOC-022 | WS-07 | WS-07-Q04 | Quy chế, phân quyền, phê duyệt, chứng từ, ý kiến chuyên môn |
| OPEN-DOC-023 | WS-07 | WS-07-Q07 | Quy chế, phân quyền, phê duyệt, chứng từ, ý kiến chuyên môn |
| OPEN-APR-001 | WS-07 | WS-07-Q01 | Quy chế, phân quyền, phê duyệt, chứng từ, ý kiến chuyên môn |
| OPEN-APR-002 | WS-07 | WS-07-Q03 | Quy chế, phân quyền, phê duyệt, chứng từ, ý kiến chuyên môn |
| OPEN-APR-003 | WS-07 | WS-07-Q03 | Quy chế, phân quyền, phê duyệt, chứng từ, ý kiến chuyên môn |
| OPEN-APR-004 | WS-07 | WS-07-Q05 | Quy chế, phân quyền, phê duyệt, chứng từ, ý kiến chuyên môn |
| OPEN-APR-005 | WS-04 | WS-04-Q04 | Danh mục kho/vật tư, mua hàng, nhận hàng, cấp phát, kiểm kê |
| OPEN-APR-006 | WS-04 | WS-04-Q05 | Danh mục kho/vật tư, mua hàng, nhận hàng, cấp phát, kiểm kê |
| OPEN-APR-007 | WS-04 | WS-04-Q07 | Danh mục kho/vật tư, mua hàng, nhận hàng, cấp phát, kiểm kê |
| OPEN-APR-008 | WS-03 | WS-03-Q05 | Hồ sơ nhân sự, kỹ năng, ca, chấm công, payroll |
| OPEN-APR-009 | WS-05 | WS-05-Q06 | Phiếu thu/chi, bàn giao tiền, công nợ, tạm ứng, kế toán |
| OPEN-APR-010 | WS-05 | WS-05-Q07 | Phiếu thu/chi, bàn giao tiền, công nợ, tạm ứng, kế toán |
| OPEN-APR-011 | WS-05 | WS-05-Q05 | Phiếu thu/chi, bàn giao tiền, công nợ, tạm ứng, kế toán |
| OPEN-APR-012 | WS-06 | WS-06-Q06 | Nghiệm thu, bảo hành, khiếu nại, an toàn, làm lại |
| OPEN-APR-013 | WS-07 | WS-07-Q02 | Quy chế, phân quyền, phê duyệt, chứng từ, ý kiến chuyên môn |
| OPEN-APR-014 | WS-07 | WS-07-Q08 | Quy chế, phân quyền, phê duyệt, chứng từ, ý kiến chuyên môn |
| OPEN-APR-015 | WS-07 | WS-07-Q01 | Quy chế, phân quyền, phê duyệt, chứng từ, ý kiến chuyên môn |
| OPEN-APR-016 | WS-07 | WS-07-Q09 | Quy chế, phân quyền, phê duyệt, chứng từ, ý kiến chuyên môn |
| OPEN-APR-017 | WS-01 | WS-01-Q02 | Tổ chức, danh mục dịch vụ, quy mô, phân vùng |
| OPEN-NFR-001 | WS-08 | WS-08-Q01 | Kiến trúc hiện trạng, dữ liệu, tích hợp, bảo mật, vận hành |
| OPEN-NFR-002 | WS-08 | WS-08-Q02 | Kiến trúc hiện trạng, dữ liệu, tích hợp, bảo mật, vận hành |
| OPEN-NFR-003 | WS-08 | WS-08-Q03 | Kiến trúc hiện trạng, dữ liệu, tích hợp, bảo mật, vận hành |
| OPEN-NFR-004 | WS-08 | WS-08-Q04 | Kiến trúc hiện trạng, dữ liệu, tích hợp, bảo mật, vận hành |
| OPEN-NFR-005 | WS-08 | WS-08-Q05 | Kiến trúc hiện trạng, dữ liệu, tích hợp, bảo mật, vận hành |
| OPEN-NFR-006 | WS-08 | WS-08-Q06 | Kiến trúc hiện trạng, dữ liệu, tích hợp, bảo mật, vận hành |
| OPEN-NFR-007 | WS-08 | WS-08-Q07 | Kiến trúc hiện trạng, dữ liệu, tích hợp, bảo mật, vận hành |
| OPEN-NFR-008 | WS-08 | WS-08-Q09 | Kiến trúc hiện trạng, dữ liệu, tích hợp, bảo mật, vận hành |
| OPEN-NFR-009 | WS-08 | WS-08-Q08 | Kiến trúc hiện trạng, dữ liệu, tích hợp, bảo mật, vận hành |
| OPEN-NFR-010 | WS-08 | WS-08-Q05 | Kiến trúc hiện trạng, dữ liệu, tích hợp, bảo mật, vận hành |
| OPEN-NFR-011 | WS-08 | WS-08-Q10 | Kiến trúc hiện trạng, dữ liệu, tích hợp, bảo mật, vận hành |
| OPEN-NFR-012 | WS-08 | WS-08-Q11 | Kiến trúc hiện trạng, dữ liệu, tích hợp, bảo mật, vận hành |
| OPEN-NFR-013 | WS-08 | WS-08-Q09 | Kiến trúc hiện trạng, dữ liệu, tích hợp, bảo mật, vận hành |
| OPEN-TRACE-001 | WS-07 | WS-07-Q10 | Quy chế, phân quyền, phê duyệt, chứng từ, ý kiến chuyên môn |
| OPEN-TRACE-002 | WS-07 | WS-07-Q10 | Quy chế, phân quyền, phê duyệt, chứng từ, ý kiến chuyên môn |
| OPEN-TRACE-003 | WS-07 | WS-07-Q03 | Quy chế, phân quyền, phê duyệt, chứng từ, ý kiến chuyên môn |
| OPEN-TRACE-004 | WS-04 | WS-04-Q02 | Danh mục kho/vật tư, mua hàng, nhận hàng, cấp phát, kiểm kê |
| OPEN-TRACE-005 | WS-02 | WS-02-Q09 | Hồ sơ khách, kênh tiếp nhận, khảo sát, báo giá, hợp đồng |
| OPEN-TRACE-006 | WS-08 | WS-08-Q01 | Kiến trúc hiện trạng, dữ liệu, tích hợp, bảo mật, vận hành |
| OPEN-TRACE-007 | WS-08 | WS-08-Q08 | Kiến trúc hiện trạng, dữ liệu, tích hợp, bảo mật, vận hành |
| OPEN-TRACE-008 | WS-08 | WS-08-Q06 | Kiến trúc hiện trạng, dữ liệu, tích hợp, bảo mật, vận hành |
| OPEN-TRACE-009 | WS-08 | WS-08-Q12 | Kiến trúc hiện trạng, dữ liệu, tích hợp, bảo mật, vận hành |
| OPEN-TRACE-010 | WS-08 | WS-08-Q09 | Kiến trúc hiện trạng, dữ liệu, tích hợp, bảo mật, vận hành |

## 6. Câu hỏi bổ sung từ RSH-01 (không thuộc tổng 153)

Các mã RSH-OPEN được giữ tách biệt. Không cộng vào tổng 153 mã BA.

| Mã RSH-OPEN | Phiên đề xuất | Câu hỏi dẫn |
|---|---|---|
| RSH-OPEN-001 | WS-03 | WS-03-Q01 — xác minh chủ đề RSH-OPEN-001 với dữ liệu thực tế, phạm vi áp dụng và người có thẩm quyền. |
| RSH-OPEN-002 | WS-03 | WS-03-Q02 — xác minh chủ đề RSH-OPEN-002 với dữ liệu thực tế, phạm vi áp dụng và người có thẩm quyền. |
| RSH-OPEN-003 | WS-03 | WS-03-Q03 — xác minh chủ đề RSH-OPEN-003 với dữ liệu thực tế, phạm vi áp dụng và người có thẩm quyền. |
| RSH-OPEN-004 | WS-03 | WS-03-Q04 — xác minh chủ đề RSH-OPEN-004 với dữ liệu thực tế, phạm vi áp dụng và người có thẩm quyền. |
| RSH-OPEN-005 | WS-03 | WS-03-Q05 — xác minh chủ đề RSH-OPEN-005 với dữ liệu thực tế, phạm vi áp dụng và người có thẩm quyền. |
| RSH-OPEN-006 | WS-03 | WS-03-Q06 — xác minh chủ đề RSH-OPEN-006 với dữ liệu thực tế, phạm vi áp dụng và người có thẩm quyền. |
| RSH-OPEN-007 | WS-03 | WS-03-Q07 — xác minh chủ đề RSH-OPEN-007 với dữ liệu thực tế, phạm vi áp dụng và người có thẩm quyền. |
| RSH-OPEN-008 | WS-03 | WS-03-Q08 — xác minh chủ đề RSH-OPEN-008 với dữ liệu thực tế, phạm vi áp dụng và người có thẩm quyền. |
| RSH-OPEN-009 | WS-03 | WS-03-Q09 — xác minh chủ đề RSH-OPEN-009 với dữ liệu thực tế, phạm vi áp dụng và người có thẩm quyền. |
| RSH-OPEN-010 | WS-03 | WS-03-Q10 — xác minh chủ đề RSH-OPEN-010 với dữ liệu thực tế, phạm vi áp dụng và người có thẩm quyền. |
| RSH-OPEN-011 | WS-03 | WS-03-Q01 — xác minh chủ đề RSH-OPEN-011 với dữ liệu thực tế, phạm vi áp dụng và người có thẩm quyền. |
| RSH-OPEN-012 | WS-03 | WS-03-Q02 — xác minh chủ đề RSH-OPEN-012 với dữ liệu thực tế, phạm vi áp dụng và người có thẩm quyền. |
| RSH-OPEN-013 | WS-03 | WS-03-Q03 — xác minh chủ đề RSH-OPEN-013 với dữ liệu thực tế, phạm vi áp dụng và người có thẩm quyền. |
| RSH-OPEN-014 | WS-03 | WS-03-Q04 — xác minh chủ đề RSH-OPEN-014 với dữ liệu thực tế, phạm vi áp dụng và người có thẩm quyền. |
| RSH-OPEN-015 | WS-02 | WS-02-Q05 — xác minh chủ đề RSH-OPEN-015 với dữ liệu thực tế, phạm vi áp dụng và người có thẩm quyền. |
| RSH-OPEN-016 | WS-02 | WS-02-Q06 — xác minh chủ đề RSH-OPEN-016 với dữ liệu thực tế, phạm vi áp dụng và người có thẩm quyền. |
| RSH-OPEN-017 | WS-02 | WS-02-Q07 — xác minh chủ đề RSH-OPEN-017 với dữ liệu thực tế, phạm vi áp dụng và người có thẩm quyền. |
| RSH-OPEN-018 | WS-02 | WS-02-Q08 — xác minh chủ đề RSH-OPEN-018 với dữ liệu thực tế, phạm vi áp dụng và người có thẩm quyền. |
| RSH-OPEN-019 | WS-02 | WS-02-Q09 — xác minh chủ đề RSH-OPEN-019 với dữ liệu thực tế, phạm vi áp dụng và người có thẩm quyền. |
| RSH-OPEN-020 | WS-05 | WS-05-Q08 — xác minh chủ đề RSH-OPEN-020 với dữ liệu thực tế, phạm vi áp dụng và người có thẩm quyền. |
| RSH-OPEN-021 | WS-05 | WS-05-Q09 — xác minh chủ đề RSH-OPEN-021 với dữ liệu thực tế, phạm vi áp dụng và người có thẩm quyền. |
| RSH-OPEN-022 | WS-01 | WS-01-Q04 — xác minh chủ đề RSH-OPEN-022 với dữ liệu thực tế, phạm vi áp dụng và người có thẩm quyền. |


## 7. Mẫu Evidence Register

| Evidence ID | Mã OPEN liên quan | Tên/loại bằng chứng | Nguồn cung cấp | Ngày/phiên bản | Phạm vi áp dụng | Tình trạng ẩn danh/quyền sử dụng | Kết luận hỗ trợ | Vị trí lưu được phép |
|---|---|---|---|---|---|---|---|---|
| EVD-001 | OPEN-... | Chưa điền | Chưa điền | Chưa điền | Chưa điền | Chưa xác minh | Chưa đánh giá | Chưa chỉ định |

Quy tắc: một bằng chứng có thể hỗ trợ nhiều quyết định nhưng phải ghi rõ giới hạn; tài liệu cũ không tự động đại diện policy hiện hành; lời kể không có chứng từ phải ghi là phỏng vấn, không mô tả như văn bản chính thức.

## 8. Mẫu Decision Log

| Trường | Giá trị cần ghi |
|---|---|
| Decision ID | Mã OPEN gốc, không tạo mã thay thế |
| Câu hỏi | Câu hỏi cụ thể cần quyết định |
| AS-IS | Cách làm thực tế và nguồn |
| Vấn đề/rủi ro | Tác động quan sát được |
| TO-BE options | Các phương án đã thảo luận và đánh đổi |
| Quyết định | Nội dung được chấp thuận hoặc lý do chưa quyết định |
| Người xác nhận | Họ tên/chức danh do doanh nghiệp cung cấp |
| Căn cứ thẩm quyền | Quy chế, ủy quyền hoặc xác nhận của cấp có thẩm quyền |
| Người rà soát chuyên môn | Kế toán/nhân sự/pháp chế/IT hoặc chuyên môn liên quan |
| Ngày xác nhận / hiệu lực | Ngày thực tế; không điền trước |
| Phạm vi | Toàn công ty/đơn vị/khu vực/dịch vụ/giao dịch |
| Evidence IDs | Liên kết EVD |
| Tác động tài liệu | BA-01…BA-09, RSH-01, GOV, mã BP/BR/EXC/DOC/Role/APR/FR/NFR |
| Trạng thái | OPEN / ASSIGNED / IN_REVIEW / DECIDED / DEFERRED / REJECTED / SUPERSEDED |
| Người cập nhật và ngày cập nhật | Chỉ điền sau khi được phân công |

Không dùng trạng thái DECIDED nếu chỉ mới có đề xuất, lời nói chưa rõ thẩm quyền hoặc bằng chứng mâu thuẫn chưa xử lý. DEFERRED cần người chấp thuận, lý do, tác động, phạm vi và thời điểm xem xét lại.

## 9. Xử lý trường hợp chưa rõ, không có policy hoặc có mâu thuẫn

- **Người trả lời không biết:** ghi “Chưa xác định”; ghi vai trò cần hỏi tiếp nếu đã được chỉ ra. Không tự điền.
- **Doanh nghiệp chưa có policy:** ghi “Chưa có quy định chính thức”; mô tả cách làm thực tế, biến thể giữa các đơn vị/ca và rủi ro. Chỉ tạo đề xuất TO-BE riêng.
- **Thực tế khác quy chế:** lưu riêng bản quy chế và bằng chứng vận hành; ghi chênh lệch, tần suất và tác động. Chuyển người có thẩm quyền xử lý.
- **Nhiều đơn vị làm khác nhau:** ghi từng biến thể theo đơn vị/khu vực/ca/dịch vụ; không lấy một đơn vị làm chuẩn toàn công ty khi chưa có quyết định.
- **Hai nguồn mâu thuẫn:** ghi Evidence ID của cả hai, thời điểm, người cung cấp, phiên bản và phạm vi; yêu cầu chủ sở hữu quy trình/đúng chuyên môn xác minh.
- **Không được cung cấp bằng chứng:** ghi rõ đã yêu cầu loại tài liệu nào, lý do không có/không được chia sẻ và mức tin cậy còn hạn chế.
- **Chưa thể quyết định:** để OPEN hoặc IN_REVIEW; nêu blocker, phụ thuộc và tác động. Không tự chuyển DEFERRED.
- **Vấn đề pháp lý/kế toán/nhân sự/dữ liệu:** chuyển chuyên gia phù hợp; không dùng ý kiến BA thay tư vấn chuyên môn hoặc văn bản pháp luật.

## 10. Bảo mật và dữ liệu cá nhân

- Chỉ thu thập dữ liệu cần thiết cho mục tiêu khảo sát; thông báo mục đích và xin phép theo quy định/quy chế của doanh nghiệp.
- Ưu tiên bản mẫu giả lập hoặc đã ẩn danh; che tên, số điện thoại, địa chỉ cụ thể, tài khoản ngân hàng, chữ ký, mã định danh, thông tin khách hàng và nhân viên.
- Không đưa hồ sơ khách hàng/nhân viên, bảng lương định danh, thông tin đăng nhập, token, khóa API, bí mật hợp đồng hoặc dữ liệu nhạy cảm vào GitHub.
- Không ghi âm/chụp ảnh màn hình nếu chưa được phép; không chuyển tài liệu nội bộ sang thiết bị hoặc dịch vụ cá nhân trái quy định.
- Ghi rõ chủ sở hữu bằng chứng, mục đích sử dụng, người được truy cập, thời hạn lưu và cách hủy theo policy đã được xác nhận.
- Nếu không xác định được căn cứ xử lý hoặc quyền chia sẻ, dừng thu thập bản dữ liệu đó và yêu cầu đầu mối phụ trách bảo vệ dữ liệu/pháp chế hướng dẫn.

## 11. Đầu ra sau mỗi phiên và cập nhật tài liệu

1. Biên bản phiên: người tham gia theo vai trò, thời gian thực tế, phạm vi, nội dung đã xác nhận và nội dung còn mở.
2. Process walk-through AS-IS và sơ đồ/luồng được người tham gia rà soát.
3. Evidence Register có trạng thái quyền sử dụng và ẩn danh.
4. Decision Log theo từng mã OPEN.
5. Danh sách mâu thuẫn, thiếu bằng chứng, phụ thuộc và câu hỏi cần chuyển cấp.
6. Danh sách tài liệu BA/FR/NFR/test cần cập nhật.
7. Sau khi có quyết định hợp lệ: cập nhật Open Decisions Register, tài liệu BA nguồn, BA-09 và SYSTEM_MAP; kiểm tra liên kết và mã định danh.

## 12. Cổng chất lượng của GOV-02

- Mỗi 153 mã OPEN có ít nhất một QID và phiên workshop trong ma trận mục 5.
- 22 mã RSH-OPEN được theo dõi riêng, không cộng vào tổng 153.
- Mỗi câu hỏi có loại bằng chứng cần xin hoặc quan sát.
- Không có câu trả lời, owner, deadline, hạn mức hoặc policy giả định.
- Không có dữ liệu cá nhân thật hoặc bí mật doanh nghiệp trong mẫu repository.
- Chưa có workshop nào được coi là đã diễn ra và chưa có mục nào được tự chuyển trạng thái.

## 13. Tài liệu liên quan

- [GOV-01 — Kế hoạch workshop](decision-workshop-plan.md)
- [Open Decisions Register](open-decisions-register.md)
- [QA-BA-01 — Rà soát tính nhất quán](10-document-consistency-audit.md)
- [BA-01 đến BA-09](../README.md)
- [RSH-01 — Nghiên cứu ngành và thị trường](research/01-vietnam-field-service-market-and-operating-model.md)
- [SYSTEM_MAP](../SYSTEM_MAP.md)

## 14. Lịch sử phiên bản

| Phiên bản | Ngày | Nội dung |
|---|---|---|
| 0.1 | 25/12/2026 | Tạo bộ câu hỏi, biểu mẫu AS-IS/TO-BE, Evidence Register và ma trận truy vết 153 mục OPEN |
| 0.2 | 25/12/2026 | Hiệu chỉnh ánh xạ từng mã OPEN theo nội dung quyết định, không chỉ phân bổ tuần tự theo mã |
