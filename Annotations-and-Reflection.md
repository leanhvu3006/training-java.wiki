# Java Reflection 
* Có thể nhận biết được những thứ (Class, field, method, ..) được chú thích bởi một Annotation nào đó. Chỉ nhận biết được các Annotation có @Retention(RetentionPolicy.RUNTIME).
# Annotation: 
* Là siêu dữ liệu được sử dụng để cung cấp thông tin bổ sung cho mã nguồn
* @Override: Dùng để chỉ ra rằng phương thức đang ghi đè phương thức từ lớp cha.
* @Deprecated: Đánh dấu một phương thức hoặc lớp đã lỗi thời và không nên được sử dụng nữa.
* @SuppressWarnings: Yêu cầu compiler bỏ qua một số cảnh báo nhất định trong mã.
* @FunctionalInterface: Dùng để đánh dấu một interface là một functional interface (interface có đúng một phương thức trừu tượng).