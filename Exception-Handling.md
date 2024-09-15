* Khái niệm: trong java hay xử lý ngoại lệ trong java là một cơ chế mạnh mẽ để xử lý các lỗi runtime để có thể duy trì luồng bình thường của ứng dụng.
* Các kiểu exception:
  * checked: lỗi có thể đoán được, được kiểm tra trong compile time, extends exception, và khi sử dụng trên method sẽ throws
  * unchecked: lỗi không được kiểm tra trong compile time, mà được kiểm tra trong lúc runtime, extends runtime exception, khi sử dụng method sẽ không throws. Ví dụ như : NullPointerException, IllegalArgumentException, ...
  * error: lỗi không đoán trước được, ví dụ như OutOfMemoryError, VirtualMachineError,...
* Các từ khóa xử lý ngoại lệ trong java:
  * try
  * catch
  * finally
  * throw
  * throws
  * finalize: dọn dẹp tài nguyên trước khi garbage collector hoạt động. Ví dụ gán null để làm cho đối tượng không còn được tham chiếu.  
  

  <img width="790" alt="Screenshot 2024-09-15 at 23 14 46" src="https://github.com/user-attachments/assets/3a9a6e24-8176-4a58-bb42-9098d0e35a94">

