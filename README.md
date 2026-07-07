# BÀI 4: Phân tích & Lựa chọn (Kỹ thuật Prompt lặp tối ưu hóa thuật toán)

## 1. Đáp án lựa chọn
**Đáp án: B**

---

## 2. Giải thích lý do lựa chọn
Phương án B là phương án tối ưu nhất vì nó áp dụng kỹ thuật **Prompt lặp (Iterative Prompting)** một cách vô cùng cụ thể và chính xác về mặt kỹ thuật:
- **Xác định rõ vấn đề hiện tại:** Nêu rõ hàm đệ quy hiện tại có độ phức tạp thời gian rất lớn $O(2^N)$ gây treo hệ thống khi $N = 50$.
- **Đưa ra giải pháp kỹ thuật cụ thể:** Yêu cầu AI chuyển sang sử dụng Quy hoạch động (Dynamic Programming - Tabulation hoặc Memoization).
- **Thiết lập thông số hiệu năng mục tiêu:** Đưa ra ràng buộc độ phức tạp thời gian rõ ràng là $O(N)$ và độ phức tạp không gian là $O(1)$ hoặc $O(N)$.
- **Thiết lập ràng buộc dữ liệu đầu ra:** Yêu cầu giữ nguyên kiểu trả về `long` (để tránh tràn số khi $N$ lớn và tương thích với mã nguồn cũ).

---

## 3. Phân tích nhược điểm của các phương án còn lại
- **Phương án A:** *"Code chạy chậm quá, viết lại bằng thuật toán khác tối ưu hơn giúp tôi."*
  - **Nhược điểm:** Thiếu thông tin kỹ thuật chi tiết. Cụm từ "chậm quá" và "thuật toán khác tối ưu hơn" rất mơ hồ. AI có thể sẽ chọn những cách tối ưu nửa vời hoặc không đúng yêu cầu của hệ thống (ví dụ: dùng ma trận lũy thừa có độ phức tạp $O(\log N)$ nhưng triển khai quá phức tạp, hoặc chỉ thay đổi nhỏ mà không giải quyết được vấn đề đệ quy tràn bộ nhớ).
- **Phương án C:** *"Hãy viết lại code tính Fibonacci bằng cách sử dụng Java Stream API để code chạy song song (parallel) cho nhanh hơn."*
  - **Nhược điểm:** Sai lầm nghiêm trọng về mặt kỹ thuật. Việc sử dụng Parallel Stream không thể tối ưu hóa độ phức tạp thuật toán từ lũy thừa $O(2^N)$ xuống tuyến tính được, thậm chí việc tạo và quản lý đa luồng (multi-threading) cho một hàm đệ quy không tối ưu sẽ càng làm hệ thống nhanh chóng cạn kiệt tài nguyên (CPU/RAM) và sập nhanh hơn.
