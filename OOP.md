# Từ khoá this : 
* Đóng vai trò như constructor của lớp hiện tại.
# Từ khoá supper : 
* Đóng vai trò như constructor của lớp cha.
# Từ khoá final : 
* Khái niệm : Được sử dụng để hạn chế người dùng.
* Biến final : đánh dấu là 1 hằng số (không thể thay đổi).
* Method final : không thể override method này. 
* Class final : không thể extends class này.
# Từ khoá static 
* Khái niệm : 
1. Khi nào nên sử dụng biến static:
  * Khi cần một giá trị hoặc thuộc tính chung cho tất cả các đối tượng của một lớp.
  * Khi cần tạo ra các phương thức tiện ích (utility methods) không cần tạo đối tượng.
  * Khi sử dụng các hằng số không thay đổi trong suốt chương trình.
2. Khi nào nên tránh sử dụng biến static:
  * Khi cần quản lý dữ liệu cụ thể cho từng đối tượng riêng lẻ.
  * Khi cần tính linh hoạt, đa hình và tính kế thừa cao.