# Java I/O hay Input/Output trong java
* Khái niệm: được sử dụng để xử lý đầu vào và đầu ra trong java.
  <img width="781" alt="Screenshot 2024-09-22 at 14 39 20" src="https://github.com/user-attachments/assets/dc671dae-1a76-4ca7-b3d3-bc3e8182aed9">
* Khác biệt InputStream và BufferedInputStream: 
  * InputStream: Đọc ghi dữ liệu vào ổ đĩa liên tục.
  * BufferedInputStream: Đọc ghi vào ổ đệm, sau khi xong mới ghi vào ổ đĩa(nhanh, hiệu quả hơn)
* Khác biệt BufferedInputStream và BufferedReader:
  * BufferedInputStream: đọc theo byte, thích hợp cho dữ liệu **không** phải văn bản(như hình ảnh, âm thanh, hoặc bất kỳ loại dữ liệu nào khác dưới dạng byte)
  * BufferedReader: Đọc theo line, thích hợp cho văn bản.
* Serialization: Tuần tự hoá trong java hay serialization trong java là một cơ chế để ghi trạng thái của một đối tượng vào một byte stream.
* Đọc ghi file phải có Serialization, nếu không có thì khi ghi ra và đọc lại sẽ k đúng.
* Note: Nếu muốn field nào đó k serialization thì sử dụng từ khoá transient.
