# MeraTrade - 03 User Story và Acceptance Criteria

Người dùng cần làm được gì, và mỗi chức năng phải đạt điều kiện nào thì được chấp nhận.

|  |  |
| --- | --- |
| **Business Analyst** | Pham Huong |
| **Phiên bản** | 1.0, ngày 30/09/2026 |
| **Sản phẩm** | Expense Claim & Approval System, hệ thống web nội bộ của MeraTrade Distribution |
| **Nội dung** | 4 epic, 11 user story, 39 acceptance criteria, kế hoạch 3 sprint |
| **Công cụ** | Jira |
| **Trạng thái** | User story đã viết xong, chưa phát triển. Giá trị trong [ngoặc vuông] là đề xuất, chờ xác nhận. |
| **Tài liệu liên quan** | [01 Case Study](01-case-study.md) · [02 SRS](02-srs.md): functional requirement, business rule, wireframe, RTM · [04 UAT](04-uat-test-cases.md): test case |

## 1. Giới thiệu

### 1.1 Mục đích

Tài liệu mô tả chi tiết các chức năng của hệ thống dưới góc nhìn người dùng. Đội phát triển dùng để xây chức năng, QA dùng acceptance criteria để viết test case, người dùng dùng để xác nhận requirement.

### 1.2 Quy ước

- **User story:** viết theo mẫu “Là [vai trò], tôi muốn [việc cần làm], để [lợi ích]”.
- **Acceptance criteria (AC):** viết theo Given (điều kiện ban đầu), When (thao tác), Then (kết quả mong đợi).
- **Độ ưu tiên:** theo MoSCoW. Must là bắt buộc có, Should là nên có nhưng thiếu thì luồng vẫn chạy.
- **Story point:** ước lượng ban đầu của BA theo độ phức tạp, sẽ được đội phát triển ước lượng lại.

## 2. Product backlog

Backlog có 11 user story, chia thành 4 epic theo nhóm chức năng, tổng cộng 50 story point.

