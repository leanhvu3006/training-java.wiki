# Request life cycle
  ![image](https://github.com/user-attachments/assets/e94877b9-db7c-438d-9f25-3521fa55d8b5)

# Spring IoC
  <img width="713" alt="Screenshot 2024-09-21 at 17 09 39" src="https://github.com/user-attachments/assets/e43f3a99-ff68-4c25-8a90-24338d48bd16">

* Khái niệm: Spring Container sẽ đọc thông tin từ các file xml, tạo ra các đối tượng và quản lý vòng đời của chúng.
* IoC Container trong Spring có 2 kiểu
  * BeanFactory: Cung cấp các chức năng cơ bản như khởi tạo bean và quản lý vòng đời của chúng.
  * ApplicationContext: Là một giao diện mở rộng của BeanFactory, cung cấp nhiều tính năng bổ sung.
    `MyBean myBean = applicationContext.getBean(MyBean.class);
        return myBean.getName();`
# Dependency injection
* Khái niệm: DI là một dạng thực hiện của IoC, bằng cách tiêm (inject) module vào một module khác cần nó.
  * Thường có 2 loại chính: constructor và setter
* @Autowired: Không khuyến khích dùng so với constructor
  * Immutable Dependencies: có thể bị thay đổi bean trong quá trình handle
  * Minh Bạch: Không thể hiện rõ được phụ thuộc cần thiết, có thể gây khó khăn trong việc theo dõi và bảo trì mã.
  * Khó test: Phải dùng Reflection để inject.
# Bean
* Khái niệm: Chúng là những thành phần cốt lõi được sử dụng để xây dựng ứng dụng, là các đối tượng mà IoC Container quản lý
* Bean Life-Cycle:
  * @PostConstruct: Đây là annotation được sử dụng để đánh dấu phương thức cần được gọi ngay sau khi bean được tạo và tiêm xong phụ thuộc
  * @PreDestroy: Annotation này được dùng để đánh dấu phương thức sẽ được gọi trước khi bean bị hủy hoặc ApplicationContext bị đóng lại
  * InitializingBean: Phương thức afterPropertiesSet() sẽ được gọi sau khi tất cả các phụ thuộc đã được tiêm vào bean
  * DisposableBean: Phương thức destroy() sẽ được gọi để làm sạch tài nguyên trước khi bean bị hủy
    <img width="650" alt="Screenshot 2024-09-21 at 17 42 54" src="https://github.com/user-attachments/assets/f60c86fb-1ad5-4e7e-a127-fa83406bac22">
* Bean Scope trong Spring: 
  * Singleton: Chỉ tạo 1 bean và sử dụng xuyên suốt.
  * Prototype: Mỗi lần được gọi sẽ tạo ra 1 bean mới.
  * Request: Giống Prototype với mỗi lần có http request.
  * Session: Giống Prototype với mỗi lần có http session.
  * Global-Session: Được sử dụng để tạo global sesion bean cho các ứng dụng Portlet.
  <img width="408" alt="Screenshot 2024-09-21 at 17 51 06" src="https://github.com/user-attachments/assets/5b2687d1-c3b6-4d28-af7f-bd8eed1e4e1f">

* Reference link : https://techmaster.vn/posts/37937/tim-hieu-ve-bean-trong-springboot#:~:text=Bean%20l%C3%A0%20g%C3%AC%3F,%C4%91%E1%BB%81u%20%C4%91%C6%B0%E1%BB%A3c%20g%E1%BB%8Di%20l%C3%A0%20Bean.




