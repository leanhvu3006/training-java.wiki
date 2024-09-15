* Nó được sử dụng để đại diện cho một giá trị có thể tồn tại hoặc không (giá trị null). Mục đích chính của Optional là giúp giảm thiểu lỗi NullPointerException.
* Không được sử dụng chung với Serializable, sẽ trả ra lỗi NotSerializableException.
* Một số phương thức điển hình:
  * isPresent: Kiểm tra có giá trị không.
  * isEmpty: Kiểm tra empty
  * orElse: Nếu Optional empty thì sẽ trả ra kết quả trong hàm orElse
  * orElseGet: Tương tự như orElse.
  * orElseThrow: Nếu optional có giá trị null thì throw lỗi bên trong hàm.
  * get: Lấy giá trị của optional.
  * filter:
  * map:
  * flatMap: 
  * stream:
  * or:
* Khác biệt map và flatMap:
  * map(): Sử dụng khi phép biến đổi không trả về Optional. Nếu trả về Optional, kết quả sẽ là một Optional lồng bên trong.
  * flatMap(): Sử dụng khi phép biến đổi trả về một Optional, và nó làm phẳng kết quả để tránh tạo ra Optional lồng nhau.
 
    <img width="691" alt="Screenshot 2024-09-15 at 22 57 08" src="https://github.com/user-attachments/assets/b748b181-b715-4a03-a82f-6fd13516ef7a">
* Khác biệt giữa orElse và orElseGet:
  * orElse(): Giá trị thay thế luôn được tính toán ngay lập tức, bất kể giá trị trong Optional có tồn tại hay không.
  * orElseGet(): Giá trị thay thế chỉ được tính toán khi Optional là rỗng.
