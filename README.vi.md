# MeraTrade - Hệ thống quản lý hoàn chi phí công tác (Expense Claim & Approval)

[English](README.md) · **Tiếng Việt**

**Vai trò:** IT Business Analyst · **Loại dự án:** Case study cá nhân cho portfolio · **Lĩnh vực:** Hệ thống nội bộ, tài chính doanh nghiệp

## 1. Tổng quan dự án

MeraTrade là case study IT Business Analyst về quy trình hoàn chi phí công tác của một doanh nghiệp phân phối. Dự án phân tích quy trình đang chạy bằng Excel, email và chứng từ giấy, rồi đề xuất một hệ thống web quản lý claim (đề nghị hoàn chi phí) từ lúc nhân viên nộp đến lúc Finance ghi nhận thanh toán.

Trọng tâm là kiểm tra chính sách ngay khi nộp, chuyển claim đến đúng người duyệt và kiểm soát để mỗi khoản chi chỉ được trả một lần.

**Luồng thực hiện:** Vấn đề kinh doanh → Phân tích → Yêu cầu → Thiết kế giải pháp → Kiểm thử → Đo kết quả ([xem kết quả từng bước](#đọc-theo-từng-bước))

## 2. Bối cảnh

MeraTrade Distribution phân phối hàng tiêu dùng cho đại lý và siêu thị, có khoảng 400 nhân viên tại Đà Nẵng, Hà Nội và TP. Hồ Chí Minh. Nhân viên kinh doanh đi công tác thường tự trả taxi, khách sạn, ăn uống và tiếp khách, rồi lập claim để công ty hoàn lại.

Công ty đã có hệ thống HR và phần mềm kế toán, nhưng chưa có nơi chung để xử lý claim.

## 3. Vấn đề kinh doanh

Nhân viên lập claim trên Excel, xin duyệt qua email và nộp chứng từ giấy. Finance kiểm tra bằng mắt sau khi claim đã duyệt, rồi gõ lại từng dòng vào phần mềm kế toán. Vì vậy hoàn tiền chậm, nhân viên không biết claim đang ở bước nào, và một khoản chi có thể bị trả hai lần.

**Vấn đề cốt lõi:** claim không được lưu thành dữ liệu ở một nơi chung, nên không theo dõi được trạng thái và không đối chiếu được với claim cũ. Xem [problem statement](docs/vi/01-case-study.md#21-problem-statement) và [quy trình As-Is](docs/vi/01-case-study.md#31-as-is) trong Case Study.

## 4. Mục tiêu dự án

- **Áp dụng chính sách nhất quán:** mọi claim được kiểm tra theo cùng một bộ quy định khi nộp.
- **Duyệt nhanh hơn:** claim tự đến đúng người duyệt theo line manager và tổng tiền.
- **Kiểm soát tài chính chặt hơn:** phát hiện khoản nghi trùng trước khi trả tiền; chỉ thanh toán claim đã ghi sổ.
- **Giảm nhập liệu cho Finance:** xuất file sang kế toán thay cho gõ lại.
- **Minh bạch trạng thái:** nhân viên tự xem claim đang ở đâu và ai đang xử lý.

## 5. Giải pháp đề xuất

Giải pháp mới ở mức đề xuất, chưa được xây dựng, gồm 4 thành phần:

| Thành phần | Nội dung |
|---|---|
| **Nộp và kiểm tra claim** | Nhân viên nhập các dòng chi phí và đính kèm chứng từ. Hệ thống kiểm tra chứng từ, hạn mức, hạn nộp ngay khi nộp và cảnh báo khoản nghi trùng. |
| **Duyệt theo tổng tiền** | Line manager duyệt trước. Claim vượt ngưỡng cần thêm Finance Manager. Không ai được duyệt claim của chính mình. |
| **Finance kiểm tra và xuất sang kế toán** | Finance Officer kết luận khoản nghi trùng, xác nhận claim hợp lệ, xuất file CSV và ghi kết quả import của từng claim. |
| **Ghi nhận thanh toán** | Chỉ ghi được cho claim mà kế toán đã nhận. Mỗi claim chỉ ghi được một lần. |

![Quy trình To-Be](assets/vi/to-be-process.png)

*Quy trình To-Be ([Case Study mục 3.2](docs/vi/01-case-study.md#32-to-be-và-thay-đổi-chính)). Bấm vào hình để xem kích thước đầy đủ.*

**Các quyết định chính**

| Quyết định | Lý do |
|---|---|
| Cảnh báo khoản nghi trùng, không chặn | Hai chuyến taxi cùng giá trong một ngày có thể đều hợp lệ, nên cần người kết luận |
| Tách claim status và export status | Đã xuất file chưa chắc kế toán đã nhận; gộp chung thì dễ trả tiền cho claim chưa ghi sổ |
| Dùng file CSV, chưa dùng API | Chưa biết phần mềm kế toán có API hay không; file CSV đã đủ để bỏ việc gõ lại |
| Claim nộp lại luôn duyệt lại từ Level 1 | Claim bị trả về có thể bị sửa ở bất kỳ trường nào, nên lần duyệt trước không còn giá trị |
| Fit-gap sản phẩm có sẵn trước, chỉ tự xây khi không đáp ứng được requirement Must | Sản phẩm có sẵn có thể đáp ứng luồng phổ biến với ít công sức hơn |

## 6. Trạng thái dự án

Dự án dừng ở phân tích nghiệp vụ và đặc tả giải pháp, chưa bước vào giai đoạn phát triển hệ thống.

| Hạng mục | Trạng thái |
|---|---|
| Phân tích nghiệp vụ và đặc tả yêu cầu | Đã có bộ tài liệu; còn 9 điểm chờ stakeholder xác nhận |
| Product backlog | 11 user story đã đưa lên Jira, chia 3 sprint; chưa phát triển |
| UAT | Đã thiết kế 18 test case, chưa thực hiện |
| Phát triển hệ thống | Chưa thực hiện |

## 7. Công cụ sử dụng

| Hoạt động | Đầu ra | Công cụ |
|---|---|---|
| Phân tích quy trình | As-Is, To-Be | draw.io |
| Đặc tả yêu cầu | Case Study, SRS, RTM | Word |
| Mô hình hóa hệ thống | Use case, vòng đời claim, ERD | draw.io |
| Thiết kế giao diện | 5 low-fidelity wireframe | Figma |
| Quản lý backlog | Epic, user story, sprint | Jira |
| Kiểm thử | UAT test case, dữ liệu test | Excel |

## 8. Tài liệu dự án

| Tài liệu | Nội dung chính |
|---|---|
| [**01 – Case Study**](docs/vi/01-case-study.md) | Bối cảnh, problem statement, stakeholder, persona, quy trình As-Is và To-Be, so sánh phương án, risk, KPI và bài học |
| [**02 – Đặc tả yêu cầu phần mềm (SRS)**](docs/vi/02-srs.md) | Business requirement, use case, business rule, functional và non-functional requirement, vòng đời claim, ERD, data dictionary, wireframe, RTM và các điểm cần xác nhận |
| [**03 – User Story và Acceptance Criteria**](docs/vi/03-user-stories.md) | Product backlog, kế hoạch sprint, 11 user story với acceptance criteria theo Given/When/Then, ảnh chụp Jira |
| [**04 – UAT**](docs/vi/04-uat-test-cases.md) ([bản Excel](docs/vi/04-uat-test-cases.xlsx)) | Kế hoạch UAT, 18 test case với điều kiện trước, các bước và kết quả mong đợi, dữ liệu test |

### Đọc theo từng bước

| Bước | Kết quả chính | Xem tại |
|---|---|---|
| **Vấn đề kinh doanh** | 5 vấn đề kèm tác động và mục tiêu, quy trình As-Is | [Case Study mục 2.1](docs/vi/01-case-study.md#21-problem-statement), [3.1](docs/vi/01-case-study.md#31-as-is) |
| **Phân tích** | 8 nhóm stakeholder, 3 persona, so sánh 3 phương án giải pháp | [Case Study mục 2.2](docs/vi/01-case-study.md#22-stakeholder), [2.3](docs/vi/01-case-study.md#23-persona-và-pain-point), [4.1](docs/vi/01-case-study.md#41-phương-án) |
| **Yêu cầu** | 5 business requirement, 8 business rule, 13 functional requirement, 6 non-functional requirement, 11 user story với 39 acceptance criteria | [SRS mục 2.1](docs/vi/02-srs.md#21-bối-cảnh-mục-tiêu-và-business-requirement), [3](docs/vi/02-srs.md#3-business-rule), [4](docs/vi/02-srs.md#4-functional-requirement), [7](docs/vi/02-srs.md#7-non-functional-requirement) · [03](docs/vi/03-user-stories.md) |
| **Thiết kế giải pháp** | Quy trình To-Be, use case, vòng đời claim, ERD, 5 wireframe, cấu trúc file CSV | [SRS mục 2.2](docs/vi/02-srs.md#22-quy-trình-to-be), [2.3](docs/vi/02-srs.md#23-use-case), [4.2](docs/vi/02-srs.md#42-vòng-đời-claim), [5](docs/vi/02-srs.md#5-dữ-liệu-và-hệ-thống-ngoài), [6](docs/vi/02-srs.md#6-yêu-cầu-giao-diện-người-dùng) |
| **Kiểm thử** | RTM, kế hoạch UAT và 18 test case | [SRS Phụ lục A](docs/vi/02-srs.md#phụ-lục-a-requirement-traceability-matrix-rtm) · [04](docs/vi/04-uat-test-cases.md) |
| **Đo kết quả** | 5 KPI với cách tính và nguồn số liệu | [Case Study mục 5.3](docs/vi/01-case-study.md#53-kpi-và-cách-đo) |

## 9. Phạm vi và giới hạn

**Phạm vi:** quy trình từ lúc nhân viên nộp claim đến lúc Finance ghi nhận thanh toán, gồm kiểm tra chính sách, duyệt, Finance kiểm tra, xuất file sang kế toán, trạng thái và thông báo email. Dự án không bao gồm chuyển khoản ngân hàng, tính thuế, tạm ứng, thẻ công ty, ngoại tệ, OCR và ứng dụng di động ([SRS mục 1.2](docs/vi/02-srs.md#12-phạm-vi)).

**Giới hạn**

- **Chưa phỏng vấn stakeholder:** requirement được xây từ desk research về hai phần mềm quản lý chi phí, nên phần quy trình hiện tại là hiểu biết ban đầu.
- **Chưa triển khai hệ thống và chưa thực hiện UAT:** 18 test case mới dừng ở mức thiết kế, không có kết quả kiểm thử thực tế.
- **Chưa có ủy quyền duyệt:** khi người duyệt vắng mặt, System Administrator phải cập nhật người thay, sau đó nhân viên nộp lại claim.
- **Chưa có baseline và target cho KPI:** cần đo quy trình hiện tại trước go-live.

**Còn chờ xác nhận trước khi triển khai** ([SRS Phụ lục B](docs/vi/02-srs.md#phụ-lục-b-điểm-cần-xác-nhận))

- Hạn mức, ngưỡng chứng từ, hạn nộp và ngưỡng cần Finance Manager duyệt.
- Mẫu import của phần mềm kế toán và cách báo kết quả import.
- Người duyệt claim của Tổng Giám đốc và người thay Finance Manager khi vắng mặt.
- Thông tin dùng để xác định hai hóa đơn là một.
