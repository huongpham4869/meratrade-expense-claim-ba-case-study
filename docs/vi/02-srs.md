# MeraTrade - 02 Software Requirements Specification (SRS)

Hệ thống phải làm gì và theo quy tắc nào.

|  |  |
| --- | --- |
| **Business Analyst** | Pham Huong |
| **Phiên bản** | 1.0, ngày 30/09/2026 |
| **Sản phẩm** | Hệ thống web nội bộ của MeraTrade Distribution, dùng trên máy tính |
| **Người đọc** | Đội phát triển, QA, Finance Manager |
| **Nội dung** | 8 business rule, 13 functional requirement, 6 non-functional requirement |
| **Trạng thái** | Chờ xác nhận các điểm ở [Phụ lục B](#phụ-lục-b-điểm-cần-xác-nhận). Giá trị trong [ngoặc vuông] là đề xuất. |

## 1. Giới thiệu

### 1.1 Mục đích tài liệu

Tài liệu mô tả yêu cầu của hệ thống quản lý claim (đề nghị hoàn chi phí công tác), từ lúc nhân viên nộp claim đến lúc ghi nhận thanh toán. Đội phát triển dùng tài liệu để xây hệ thống, QA dùng để viết test, Finance Manager dùng để xác nhận quy tắc.

### 1.2 Phạm vi

| In scope | Out of scope |
| --- | --- |
| • Tạo, nộp, rút lại, sửa và nộp lại claim kèm chứng từ<br>• Kiểm tra chính sách và cảnh báo khoản nghi trùng khi nộp<br>• Duyệt một hoặc hai cấp theo tổng tiền<br>• Finance kiểm tra, xuất CSV, ghi kết quả import và thanh toán<br>• Trạng thái, lịch sử và thông báo email<br>• Quản lý chính sách chi phí, ngưỡng duyệt và line manager | • Chuyển khoản ngân hàng, tính thuế<br>• Tạm ứng, thẻ công ty, ngoại tệ<br>• Đọc chứng từ bằng OCR, ứng dụng di động<br>• Giai đoạn sau: báo cáo chi phí<br>• Giai đoạn sau: ủy quyền duyệt và nhắc việc<br>• Giai đoạn sau: kết nối API với kế toán và HR |

### 1.3 Thuật ngữ và từ viết tắt

#### Từ viết tắt

| Từ viết tắt | Giải thích |
| --- | --- |
| **API** | Application Programming Interface - Cách để hai hệ thống tự trao đổi dữ liệu với nhau. |
| **CSV** | Comma-Separated Values - Định dạng file dữ liệu dạng bảng, dùng để chuyển claim sang phần mềm kế toán. |
| **ERD** | Entity Relationship Diagram - Sơ đồ quan hệ giữa các bảng dữ liệu. |
| **OCR** | Optical Character Recognition - Đọc tự động nội dung từ ảnh chụp chứng từ. |
| **RTM** | Requirement Traceability Matrix - Bảng truy vết từ business requirement đến test case. |
| **SSO** | Single Sign-On - Đăng nhập bằng tài khoản công ty, không cần tạo tài khoản riêng. |
| **UAT** | User Acceptance Testing - Người dùng kiểm thử để xác nhận hệ thống đúng requirement. |

#### Thuật ngữ

| Thuật ngữ | Nghĩa trong tài liệu này |
| --- | --- |
| **Dòng chi phí** | Một khoản chi trong claim, có loại chi phí, ngày chi, số tiền, mô tả và chứng từ. |
| **Level 1, Level 2** | Hai cấp duyệt: line manager và Finance Manager. |
| **Over limit, Late** | Cờ của dòng vượt hạn mức hoặc nộp trễ. Vẫn nộp được nếu có giải trình. |
| **Potential duplicate** | Cờ của dòng giống một khoản đã claim. Finance Officer phải kết luận trước khi verify. |
| **Verify** | Finance Officer xác nhận claim hợp lệ, sẵn sàng xuất sang kế toán. |
| **Export status** | Cho biết phần mềm kế toán đã nhận claim hay chưa. |
| **Record payment** | Ghi lại lần chuyển tiền đã thực hiện ngoài hệ thống. |

### 1.4 Quy ước trong tài liệu

- **Mã định danh:** BRQ-xx (business requirement), BR-xx (business rule), FR-xx (functional requirement), NFR-xx (non-functional requirement), US-xx (user story), TC-xx (test case).
- **Độ ưu tiên:** theo MoSCoW. Must là bắt buộc có, Should là nên có nhưng thiếu thì luồng vẫn chạy.
- **Giá trị đề xuất:** giá trị trong [ngoặc vuông] là đề xuất, chờ xác nhận.
- **Tiền và ngày:** số tiền tính bằng VND. Ngày ghi theo dạng ngày/tháng/năm, ví dụ 15/10/2026.

## 2. Tổng quan hệ thống

### 2.1 Bối cảnh, mục tiêu và business requirement

Nhân viên kinh doanh của MeraTrade tự trả chi phí công tác, rồi lập claim để công ty hoàn lại. Hiện claim được xử lý qua Excel, email và chứng từ giấy, nên khó biết claim đang ở bước nào, Finance phải gõ lại từng khoản và một khoản chi có thể bị trả hai lần. Hệ thống này là nơi chung để xử lý claim, từ lúc nhân viên nộp đến lúc Finance ghi nhận thanh toán. Hệ thống dùng dữ liệu nhân viên từ HR, SSO và email sẵn có của công ty, và xuất claim đã kiểm tra sang phần mềm kế toán ([mục 5.4](#54-giao-tiếp-với-hệ-thống-ngoài)).

Mục tiêu của hệ thống là áp dụng chính sách chi phí nhất quán, duyệt nhanh hơn, ngăn trả trùng, giảm nhập liệu cho Finance và giúp nhân viên tự theo dõi claim. Các business requirement dưới đây cụ thể hóa những mục tiêu này.

| ID | Business requirement |
| --- | --- |
| **BRQ-01** | Mọi claim được kiểm tra theo cùng một bộ quy định ngay khi nộp. |
| **BRQ-02** | Claim tự đến đúng người duyệt theo quan hệ báo cáo và ngưỡng tiền. |
| **BRQ-03** | Khoản chi trùng được phát hiện trước khi trả tiền. Chỉ claim đã ghi sổ mới được thanh toán. |
| **BRQ-04** | Claim đã duyệt được chuyển sang kế toán mà không gõ lại. |
| **BRQ-05** | Nhân viên tự xem được claim đang ở bước nào và ai đang xử lý. |

### 2.2 Quy trình To-Be

![Quy trình To-Be: từ lúc nộp claim đến lúc ghi nhận thanh toán.](../../assets/vi/to-be-process.png)

*Hình 1. Quy trình To-Be: từ lúc nộp claim đến lúc ghi nhận thanh toán.*

Quy trình hiện tại và phần so sánh trước sau nằm ở [Case Study mục 3](01-case-study.md#3-quy-trình).

### 2.3 Use case

![Use case diagram](../../assets/vi/use-case.png)

*Hình 2. Use case diagram. Giao người duyệt (FR-04) và gửi email (FR-12) do hệ thống tự làm nên không vẽ thành use case.*

#### Đặc tả use case: Tạo và nộp claim

Use case này đi qua ba user story US-01, US-02 và US-03, nên được đặc tả để thấy trọn luồng. Các use case còn lại xem acceptance criteria ở [file 03 User Story và Acceptance Criteria](03-user-stories.md).

|  |  |
| --- | --- |
| **Actor** | Employee |
| **Mục tiêu** | Nộp một claim đủ thông tin và chuyển claim đến đúng người duyệt. |
| **Precondition** | Nhân viên đã đăng nhập bằng tài khoản công ty. |
| **Luồng chính** | 1. Nhân viên nhập mục đích, các dòng chi phí và đính kèm chứng từ. Claim có thể lưu nháp.<br>2. Hệ thống hiển thị tổng tiền và các cấp duyệt.<br>3. Nhân viên chọn Submit.<br>4. Hệ thống kiểm tra thông tin, chứng từ, hạn mức, hạn nộp và line manager của nhân viên.<br>5. Hệ thống kiểm tra khoản nghi trùng.<br>6. Hệ thống xác định cấp duyệt: line manager duyệt Level 1; claim có tổng trên [5.000.000 VND] cần thêm Finance Manager duyệt Level 2.<br>7. Hệ thống chuyển claim sang Pending Approval, lưu lịch sử và gửi email cho người duyệt Level 1. |
| **Luồng thay thế** | 4a. Có dòng vượt hạn mức, hoặc ngày chi đã quá [30] ngày: hệ thống gắn cờ Over limit hoặc Late và yêu cầu giải trình. Nhân viên nhập giải trình rồi quay lại bước 3.<br>5a. Có khoản nghi trùng, nhân viên chọn “Go back and edit”: claim chưa được nộp, quay lại bước 1.<br>5b. Có khoản nghi trùng, nhân viên chọn “Submit anyway”: dòng mang cờ Potential duplicate, tiếp tục bước 6.<br>6a. Người duyệt của một cấp cũng là người nộp: cấp đó chuyển cho line manager của họ. Người giữ cả hai cấp chỉ duyệt một lần. |
| **Ngoại lệ** | 4b. Thiếu hoặc sai dữ liệu, hoặc dòng vượt ngưỡng chứng từ chưa có chứng từ: claim không được nộp. Hệ thống hiển thị mọi lỗi cùng lúc, cạnh dòng liên quan. Quay lại bước 1.<br>4c. Nhân viên không có line manager đang hoạt động: claim không được nộp. Hệ thống hướng dẫn liên hệ System Administrator. |
| **Postcondition** | Thành công: claim ở Pending Approval và chờ duyệt Level 1.<br>Không thành công: claim vẫn ở Draft và chưa đến người duyệt. |

### 2.4 Actor và quyền

| Actor | Được làm | Giới hạn |
| --- | --- | --- |
| **Employee** | Tạo, nộp, rút lại, sửa, hủy và xem claim của mình | Không sửa được claim đã nộp |
| **Line Manager** | Duyệt, trả về, từ chối claim của nhóm ở Level 1 | Không duyệt claim của chính mình |
| **Finance Manager** | Duyệt, trả về, từ chối claim vượt ngưỡng ở Level 2 | Không duyệt claim của chính mình |
| **Finance Officer** | Kiểm tra claim, xuất file, ghi kết quả import, ghi thanh toán | Không kiểm tra hoặc ghi thanh toán cho claim của mình; không kiểm tra claim mình đã duyệt |
| **System Administrator** | Quản lý loại chi phí, hạn mức, hạn nộp, ngưỡng, nhân viên và line manager | Không xem claim của người khác, không có quyền Finance |
| **System** | Kiểm tra claim, giao người duyệt, đổi trạng thái, gửi email, lưu lịch sử | – |

Mọi người dùng đều là nhân viên, nên ai cũng nộp và xem được claim của mình. Người duyệt xem thêm claim được giao cho họ. Finance Officer xem thêm claim đã đủ cấp duyệt.

### 2.5 Assumption, constraint và dependency

#### Assumption

- Phần mềm kế toán import được file CSV và nhận hoặc từ chối nguyên một claim.
- Finance chuyển tiền ngoài hệ thống, sau khi claim đã ghi sổ.
- Có ít nhất hai Finance Officer, để claim của người này do người kia xử lý.

#### Constraint

- Hệ thống chạy trên web máy tính, chưa có ứng dụng di động.
- Dữ liệu sang kế toán đi bằng file CSV, chưa kết nối API.
- Người dùng đăng nhập bằng SSO của công ty, không tạo tài khoản riêng.

#### Dependency

- Finance và IT cung cấp mẫu import kế toán trước khi xây FR-08 và FR-09.
- HR cung cấp dữ liệu nhân viên và line manager trước UAT.
- Công ty đã có sẵn SSO và dịch vụ email để hệ thống sử dụng.

## 3. Business rule

| ID | Quy tắc | Nội dung |
| --- | --- | --- |
| **BR-01** | **Điều kiện nộp** | Claim phải có mục đích và ít nhất một dòng chi phí. Mỗi dòng phải có loại chi phí, ngày chi (không ở tương lai), số tiền lớn hơn 0 và mô tả. Dòng vượt ngưỡng chứng từ của loại chi phí phải có chứng từ. |
| **BR-02** | **Vượt hạn mức, nộp trễ** | Dòng vượt hạn mức của loại chi phí, hoặc nộp lần đầu khi ngày chi đã quá [30] ngày, vẫn nộp được nhưng phải có giải trình. |
| **BR-03** | **Cấp duyệt** | Level 1 là line manager của người nộp. Claim có tổng trên [5.000.000 VND] cần thêm Level 2 là Finance Manager. Người giữ cả hai cấp chỉ duyệt một lần. Không có line manager đang hoạt động thì không nộp được claim. |
| **BR-04** | **Không tự xử lý claim của mình** | Không ai được duyệt, kiểm tra hoặc ghi nhận thanh toán cho claim của chính mình. Nếu người duyệt cũng là người nộp, cấp đó chuyển cho line manager của họ. Finance Officer cũng không kiểm tra claim mà mình đã duyệt. |
| **BR-05** | **Trả về và nộp lại** | Trả về hoặc từ chối phải có nhận xét. Claim nộp lại được kiểm tra lại từ đầu và duyệt lại từ Level 1. |
| **BR-06** | **Khoản nghi trùng** | Một dòng bị gắn cờ Potential duplicate khi trùng mã số thuế người bán, ký hiệu và số hóa đơn với một dòng ở claim khác; hoặc trùng người nộp, ngày chi, loại chi phí và số tiền với một dòng khác, kể cả trong cùng claim. Không tính claim khác đang ở Draft, Rejected hoặc Cancelled. Finance Officer là người kết luận; dòng Confirmed duplicate làm claim không verify được. |
| **BR-07** | **Xuất sang kế toán** | Chỉ xuất claim Finance Verified có đủ mã kế toán. Claim đang chờ kết quả import hoặc đã Imported thì không xuất lại hay trả về được. |
| **BR-08** | **Thanh toán** | Chỉ ghi nhận thanh toán cho claim Imported, kèm ngày và mã tham chiếu. Hệ thống ghi nhận, không chuyển tiền. |

Giá trị trong [ngoặc vuông] chờ Finance Manager xác nhận. Ngưỡng chứng từ và hạn mức của từng loại chi phí là giá trị cấu hình (FR-13); giá trị đề xuất nằm ở [file 04 UAT, phần Dữ liệu test](04-uat-test-cases.md#5-dữ-liệu-test).

## 4. Functional requirement

### 4.1 Danh sách functional requirement

| ID | Actor | Requirement | Ưu tiên |
| --- | --- | --- | --- |
| **FR-01** | Employee | Hệ thống phải cho phép nhân viên tạo claim gồm mục đích và một hoặc nhiều dòng chi phí, đính kèm chứng từ cho từng dòng và lưu nháp. | Must |
| **FR-02** | System | Khi nộp claim, hệ thống phải kiểm tra theo chính sách đang áp dụng và hiển thị mọi lỗi cùng lúc, cạnh dòng liên quan. | Must |
| **FR-03** | System | Khi nộp claim, hệ thống phải cảnh báo dòng nghi trùng mà không hiển thị claim của người khác. Nhân viên có thể quay lại sửa hoặc vẫn nộp. | Must |
| **FR-04** | System | Hệ thống phải xác định các cấp duyệt theo line manager và tổng tiền, rồi giao claim cho từng người duyệt theo thứ tự. | Must |
| **FR-05** | Line Manager, Finance Manager | Hệ thống phải cho phép người duyệt hiện tại xem chi tiết claim, duyệt, trả về hoặc từ chối. | Must |
| **FR-06** | Employee | Hệ thống phải cho phép nhân viên rút lại claim đang chờ duyệt, sửa và nộp lại claim bị trả về, hoặc hủy claim ở Draft và Returned. | Must |
| **FR-07** | Finance Officer | Hệ thống phải cho phép Finance Officer kết luận từng dòng nghi trùng, rồi verify, trả về hoặc từ chối claim. | Must |
| **FR-08** | Finance Officer | Hệ thống phải cho phép chọn các claim đủ điều kiện và xuất thành một file CSV cho phần mềm kế toán. Claim thiếu mã kế toán bị loại kèm lý do. | Must |
| **FR-09** | Finance Officer | Hệ thống phải cho phép ghi kết quả import của từng claim: Imported, hoặc Not imported kèm lý do. Claim chưa xuất hoặc import lỗi thì trả về được. | Must |
| **FR-10** | Finance Officer | Hệ thống phải chỉ mở chức năng ghi nhận thanh toán khi export status là Imported, và không cho ghi hai lần. | Must |
| **FR-11** | Người có quyền xem | Hệ thống phải hiển thị trạng thái, người đang xử lý và lịch sử thao tác của từng claim. | Must |
| **FR-12** | System | Hệ thống phải gửi email cho người duyệt khi đến lượt họ, và cho nhân viên khi claim bị trả về, bị từ chối hoặc đã thanh toán. | Should |
| **FR-13** | System Administrator | Hệ thống phải cho phép quản lý loại chi phí, hạn mức, ngưỡng chứng từ, hạn nộp, ngưỡng duyệt và dữ liệu nhân viên, gồm vai trò và line manager. Mỗi thay đổi được lưu lịch sử. | Must |

FR-12 là Should vì không có email thì luồng vẫn chạy. Thiếu một FR Must thì claim bị kẹt hoặc mất một bước kiểm soát.

### 4.2 Vòng đời claim

![Claim status và các thao tác làm đổi trạng thái. Trong ngoặc vuông là điều kiện.](../../assets/vi/claim-status.png)

*Hình 3. Claim status và các thao tác làm đổi trạng thái. Trong ngoặc vuông là điều kiện.*

| Claim status | Ý nghĩa | Bước tiếp theo |
| --- | --- | --- |
| **Draft** | Nhân viên đang soạn | Nhân viên nộp hoặc hủy |
| **Pending Approval** | Chờ duyệt Level 1 hoặc Level 2 | Duyệt, trả về hoặc từ chối; nhân viên có thể rút lại |
| **Returned** | Bị trả về kèm nhận xét | Nhân viên sửa và nộp lại, hoặc hủy |
| **Finance Review** | Đã đủ cấp duyệt | Finance Officer verify, trả về hoặc từ chối |
| **Finance Verified** | Finance đã kiểm tra xong | Xuất file, ghi kết quả import, ghi thanh toán |
| **Paid** | Đã ghi nhận thanh toán | Kết thúc |
| **Rejected** | Bị từ chối, không hoàn tiền | Kết thúc |
| **Cancelled** | Nhân viên tự hủy | Kết thúc |

### 4.3 Export status và kiểm soát thanh toán

Khi claim ở **Finance Verified**, hệ thống theo dõi thêm **export status**: phần mềm kế toán đã nhận claim hay chưa. Nút Record payment chỉ mở khi export status là **Imported**.

| Export status | Ý nghĩa | Record payment | Finance Officer làm gì tiếp |
| --- | --- | --- | --- |
| **Not Exported** | Chưa nằm trong file xuất nào | Khóa | Xuất file, hoặc trả claim về |
| **Pending Import Result** | Đã xuất file, chờ kết quả từ kế toán | Khóa | Ghi kết quả import |
| **Import Failed** | Kế toán không nhận, có ghi lý do | Khóa | Xuất lại, hoặc trả claim về |
| **Imported** | Kế toán đã nhận claim | **Mở** | Ghi ngày và mã tham chiếu |

## 5. Dữ liệu và hệ thống ngoài

### 5.1 ERD

![Logical ERD. Line manager ID trỏ về chính bảng Employee. Policy Setting lưu ngưỡng Level 2 và hạn nộp.](../../assets/common/erd.png)

*Hình 4. Logical ERD. Line manager ID trỏ về chính bảng Employee. Policy Setting lưu ngưỡng Level 2 và hạn nộp. Để gọn, sơ đồ không vẽ bảng lưu lịch sử thay đổi thiết lập (FR-13).*

### 5.2 Data dictionary

Bốn bảng dưới đây mô tả các trường do hệ thống tạo hoặc tính, kết luận của Finance và thiết lập của System Administrator. Các trường nhập trên form xem ở [mục 6](#6-yêu-cầu-giao-diện-người-dùng).

#### Expense Claim

| Trường | Kiểu | Bắt buộc | Nguồn | Giá trị và ý nghĩa |
| --- | --- | --- | --- | --- |
| **Claim ID** | Text | Có | Hệ thống | Mã claim, không trùng. Ví dụ EC-2026-00031. |
| **Total amount** | Number | Có | Hệ thống | Tổng các dòng (VND), dùng để xét Level 2 (BR-03). |
| **Claim status** | Danh sách | Có | Hệ thống | 8 giá trị ở [mục 4.2](#42-vòng-đời-claim). Mặc định là Draft. |
| **Approval levels** | Number | Khi đã nộp | Hệ thống | 1 hoặc 2 (BR-03). |
| **Current approver** | Nhân viên | Khi Pending Approval | Hệ thống | Người đang giữ claim. |
| **Export status** | Danh sách | Từ khi Finance Verified | Hệ thống | 4 giá trị ở [mục 4.3](#43-export-status-và-kiểm-soát-thanh-toán). Mặc định là Not Exported. |

#### Expense Line

| Trường | Kiểu | Bắt buộc | Nguồn | Giá trị và ý nghĩa |
| --- | --- | --- | --- | --- |
| **First-submitted date** | Date | Khi đã nộp | Hệ thống | Ngày nộp lần đầu, giữ nguyên khi nộp lại. Dùng để tính cờ Late (BR-02). |
| **Flags** | Danh sách, chọn nhiều | Không | Hệ thống | Over limit, Late, Potential duplicate. |
| **Duplicate decision** | Danh sách | Khi có cờ Potential duplicate | Finance Officer | Not a duplicate hoặc Confirmed duplicate (BR-06). |

#### Expense Category

| Trường | Kiểu | Bắt buộc | Nguồn | Giá trị và ý nghĩa |
| --- | --- | --- | --- | --- |
| **GL account code** | Text | Không | System Administrator | Mã tài khoản kế toán. Để trống thì claim không xuất được (BR-07). |
| **Receipt threshold** | Number | Có | System Administrator | Trên số tiền này (VND) phải có chứng từ (BR-01). Nhập 0 nghĩa là luôn cần. |
| **Limit per line** | Number | Không | System Administrator | Hạn mức mỗi dòng (VND, BR-02). Để trống nghĩa là không giới hạn. |

#### Policy Setting

| Trường | Kiểu | Bắt buộc | Nguồn | Giá trị và ý nghĩa |
| --- | --- | --- | --- | --- |
| **Value** | Number | Có | System Administrator | Ngưỡng Level 2 (VND, BR-03) hoặc hạn nộp (số ngày, BR-02). |
| **Effective from** | Date | Có | System Administrator | Ngày bắt đầu áp dụng. Claim nộp trước đó giữ nguyên cấp duyệt (US-11). |

### 5.3 File CSV cho kế toán

Mỗi dòng chi phí là một hàng trong file CSV. Cấu trúc này là đề xuất, sẽ chỉnh theo mẫu import thật.

| Cột CSV | Lấy từ | Ví dụ |
| --- | --- | --- |
| **BatchID** | Mã lần xuất file | EXP-20261016-01 |
| **DocRef, DocLine** | Mã claim, số thứ tự dòng | EC-2026-00031, 1 |
| **EmployeeCode** | Mã nhân viên của người nộp | E-1001 |
| **TxnDate** | Ngày chi | 15/10/2026 |
| **AccountCode** | Mã tài khoản kế toán của loại chi phí | 6418 |
| **CostCenter** | Mã cost center của phòng ban | CC-SDN |
| **Amount, Description** | Số tiền và mô tả của dòng | 150000, Taxi to customer |

### 5.4 Giao tiếp với hệ thống ngoài

Hệ thống trao đổi dữ liệu với bốn nguồn bên ngoài. Kết nối API với kế toán và HR thuộc giai đoạn sau ([mục 1.2](#12-phạm-vi)).

| Hệ thống ngoài | Dữ liệu trao đổi | Cách làm | Liên quan |
| --- | --- | --- | --- |
| **Phần mềm kế toán** | Gửi claim đã verify. Nhận kết quả import của từng claim. | Finance Officer import file CSV vào phần mềm kế toán, rồi ghi kết quả vào hệ thống. | FR-08, FR-09; [mục 5.3](#53-file-csv-cho-kế-toán) |
| **Dịch vụ email** | Gửi thông báo cho người duyệt và nhân viên. | Hệ thống tự gửi qua dịch vụ email của công ty. | FR-12 |
| **SSO của công ty** | Nhận thông tin người đăng nhập. | Người dùng đăng nhập bằng tài khoản công ty. | NFR-01 |
| **Dữ liệu HR** | Nhận dữ liệu nhân viên và line manager. | HR cung cấp trước UAT. Sau đó System Administrator cập nhật trong hệ thống. | FR-13; [mục 2.5](#25-assumption-constraint-và-dependency) |

## 6. Yêu cầu giao diện người dùng

Năm wireframe cho các màn hình chính. Màn hình quản trị của FR-13 chưa vẽ. Nút nền đen là thao tác chính. Nút viền đứt là nút đang bị khóa và có kèm lý do. Người không có quyền thì không thấy nút.

| # | Màn hình | Người dùng | Dùng để | FR |
| --- | --- | --- | --- | --- |
| **1** | **My Claims** | Employee | Xem trạng thái và lịch sử claim | FR-06, FR-11 |
| **2** | **Claim form** | Employee | Tạo, sửa, nộp; xem lỗi, cảnh báo | FR-01–04, FR-06 |
| **3** | **Approvals** | Line Manager, Finance Manager | Xem và quyết định claim chờ mình | FR-04, FR-05 |
| **4** | **Finance review** | Finance Officer | Kết luận khoản nghi trùng, verify | FR-07 |
| **5** | **Export & payment** | Finance Officer | Xuất file, ghi import và thanh toán | FR-08, FR-09, FR-10 |

### 6.1 My Claims

![My Claims: danh sách claim và lịch sử của claim đang chọn.](../../assets/common/wireframe-1-my-claims.png)

*Hình 5. My Claims: danh sách claim và lịch sử của claim đang chọn.*

- Mỗi claim cho biết trạng thái và người đang xử lý (With).
- Lịch sử ghi người thực hiện, thời gian và nhận xét. Claim nộp lại bắt đầu từ Level 1.
- Nút Withdraw chỉ có khi claim đang chờ duyệt.

### 6.2 Claim form

![Claim form sau lần nhấn Submit đầu tiên, và pop-up cảnh báo trùng.](../../assets/common/wireframe-2-claim-form.png)

*Hình 6. Claim form sau lần nhấn Submit đầu tiên, và pop-up cảnh báo trùng.*

- Lỗi hiển thị ở đầu form và ở dòng liên quan. Còn lỗi thì claim chưa được nộp.
- Pop-up chỉ hiện khi không còn lỗi. Nhân viên chọn sửa hoặc vẫn nộp.
- Nút Cancel claim chỉ có khi claim ở Draft hoặc Returned.

| Trường | Kiểu | Bắt buộc | Điều kiện và cách xử lý |
| --- | --- | --- | --- |
| **Purpose** | Text | Có | Một claim có một mục đích, dùng chung cho mọi dòng. |
| **Category** | Dropdown | Có | Quyết định ngưỡng chứng từ, hạn mức và mã kế toán của dòng. |
| **Date** | Date | Có | Không ở tương lai. Quá [30] ngày khi nộp lần đầu thì dòng mang cờ Late. |
| **Amount** | Number | Có | Lớn hơn 0. Vượt hạn mức của loại chi phí thì dòng mang cờ Over limit. |
| **Description** | Text | Có | Được đưa vào cột Description của file CSV. |
| **Invoice** | Text (3 ô) | Không | Mã số thuế người bán, ký hiệu và số hóa đơn. Dùng để tìm khoản nghi trùng (BR-06). |
| **Receipt** | File | Khi vượt ngưỡng chứng từ | PDF, JPG hoặc PNG, tối đa [10 MB]. Thiếu thì báo “Receipt required”. |
| **Justification** | Text | Khi có cờ Over limit hoặc Late | Người duyệt và Finance đều xem được. |
| **Total, Approval** | Tự tính | – | Tổng các dòng, và các cấp duyệt: Level 1, và thêm Level 2 khi tổng trên [5.000.000 VND]. Nhân viên thấy trước khi nộp. |

### 6.3 Approvals

![Approvals: người duyệt Level 1 xem một claim vượt ngưỡng.](../../assets/common/wireframe-3-approvals.png)

*Hình 7. Approvals: người duyệt Level 1 xem một claim vượt ngưỡng.*

- Màn hình cho biết các cấp duyệt và ai đang giữ claim.
- Thông tin dòng bị trùng hiển thị để người duyệt tham khảo. Finance mới là người kết luận.
- Return và Reject bắt buộc có nhận xét.

### 6.4 Finance review

![Finance review: Verify bị khóa cho đến khi dòng nghi trùng có kết luận.](../../assets/common/wireframe-4-finance-review.png)

*Hình 8. Finance review: Verify bị khóa cho đến khi dòng nghi trùng có kết luận.*

- Mỗi dòng nghi trùng cần một kết luận. Chọn Not a duplicate thì Verify mở; chọn Confirmed duplicate thì chỉ còn Return và Reject.

### 6.5 Export & payment

![Export & payment: mỗi dòng là một trường hợp; Record payment chỉ mở khi đã Imported.](../../assets/common/wireframe-5-export-payment.png)

*Hình 9. Export & payment: mỗi dòng là một trường hợp; Record payment chỉ mở khi đã Imported.*

- Finance chọn nhiều claim để tạo một file CSV. Claim thiếu mã kế toán bị loại khỏi file và hiện lý do.
- Import lỗi: xuất lại hoặc trả claim về.

| Trường | Kiểu | Bắt buộc | Điều kiện và cách xử lý |
| --- | --- | --- | --- |
| **Import result** | Chọn một | Khi claim ở Pending Import Result | Imported thì mở phần thanh toán. Not imported thì claim sang Import Failed. |
| **Reason** | Text | Khi chọn Not imported | Lý do phần mềm kế toán không nhận, ví dụ “Cost center not found”. |
| **Date** | Date | Khi ghi thanh toán | Ngày chuyển tiền. Chỉ nhập được khi export status là Imported. |
| **Reference** | Text | Khi ghi thanh toán | Mã tham chiếu của lần chuyển tiền, ví dụ FT2610160001. |

## 7. Non-functional requirement

| ID | Nhóm | Requirement |
| --- | --- | --- |
| **NFR-01** | Bảo mật | Đăng nhập bằng tài khoản công ty (SSO). Người dùng chỉ xem và thao tác được trên claim thuộc quyền của mình, kể cả khi mở bằng đường link hoặc gửi request ngoài giao diện. |
| **NFR-02** | Lịch sử | Không ai sửa hoặc xóa được lịch sử claim và lịch sử thay đổi thiết lập. |
| **NFR-03** | Nhất quán dữ liệu | Thao tác từ màn hình đã cũ hoặc bị gửi hai lần phải bị từ chối và không làm đổi claim. |
| **NFR-04** | Hiệu năng | Danh sách và trang chi tiết claim mở trong [3 giây] trên mạng văn phòng. |
| **NFR-05** | Tệp và trình duyệt | Chứng từ PDF, JPG hoặc PNG, tối đa [10 MB] mỗi tệp. Chạy trên Chrome và Edge. |
| **NFR-06** | Lưu trữ | Claim, chứng từ và lịch sử được lưu theo quy định lưu trữ chứng từ kế toán. |

## Phụ lục A. Requirement Traceability Matrix (RTM)

Mỗi functional requirement nối với business requirement (BRQ), business rule (BR), user story, màn hình và test case. Business requirement nằm ở [mục 2.1](#21-bối-cảnh-mục-tiêu-và-business-requirement). User story nằm ở [file 03](03-user-stories.md). Test case nằm ở [file 04](04-uat-test-cases.md).

| Business requirement | FR | Requirement | Business rule | User story | Màn hình | Test case |
| --- | --- | --- | --- | --- | --- | --- |
| BRQ-01 | FR-01 | Tạo claim | BR-01 | US-01 | Claim form | TC-01, TC-04 |
| BRQ-01 | FR-02 | Kiểm tra claim khi nộp | BR-01, BR-02 | US-01 | Claim form | TC-01, TC-04, TC-05 |
| BRQ-03 | FR-03 | Cảnh báo khoản nghi trùng | BR-06 | US-02 | Claim form | TC-06, TC-07 |
| BRQ-02 | FR-04 | Giao người duyệt | BR-03, BR-04 | US-03 | Claim form, Approvals | TC-01, TC-02, TC-03, TC-10, TC-14, TC-17 |
| BRQ-02 | FR-05 | Duyệt, trả về, từ chối | BR-04, BR-05 | US-04 | Approvals | TC-01, TC-02, TC-03, TC-05, TC-06, TC-08, TC-14 |
| BRQ-01 | FR-06 | Rút lại, sửa, nộp lại, hủy | BR-05 | US-05 | My Claims, Claim form | TC-08, TC-09 |
| BRQ-03 | FR-07 | Finance kiểm tra claim | BR-04, BR-05, BR-06 | US-07 | Finance review | TC-01, TC-06, TC-07, TC-15 |
| BRQ-04 | FR-08 | Xuất file CSV | BR-07 | US-08 | Export & payment | TC-01, TC-11, TC-12 |
| BRQ-03, BRQ-04 | FR-09 | Ghi kết quả import | BR-07 | US-08 | Export & payment | TC-01, TC-12 |
| BRQ-03 | FR-10 | Ghi nhận thanh toán | BR-04, BR-08 | US-09 | Export & payment | TC-01, TC-12, TC-13, TC-15 |
| BRQ-05 | FR-11 | Trạng thái và lịch sử | – | US-06 | My Claims | TC-16 |
| BRQ-02, BRQ-05 | FR-12 | Thông báo email | BR-05 | US-10 | – | TC-01, TC-03, TC-06, TC-08 |
| BRQ-01, BRQ-02 | FR-13 | Quản lý chính sách và người duyệt | BR-01, BR-02, BR-03 | US-11 | Administration (chưa vẽ) | TC-10, TC-17 |

## Phụ lục B. Điểm cần xác nhận

| Câu hỏi | Đang áp dụng | Người quyết định |
| --- | --- | --- |
| Ai duyệt claim của Tổng Giám đốc và quản lý cấp cao? | Người duyệt được chỉ định sẵn | CFO |
| Ai thay Finance Manager duyệt Level 2 khi vắng mặt? | CFO chỉ định khi cần | CFO |
| Hạn mức, ngưỡng chứng từ, hạn nộp, ngưỡng Level 2 là bao nhiêu? | Giá trị đề xuất ở [file 04, phần Dữ liệu test](04-uat-test-cases.md#5-dữ-liệu-test) | Finance Manager |
| Ngưỡng Level 2 tính theo từng claim hay cả chuyến công tác? | Theo từng claim | Finance Manager |
| Thông tin nào xác định hai hóa đơn là một? | Mã số thuế, ký hiệu và số hóa đơn | Finance Officer |
| Phần mềm kế toán cần mẫu import nào, báo kết quả ra sao? | File CSV ở [mục 5.3](#53-file-csv-cho-kế-toán) | Finance Officer, IT |
| Thanh toán trước hay sau khi ghi sổ? | Sau khi ghi sổ | Finance Manager |
| Claim nộp lại có luôn phải duyệt lại từ Level 1 không? | Có, trong mọi trường hợp | Finance Manager |
| Giao diện dùng tiếng Việt, tiếng Anh hay cả hai? | Tiếng Anh, như wireframe ở [mục 6](#6-yêu-cầu-giao-diện-người-dùng) | CFO |
