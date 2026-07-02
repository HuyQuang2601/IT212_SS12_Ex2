Prompt 1:Tiếp tục sử dụng toàn bộ kết quả phân tích nghiệp vụ của Bài 01.

Bạn vẫn đóng vai Senior Business Analyst có hơn 10 năm kinh nghiệm trong lĩnh vực FinTech và Ngân hàng số, đồng thời là chuyên gia viết tài liệu Software Requirements Specification (SRS) theo chuẩn IEEE 830/IEEE 29148.

Nhiệm vụ của bạn là xây dựng tài liệu SRS hoàn chỉnh cho hệ thống mở tài khoản trực tuyến eKYC của ABC Bank.

Yêu cầu:

Viết tài liệu bằng Markdown, trình bày chuyên nghiệp với đầy đủ tiêu đề, bảng biểu và đánh số mục.

Tài liệu phải bao gồm đầy đủ các phần sau:

# 1. Introduction

- Purpose
- Scope
- Definitions
- Acronyms
- References
- Document Overview

# 2. Overall Description

- Product Perspective
- Product Functions
- User Classes and Characteristics
- Operating Environment
- Design and Implementation Constraints
- User Documentation
- Assumptions and Dependencies

# 3. Specific Functional Requirements

Mô tả chi tiết từng module:

- Đăng ký tài khoản
- Nhập thông tin cá nhân
- Upload CCCD
- OCR đọc thông tin CCCD
- Liveness Check
- Đối chiếu khuôn mặt
- Kiểm tra dữ liệu
- Cấp số tài khoản
- Kích hoạt tài khoản
- Thông báo kết quả

Đối với mỗi chức năng cần mô tả:

- Requirement ID
- Description
- Actor
- Preconditions
- Main Flow
- Alternative Flow
- Post Conditions
- Acceptance Criteria

# 4. Non-Functional Requirements

Phân tích đầy đủ các nhóm:

- Security
- Performance
- Availability
- Reliability
- Scalability
- Maintainability
- Audit Logging
- Compliance
- Backup & Recovery
- Usability

Mỗi yêu cầu cần có:

- Requirement ID
- Description
- Priority
- Acceptance Criteria

Kết quả phải có định dạng giống một tài liệu SRS chính thức có thể bàn giao cho đội Development và QA.

Prompt 2:
Tiếp tục dựa trên tài liệu SRS vừa tạo.

Hãy bổ sung phần Visual Diagram cho tài liệu.

Sinh mã Mermaid cho các sơ đồ sau:

## 1. Use Case Diagram

Bao gồm các Actor:

- Customer
- eKYC System
- OCR Service
- Face Recognition Service

Các Use Case tối thiểu:

- Đăng ký tài khoản
- Nhập thông tin cá nhân
- Upload CCCD
- OCR thông tin
- Thực hiện Liveness Check
- Đối chiếu khuôn mặt
- Kiểm tra dữ liệu
- Cấp số tài khoản
- Kích hoạt tài khoản
- Thông báo kết quả

## 2. Activity Diagram

Mô tả toàn bộ quy trình:

Khách hàng tải app
→ Đăng ký
→ Upload CCCD
→ OCR
→ Liveness Check
→ Đối chiếu dữ liệu
→ Kiểm tra hợp lệ

Nếu hợp lệ:
→ Cấp tài khoản
→ Kích hoạt

Nếu không hợp lệ:
→ Thông báo lỗi
→ Cho phép thực hiện lại.

## 3. Sequence Diagram

Mô tả tương tác giữa:

- Customer
- Mobile App
- eKYC System
- OCR Service
- Face Recognition Service
- Core Banking System

Toàn bộ sơ đồ phải sử dụng cú pháp Mermaid chuẩn, có thể render trực tiếp trên Mermaid Live Editor hoặc draw.io.

Cuối cùng, đề xuất vị trí chèn từng sơ đồ vào tài liệu SRS để tài liệu hoàn chỉnh và chuyên nghiệp.