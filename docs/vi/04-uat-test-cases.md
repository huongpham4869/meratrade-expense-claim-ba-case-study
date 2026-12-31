# MeraTrade - 04 UAT

Bản Excel: [04-uat-test-cases.xlsx](04-uat-test-cases.xlsx). Người test ghi kết quả thực tế và status trong bản này.

## 1. Kế hoạch UAT

| Mục | Nội dung |
| --- | --- |
| **Mục tiêu** | Người dùng xác nhận hệ thống chạy đúng requirement trong [SRS](02-srs.md). |
| **Phạm vi** | 11 user story với [39 acceptance criteria](03-user-stories.md), kiểm tra bằng 18 test case. Truy vết từ requirement đến test case xem ở [SRS Phụ lục A](02-srs.md#phụ-lục-a-requirement-traceability-matrix-rtm). |
| **Thời điểm** | Sau technical test của IT/QA, trước go-live. |
| **Người chạy** | Nhân viên, người duyệt, Finance Officer và System Administrator. BA chuẩn bị dữ liệu và ghi kết quả. |
| **Điều kiện bắt đầu** | Requirement đã được duyệt. Có môi trường test, dữ liệu test và mẫu import thật của phần mềm kế toán. |
| **Điều kiện kết thúc** | Mọi test case ưu tiên High đạt. Không còn defect chặn một requirement Must. |
| **Xử lý lỗi** | Ghi mã test case và mức độ. Sai requirement là defect; nhu cầu mới là change request. |
| **Sign-off** | Finance Manager ký UAT. CFO phê duyệt go-live. |
| **Ngoài UAT** | IT/QA kiểm tra riêng: SSO, request ngoài giao diện, hai người thao tác cùng lúc, thời gian phản hồi, lỗi gửi email. |

## 2. Kết quả chạy

UAT chưa chạy.

| Ưu tiên | Not run | Pass | Fail | Blocked | Tổng |
| --- | --- | --- | --- | --- | --- |
| High | 14 | 0 | 0 | 0 | 14 |
| Medium | 4 | 0 | 0 | 0 | 4 |
| **Tổng** | 18 | 0 | 0 | 0 | 18 |

## 3. Danh sách test case

| ID | Tình huống | Ưu tiên | Status |
| --- | --- | --- | --- |
| [TC-01](#tc-01) | Luồng chính, từ nộp đến thanh toán | High | Not run |
| [TC-02](#tc-02) | Tổng tiền đúng bằng ngưỡng | High | Not run |
| [TC-03](#tc-03) | Tổng tiền vượt ngưỡng | High | Not run |
| [TC-04](#tc-04) | Thiếu chứng từ và thiếu dữ liệu | High | Not run |
| [TC-05](#tc-05) | Vượt hạn mức và nộp trễ | Medium | Not run |
| [TC-06](#tc-06) | Trùng hóa đơn với claim của người khác | High | Not run |
| [TC-07](#tc-07) | Khoản giống nhau nhưng hợp lệ | Medium | Not run |
| [TC-08](#tc-08) | Trả về ở Level 2 và nộp lại | High | Not run |
| [TC-09](#tc-09) | Rút lại khi người duyệt đang mở claim | Medium | Not run |
| [TC-10](#tc-10) | Nhân viên chưa có line manager | High | Not run |
| [TC-11](#tc-11) | Claim thiếu mã kế toán | High | Not run |
| [TC-12](#tc-12) | Chờ kết quả import, sau đó import lỗi | High | Not run |
| [TC-13](#tc-13) | Ghi thanh toán hai lần | High | Not run |
| [TC-14](#tc-14) | Finance Manager nộp claim của mình | High | Not run |
| [TC-15](#tc-15) | Finance Officer nộp claim của mình | High | Not run |
| [TC-16](#tc-16) | Theo dõi claim và quyền xem | High | Not run |
| [TC-17](#tc-17) | Đổi ngưỡng duyệt | Medium | Not run |
| [TC-18](#tc-18) | Finance Officer mở claim mình đã duyệt | High | Not run |

## 4. Chi tiết test case

### TC-01

**Luồng chính, từ nộp đến thanh toán** · High

| Điều kiện trước | Các bước | Kết quả mong đợi |
| --- | --- | --- |
| Taxi không vượt ngưỡng chứng từ và đã có mã kế toán. | 1. An nộp claim gồm hai chuyến taxi 150.000 và 120.000 VND.<br>2. Bình duyệt.<br>3. Hoa verify, xuất file CSV rồi ghi “Imported”.<br>4. Hoa ghi ngày và mã tham chiếu thanh toán. | • Tổng 270.000 VND, chỉ cần Level 1.<br>• Claim lần lượt qua Pending Approval, Finance Review, Finance Verified và Paid.<br>• File CSV có 2 hàng. Claim đã Imported không xuất lại được.<br>• An nhận email báo đã thanh toán. |

[↑ Về danh sách](#3-danh-sách-test-case)

### TC-02

**Tổng tiền đúng bằng ngưỡng** · High

| Điều kiện trước | Các bước | Kết quả mong đợi |
| --- | --- | --- |
| Ngưỡng Level 2 là 5.000.000 VND. | 1. An nộp 4 đêm khách sạn, mỗi đêm 1.250.000 VND (tổng 5.000.000 VND).<br>2. Bình duyệt. | • Chỉ cần Level 1, vì tổng chưa vượt ngưỡng.<br>• Claim sang Finance Review. |

[↑ Về danh sách](#3-danh-sách-test-case)

### TC-03

**Tổng tiền vượt ngưỡng** · High

| Điều kiện trước | Các bước | Kết quả mong đợi |
| --- | --- | --- |
| Ngưỡng Level 2 là 5.000.000 VND. | 1. An nộp 3 đêm khách sạn, mỗi đêm 1.400.000 VND, và một khoản tiếp khách 2.000.000 VND (tổng 6.200.000 VND).<br>2. Bình duyệt.<br>3. Châu duyệt. | • Bước 1: Bình nhận email.<br>• Bước 2: claim vẫn ở Pending Approval và đến Châu. Châu nhận email.<br>• Bước 3: claim sang Finance Review. |

[↑ Về danh sách](#3-danh-sách-test-case)

### TC-04

**Thiếu chứng từ và thiếu dữ liệu** · High

| Điều kiện trước | Các bước | Kết quả mong đợi |
| --- | --- | --- |
| Ăn uống khi công tác cần chứng từ khi trên 200.000 VND. | 1. An tạo dòng ăn uống 350.000 VND và đính kèm một file DOCX.<br>2. An thêm một dòng chưa có số tiền.<br>3. An nộp claim. | • Bước 1: file DOCX bị từ chối.<br>• Bước 3: claim không được nộp. Lỗi thiếu chứng từ và thiếu số tiền hiển thị cùng lúc, cạnh từng dòng. |

[↑ Về danh sách](#3-danh-sách-test-case)

### TC-05

**Vượt hạn mức và nộp trễ** · Medium

| Điều kiện trước | Các bước | Kết quả mong đợi |
| --- | --- | --- |
| Hạn mức khách sạn là 1.500.000 VND mỗi dòng. Hạn nộp là 30 ngày sau ngày chi. | 1. An nộp một đêm khách sạn 1.700.000 VND và một chuyến taxi đã chi 36 ngày trước, chưa có giải trình.<br>2. An nhập giải trình cho hai dòng rồi nộp.<br>3. Bình mở claim. | • Bước 1: không nộp được. Hai dòng mang cờ Over limit và Late.<br>• Bước 2: nộp được.<br>• Bước 3: Bình thấy dòng chi phí, chứng từ, cờ và giải trình. |

[↑ Về danh sách](#3-danh-sách-test-case)

### TC-06

**Trùng hóa đơn với claim của người khác** · High

| Điều kiện trước | Các bước | Kết quả mong đợi |
| --- | --- | --- |
| An có một claim Paid chứa một hóa đơn ăn uống. | 1. Minh nộp dòng ăn uống 450.000 VND, dùng chính hóa đơn đó.<br>2. Minh chọn “Go back and edit”, sau đó nộp lần nữa và chọn “Submit anyway”.<br>3. Bình mở claim và duyệt.<br>4. Hoa mở claim và kết luận “Confirmed duplicate”.<br>5. Hoa chọn Reject khi chưa nhập nhận xét, sau đó nhập nhận xét rồi chọn Reject. | • Bước 1: Minh thấy cảnh báo, không thấy claim của An.<br>• Bước 2: lần đầu claim chưa được nộp và sửa được; lần sau claim được nộp.<br>• Bước 3: Bình thấy thông tin dòng bị trùng.<br>• Bước 4: nút Verify bị khóa trước và sau khi kết luận. Hoa chỉ trả về hoặc từ chối được.<br>• Bước 5: chưa có nhận xét thì không từ chối được. Có nhận xét thì claim sang Rejected, Minh nhận email kèm nhận xét. |

[↑ Về danh sách](#3-danh-sách-test-case)

### TC-07

**Khoản giống nhau nhưng hợp lệ** · Medium

| Điều kiện trước | Các bước | Kết quả mong đợi |
| --- | --- | --- |
| Taxi không vượt ngưỡng chứng từ. | 1. An nộp hai chuyến taxi cùng ngày, cùng 180.000 VND và chọn “Submit anyway”.<br>2. Bình duyệt.<br>3. Hoa kết luận “Not a duplicate” cho từng dòng, rồi chọn Verify. | • Bước 1: claim được nộp, cả hai dòng mang cờ Potential duplicate.<br>• Bước 3: khi cả hai dòng đã có kết luận, Hoa verify được claim. |

[↑ Về danh sách](#3-danh-sách-test-case)

### TC-08

**Trả về ở Level 2 và nộp lại** · High

| Điều kiện trước | Các bước | Kết quả mong đợi |
| --- | --- | --- |
| Một claim 6.200.000 VND của An đã qua Bình và đang chờ Châu. | 1. Châu chọn Return mà không nhập nhận xét.<br>2. Châu nhập nhận xét rồi chọn Return.<br>3. An mở claim, sửa và nộp lại. | • Bước 1: không trả về được.<br>• Bước 2: claim sang Returned. An nhận email kèm nhận xét.<br>• Bước 3: An thấy nhận xét và sửa được. Claim nộp lại đến Bình ở Level 1, không về thẳng Châu. |

[↑ Về danh sách](#3-danh-sách-test-case)

### TC-09

**Rút lại khi người duyệt đang mở claim** · Medium

| Điều kiện trước | Các bước | Kết quả mong đợi |
| --- | --- | --- |
| Một claim của An đang Pending Approval. Bình đang mở claim đó. | 1. An rút lại claim.<br>2. Bình chọn Approve trên trang đang mở.<br>3. An hủy claim. | • Bước 1: claim về Draft.<br>• Bước 2: thao tác của Bình bị từ chối.<br>• Bước 3: claim sang Cancelled và không nộp lại được. |

[↑ Về danh sách](#3-danh-sách-test-case)

### TC-10

**Nhân viên chưa có line manager** · High

| Điều kiện trước | Các bước | Kết quả mong đợi |
| --- | --- | --- |
| Lan chưa có line manager. | 1. Lan nộp claim taxi 100.000 VND.<br>2. System Administrator gán line manager cho Lan.<br>3. Lan nộp claim lần nữa. | • Bước 1: không nộp được, có hướng dẫn liên hệ System Administrator.<br>• Bước 3: claim đến line manager vừa gán. |

[↑ Về danh sách](#3-danh-sách-test-case)

### TC-11

**Claim thiếu mã kế toán** · High

| Điều kiện trước | Các bước | Kết quả mong đợi |
| --- | --- | --- |
| Hai claim ở Finance Verified. Một claim có dòng Đào tạo, loại chi phí chưa có mã kế toán. | 1. Hoa chọn cả hai claim và tạo file CSV. | • Claim thiếu mã bị loại kèm lý do.<br>• File chỉ có claim còn lại. Claim này chuyển sang Pending Import Result. |

[↑ Về danh sách](#3-danh-sách-test-case)

### TC-12

**Chờ kết quả import, sau đó import lỗi** · High

| Điều kiện trước | Các bước | Kết quả mong đợi |
| --- | --- | --- |
| Một claim đang ở Pending Import Result. | 1. Hoa mở claim.<br>2. Hoa ghi “Not imported” với lý do “Cost center not found”.<br>3. Hoa trả claim về kèm nhận xét. | • Bước 1: không xuất lại, trả về hay ghi thanh toán được.<br>• Bước 2: export status là Import Failed. Xuất lại được nhưng chưa ghi thanh toán được.<br>• Bước 3: claim sang Returned. Nhân viên thấy nhận xét, sửa và nộp lại được. |

[↑ Về danh sách](#3-danh-sách-test-case)

### TC-13

**Ghi thanh toán hai lần** · High

| Điều kiện trước | Các bước | Kết quả mong đợi |
| --- | --- | --- |
| Một claim đã Imported. Hoa mở claim đó trên hai tab. | 1. Hoa ghi thanh toán ở tab thứ nhất.<br>2. Hoa ghi lần nữa ở tab thứ hai. | • Bước 1: claim sang Paid.<br>• Bước 2: bị từ chối. Lịch sử chỉ có một lần thanh toán. |

[↑ Về danh sách](#3-danh-sách-test-case)

### TC-14

**Finance Manager nộp claim của mình** · High

| Điều kiện trước | Các bước | Kết quả mong đợi |
| --- | --- | --- |
| Line manager của Châu là Dũng. | 1. Châu nộp claim 6.000.000 VND.<br>2. Châu mở claim vừa nộp.<br>3. Dũng duyệt một lần. | • Bước 1: cả hai cấp được giao cho Dũng.<br>• Bước 2: Châu không duyệt được claim của mình.<br>• Bước 3: claim sang Finance Review. |

[↑ Về danh sách](#3-danh-sách-test-case)

### TC-15

**Finance Officer nộp claim của mình** · High

| Điều kiện trước | Các bước | Kết quả mong đợi |
| --- | --- | --- |
| Line manager của Hoa là Châu. | 1. Hoa nộp claim, Châu duyệt.<br>2. Hoa mở claim trong danh sách Finance.<br>3. Khánh verify, xuất file và ghi “Imported”.<br>4. Hoa mở lại claim.<br>5. Khánh ghi thanh toán. | • Bước 2: Hoa không có nút Verify, Return và Reject.<br>• Bước 4: Hoa không có nút Record payment.<br>• Khánh kiểm tra và ghi thanh toán được. |

[↑ Về danh sách](#3-danh-sách-test-case)

### TC-16

**Theo dõi claim và quyền xem** · High

| Điều kiện trước | Các bước | Kết quả mong đợi |
| --- | --- | --- |
| Claim của An ở TC-08 đã có lịch sử. | 1. An mở My Claims và lịch sử của claim.<br>2. Minh mở claim đó bằng đường link. | • Bước 1: An thấy trạng thái, tổng tiền, người đang xử lý và từng thao tác kèm nhận xét.<br>• Bước 2: Minh bị từ chối truy cập. |

[↑ Về danh sách](#3-danh-sách-test-case)

### TC-17

**Đổi ngưỡng duyệt** · Medium

| Điều kiện trước | Các bước | Kết quả mong đợi |
| --- | --- | --- |
| Ngưỡng Level 2 là 5.000.000 VND. Minh đã nộp một claim 4.000.000 VND. | 1. System Administrator đổi ngưỡng xuống 3.000.000 VND.<br>2. Minh nộp thêm một claim 4.000.000 VND.<br>3. System Administrator mở lịch sử thay đổi. | • Bước 1: claim đã nộp vẫn chỉ cần Level 1.<br>• Bước 2: claim mới cần Level 1 và Level 2.<br>• Bước 3: lịch sử ghi giá trị cũ, giá trị mới, người đổi và thời gian. |

[↑ Về danh sách](#3-danh-sách-test-case)

### TC-18

**Finance Officer mở claim mình đã duyệt** · High

| Điều kiện trước | Các bước | Kết quả mong đợi |
| --- | --- | --- |
| Hoa là line manager của Nam. Taxi không vượt ngưỡng chứng từ. | 1. Nam nộp claim taxi 150.000 VND.<br>2. Hoa duyệt claim.<br>3. Hoa mở claim trong danh sách Finance.<br>4. Khánh mở claim và chọn Verify. | • Bước 1: claim đến Hoa.<br>• Bước 2: claim sang Finance Review.<br>• Bước 3: Hoa không có nút Verify, Return và Reject.<br>• Bước 4: claim sang Finance Verified. |

[↑ Về danh sách](#3-danh-sách-test-case)

## 5. Dữ liệu test

### 5.1 Loại chi phí

| Loại chi phí | Mã tài khoản kế toán | Cần chứng từ khi trên (VND) | Hạn mức mỗi dòng (VND) |
| --- | --- | --- | --- |
| Taxi và đi lại | 6418 | 200.000 | Không giới hạn |
| Khách sạn | 6418 | Luôn cần | 1.500.000 |
| Ăn uống khi công tác | 6418 | 200.000 | 500.000 |
| Tiếp khách | 6428 | Luôn cần | 3.000.000 |
| Văn phòng phẩm | 6428 | 200.000 | 1.000.000 |
| Đào tạo | Chưa có | Luôn cần | Không giới hạn |

### 5.2 Thiết lập chung

| Thiết lập | Giá trị | Business rule |
| --- | --- | --- |
| Hạn nộp, tính từ ngày chi (ngày) | 30 | BR-02 |
| Cần Level 2 khi tổng trên (VND) | 5.000.000 | BR-03 |

### 5.3 Người dùng test

| Tên trong test case | Vai trò | Line manager | Test case có tham gia |
| --- | --- | --- | --- |
| An | Employee | Bình | TC-01, TC-02, TC-03, TC-04, TC-05, TC-06, TC-07, TC-08, TC-09, TC-16 |
| Minh | Employee | Bình | TC-06, TC-16, TC-17 |
| Lan | Employee | Chưa có, sẽ gán ở TC-10 | TC-10 |
| Nam | Employee | Hoa | TC-18 |
| Bình | Line Manager (Level 1) | Dũng | TC-01, TC-02, TC-03, TC-05, TC-06, TC-07, TC-08, TC-09 |
| Châu | Finance Manager (Level 2) | Dũng | TC-03, TC-08, TC-14, TC-15 |
| Hoa | Finance Officer | Châu | TC-01, TC-06, TC-07, TC-11, TC-12, TC-13, TC-15, TC-18 |
| Khánh | Finance Officer | Châu | TC-15, TC-18 |
| Dũng | Tổng Giám đốc | – | TC-14 |
| System Administrator | System Administrator | – | TC-10, TC-17 |
