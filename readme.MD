# BÀI TẬP VỀ NHÀ: VẼ QUY TRÌNH BPMN
## Quy trình tuyển sinh sinh viên - Đại học Newtown

---

**Môn học:** Hệ thống Thông tin Quản lý (IE203)

**Giảng viên:** [Tên giảng viên]

**Nhóm sinh viên:**
- Trần Văn Thắng – MSSV: 24730066
- Lê Văn Hiếu – MSSV: 24730084
- Nguyễn Vũ Hoài Nam – MSSV: 24410069
- Nguyễn Hoàng Khanh – MSSV: 24730160
- Đinh Đức Tâm – MSSV: 24730162
- Lê Thị Hồng Phương – MSSV: 24210067

**Ngày nộp:** [Ngày tháng năm]

---

## MỤC LỤC

1. Giới thiệu
2. Phân tích nội dung phỏng vấn
3. Mô tả quy trình BPMN
4. Sơ đồ BPMN
5. Các vấn đề và đề xuất cải tiến
6. Kết luận

---

## 1. GIỚI THIỆU

### 1.1. Bối cảnh
Trường Đại học Newtown đang thực hiện quy trình tuyển sinh sinh viên với sự tham gia của nhiều bộ phận khác nhau. Để hiểu rõ và tối ưu hóa quy trình này, nhóm đã tiến hành phỏng vấn các bên liên quan và vẽ sơ đồ BPMN (Business Process Model and Notation) để mô tả chi tiết quy trình.

### 1.2. Mục tiêu
- Phân tích quy trình tuyển sinh hiện tại từ nội dung phỏng vấn
- Vẽ sơ đồ BPMN chi tiết theo chuẩn BPMN 2.0
- Xác định các vấn đề trong quy trình
- Đề xuất các cải tiến

### 1.3. Phương pháp
- Thu thập thông tin từ phỏng vấn 3 vai trò chính:
  - Mary Adams & Louise Smith (Student Admission Officers)
  - Peter Capello (Academic Committee Member)
  - Quan sát thực tế với vai trò Applicant
- Sử dụng BPMN 2.0 để mô hình hóa quy trình

---

## 2. PHÂN TÍCH NỘI DUNG PHỎNG VẤN

### 2.1. Các bên liên quan (Stakeholders)

#### 2.1.1. Applicant (Ứng viên)
**Vai trò:** Người nộp đơn xin nhập học

**Hoạt động chính:**
- Chuẩn bị hồ sơ: academic transcripts, essay, 2 reference letters
- Nộp đơn qua Web Portal
- Nhận phản hồi: Letter of Offer / Rejection Letter / Request for Clarification
- Ký và trả lại Letter of Offer trong vòng 4 tuần (nếu được nhận)

**Vấn đề gặp phải:**
- Đôi khi phải bổ sung hồ sơ nhiều lần do Web Portal có bugs
- Thời hạn 4 tuần để trả lời offer có thể không đủ

---

#### 2.1.2. Student Admission Officer (Nhân viên tuyển sinh)
**Vai trò:** Tiếp nhận và xử lý hồ sơ, làm cầu nối giữa ứng viên và Academic Committee

**Hoạt động chính:**
- Kiểm tra tính đầy đủ của hồ sơ (name, address, phone, email)
- Gửi yêu cầu bổ sung nếu hồ sơ thiếu
- Chuyển hồ sơ đầy đủ cho Academic Committee
- Nhận kết quả từ Academic Committee
- Chuẩn bị và gửi Letter of Offer hoặc Rejection Letter
- Chờ nhận signed offer từ ứng viên (trong 4 tuần)

**Vấn đề gặp phải:**
- Web Portal có bugs, đôi khi cho phép hồ sơ không đầy đủ được submit
- Phải đi lại nhiều lần với ứng viên để bổ sung hồ sơ
- Academic Committee phản hồi chậm
- Internal system đôi khi mất messages

**Quan điểm:**
- Mary Adams: "Academic committee is often too slow to reply. I wonder if these academics are just too overloaded with work..."
- Louise Smith: "Web portal has many bugs... a nightmare to rectify!"

---

#### 2.1.3. Academic Committee (Hội đồng học thuật)
**Vai trò:** Đánh giá chất lượng học thuật của ứng viên

