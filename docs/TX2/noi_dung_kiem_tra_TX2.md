# Bài kiểm tra thường xuyên 2 – Kiểm thử phần mềm (IT6084) – 2026

## Câu 1.1. Kiểm thử API và dịch vụ web (0,5 điểm)

a) Trình bày mục đích và vai trò của kiểm thử API trong quá trình phát triển phần mềm.

b) Phân biệt kiểm thử API với kiểm thử giao diện người dùng (UI Testing). Nêu ít nhất 3 loại kiểm tra thường được thực hiện khi kiểm thử API.

c) Giải thích ý nghĩa của các phương thức HTTP GET, POST, PUT/PATCH và DELETE. Nêu một tình huống sử dụng tương ứng với từng phương thức.

## Câu 2. Mini Project – Kiểm thử API, kiểm thử tự động và kiểm thử hiệu năng, bảo mật cơ bản (7,0 điểm). CĐR: L2

### 2.2. Nội dung thực hiện

#### Nội dung 1. Phân tích hệ thống và xác định phạm vi kiểm thử (0,5 điểm)

Nhóm thực hiện:

- Giới thiệu ngắn gọn hệ thống và các chức năng chính.
- Xác định tối thiểu 3 chức năng nghiệp vụ có thể kiểm thử thông qua API.
- Xác định các API/Endpoint tương ứng với những chức năng được lựa chọn.
- Mô tả phương pháp xác thực, dữ liệu đầu vào và kết quả đầu ra mong đợi của các API.

Sản phẩm cần có:

- Bảng mô tả các chức năng và API được lựa chọn.
- Sơ đồ hoặc tài liệu mô tả luồng tương tác giữa các thành phần liên quan (nếu có).

#### Nội dung 2. Thiết kế và thực hiện kiểm thử API (1,5 điểm)

Nhóm cần xây dựng và thực hiện các kịch bản kiểm thử cho những API đã lựa chọn.

**Yêu cầu tối thiểu:**

- Có ít nhất 3 API/Endpoint được kiểm thử.
- Thiết kế tối thiểu 12 test case cho kiểm thử API.
- Các test case phải bao gồm cả trường hợp hợp lệ (Positive Testing) và không hợp lệ (Negative Testing).
- Kiểm tra các nội dung phù hợp với API được lựa chọn, bao gồm:
  - HTTP Method và Endpoint.
  - Request Parameters, Request Body và Headers.
  - Mã trạng thái HTTP (HTTP Status Code).
  - Cấu trúc và nội dung Response.
  - Kiểm tra dữ liệu trả về và các ràng buộc nghiệp vụ.
  - Kiểm tra xác thực và phân quyền nếu API có hỗ trợ.

Có thể sử dụng Postman, Newman, REST Assured, pytest, hoặc công cụ phù hợp với công nghệ của nhóm.

**Sản phẩm cần có:**

- Danh sách API/Endpoint.
- Bộ test case kiểm thử API.
- Bộ sưu tập kiểm thử (Collection) hoặc mã nguồn kiểm thử.
- Kết quả thực thi và minh chứng tương ứng.
