* Generic trong Java là một tính năng cho phép bạn định nghĩa các class, interface, và method với các kiểu tham số (type parameters) thay vì các kiểu dữ liệu cụ thể.
* Generic giúp tăng tính linh hoạt và khả năng tái sử dụng mã bằng cách cho phép bạn làm việc với bất kỳ kiểu dữ liệu nào, đồng thời cung cấp kiểm tra kiểu (type safety) tại thời điểm biên dịch.
* Được khái báo trong dấu "<>"
  * T: Type (kiểu dữ liệu bất kỳ)
  * E: Element (thường dùng trong các cấu trúc dữ liệu như danh sách)
  * K, V: Key và Value (thường dùng trong các lớp ánh xạ như Map)
1. Generic Class: `public class Box<T>`
2. Generic Method: `public static <T> void printArray(T[] array)`
3. Generic Interface: `public interface Container<T>`
4. Bounded Type Parameters (Tham số kiểu giới hạn): `public class Box<T extends Number>`
5. Wildcard (Ký tự đại diện): `public static void printNumbers(List<? super Number> list)`
6. Generic Object: `Box<Integer> intBox`
* Note: Chỉ áp dụng cho đối tượng, không áp dụng cho biến primitive. Không thể compile. 
  * Ví dụ: `List<int> list = new ArrayList<>();`