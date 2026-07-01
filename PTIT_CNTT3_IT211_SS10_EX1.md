# Bài 1: Phân Tích & Lựa Chọn Chiến Lược Tài Liệu Hóa 

---

### 1. ĐÁP ÁN LỰA CHỌN
**Đáp án tối ưu nhất: Phương án B**

---

### 2. LÝ DO LỰA CHỌN PHƯƠNG ÁN B

Phương án B là giải pháp duy nhất phát huy trọn vẹn sức mạnh của kiến trúc xử lý mã nguồn tầm hệ thống (Repository-wide Context) được học trong Session 10:

* **Tư duy hướng End-to-End Traceability (Khả năng truy vết toàn diện):** Luồng thanh toán (`Checkout Flow`) trong thực tế không bao giờ vận hành độc lập mà là một chuỗi mắt xích liên kết. Việc cho phép AI index toàn bộ Workspace giúp nó tự động dựng lại bản đồ phụ thuộc (Dependency Graph), đi xuyên qua các lớp kiến trúc từ HTTP Request, Security Filter, Business Service cho đến Data Access Layer (Repository).
* **Bảo toàn tính toàn vẹn ngữ cảnh (Context Preservation):** Bằng cách "nhìn" thấy toàn bộ dự án, AI hiểu được mối quan hệ giữa các đối tượng (ví dụ: cơ chế nạp User Principle từ JWT Filter vào Spring Security Context trước khi Controller tiếp nhận). Điều này giúp bản tài liệu SRS có góc nhìn hệ thống chính xác, không bị cô lập.
* **Tối ưu hóa khuôn mẫu SRS thông qua cấu trúc Prompt nâng cao:** Prompt ở phương án B sử dụng kỹ thuật gán vai trò rõ ràng (`Act as a System Analyst`) và định hình cấu trúc đầu ra nghiêm ngập của một kỹ sư BA/SA (`Pre-conditions`, `Main flow`, `Exceptions`). AI có thể tự bóc tách các trường hợp biên (Edge Cases) từ mã nguồn để chuyển dịch thành tài liệu Use Case chuẩn nghiệp vụ mà lập trình viên không cần mớm dữ liệu.

---

### 3. PHÂN TÍCH LỖ HỔNG LOGIC VÀ RỦI RO CỦA CÁC PHƯƠNG ÁN CÒN LẠI

#### ❌ Lỗ hổng của Phương án A (Dùng GitHub Copilot Chat trên từng file):
* **Rủi ro thất thoát ngữ cảnh (Severe Context Loss):** Khi bôi đen từng đoạn code riêng lẻ, GitHub Copilot chỉ nhìn thấy logic cục bộ trong phạm vi hẹp (Line-by-line Context). Nó hoàn toàn không biết dữ liệu đầu vào của hàm này được xử lý từ Filter nào trước đó, hoặc kết quả sẽ được lưu xuống DB theo cơ chế transaction nào.
* **Gánh nặng thủ công (Manual Overhead):** Lập trình viên phải đóng vai trò "bộ dịch" trung gian, tự chắp vá các câu trả lời vụn vặt của AI thành một tài liệu tổng thể. Điều này rất dễ dẫn đến sai lệch logic nghiệp vụ do hiểu sai sự tương tác giữa các Class.

#### ❌ Lỗ hổng của Phương án C (Copy-Paste thủ công 5 file vào Web Chat):
* **Lỗi ranh giới ngữ cảnh (Context Blindspot):** Việc chỉ copy 5 file liên quan trực tiếp tạo ra một "hòn đảo dữ liệu". AI sẽ bị mù thông tin đối với các Class tiện ích (Utils), các Exception cấu hình toàn cục (Global Exception Handlers), hoặc các lớp cấu hình cấu trúc dữ liệu chung của dự án `Guai-api`.
* **Hiệu ứng ảo giác do đứt gãy dữ liệu (Hallucination):** Khi gặp các hàm gọi sang các lớp nằm ngoài 5 file này, AI sẽ buộc phải tự "đoán" hành vi (ảo giác). Hệ quả là tài liệu SRS sinh ra sẽ chứa các giả định sai lệch, không phản ánh đúng logic vận hành thực tế trên môi trường Production.