| Mã | User story | Epic | FR | Ưu tiên | Story point | Sprint |
| --- | --- | --- | --- | --- | --- | --- |
| [US-01](#us-01-nộp-claim) | Nộp claim | Nộp và theo dõi claim | FR-01, FR-02 | Must | 5 | 1 |
| [US-02](#us-02-được-cảnh-báo-khoản-nghi-trùng) | Được cảnh báo khoản nghi trùng | Nộp và theo dõi claim | FR-03 | Must | 5 | 2 |
| [US-03](#us-03-claim-đến-đúng-người-duyệt) | Claim đến đúng người duyệt | Duyệt claim | FR-04 | Must | 5 | 1 |
| [US-04](#us-04-duyệt-trả-về-hoặc-từ-chối) | Duyệt, trả về hoặc từ chối | Duyệt claim | FR-05 | Must | 5 | 1 |
| [US-05](#us-05-rút-lại-sửa-và-nộp-lại) | Rút lại, sửa và nộp lại | Nộp và theo dõi claim | FR-06 | Must | 3 | 2 |
| [US-06](#us-06-theo-dõi-claim) | Theo dõi claim | Nộp và theo dõi claim | FR-11 | Must | 3 | 1 |
| [US-07](#us-07-finance-kiểm-tra-claim) | Finance kiểm tra claim | Finance và kế toán | FR-07 | Must | 5 | 2 |
| [US-08](#us-08-xuất-claim-sang-kế-toán) | Xuất claim sang kế toán | Finance và kế toán | FR-08, FR-09 | Must | 8 | 3 |
| [US-09](#us-09-kiểm-soát-thanh-toán) | Kiểm soát thanh toán | Finance và kế toán | FR-10 | Must | 3 | 3 |
| [US-10](#us-10-nhận-thông-báo-email) | Nhận thông báo email | Duyệt claim | FR-12 | Should | 3 | 2 |
| [US-11](#us-11-quản-lý-chính-sách-và-người-duyệt) | Quản lý chính sách và người duyệt | Quản trị chính sách | FR-13 | Must | 5 | 1 |

## 3. Kế hoạch sprint

Ba sprint được xếp theo thứ tự phụ thuộc: chức năng nào cần có trước thì làm trước. Kế hoạch này tính cho phương án tự xây. Nếu công ty chọn cấu hình sản phẩm có sẵn, thứ tự ưu tiên giữ nguyên, còn phần việc chuyển thành cấu hình.

| Sprint | Mục tiêu | User story | Story point | Vì sao xếp ở đây |
| --- | --- | --- | --- | --- |
| 1 | Nộp và duyệt claim | US-01, US-03, US-04, US-06, US-11 | 23 | Cần có thiết lập và line manager trước, sau đó claim mới nộp và duyệt được. |
| 2 | Kiểm tra và sửa claim | US-02, US-05, US-07, US-10 | 16 | Cảnh báo trùng, nộp lại, Finance kiểm tra và email đều cần claim đã nộp. |
| 3 | Kế toán và thanh toán | US-08, US-09 | 11 | Cần claim đã được Finance verify và mẫu import thật của phần mềm kế toán. |

## 4. Chi tiết user story

### US-01 Nộp claim

**Mô tả:** Là nhân viên, tôi muốn nộp claim và được báo lỗi ngay, để claim không bị trả về vì thiếu thông tin.

**Acceptance criteria:**

1. Given claim đủ thông tin và chứng từ. When tôi nộp claim. Then claim chuyển sang Pending Approval và tổng tiền bằng tổng các dòng.
2. Given một dòng vượt ngưỡng chứng từ nhưng chưa có chứng từ. When tôi nộp claim. Then claim không được nộp và dòng đó hiển thị “Receipt required”.
3. Given claim thiếu mục đích, hoặc có dòng thiếu hay sai dữ liệu. When tôi nộp claim. Then claim không được nộp và mọi lỗi hiển thị cùng lúc, cạnh dòng liên quan.
4. Given một dòng vượt hạn mức, hoặc ngày chi đã quá [30] ngày. When tôi nộp claim. Then dòng bị gắn cờ Over limit hoặc Late, và claim chỉ được nộp khi tôi đã nhập giải trình.

### US-02 Được cảnh báo khoản nghi trùng

**Mô tả:** Là nhân viên, tôi muốn được cảnh báo khi một khoản chi giống khoản đã claim, để không vô tình claim hai lần.

**Acceptance criteria:**

1. Given một dòng trùng mã số thuế người bán, ký hiệu và số hóa đơn với một dòng ở claim khác; hoặc trùng người nộp, ngày chi, loại chi phí và số tiền với một dòng khác. When tôi nộp claim. Then tôi thấy cảnh báo “Potential duplicate”, nhưng không thấy claim của người khác.
2. Given cảnh báo đang hiển thị. When tôi chọn “Go back and edit”. Then claim chưa được nộp và tôi sửa được.
3. Given cảnh báo đang hiển thị. When tôi chọn “Submit anyway”. Then claim được nộp và dòng vẫn mang cờ để người duyệt và Finance xem.

### US-03 Claim đến đúng người duyệt

**Mô tả:** Là nhân viên, tôi muốn claim tự đến đúng người duyệt, để không phải nhắc qua email.

**Acceptance criteria:**

1. Given tổng claim không quá [5.000.000 VND]. When tôi nộp claim. Then claim chỉ cần line manager duyệt (Level 1).
2. Given tổng claim trên [5.000.000 VND]. When tôi nộp claim. Then line manager duyệt trước, sau đó đến Finance Manager (Level 2).
3. Given tôi chưa có line manager đang hoạt động. When tôi nộp claim. Then claim không được nộp và tôi được hướng dẫn liên hệ System Administrator.
4. Given tôi là Finance Manager và claim của tôi vượt ngưỡng. When tôi nộp claim. Then cả hai cấp được giao cho line manager của tôi, và người này chỉ duyệt một lần.

### US-04 Duyệt, trả về hoặc từ chối

**Mô tả:** Là người duyệt, tôi muốn xem đủ thông tin và quyết định ngay trên claim, để claim không bị kẹt trong email.

**Acceptance criteria:**

1. Given một claim đang chờ tôi duyệt. When tôi mở claim. Then tôi thấy dòng chi phí, chứng từ, cờ, giải trình và thông tin dòng bị trùng.
2. Given claim còn cần Level 2. When tôi duyệt ở Level 1. Then claim vẫn ở Pending Approval và được giao cho Finance Manager.
3. Given tôi là cấp duyệt cuối. When tôi duyệt. Then claim chuyển sang Finance Review.
4. Given một claim đang chờ tôi duyệt. When tôi trả về hoặc từ chối mà không nhập nhận xét. Then thao tác không được chấp nhận.

### US-05 Rút lại, sửa và nộp lại

**Mô tả:** Là nhân viên, tôi muốn sửa và nộp lại claim, để không phải lập lại từ đầu.

**Acceptance criteria:**

1. Given claim của tôi bị trả về. When tôi mở claim. Then tôi thấy nhận xét và sửa được claim.
2. Given tôi đã sửa claim bị trả về. When tôi nộp lại. Then claim được kiểm tra lại và duyệt lại từ Level 1.
3. Given claim của tôi đang Pending Approval. When tôi rút lại claim. Then claim về Draft và người duyệt không xử lý được nữa.
4. Given claim của tôi ở Draft hoặc Returned. When tôi hủy claim. Then claim chuyển sang Cancelled và không nộp lại được.

### US-06 Theo dõi claim

**Mô tả:** Là nhân viên, tôi muốn xem claim đang ở bước nào và ai đang xử lý, để không phải hỏi Finance.

**Acceptance criteria:**

1. Given tôi có claim ở nhiều trạng thái. When tôi mở My Claims. Then mỗi claim hiển thị trạng thái, tổng tiền và người đang xử lý.
2. Given claim đã qua nhiều bước. When tôi mở lịch sử claim. Then tôi thấy từng thao tác, người thực hiện, thời gian và nhận xét.
3. Given một claim tôi không có quyền xem. When tôi mở claim bằng đường link. Then hệ thống từ chối truy cập.

### US-07 Finance kiểm tra claim

**Mô tả:** Là Finance Officer, tôi muốn kiểm tra claim và kết luận khoản nghi trùng, để chỉ trả khoản chi hợp lệ.

**Acceptance criteria:**

1. Given claim còn dòng nghi trùng chưa có kết luận. When tôi mở claim. Then nút Verify bị khóa.
2. Given mọi dòng nghi trùng đã được kết luận “Not a duplicate”. When tôi chọn Verify. Then claim chuyển sang Finance Verified, export status là Not Exported.
3. Given một dòng được kết luận “Confirmed duplicate”. When tôi xử lý claim. Then nút Verify bị khóa và tôi chỉ trả về hoặc từ chối được, kèm nhận xét.
4. Given claim là của tôi, hoặc tôi đã duyệt claim đó. When tôi mở claim. Then tôi không có nút xử lý, và một Finance Officer khác sẽ kiểm tra.

### US-08 Xuất claim sang kế toán

**Mô tả:** Là Finance Officer, tôi muốn xuất file và ghi kết quả import, để không gõ lại và biết claim nào đã ghi sổ.

**Acceptance criteria:**

1. Given tôi đã chọn các claim đủ điều kiện. When tôi tạo file. Then file CSV có một hàng cho mỗi dòng chi phí và export status là Pending Import Result.
2. Given một claim được chọn thiếu mã kế toán. When tôi tạo file. Then claim đó bị loại kèm lý do, và các claim còn lại vẫn được xuất.
3. Given claim ở Pending Import Result. When tôi ghi “Imported”. Then export status là Imported và claim không xuất lại được.
4. Given claim ở Pending Import Result. When tôi ghi “Not imported” kèm lý do. Then export status là Import Failed, và claim có thể được xuất lại hoặc trả về.

### US-09 Kiểm soát thanh toán

**Mô tả:** Là Finance Officer, tôi muốn chỉ ghi nhận thanh toán cho claim đã ghi sổ, để không trả nhầm hoặc trả hai lần.

**Acceptance criteria:**

1. Given export status chưa phải Imported. When tôi mở claim. Then nút Record payment bị khóa kèm lý do.
2. Given export status là Imported. When tôi nhập ngày, mã tham chiếu và xác nhận. Then claim chuyển sang Paid.
3. Given claim đã Paid. When tôi ghi nhận lần nữa từ một trang mở trước đó. Then thao tác bị từ chối và không có lần thanh toán thứ hai.
4. Given claim là của tôi. When tôi mở claim. Then tôi không có nút Record payment, và một Finance Officer khác sẽ ghi nhận.

### US-10 Nhận thông báo email

**Mô tả:** Là người duyệt hoặc nhân viên, tôi muốn nhận email khi claim cần xử lý hoặc có kết quả, để không bỏ lỡ.

**Acceptance criteria:**

1. Given tôi là người duyệt của claim. When claim đến lượt tôi ở Level 1 hoặc Level 2. Then tôi nhận email có mã claim và đường link.
2. Given tôi là người nộp claim. When claim bị trả về, bị từ chối hoặc đã thanh toán. Then tôi nhận email kèm nhận xét hoặc ngày thanh toán.

### US-11 Quản lý chính sách và người duyệt

**Mô tả:** Là System Administrator, tôi muốn sửa hạn mức, ngưỡng và line manager, để áp dụng đúng chính sách.

**Acceptance criteria:**

1. Given có claim đã nộp theo ngưỡng cũ. When tôi đổi ngưỡng Level 2. Then claim nộp sau đó dùng ngưỡng mới, còn claim đã nộp giữ nguyên cấp duyệt.
2. Given một nhân viên được gán line manager mới. When nhân viên nộp hoặc nộp lại claim. Then claim đến line manager mới.
3. Given tôi vừa đổi một thiết lập. When tôi mở lịch sử thay đổi. Then tôi thấy giá trị cũ, giá trị mới, người đổi và thời gian.

## 5. Quản lý trên Jira

Backlog được quản lý trên một project Jira theo Scrum, gồm epic, user story, story point và 3 sprint như mục 2 và mục 3, cùng Sprint 0 cho phần phân tích của BA.

### 5.1 Product backlog

Sprint 0 gồm 6 task phân tích của BA và đang chạy. Sprint 1, Sprint 2 và Sprint 3 gồm 11 user story, chưa bắt đầu.

![Product backlog trên Jira với Sprint 0 và 3 sprint phát triển, epic, trạng thái và story point](../../assets/common/jira-backlog.png)

*Hình 1. Product backlog trên Jira, chia theo sprint.*

### 5.2 Board Sprint 0

Phần phân tích, SRS, wireframe và test case đã xong. User story chỉ được phát triển sau khi hai task còn lại xong.

![Board Sprint 0 trên Jira với ba cột To Do, In Progress, Done](../../assets/common/jira-board-sprint-0.png)

*Hình 2. Board Sprint 0 trên Jira.*

### 5.3 Chi tiết một user story

Mỗi user story trên Jira có mô tả, acceptance criteria, epic, sprint, story point và nhãn functional requirement.

![User story US-01 Nộp claim trên Jira với acceptance criteria](../../assets/common/jira-user-story.png)

*Hình 3. US-01 Nộp claim trên Jira.*
