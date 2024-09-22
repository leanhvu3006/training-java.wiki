* Khái niệm: JVM (viết tắt của Java Virtual Machine) là máy ảo có thể giúp máy tính chạy các chương trình Java.
* JVM là có sẵn cho nhiều nền tảng (Windows, Linux...). Mỗi hệ điều hành sẽ có JVM khác nhau.
* Java là độc lập nền tảng.
* Các nhiệm vụ chính của JVM
  * Biên dịch: Mã nguồn Java được biên dịch thành mã byte code bằng trình biên dịch Java (javac).
  * Tải lên lưu trữ: Mã bytecode được tải lên lưu trữ và chờ để thực thi.
  * Kiểm tra bytecode: Trước khi thực thi, JVM kiểm tra mã bytecode để đảm bảo tính toàn vẹn và an toàn của chương trình. Nếu có lỗi trong mã bytecode, JVM sẽ báo lỗi và chương trình sẽ không thực thi.
  * Thực thi: Mã bytecode được thực thi bởi JVM. JVM đọc từng bytecode trong chương trình Java và thực hiện các hành động tương ứng với bytecode đó. Nếu có lỗi xảy ra trong quá trình thực thi, JVM sẽ thông báo lỗi và dừng thực thi chương trình.
  * Quản lý bộ nhớ: JVM quản lý bộ nhớ được sử dụng bởi chương trình Java. JVM sẽ tự động quản lý bộ nhớ và giải phóng bộ nhớ không sử dụng được.
  * Thu gom rác: JVM sử dụng một tiến trình thu gom rác để giải phóng bộ nhớ đã không sử dụng được.
  * Kết thúc chương trình: Khi chương trình kết thúc, JVM giải phóng tất cả bộ nhớ và tài nguyên được sử dụng bởi chương trình.
* Các thành phần Kiến trúc bên trong của JVM
  * Class Loader: Lớp Class Loader là thành phần đầu tiên của JVM. Nó có trách nhiệm tải các file .class vào bộ nhớ JVM để chúng có thể được thực thi. Class Loader được phân chia thành ba loại: Bootstrap Classloader, Extension Class Loader và System Class Loader.
  * Runtime Data Area: Runtime Data Area là không gian bộ nhớ sử dụng bởi JVM để thực thi các chương trình Java. Nó được chia thành 5 khu vực:
  * Method Area: Khu vực này lưu trữ các mã bytecode và các thông tin cần thiết cho các method trong chương trình Java.
  * Heap: Heap là nơi lưu trữ các đối tượng Java được tạo ra bởi chương trình Java. Khu vực này cũng được sử dụng để quản lý bộ nhớ động trong Java.
  * Java Stack: Java Stack lưu trữ các biến cục bộ và các giá trị ngăn xếp được sử dụng trong các method của chương trình Java.
  * Native Method Stack: Native Method Stack là nơi lưu trữ các thông tin liên quan đến các method được thực thi bên ngoài JVM.
  * PC Registers: PC Registers chứa các thông tin về trạng thái thực thi của thread.
  * Execution Engine: Execution Engine là thành phần thực thi mã bytecode. Nó có trách nhiệm biên dịch các mã bytecode thành mã máy để thực thi chương trình Java.
  * Native Method Interface: Native Method Interface cung cấp một cách để kết nối chương trình Java với các thư viện và ứng dụng bên ngoài được viết bằng các ngôn ngữ khác như C, C++.
  * Java Native Interface: Java Native Interface cung cấp một cách để kết nối chương trình Java với các ứng dụng và thư viện bên ngoài.
  * Security Manager: Security Manager là thành phần quản lý an ninh của JVM. Nó đảm bảo rằng các chương trình Java không được thực thi các hành động đe dọa an ninh hệ thống.
    <img width="570" alt="Screenshot 2024-09-22 at 17 32 32" src="https://github.com/user-attachments/assets/f24d2d73-d9ba-433a-8d74-b567a0219b37">
  * GC sử dụng một số thuật toán để quản lý bộ nhớ. Các thuật toán này bao gồm:
    * Mark and Sweep: Thuật toán này quét toàn bộ bộ nhớ và đánh dấu các đối tượng được sử dụng. Sau đó, nó thu hồi bộ nhớ của các đối tượng không được đánh dấu.
    * Copying: Thuật toán này tách bộ nhớ thành hai phần. Một phần được sử dụng để lưu trữ các đối tượng đang được sử dụng. Còn lại được sử dụng để lưu trữ các đối tượng không còn sử dụng. Sau đó, sao chép các đối tượng đang sử dụng sang một phần của bộ nhớ . Chúng sẽ được giải phóng phần bộ nhớ còn lại.
    * Generational: Thuật toán này sử dụng việc phân loại các đối tượng theo tuổi để quản lý bộ nhớ. Các đối tượng mới được tạo ra được lưu trữ trong một vùng bộ nhớ được gọi là “eden space”.
Sau đó, các đối tượng được chuyển sang vùng bộ nhớ “survivor space” khi sống sót qua một lần quét. Các đối tượng có tuổi cao hơn được chuyển sang vùng bộ nhớ “old generation”. Khi bộ nhớ “eden space” hoặc “survivor space” đầy, GC sẽ chuyển các đối tượng sang vùng bộ nhớ khác.
* Refer: https://lanit.com.vn/jvm-la-gi-cach-hoat-dong-cua-java-virtual-machine-jvm.html
  