**Hoạt động chính:**
1. Nhận hồ sơ từ Admission Officer
2. Trích xuất điểm từ bằng cấp trước đó
3. Chuyển đổi sang điểm chuẩn (dựa vào conversion table)
4. Kiểm tra điều kiện: điểm ≥ 70%
   - Nếu < 70% → Reject ngay
5. Kiểm tra đạo văn essay bằng plagiarism detection software
   - Nếu phát hiện đạo văn → Reject
6. Đọc và chấm điểm essay
7. Đọc 2 thư giới thiệu
8. Đánh giá tổng thể dựa trên: điểm, chất lượng essay, thư giới thiệu
9. Quyết định Accept hoặc Reject
10. Lưu trữ kết quả đánh giá vào database
11. Gửi thông báo cho Admission Officer

**Vấn đề gặp phải:**
- Internal system "a piece of junk, sometimes messages get lost"
- Phải gửi lại messages nếu phát hiện bị mất

**Quan điểm:**
- Peter Capello: "There's a lot you can learn from a reference letter. Often there are subtle messages..."

---

### 2.2. Các hệ thống liên quan

1. **Web Portal**
   - Chức năng: Nhận đơn xin nhập học từ ứng viên
   - Vấn đề: Có bugs, đôi khi cho phép hồ sơ không đầy đủ được submit

2. **Internal Student Admission System**
   - Chức năng: Giao tiếp giữa Admission Office và Academic Committee
   - Vấn đề: Đôi khi mất messages

3. **Plagiarism Detection Software**
   - Chức năng: Kiểm tra đạo văn trong essay
   - Hoạt động: Tự động

4. **Database**
   - Chức năng: Lưu trữ kết quả đánh giá
   - Hoạt động: Tự động

---

## 3. MÔ TẢ QUY TRÌNH BPMN

### 3.1. Cấu trúc tổng quan

Quy trình được mô hình hóa bằng **3 POOLS**:

1. **POOL 1: Applicant** - Ứng viên
2. **POOL 2: Student Admission Office** - Văn phòng tuyển sinh
3. **POOL 3: Academic Committee** - Hội đồng học thuật

Các Pools giao tiếp với nhau thông qua **Message Flows** (đường nét đứt).

---

### 3.2. Chi tiết từng Pool

#### 3.2.1. POOL 1: APPLICANT

**Start Event:** Ứng viên có nhu cầu nộp đơn

**Luồng chính:**

1. **Prepare application documents** (Manual Task)
   - Chuẩn bị: Academic transcripts, Essay, 2 Reference letters

2. **Submit application via Web Portal** (User Task)
   - Message Flow → Student Admission Office

3. **Receive response** (Receive Task)

4. **Exclusive Gateway:** Loại phản hồi nhận được?

   **Nhánh 1: Letter of Offer**
   - Sign letter of offer (Manual Task)
   - Return signed offer via post (Send Task) - trong 4 tuần
   - End Event: Successfully enrolled

   **Nhánh 2: Rejection Letter**
   - End Event: Application rejected

   **Nhánh 3: Request for Clarification**
   - Provide required documentation (Manual Task)
   - Submit updated application via Web Portal (User Task)
   - Loop back về bước nhận phản hồi

**Data Objects:**
- Application Form
- Academic Transcripts
- Essay
- Reference Letters (x2)
- Letter of Offer
- Signed Offer

---

#### 3.2.2. POOL 2: STUDENT ADMISSION OFFICE

**Start Event:** Nhận đơn từ Web Portal (Message Event)

**Luồng chính:**

1. **Check completeness of application** (User Task)
   - Kiểm tra: name, address, phone number, email address

2. **Exclusive Gateway:** Hồ sơ đầy đủ?

   **Nhánh NO (Incomplete):**
   - Send request for clarification (Send Task - Email)
   - Message Flow → Applicant
   - Wait for updated application (Receive Task)
   - Loop back về bước kiểm tra

   **Nhánh YES (Complete):**
   - Forward application to Academic Committee (Send Task)
   - Message Flow → Academic Committee

3. **Receive response from Academic Committee** (Receive Task)
   - Message Flow ← Academic Committee

