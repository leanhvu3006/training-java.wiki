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