# MeraTrade - 01 Case Study

Đưa quy trình hoàn chi phí công tác từ Excel, email và chứng từ giấy lên một hệ thống: nộp claim, duyệt, Finance kiểm tra, ghi sổ kế toán và thanh toán.

|  |  |
| --- | --- |
| **Bài toán** | Nhân viên kinh doanh tự trả chi phí công tác, rồi xin hoàn lại qua Excel, email và chứng từ giấy. Hoàn tiền chậm, khó biết claim đang ở đâu, một khoản chi có thể bị trả hai lần. |
| **Việc đã làm** | Phân tích quy trình hiện tại và người dùng, thiết kế quy trình mới, viết requirement, vẽ wireframe, thiết kế test case và cách đo KPI. |
| **Kết quả** | 8 business rule, 13 functional requirement, 11 user story với 39 acceptance criteria, 5 wireframe và 18 test case. Mỗi functional requirement nối được từ mục tiêu đến test case. |
| **Business Analyst** | Pham Huong |
| **Thời gian** | Tháng 8/2026 đến tháng 10/2026 |
| **Doanh nghiệp** | MeraTrade Distribution, phân phối hàng tiêu dùng, khoảng 400 nhân viên |
| **Sản phẩm** | Hệ thống web nội bộ, dùng trên máy tính |
| **Phương pháp** | Agile: requirement viết thành user story, chia 3 sprint |
| **Công cụ** | Word, Excel, draw.io, Figma, Jira |
| **Trạng thái** | Đã có requirement, wireframe và test case. Chưa phỏng vấn stakeholder, chưa chạy UAT. |
| **Tài liệu kèm theo** | [02 SRS](02-srs.md) · [03 User Story và Acceptance Criteria](03-user-stories.md) · [04 UAT](04-uat-test-cases.md) |

## 1. Tổng quan dự án

### 1.1 Bối cảnh và sản phẩm

MeraTrade phân phối hàng tiêu dùng cho đại lý và siêu thị, có văn phòng ở Đà Nẵng, Hà Nội và TP. Hồ Chí Minh. Nhân viên kinh doanh đi công tác thường tự trả taxi, khách sạn, ăn uống, tiếp khách, rồi lập **claim** (đề nghị hoàn chi phí) để công ty trả lại. Công ty có hệ thống HR và phần mềm kế toán, nhưng chưa có nơi chung để xử lý claim.

Dự án đề xuất một hệ thống web quản lý claim từ lúc nộp đến lúc ghi nhận thanh toán, với ba thay đổi chính:

- **Luôn biết claim đang ở đâu:** Mỗi claim có một trạng thái và một người đang xử lý. Nhân viên tự xem, không phải hỏi Finance.
- **Claim tự đến đúng người duyệt:** Line manager duyệt trước. Claim vượt ngưỡng tiền có thêm Finance Manager.
- **Mỗi khoản chỉ trả một lần:** Khoản nghi trùng phải được Finance kết luận. Chỉ claim đã ghi sổ kế toán mới được thanh toán.

### 1.2 Công việc BA theo từng bước