4. **Exclusive Gateway:** Loại phản hồi?

   **Nhánh Acceptance:**
   - Prepare letter of offer (User Task)
   - Send letter of offer via post (Send Task)
   - Message Flow → Applicant
   - Wait for signed offer (Receive Task)
     - **Timer Boundary Event:** 4 weeks timeout
   - End Event: Process complete

   **Nhánh Rejection:**
   - Formulate rejection letter (User Task)
   - Send rejection letter via post (Send Task)
   - Message Flow → Applicant
   - End Event: Process complete

**Data Objects:**
- Application Form
- Letter of Offer
- Rejection Letter
- Signed Offer

---

#### 3.2.3. POOL 3: ACADEMIC COMMITTEE

**Start Event:** Nhận hồ sơ từ Admission Officer (Message Event)

**Luồng chính:**

1. **Extract grade from previous degree** (User Task)

2. **Convert to standard score** (Business Rule Task)
   - Sử dụng conversion table

3. **Exclusive Gateway:** Điểm ≥ 70%?

   **Nhánh NO:**
   - Send rejection notification (Send Task)
   - Archive assessment results (Service Task)
   - End Event

   **Nhánh YES:**
   - Continue

4. **Perform plagiarism check** (Service Task)
   - Sử dụng plagiarism detection software

5. **Exclusive Gateway:** Essay plagiarism-free?

   **Nhánh NO:**
   - Send rejection notification (Send Task)
   - Archive assessment results (Service Task)
   - End Event

   **Nhánh YES:**
   - Continue

6. **Read and score essay** (User Task)

7. **Read two reference letters** (User Task)

8. **Assess overall qualification** (User Task)
   - Dựa trên: score, essay quality, reference letters

9. **Exclusive Gateway:** Ứng viên đủ điều kiện?

   **Nhánh YES:**
   - Send acceptance notification (Send Task)
   - Archive assessment results (Service Task)
   - End Event

   **Nhánh NO:**
   - Send rejection notification (Send Task)
   - Archive assessment results (Service Task)
   - End Event

**Data Objects:**
- Application Form
- Conversion Table
- Essay
- Reference Letters (x2)
- Assessment Results

---

### 3.3. Các thành phần BPMN sử dụng

#### Events:
- **Start Event:** Bắt đầu quy trình
- **End Event:** Kết thúc quy trình
- **Message Event:** Nhận/gửi thông điệp
- **Timer Event:** Sự kiện thời gian (4 weeks deadline)
- **Boundary Event:** Sự kiện gắn với task (timeout)

#### Tasks:
- **User Task:** Công việc do người dùng thực hiện trong hệ thống
- **Manual Task:** Công việc thủ công ngoài hệ thống
- **Service Task:** Công việc tự động bởi hệ thống
- **Business Rule Task:** Công việc dựa trên quy tắc nghiệp vụ
- **Send Task:** Gửi thông điệp
- **Receive Task:** Nhận thông điệp

#### Gateways:
- **Exclusive Gateway (XOR):** Chỉ một nhánh được chọn

#### Flows:
- **Sequence Flow:** Luồng tuần tự trong cùng Pool
- **Message Flow:** Luồng thông điệp giữa các Pools

#### Data Objects:
- Thể hiện dữ liệu được sử dụng trong quy trình

---

## 4. SƠ ĐỒ BPMN

[Xem file đính kèm: Student_Admission_Process.png]

---

## 5. CÁC VẤN ĐỀ VÀ ĐỀ XUẤT CẢI TIẾN

### 5.1. Các vấn đề phát hiện

#### 5.1.1. Vấn đề về hệ thống

**Vấn đề 1: Web Portal có bugs**
- **Mô tả:** Web Portal đôi khi cho phép hồ sơ không đầy đủ được submit
- **Tác động:** Tăng công việc cho Admission Officer, phải đi lại nhiều lần với ứng viên
- **Mức độ:** Cao

**Vấn đề 2: Internal system mất messages**
- **Mô tả:** Hệ thống giao tiếp nội bộ đôi khi mất messages
- **Tác động:** Phải gửi lại, gây chậm trễ, có thể bỏ sót
- **Mức độ:** Cao

#### 5.1.2. Vấn đề về quy trình

**Vấn đề 3: Academic Committee phản hồi chậm**
- **Mô tả:** Academic Committee thường phản hồi chậm
- **Nguyên nhân:** Quá tải công việc
- **Tác động:** Kéo dài thời gian xử lý hồ sơ
- **Mức độ:** Trung bình

