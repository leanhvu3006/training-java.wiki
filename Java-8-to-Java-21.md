# Java 8: 
  * Lambda Expressions: Giới thiệu cú pháp lambda cho phép viết các biểu thức hàm ngắn gọn hơn.
  * Streams API: Cung cấp cách xử lý tập hợp dữ liệu (collections) theo phong cách hàm.
  * Default Methods: Cho phép các interface định nghĩa default method.
  * Optional: Cung cấp lớp Optional để tránh việc sử dụng null và giảm lỗi NullPointerException.
  * New Date and Time API: Cung cấp lớp java.time để làm việc với ngày và giờ thay thế cho java.util.Date và java.util.Calendar.
  * Type Annotations: Hỗ trợ annotations trên các loại dữ liệu, giúp cải thiện khả năng kiểm tra kiểu tại thời gian biên dịch.
# Java 11:
* Java 11 is the first long-term support (LTS) release after Java 8
* New String Methods: Thêm các phương thức mới như isBlank(), lines(), strip(), stripLeading(), stripTrailing(), và repeat().
* HTTP Client API: Cung cấp API HTTP mới để thay thế HttpURLConnection, hỗ trợ HTTP/2 và WebSocket(HttpClient, HttpRequest,...).
* Loại bỏ các mô-đun Java EE (Java Enterprise Edition) và CORBA (Common Object Request Broker Architecture).
* Local-Variable Syntax for Lambda Parameters: Cung cấp cú pháp var cho tham số lambda.
* ZGC (Garbage Collector): Cung cấp một garbage collector mới với thời gian dừng cực thấp.
# Java 17:
* LTS Release: TS support and licenses.
* Sealed Classes: Cho phép bạn hạn chế các lớp hoặc interface có thể kế thừa hoặc triển khai.
* Pattern Matching for instanceof: Cung cấp cách đơn giản hơn để kiểm tra và ép kiểu đối tượng.
* Records: Cung cấp một cú pháp mới để tạo các lớp dữ liệu không thay đổi.  
`record Person(String name, int age) {}`
* Text Blocks: Cung cấp cú pháp mới để xử lý các chuỗi đa dòng.  
`String textBlock = """
    Line 1
    Line 2
    Line 3
    """;`
* Foreign Function & Memory API (Incubator): Cung cấp API để làm việc với mã ngoài và bộ nhớ ngoài.
# Java 21:
* Virtual Threads (Second Preview): Cung cấp luồng ảo để cải thiện khả năng mở rộng của ứng dụng đồng thời.
* Structured Concurrency (Third Preview): Cải thiện API Structured Concurrency để quản lý các luồng đồng thời một cách hiệu quả hơn.
* String Templates (Preview): Cung cấp cú pháp mới để tạo chuỗi với biến và biểu thức.  
`String message = STR."Hello, \{name}!";`
* Record Patterns (Second Preview): Cung cấp tính năng pattern matching cho các lớp record.
* Foreign Function & Memory API (Second Incubator): Tiếp tục cải thiện API để làm việc với mã ngoài và bộ nhớ ngoài.