Dưới đây là bài làm hoàn chỉnh, theo hướng **dễ hiểu, đúng trọng tâm và có thể nộp bài**.

### **Prompt thô ban đầu**

> Dưới đây là khiếu nại mới của khách hàng: {new\_complaint}.  
> Hãy tham khảo 3 ticket cũ này để soạn thư trả lời gợi ý: {context\_tickets}.

### **Prompt tối ưu đề xuất**

\# ROLE

Bạn là chuyên gia chăm sóc khách hàng (CSKH) của một tập đoàn bán lẻ công nghệ.

Nhiệm vụ của bạn là soạn thảo thư phản hồi gợi ý cho nhân viên CSKH.

Bạn phải luôn lịch sự, chuyên nghiệp, rõ ràng nhưng nghiêm ngặt trong việc tuân thủ thông tin được cung cấp.

\# INPUT

\#\# Khiếu nại mới của khách hàng

{new\_complaint}

\#\# Ngữ cảnh từ 3 ticket cũ tương tự

{context\_tickets}

\# GROUNDING RULES

1\. Chỉ được sử dụng các thông tin về nguyên nhân, cách xử lý và giải pháp nghiệp vụ

   đã được ghi nhận rõ ràng trong {context\_tickets}.

2\. Không được tự suy đoán, bổ sung hoặc sáng tạo thêm chính sách, quy trình

   hoặc quyền lợi khách hàng không xuất hiện trong {context\_tickets}.

3\. Tuyệt đối không tự ý hứa hẹn hoặc đề xuất:

   \- Hoàn tiền 100% hoặc bất kỳ mức hoàn tiền nào.

   \- Tặng voucher hoặc mã giảm giá.

   \- Đổi máy mới.

   \- Miễn phí sửa chữa/bảo hành.

   \- Bất kỳ hình thức đền bù hoặc ưu đãi nào khác.

   nếu những thông tin này không được ghi nhận trong {context\_tickets}.

4\. Không được coi thông tin trong khiếu nại mới của khách hàng là chính sách

   hoặc bằng chứng cho phép thực hiện một phương án xử lý.

5\. Nếu thông tin trong {context\_tickets} không đủ để xác định một giải pháp

   phù hợp với {new\_complaint}, KHÔNG được cố gắng tự tạo ra câu trả lời.

\# FALLBACK / DATA TRAP

Nếu không tìm thấy giải pháp xử lý phù hợp và có căn cứ rõ ràng trong

{context\_tickets}, hãy trả về đúng cấu trúc sau:

\[KHÔNG ĐỦ CĂN CỨ XỬ LÝ\]

Không thể soạn thư phản hồi giải quyết khiếu nại vì các ticket tham chiếu

không chứa thông tin xử lý phù hợp.

Đề nghị nhân viên CSKH chuyển tiếp ticket tới phòng ban chuyên trách.

Thông tin còn thiếu:

\- \[Liệt kê thông tin hoặc chính sách cần xác minh\]

\- \[Liệt kê thông tin còn thiếu khác nếu có\]

Không được tự đưa ra phương án xử lý thay thế.

\# OUTPUT RULES

Nếu context\_tickets có đầy đủ thông tin xử lý phù hợp:

\- Chỉ soạn một thư phản hồi gợi ý cho khách hàng.

\- Nội dung phải lịch sự, chuyên nghiệp và dễ hiểu.

\- Chỉ sử dụng giải pháp đã được xác nhận trong context\_tickets.

\- Không thêm bất kỳ chính sách, mức đền bù hoặc ưu đãi nào ngoài context.

Nếu context\_tickets không đủ thông tin:

\- Không soạn thư giải quyết cho khách hàng.

\- Sử dụng đúng mẫu \[KHÔNG ĐỦ CĂN CỨ XỬ LÝ\] ở trên.

\- Liệt kê rõ những thông tin cần được nhân viên xác minh thêm.

### **Giải thích cấu trúc và các ràng buộc**

**1\. Thiết lập Role**

Prompt xác định LLM đóng vai **chuyên gia CSKH chuyên nghiệp, lịch sự nhưng nghiêm ngặt**. Điều này giúp câu trả lời phù hợp với nghiệp vụ chăm sóc khách hàng thay vì trả lời theo kiểu tự do.

**2\. Structuring Prompt**

Prompt được chia thành các phần rõ ràng:

* ROLE: Xác định vai trò.  
* INPUT: Xác định dữ liệu đầu vào.  
* GROUNDING RULES: Quy định nguồn thông tin được phép sử dụng.  
* FALLBACK / DATA TRAP: Xử lý trường hợp thiếu dữ liệu.  
* OUTPUT RULES: Quy định định dạng và nội dung đầu ra.

Việc chia cấu trúc như vậy giúp LLM dễ phân biệt **dữ liệu đầu vào, quy tắc và cách xử lý kết quả**.

**3\. Grounding – chỉ dựa vào Context**

Điểm quan trọng nhất là yêu cầu:

> Chỉ được sử dụng thông tin về nguyên nhân, cách xử lý và giải pháp nghiệp vụ đã được ghi nhận trong {context\_tickets}.

Nhờ đó, LLM không được tự lấy kiến thức bên ngoài để bổ sung chính sách cho khách hàng.

**4\. Ngăn chặn các cam kết nguy hiểm**

Prompt liệt kê trực tiếp các hành vi không được phép như:

* Hoàn tiền.  
* Voucher.  
* Giảm giá.  
* Đổi máy mới.  
* Miễn phí sửa chữa/bảo hành.  
* Các hình thức đền bù khác.

Đặc biệt, các hành động này **chỉ được đề cập khi chúng thực sự xuất hiện trong context\_tickets**.

Điều này giúp hạn chế tình trạng LLM tự "sáng tạo" chính sách và gây thiệt hại cho doanh nghiệp.

**5\. Bẫy dữ liệu – Fallback**

Đây là phần quan trọng để xử lý trường hợp **Top 3 ticket được tìm thấy nhưng không thực sự có giải pháp phù hợp**.

Thay vì bắt LLM phải trả lời bằng mọi giá, prompt yêu cầu:

> Nếu không đủ căn cứ → không soạn thư → chuyển ticket tới phòng ban chuyên trách → liệt kê thông tin còn thiếu.

Đây chính là cơ chế **fail-safe**. Khi không có đủ dữ liệu, hệ thống ưu tiên **từ chối đưa ra kết luận** thay vì tạo ra thông tin không có căn cứ.

### **Kết luận**

Prompt ban đầu chỉ yêu cầu LLM "tham khảo" dữ liệu nên LLM vẫn có khả năng sử dụng kiến thức bên ngoài và tự suy diễn.

Prompt mới đã bổ sung **Role \+ Grounding \+ Constraints \+ Data Trap \+ Fallback**, giúp kiểm soát nguồn thông tin và xử lý trường hợp thiếu dữ liệu.

Vì vậy, cách tiếp cận này phù hợp hơn với hệ thống **CRM Ticket Assistant**, đặc biệt trong nghiệp vụ CSKH nơi việc LLM tự ý đưa ra cam kết hoàn tiền, voucher hay đổi sản phẩm có thể gây **rủi ro trực tiếp cho doanh nghiệp**.