**Vấn đề 4: Thời hạn 4 tuần không đủ**
- **Mô tả:** Ứng viên có 4 tuần để trả lời offer, có thể không đủ
- **Tác động:** Mất ứng viên tiềm năng
- **Mức độ:** Trung bình

**Vấn đề 5: Thiếu tiêu chí đánh giá rõ ràng**
- **Mô tả:** Không có rubric cụ thể cho essay và reference letters
- **Tác động:** Đánh giá mang tính chủ quan, không nhất quán
- **Mức độ:** Cao

---

### 5.2. Đề xuất cải tiến

#### 5.2.1. Cải tiến hệ thống

**Đề xuất 1: Sửa bugs Web Portal**
- **Giải pháp:** 
  - Thêm validation bắt buộc cho các trường thông tin
  - Không cho phép submit nếu thiếu thông tin
- **Lợi ích:** Giảm công việc đi lại, tăng hiệu quả

**Đề xuất 2: Nâng cấp Internal System**
- **Giải pháp:**
  - Thêm message queue để đảm bảo messages không bị mất
  - Thêm notification khi message được gửi/nhận thành công
  - Implement retry mechanism
- **Lợi ích:** Đảm bảo độ tin cậy, giảm thời gian xử lý

#### 5.2.2. Cải tiến quy trình

**Đề xuất 3: Tự động hóa một số bước**
- **Giải pháp:**
  - Tự động kiểm tra completeness bằng system
  - Tự động convert điểm sang standard score
  - Tự động gửi email/letter
- **Lợi ích:** Giảm thời gian xử lý, giảm lỗi

**Đề xuất 4: Xây dựng rubric đánh giá**
- **Giải pháp:**
  - Tạo rubric chi tiết cho essay (structure, content, language...)
  - Tạo rubric cho reference letters (credibility, content...)
  - Training cho Academic Committee
- **Lợi ích:** Đánh giá nhất quán, khách quan hơn

**Đề xuất 5: Điều chỉnh thời hạn**
- **Giải pháp:**
  - Tăng thời hạn từ 4 tuần lên 6 tuần
  - Hoặc cho phép gia hạn trong trường hợp đặc biệt
- **Lợi ích:** Tăng tỷ lệ chấp nhận offer

**Đề xuất 6: Thêm SLA cho Academic Committee**
- **Giải pháp:**
  - Quy định thời gian phản hồi tối đa (ví dụ: 5 ngày làm việc)
  - Monitor và báo cáo định kỳ
- **Lợi ích:** Giảm thời gian chờ đợi

---

## 6. KẾT LUẬN

### 6.1. Tổng kết
Qua việc phân tích nội dung phỏng vấn và vẽ sơ đồ BPMN, nhóm đã:
- Hiểu rõ quy trình tuyển sinh hiện tại của Đại học Newtown
- Xác định được 3 vai trò chính và luồng công việc của từng vai trò
- Phát hiện 5 vấn đề chính trong quy trình
- Đề xuất 6 giải pháp cải tiến

### 6.2. Bài học kinh nghiệm
- BPMN là công cụ hiệu quả để mô hình hóa quy trình nghiệp vụ
- Phỏng vấn nhiều stakeholders giúp có cái nhìn toàn diện
- Việc phát hiện vấn đề từ góc nhìn của từng vai trò rất quan trọng

### 6.3. Hướng phát triển
- Triển khai các đề xuất cải tiến
- Monitor và đánh giá hiệu quả sau khi cải tiến
- Tiếp tục tối ưu hóa quy trình

---

## TÀI LIỆU THAM KHẢO

1. BPMN 2.0 Specification - Object Management Group (OMG)
2. "Giải ngố các ký hiệu BPMN" - Thinhnotes.com
3. Nội dung phỏng vấn từ Mary Adams, Louise Smith, Peter Capello
4. Tài liệu môn học IE203 - Hệ thống Thông tin Quản lý

---

**PHỤ LỤC**

- Phụ lục A: Transcript phỏng vấn đầy đủ
- Phụ lục B: Sơ đồ BPMN chi tiết (file riêng)
- Phụ lục C: Danh sách Data Objects

