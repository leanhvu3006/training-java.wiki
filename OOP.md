# Biến trong java:
* Biến nguyên thuỷ: int, float,...
* Biến đối tượng: Integer, Float,...
# Từ khoá this
* Đóng vai trò như constructor của lớp hiện tại.
# Từ khoá supper 
* Đóng vai trò như constructor của lớp cha.
# Từ khoá final 
* Khái niệm : Được sử dụng để hạn chế người dùng.
* Biến final : đánh dấu là 1 hằng số (không thể thay đổi).
* Method final : không thể override method này. 
* Class final : không thể extends class này.
# Từ khoá static 
* Khái niệm : Nó là 1 biến chung của class, nó thay đổi thì các đối tượng trong class cũng sẽ bị thay đổi theo.
1. Khi nào nên sử dụng biến static:
  * Khi cần một giá trị hoặc thuộc tính chung cho tất cả các đối tượng của một lớp.
  * Khi cần tạo ra các phương thức tiện ích (utility methods) không cần tạo đối tượng.
  * Khi sử dụng các hằng số không thay đổi trong suốt chương trình.
2. Khi nào nên tránh sử dụng biến static:
  * Khi cần quản lý dữ liệu cụ thể cho từng đối tượng riêng lẻ.
  * Khi cần tính linh hoạt, đa hình và tính kế thừa cao.
3. Cách sử dụng: Class.staticVariable.
4. Note: 
* Method không static có thể gọi được static, nhưng method có static chỉ có thể gọi static.
* Từ khóa this và super không thể được sử dụng trong ngữ cảnh static trong Java.
# Access Modifier trong java:
<img width="780" alt="Screenshot 2024-09-15 at 15 04 54" src="https://github.com/user-attachments/assets/2e21f49d-772c-430f-921e-2fdd3b968241">

# Interface trong java:
* Là một bản thiết kế của một lớp. Nó chỉ có các phương thức trừu tượng.
* Note: 
  * Không có constructor.
  * Biến trong interface luôn là public static final variable(constant).
  * Sử dụng được public, default, private, static method.
  * Không khai báo access modifier thì interface mặc định là **public** còn class bình thường là **default**.
  * Một interface có thể extends nhiều interface.
  * Functional interface là interface **chỉ có duy nhất một abstract method**(Function, Predicate, Consumer, Supplier).
# Abstract trong java: 
* Một lớp được khai báo với từ khóa abstract.
* Có thể có abstract method hoặc không.
* Abstract method thì có tính chất như abstract method trong interface.
* Abstract method được override lại với lớp con extends nó.
# Khác biệt so sánh ==, equals, hasCode:
* == so sánh địa chỉ bộ nhớ.
* equals so sánh giá trị.
* hasCode là một phương thức được định nghĩa trong lớp Object và được sử dụng để trả về một giá trị băm (hash code) của đối tượng.
* Note: 
  * hasCode giống nhau, chưa chắc giá trị(equals) đã giống nhau. Nhưng giá trị(equals) giống nhau thì hasCode chắc chắn sẽ giống nhau.
# Đệ quy:
* Là quá trình trong đó một phương thức gọi lại chính nó một cách liên tiếp.
* Ví dụ: 
`void getName() {  
    // code
    getName();
} `
# Wrapper:
* Định nghĩa: là cơ chế để chuyển đổi kiểu dữ liệu nguyên thủy thành kiểu đối tượng và từ đối tượng thành kiểu dữ liệu nguyên thủy.
* Autoboxing: kiểu nguyên thuỷ -> kiểu đối tượng. 
`int primitiveInt = 10;
        Integer boxedInt = primitiveInt; // Auto-boxing`
* Unboxing: kiểu đối tượng -> kiểu nguyên thuỷ.
`Integer anotherBoxedInt = new Integer(20);
        int unboxedInt = anotherBoxedInt.intValue(); // Unboxing`
# Instanceof: 
* Định nghĩa: được sử dụng để kiểm tra một đối tượng có phải là thể hiển của một kiểu dữ liệu cụ thể không (lớp, lớp con, interface).
# Java Regex hoặc Regular Expression (biểu thức chính quy):
* Định nghĩa: là một API để định nghĩa một mẫu để tìm kiếm hoặc thao tác với chuỗi.
* Ví dụ: 
<img width="640" alt="Screenshot 2024-09-15 at 16 04 35" src="https://github.com/user-attachments/assets/39e1de8c-d10e-48cb-b8b5-dda7f29ce58d">  

# Inner class: 
* Định nghĩa: là một lớp được định nghĩa bên trong một lớp khác.
# Enum: 
* Định nghĩa: là một kiểu dữ liệu đặc biệt dùng để định nghĩa tập hợp các hằng số (constant) cố định.
* Tất cả hằng số của enum là public, static, and final.
* Constructor enum luôn là private
