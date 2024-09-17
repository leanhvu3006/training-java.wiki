* Định nghĩa: RESTful API là một tiêu chuẩn dùng trong việc thiết kế API cho các ứng dụng web (thiết kế Web services) để tiện cho việc quản lý các resource.
  * GET: Tiêu chuẩn thường dùng để lấy dữ liệu.
  * POST: Tiêu chuẩn thường dùng để tạo ra dữ liệu mới.
  * PUT: Tiêu chuẩn thường dùng để update dữ liệu(update tất cả các trường).
  * DELETE: Tiêu chuẩn thường dùng để xoá dữ liệu.
  * PATCH: Khá giống như PUT(chỉ update những trường muốn cập nhật).
* Header: trong các giao tiếp HTTP là các cặp key-value chứa thông tin giao tiếp giữa client và server
* Request body: được truyền từ client xuống bằng json.
* Request parameter: được truyền từ client xuống bằng cặp key-value(https://example.com?name=vule&age=29).
* Path Variable: Nó là 1 phần của URL để truyền giá trị (https://example.com/api/users/123).
* MultipartFile: Dùng để đọc dữ liệu file(@RequestParam("file") MultipartFile file).