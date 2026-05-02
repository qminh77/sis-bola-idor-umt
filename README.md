# Broken Object Level Authorization (BOLA/IDOR)  
**Student Information System – sis.umt.edu.vn**

**Lỗ hổng nghiêm trọng cho phép sinh viên A đọc toàn bộ dữ liệu cá nhân, học tập và tài chính của sinh viên B chỉ bằng một token sinh viên hợp lệ.**

---

## Thông tin báo cáo
- **Tên lỗ hổng**: Broken Object Level Authorization (BOLA) / Insecure Direct Object Reference (IDOR)
- **Hệ thống**: Student Information System (SIS) – https://sis.umt.edu.vn  
- **API chính**: https://apisis.umt.edu.vn/api/v1.0/
- **Phương pháp phát hiện**: Black-box / Gray-box, authenticated (read-only)
- **Reporter**: Nguyễn Quốc Minh  
- **Student ID**: 2403700068  
- **Email**: 2403700068@st.umt.edu.vn  
- **Ngày báo cáo**: 02/05/2026  
- **Severity**: **Critical** (CVSS v4.0: 9.1)

## Tóm tắt lỗ hổng
Một sinh viên bình thường (Student A) có thể đọc dữ liệu của bất kỳ sinh viên nào khác (Student B) chỉ bằng cách thay đổi các tham số `ses_studentid`, `studentId` hoặc các object identifier trong request.

- **Authentication**: Có (token hợp lệ)
- **Object-level Authorization**: Không tồn tại trên nhiều endpoint read-only
- **Phạm vi ảnh hưởng**: Hàng chục endpoint, bao gồm thông tin cá nhân (PII), điểm số, học phí, degree plan, lịch học...

**Chỉ cần 1 token sinh viên hợp lệ là có thể khai thác.**

## Danh sách endpoint bị ảnh hưởng (một phần)

| Endpoint | Loại dữ liệu | Mức độ nhạy cảm | Trạng thái |
|----------|--------------|------------------|------------|
| `/students/{studentBId}` | Hồ sơ cá nhân (PII) | Critical | 200 OK |
| `/sessions/?ses_studentid=` | Lịch học, môn học | High | 200 OK |
| `/testscores/student/{studentBId}` | Điểm số, điểm thành phần | Critical | 200 OK |
| `/degreeplanners?ses_studentid=` | Degree planner, chương trình học | High | 200 OK |
| `/financial/statstudentreceivables?ses_studentid=` | Học phí, công nợ, hỗ trợ tài chính | Critical | 200 OK |
| `/orders/?ses_studentid=` | Đơn hàng, hóa đơn | High | 200 OK |
| `/shoppingsessions/?ses_studentid=` | Thông tin thanh toán | High | 200 OK |

**Tổng cộng**: Hơn 98 sinh viên khác có thể bị lộ dữ liệu từ một tài khoản sinh viên bình thường (đã xác nhận qua nhiều kỳ học).

## Tác động (Impact)
- **PII**: Họ tên, email, số điện thoại, ngày sinh, CCCD, địa chỉ, thông tin phụ huynh.
- **Học tập**: Điểm số, lịch học, degree plan, chương trình đào tạo.
- **Tài chính**: Công nợ học phí, hỗ trợ tài chính, lịch sử thanh toán.
- **Rủi ro thực tế**: Phishing, tống tiền, bán dữ liệu cá nhân, vi phạm quyền riêng tư, ảnh hưởng danh tiếng trường.

## Cách tái hiện (Reproduction)
1. Sử dụng token sinh viên hợp lệ (Student A).
2. Lấy danh sách `ses_studentid` của các sinh viên khác qua endpoint `/classes/student/classdates`.
3. Thay `ses_studentid` hoặc `studentId` bằng ID của sinh viên khác → nhận được dữ liệu đầy đủ.

**Mã tái hiện (pseudocode)** và code mẫu JavaScript/Node.js đã được cung cấp trong thư mục `docs/`.

## Khuyến nghị khắc phục (Remediation)
1. **Server-side ownership check**: Luôn so sánh `requestedStudentId` với `jwt.studentId` của người dùng hiện tại.
2. **Không chấp nhận studentId từ client** trên endpoint sinh viên (resolve từ token).
3. **Ẩn StudentSections** của sinh viên khác trong response `/classes/student/classdates` (chỉ trả về aggregate count nếu cần).
4. **Role-based access**: Advisor chỉ xem được advisee của mình, faculty chỉ xem lớp mình dạy.
5. **Logging & alerting**: Ghi log và cảnh báo khi một token truy cập nhiều studentId khác nhau.
6. **Regression test**: Thêm test case Student A không được đọc dữ liệu Student B.

## Tham khảo
- OWASP API Security Top 10 2023 – API1:2023 Broken Object Level Authorization
- OWASP API Security Top 10 2019 – API1:2019 Broken Object Level Authorization
- CWE-639: Authorization Bypass Through User-Controlled Key
- CWE-862: Missing Authorization

---

## Cấu trúc repository
- `docs/` – Tài liệu chi tiết (đã redact toàn bộ PII)
- `README.md` – Trang giới thiệu (file này)
- `LICENSE` – MIT License

**Mục tiêu**: Làm portfolio nghiên cứu bảo mật, minh chứng khả năng tìm và báo cáo lỗ hổng nghiêm trọng trong hệ thống giáo dục.

---

**Lưu ý**:  
Phiên bản public này đã **redact hoàn toàn** dữ liệu cá nhân (PII).  
Phiên bản đầy đủ (có raw evidence) chỉ được lưu ở repo private.

---

**Tác giả**: Nguyễn Quốc Minh (2403700068)  
**Ngày cập nhật**: 02/05/2026