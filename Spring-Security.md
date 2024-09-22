# Authentication
* Khái niệm: cung cấp các tính năng bảo mật toàn diện như xác thực (authentication), phân quyền (authorization), bảo vệ chống tấn công (CSRF, XSS, clickjacking), và nhiều tính năng bảo mật khác .
* Filter chain: là một chuỗi các filter.
* Vai trò của Filter Chain:
  * Xác thực: Kiểm tra thông tin đăng nhập của người dùng và xác thực họ.
  * Phân quyền: Kiểm tra xem người dùng có quyền truy cập vào tài nguyên được yêu cầu hay không.
  * Ghi log: Ghi lại thông tin về yêu cầu và phản hồi, giúp theo dõi và phân tích.
  * Bảo mật: Xử lý các vấn đề bảo mật như chống tấn công CSRF, CORS, và các yêu cầu không hợp lệ.
* Một số filter thường được sử dụng trong Spring Security bao gồm
  * UsernamePasswordAuthenticationFilter: Xử lý xác thực thông qua username và password.
  * BasicAuthenticationFilter: Xử lý xác thực dựa trên HTTP Basic Authentication.
  * JwtAuthenticationFilter: Kiểm tra JWT trong header của yêu cầu.
  * ExceptionTranslationFilter: Xử lý các ngoại lệ xảy ra trong quá trình xác thực và phân quyền.
  * SecurityContextPersistenceFilter: Quản lý phiên làm việc của người dùng và bảo vệ SecurityContext.
  <img width="618" alt="Screenshot 2024-09-21 at 14 47 09" src="https://github.com/user-attachments/assets/4418c10f-79ea-4cfc-8bc2-af9206c4bb80">
* SecurityContextHolder
  * Chứa SecurityContext và Authentication 
  * Default là sử dụng với ThreadLocal
  * Muốn all thread use chung 1 security context thì phải config SecurityContextHolder.MODE_INHERITABLETHREADLOCAL,...v..v....
* SecurityContext: có được từ SecurityContextHolder và chứa authentication.
* Authentication: 
  * Cung cấp thông tin đăng nhập(authenticationManager).
  * Đại diện cho người dùng xác thực hiện tại. có đc authentication hiện tại từ SecurityContext.
  * Principal (User Details )
  * Credential: Thường sẽ được clean sau khi user authenticated tránh leak thông tin.
  * Authorization: Quyền(role hoặc scope)
  * Ví dụ
    * SecurityContext context = SecurityContextHolder.getContext();
    * Authentication authentication = context.getAuthentication();
    * String username = authentication.getName();
    * Object principal = authentication.getPrincipal();
    * Collection<? extends GrantedAuthority> authorities = authentication.getAuthorities();
* AuthenticationManager: kiểm tra thông tin đăng nhập của người dùng và trả về kết quả xác thực thành công hoặc thất bại.
* ProviderManager: quản lý nhiều loại AuthenticationProvider, mỗi loại có thể xử lý một kiểu xác thực khác nhau
* AuthenticationProvider: trong Spring Security là một interface chịu trách nhiệm xử lý quá trình xác thực. Mỗi AuthenticationProvider có thể xác thực theo một cách riêng biệt
* DaoAuthenticationProvider: sẽ được sử dụng để xác thực người dùng qua cơ sở dữ liệu.
* UsernamePasswordAuthenticationToken: lớp con của Authentication và đại diện cho quá trình xác thực bằng username và password trong Spring Security.
  <img width="677" alt="Screenshot 2024-09-21 at 14 14 32" src="https://github.com/user-attachments/assets/f212b312-0a22-473f-9267-d245be2c24b4">
* AuthenticationEntryPoint: là một interface được sử dụng để xử lý các yêu cầu truy cập không xác thực. 
* AccessDenied: cố gắng truy cập vào một tài nguyên mà họ không có quyền truy cập.
  <img width="709" alt="Screenshot 2024-09-21 at 14 23 08" src="https://github.com/user-attachments/assets/570b00fd-0cdb-4c9e-9d6f-de9c0b1251b6">
* Reference link: https://backendstory.com/spring-security-exception-handling/
# Jwt
* Khái niệm: được sử dụng để xác thực và trao đổi thông tin an toàn trong các ứng dụng web
* Header: Chứa thông tin về cách mã hóa và loại token
  * `{
    "alg": "HS256",
    "typ": "JWT"
}`
* Payload: Chứa các tuyên bố (claims), là các thông tin về người dùng và các thông tin khác mà bạn muốn truyền tải.
  * `{
    "sub": "1234567890",
    "name": "John Doe",
    "iat": 1516239022
}`
* Signature: Được tạo bằng cách mã hóa header và payload với một khóa bí mật.
  * `HMACSHA256(
  base64UrlEncode(header) + "." +
  base64UrlEncode(payload),
  your-256-bit-secret)`
* Quá trình hoạt động:
  * Xác thực người dùng: Khi người dùng đăng nhập, hệ thống xác thực thông tin đăng nhập và phát hành một JWT.
  * Gửi JWT: JWT sẽ được gửi về client (thường trong HTTP header).
  * Lưu trữ JWT: Client lưu trữ JWT (ví dụ trong Local Storage hoặc Cookie).
  * Sử dụng JWT: Khi client gửi yêu cầu đến server, nó sẽ đính kèm JWT trong header. Server kiểm tra JWT để xác thực người dùng và cấp quyền truy cập.
  * Note: nên lưu trong Cookie hơn Local Storage vì 
    * Cookies có thể được cấu hình với thuộc tính HttpOnly, giúp ngăn không cho JavaScript truy cập vào giá trị của cookie. Điều này bảo vệ JWT khỏi việc bị đánh cắp qua các cuộc tấn công XSS.
    * Cookies có thể được cấu hình với thuộc tính Secure, đảm bảo rằng cookie chỉ được gửi qua kết nối HTTPS. Điều này làm giảm nguy cơ bị đánh cắp token khi dữ liệu được truyền qua mạng.
    * Cookies cũng có thể được cấu hình với thời gian sống (Max-Age hoặc Expires), giúp quản lý thời gian sống của token một cách tự động.
    * Dễ quản lý và xoá khi đăng xuất.
  <img width="808" alt="Screenshot 2024-09-21 at 14 39 39" src="https://github.com/user-attachments/assets/6004c7cf-2969-4519-8843-e09da7c1d299">
* RefreshToken: khi token expire.
* PrivateKey/PublicKey: Dùng private key encrypt, và dùng public key để decrypt
* SecretKey: Dùng chung.

