## **1\. Đáp án lựa chọn**

**Phương án B là phương án phản hồi tối ưu nhất.**

## **2\. Giải thích lý do lựa chọn Phương án B**

**Phương án B thể hiện xuất sắc kỹ thuật Iterative Prompting (Prompt lặp có tính xây dựng) nhờ cung cấp đầy đủ các thông số kỹ thuật, định hướng giải thuật và ràng buộc rõ ràng cho AI:**

* **Chỉ ra nguyên nhân định lượng cụ thể: Thay vì chỉ chê "chậm", prompt chỉ rõ thuật toán cũ có độ phức tạp thời gian là $O(2^N)$ và đưa ra bằng chứng thực nghiệm ($n \= 50$ gây treo hệ thống). Điều này giúp AI xác định chính xác vấn đề nằm ở sự bùng nổ tổ hợp của cây đệ quy.**  
* **Định hướng giải thuật rõ ràng: Khóa tư duy của AI vào một giải pháp cụ thể: Quy hoạch động (Dynamic Programming) với hai trường hợp cụ thể là Tabulation (Bottom-up) hoặc Memoization (Top-down). Việc này ngăn AI thử sai bằng các phương pháp không hiệu quả khác.**  
* **Đặt ra ràng buộc hiệu năng (Constraints): Áp đặt mục tiêu toán học cụ thể là đưa độ phức tạp thời gian về $O(N)$ và không gian về $O(1)$ hoặc $O(N)$.**  
* **Bảo toàn kiến trúc phần mềm: Ràng buộc *"Giữ nguyên kiểu trả về long"* đảm bảo hàm mới sau khi sinh ra có khả năng tương thích ngược hoàn hảo với các module đang gọi nó trong dự án, tránh phát sinh lỗi kiểu dữ liệu (kiểu dữ liệu int sẽ bị tràn số khi $n \= 50$).**

  ## **3\. Phân tích nhược điểm của hai phương án còn lại**

  ### **Phương án A: *"Code chạy chậm quá, viết lại bằng thuật toán khác tối ưu hơn giúp tôi."***

* **Quá mơ hồ (Vague): Prompt này thiếu trầm trọng thông tin kỹ thuật. AI sẽ không hiểu "chậm" là do cấu hình máy, do dữ liệu lớn hay do thuật toán.**  
* **Mất kiểm soát đầu ra: Từ "tối ưu hơn" mang tính định tính. AI có thể sẽ tiếp tục đề xuất một giải pháp nửa vời (ví dụ: đệ quy có đuôi \- Tail Recursion nhưng Java không hỗ trợ tối ưu hóa khử đệ quy này một cách tự động) hoặc chuyển hẳn sang một ngôn ngữ/thư viện khác không đúng ý bạn. Bạn sẽ phải mất thêm nhiều lượt chat để sửa sai.**

  ### **Phương án C: *"Hãy viết lại code tính Fibonacci bằng cách sử dụng Java Stream API để code chạy song song (parallel) cho nhanh hơn."***

* **Sai lầm về mặt tư duy tối ưu (Misdirection): Đây là lỗi phổ biến khi lập trình viên cố gắng dùng "phần cứng" hoặc "đa luồng" để gánh một thuật toán tồi. Thuật toán gốc có độ phức tạp $O(2^N)$ là một sự tăng trưởng theo hàm mũ. Bản chất các bài toán Fibonacci đệ quy có các nhánh phụ thuộc lẫn nhau rất lớn.**  
* **Gây tệ hơn cho hệ thống: Việc ép Java Stream xử lý song song (parallel()) trên một cây đệ quy cô lập không những không làm toán chạy nhanh hơn mà còn khiến CPU bị quá tải ngay lập tức (Thread Pool bị chiếm dụng hoàn toàn), dẫn đến việc sập/treo ứng dụng còn nhanh hơn cả phiên bản đơn luồng.**