| Bước | Đã làm | Công cụ | Xem ở |
| --- | --- | --- | --- |
| **Elicitation** | Desk research, danh sách câu hỏi cho stakeholder | Word | [Mục 1.3](#13-nguồn-requirement); [SRS Phụ lục B](02-srs.md#phụ-lục-b-điểm-cần-xác-nhận) |
| **Analysis** | Problem statement, stakeholder, 3 persona | Word | [Mục 2](#2-vấn-đề-và-người-dùng) |
| **Process** | As-Is, To-Be, use case, vòng đời claim, ERD | draw.io | [Mục 3](#3-quy-trình); SRS mục [2](02-srs.md#2-tổng-quan-hệ-thống), [4](02-srs.md#4-functional-requirement), [5](02-srs.md#5-dữ-liệu-và-hệ-thống-ngoài) |
| **Requirement** | 8 business rule, 13 FR, 6 NFR, 11 user story | Word, Jira | SRS mục [3](02-srs.md#3-business-rule), [4](02-srs.md#4-functional-requirement), [7](02-srs.md#7-non-functional-requirement); [file 03](03-user-stories.md) |
| **Design** | 5 wireframe | Figma | [Mục 5.2](#52-hai-màn-hình-tiêu-biểu); [SRS mục 6](02-srs.md#6-yêu-cầu-giao-diện-người-dùng) |
| **Validation** | RTM, 18 test case cho UAT | Word, Excel | [SRS Phụ lục A](02-srs.md#phụ-lục-a-requirement-traceability-matrix-rtm); [file 04 UAT](04-uat-test-cases.md) |

### 1.3 Nguồn requirement

Requirement được xây từ desk research: trang trợ giúp và diễn đàn công khai của Zoho Expense và SAP Concur, hai phần mềm quản lý chi phí. Chưa phỏng vấn stakeholder, nên phần quy trình hiện tại là hiểu biết ban đầu. Chỗ chưa chắc được ghi thành câu hỏi ở [SRS Phụ lục B](02-srs.md#phụ-lục-b-điểm-cần-xác-nhận), kèm phương án đang áp dụng và người quyết định.

## 2. Vấn đề và người dùng

### 2.1 Problem statement

**Vấn đề cốt lõi:** claim không được lưu thành dữ liệu ở một nơi chung. Vì vậy trạng thái không theo dõi được, quy định phải kiểm tra bằng mắt và Finance phải gõ lại từng khoản vào phần mềm kế toán.

| # | Vấn đề | Tác động | Mục tiêu |
| --- | --- | --- | --- |
| **1** | Không có kiểm tra khi lập claim. Chứng từ, hạn mức và hạn nộp được xem bằng mắt sau đó. | Claim bị trả về, hoàn tiền chậm. | Áp dụng chính sách nhất quán |
| **2** | Yêu cầu duyệt nằm trong email. | Duyệt chậm, khó biết ai đã duyệt. | Duyệt nhanh hơn |
| **3** | Không có cách đối chiếu hóa đơn mới với claim cũ, hay biết claim đã ghi sổ chưa. | Một khoản chi có thể được trả hai lần, hoặc trả trước khi ghi sổ. | Kiểm soát tài chính chặt hơn |
| **4** | Finance gõ lại từng dòng vào phần mềm kế toán. | Mất thời gian, dễ ghi sổ sai. | Giảm nhập liệu cho Finance |
| **5** | Nhân viên không biết claim đang ở bước nào. | Finance và quản lý phải trả lời nhiều câu hỏi về trạng thái. | Minh bạch trạng thái |

### 2.2 Stakeholder

| Stakeholder | Nhóm | Vai trò |
| --- | --- | --- |
| **Employee** | Người dùng chính | Nộp claim và theo dõi tiến độ. |
| **Line Manager** | Người dùng chính | Duyệt claim của nhóm mình ở Level 1. |
| **Finance Officer** | Người dùng chính | Kiểm tra claim, xuất sang kế toán, ghi nhận thanh toán. |
| **Finance Manager** | Người dùng chính | Duyệt claim vượt ngưỡng ở Level 2. Sở hữu chính sách chi phí. |
| **System Administrator** | Người dùng hỗ trợ | Quản lý loại chi phí, hạn mức, ngưỡng và dữ liệu người duyệt. |
| **CFO** | Sponsor | Phê duyệt scope, quy tắc kiểm soát và go-live. |
| **HR** | Cung cấp dữ liệu | Sở hữu dữ liệu nhân viên và quan hệ báo cáo. |
| **IT và QA** | Triển khai | Cung cấp SSO, email, môi trường test. Chạy technical test. |

### 2.3 Persona và pain point

| Persona | Công việc và nhu cầu | Pain point |
| --- | --- | --- |
| **Nguyễn Văn An**<br>Sales Executive<br>Người nộp claim | Đi công tác thường xuyên, nộp claim vài lần mỗi tháng.<br>**Cần:** Được hoàn tiền sớm mà không phải đi hỏi. | • Không biết claim đang ở bước nào, khi nào có tiền.<br>• Thiếu chứng từ nhưng lúc nộp không ai báo, sau đó claim bị trả về.<br>• Phải nhắc quản lý duyệt qua email. |
| **Trần Thị Bình**<br>Sales Team Leader<br>Người duyệt Level 1 | Duyệt claim của nhóm vài lần mỗi tuần.<br>**Cần:** Thấy đủ thông tin để quyết định nhanh. | • Yêu cầu duyệt lẫn với các email khác.<br>• Không có gì báo khoản nào vượt hạn mức hay nộp trễ.<br>• Khó tra lại claim nào mình đã duyệt. |
| **Võ Thị Hoa**<br>Accountant<br>Finance Officer | Kiểm tra, ghi sổ và thanh toán claim hằng ngày.<br>**Cần:** Bớt nhập liệu, kiểm soát được từng khoản chi. | • Gõ lại từng dòng vào phần mềm kế toán.<br>• Khó phát hiện một hóa đơn bị claim hai lần.<br>• Khó biết claim nào đã ghi sổ, claim nào đã trả tiền. |

## 3. Quy trình

### 3.1 As-Is

![Quy trình As-Is: mọi bước duyệt, kiểm tra và chuyển tiếp đều làm bằng tay.](../../assets/vi/as-is-process.png)

*Hình 1. Quy trình As-Is: mọi bước duyệt, kiểm tra và chuyển tiếp đều làm bằng tay.*

Finance chỉ kiểm tra sau khi line manager đã duyệt, nên lỗi được phát hiện muộn và claim phải quay lại từ đầu.

### 3.2 To-Be và thay đổi chính

Bảng dưới đặt từng điểm vướng của As-Is cạnh thay đổi trong To-Be, theo số thứ tự ở [mục 2.1](#21-problem-statement).

| # | As-Is | To-Be |
| --- | --- | --- |
| **1** | Chứng từ, hạn mức, hạn nộp được kiểm tra bằng mắt, sau khi claim đã duyệt. | Hệ thống kiểm tra chính sách ngay khi nộp. Còn lỗi thì chưa nộp được. |
| **2** | Yêu cầu duyệt lẫn với các email khác. | Claim tự đến line manager. Claim vượt ngưỡng có thêm Finance Manager. |
| **3** | Trước khi chuyển khoản, không có gì để đối chiếu với claim cũ và sổ kế toán. | Khoản nghi trùng phải có kết luận. Chỉ claim kế toán đã nhận mới được ghi nhận thanh toán. |
| **4** | Finance gõ lại từng dòng vào phần mềm kế toán. | Finance xuất một file CSV cho nhiều claim. |
| **5** | Nhân viên không thấy claim đang ở bước nào. | Nhân viên tự xem trạng thái, lịch sử và người đang xử lý. |

![Quy trình To-Be: từ lúc nộp claim đến lúc ghi nhận thanh toán.](../../assets/vi/to-be-process.png)

*Hình 2. Quy trình To-Be: từ lúc nộp claim đến lúc ghi nhận thanh toán.*

## 4. Giải pháp

### 4.1 Phương án

Ba phương án được so sánh ở mức định tính, vì chưa có số liệu chi phí.

| Phương án | Giải quyết được vấn đề? | Công sức | Rủi ro chính |
| --- | --- | --- | --- |
| **A. Cải tiến Excel và email** | Một phần. Vẫn không theo dõi được trạng thái và vẫn phải gõ lại. | Thấp | Phần lớn vấn đề còn nguyên. |
| **B. Cấu hình sản phẩm có sẵn** | Có thể đáp ứng luồng phổ biến. Cần fit-gap với các requirement Must. | Trung bình | Phải theo cách vận hành của sản phẩm. Chưa rõ chi phí. |
| **C. Tự xây web app** | Đầy đủ, vì xây theo đúng requirement. | Cao | Tốn chi phí và thời gian. |

**Đề xuất:** fit-gap một, hai sản phẩm có sẵn trước (B); chỉ tự xây (C) khi có requirement Must không đáp ứng được. SRS dùng được cho cả hai hướng.

### 4.2 Scope

- **Trong scope:** nộp, kiểm tra và duyệt claim; Finance kiểm tra; xuất file CSV và ghi nhận thanh toán; trạng thái, lịch sử và email; quản lý chính sách và người duyệt.
- **Ngoài scope:** chuyển khoản ngân hàng, tính thuế, tạm ứng, thẻ công ty, ngoại tệ, OCR, ứng dụng di động.
- **Giai đoạn sau:** báo cáo chi phí, ủy quyền duyệt, nhắc việc, kết nối API với kế toán và HR.

### 4.3 Kiểm soát thanh toán

Claim được duyệt xong chưa chắc kế toán đã nhận, vì file import có thể lỗi. Vì vậy hệ thống theo dõi riêng **export status**, và nút Record payment chỉ mở khi export status là **Imported**.

| Export status | Ý nghĩa | Record payment |
| --- | --- | --- |
| **Not Exported** | Chưa nằm trong file xuất nào | Khóa |
| **Pending Import Result** | Đã xuất file, chờ kết quả từ kế toán | Khóa |
| **Import Failed** | Kế toán không nhận: xuất lại hoặc trả claim về | Khóa |
| **Imported** | Kế toán đã nhận claim | **Mở** |

### 4.4 Quyết định và đánh đổi

| Quyết định đề xuất | Vì sao | Đánh đổi |
| --- | --- | --- |
| **Cảnh báo khoản nghi trùng, không chặn** | Hai chuyến taxi cùng giá trong một ngày có thể đều hợp lệ, nên cần người kết luận. | Nhân viên thêm một bước xác nhận. Finance vẫn phải xem chứng từ. |
| **Tách claim status và export status** | Có file chưa chắc kế toán đã nhận. Gộp chung thì dễ trả tiền cho claim chưa ghi sổ. | Có thêm một trạng thái phải giải thích và kiểm thử. |
| **Dùng file CSV, chưa dùng API** | Chưa biết phần mềm kế toán có API hay không. File CSV đã đủ để bỏ việc gõ lại. | Finance vẫn phải import và ghi kết quả bằng tay. |
| **Claim nộp lại luôn duyệt lại từ Level 1** | Claim bị trả về có thể bị sửa ở bất kỳ trường nào, nên lần duyệt trước không còn giá trị. | Line manager có thể phải duyệt lại một thay đổi nhỏ. |

### 4.5 Risk

| Risk | Cách xử lý |
| --- | --- |
| Người duyệt vắng mặt hoặc nghỉ việc làm claim bị kẹt, vì chức năng ủy quyền duyệt chưa nằm trong scope. | System Administrator cập nhật line manager hoặc người giữ vai trò Finance Manager. Nhân viên rút lại và nộp lại claim. |
| Cảnh báo trùng có thể nhầm, hoặc bỏ sót khoản đã đổi ngày hay số tiền. | Chỉ cảnh báo, không chặn. Finance vẫn xem chứng từ trước khi kết luận. |
| Một chuyến công tác bị tách thành nhiều claim để không qua Level 2. | Xác nhận với Finance Manager: ngưỡng tính theo claim hay theo chuyến. |
| Mẫu import thật khác cấu trúc file dự kiến. | Lấy mẫu import trước khi xây chức năng xuất file. |

## 5. Kết quả phân tích

### 5.1 Bộ tài liệu

| Tài liệu | Trả lời câu hỏi | Nội dung chính |
| --- | --- | --- |
| **01 Case Study** | Vì sao cần làm, và chọn cách nào? | Vấn đề, quy trình, giải pháp, KPI (tài liệu này) |
| [**02 SRS**](02-srs.md) | Hệ thống phải làm gì? | 8 business rule, 13 functional requirement, 6 non-functional requirement, ERD, 5 wireframe, RTM |
| [**03 User Story và Acceptance Criteria**](03-user-stories.md) | Người dùng cần gì, và khi nào thì đạt? | 4 epic, 11 user story với 39 acceptance criteria, kế hoạch 3 sprint, ảnh Jira |
| [**04 UAT**](04-uat-test-cases.md) | Làm sao biết hệ thống làm đúng? | 18 test case, dữ liệu test, kế hoạch UAT |
| [**File nguồn sơ đồ**](../../assets/vi/diagrams.drawio) | Sửa hình ở đâu? | 5 sơ đồ draw.io |

### 5.2 Hai màn hình tiêu biểu

![Claim form sau lần nhấn Submit đầu tiên, và pop-up cảnh báo trùng.](../../assets/common/wireframe-2-claim-form.png)

*Hình 3. Claim form sau lần nhấn Submit đầu tiên, và pop-up cảnh báo trùng.*

- Giải quyết vấn đề 1: hệ thống báo lỗi ngay trên dòng liên quan. Còn lỗi thì claim chưa được nộp.
- Giải quyết vấn đề 3: khoản nghi trùng được cảnh báo trước khi nộp. Nhân viên chọn sửa hoặc vẫn nộp.

![Export & payment: mỗi dòng là một trường hợp; Record payment chỉ mở khi đã Imported.](../../assets/common/wireframe-5-export-payment.png)

*Hình 4. Export & payment: mỗi dòng là một trường hợp; Record payment chỉ mở khi đã Imported.*

- Giải quyết vấn đề 4: Finance chọn nhiều claim và tạo một file CSV, thay cho gõ lại.
- Giải quyết vấn đề 3: claim chưa được kế toán nhận thì không ghi nhận thanh toán được.

### 5.3 KPI và cách đo

Hệ thống chưa chạy thật nên chưa có số liệu và chưa đặt target. Số thứ tự khớp với bảng vấn đề ở [mục 2.1](#21-problem-statement).

| # | KPI và cách tính | Kỳ vọng | Nguồn trước go-live | Nguồn sau go-live |
| --- | --- | --- | --- | --- |
| **1** | **Tỷ lệ claim bị trả về**<br>Số claim bị trả về ít nhất một lần ÷ số claim đã nộp | Giảm, vì lỗi được báo ngay khi nộp | Email trả claim của quản lý và Finance | Lịch sử claim |
| **2** | **Thời gian duyệt**<br>Số ngày trung bình từ lần nộp đầu đến khi duyệt xong | Giảm, vì claim tự đến đúng người duyệt | Ngày gửi claim và ngày trả lời email duyệt | Lịch sử claim |
| **3** | **Số khoản trùng**<br>Số khoản được xác nhận là trùng, tính riêng trước và sau thanh toán | Phát hiện trước khi trả tiền, không phải sau đó | Rà soát một mẫu claim đã trả | Kết luận trùng của Finance và rà soát mẫu |
| **4** | **Thời gian Finance cho mỗi claim**<br>Tổng thời gian kiểm tra và ghi sổ ÷ số claim | Giảm, vì không phải gõ lại | Finance ghi thời gian xử lý trên một mẫu claim | Đo lại trên mẫu cùng cỡ |
| **5** | **Số câu hỏi về trạng thái**<br>Số lần nhân viên hỏi Finance hoặc quản lý mỗi tháng | Giảm, vì nhân viên tự xem được | Email, tin nhắn hỏi Finance và quản lý | Đếm lại theo cùng cách |

**Cách đo:** trước go-live, đo quy trình hiện tại để có baseline rồi đặt target cùng Finance Manager. Sau go-live, đo lại với cùng cách tính và so sánh. UAT đạt chỉ cho thấy hệ thống đúng requirement; quy trình có tốt hơn hay không thì phải xem KPI.

## 6. Bài học

- **Đối chiếu sơ đồ với business rule sớm hơn.** Bản đầu của To-Be thiếu nhánh trả claim về khi import lỗi, dù business rule cho phép. Lỗi này chỉ lộ ra khi đặt sơ đồ cạnh BR-07 và sơ đồ trạng thái.
- **Hỏi mẫu import trước khi thiết kế phần xuất file.** FR-08 và FR-09 đang dựa trên cấu trúc CSV dự kiến. Mẫu thật khác đi thì phải sửa lại cả ERD và test case.
- **Giữ mô hình dữ liệu đơn giản ở bản đầu.** ERD từng có thêm một bảng lưu từng claim trong mỗi lần xuất file. Bảng này được bỏ, vì Claim History đã đủ để tra lại các lần trước.

**Bước tiếp theo:** phỏng vấn Finance Manager và Finance Officer để chốt các câu hỏi ở [SRS Phụ lục B](02-srs.md#phụ-lục-b-điểm-cần-xác-nhận), đo baseline cho 5 KPI, rồi walkthrough requirement với người dùng trước khi xây.
