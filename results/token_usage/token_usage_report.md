BÁO CÁO SỬ DỤNG MODEL TỪ LOG OPENCLAW

Nguồn: log cục bộ trên máy, không phải báo cáo thanh toán của nhà cung cấp.
Phạm vi log: 12/03/2026–26/07/2026, giờ Việt Nam UTC+7.
Đã đọc 5.413 tệp; tổng hợp 14.177 bản ghi assistant có usage.

GPT-5.2 qua openai-codex, trong các phiên được nhận diện là chấm bài:
- 5.488 bản ghi có usage; 5.399 bản ghi có totalTokens lớn hơn 0.
- Input: 33.398.438 token.
- Output: 1.950.294 token.
- Cache read: 280.487.168 token.
- TotalTokens theo log: 315.835.900 token.
- Tổng usage.cost.total: 134,83663690. Chưa xác minh đơn vị; KHÔNG phải tiền thực trả hoặc hóa đơn.

Giai đoạn 24–31/07/2026, theo dữ liệu còn lưu:
- deepseek-chat: 3.401 bản ghi, 103.239.664 totalTokens.
- deepseek-v4-flash: 3.349 bản ghi, 108.501.851 totalTokens.
- GPT-5.2 qua openai-codex: 1 bản ghi, 0 token.
- DeepSeek ghi cost=0 trong log. Không thể dùng số này để kết luận chi phí thanh toán bằng 0.

Các tệp:
- daily-grading-sessions.csv: theo ngày, provider và model trong các phiên nhận diện là chấm bài.
- totals-grading-by-model.csv: tổng theo model của các phiên đó.
- daily-all.csv và totals-by-model.csv: toàn bộ hoạt động còn lưu.
- daily-2026-07-24-to-31.csv: khoảng ngày theo tên tệp DeepSeek trong ảnh.
- calls.csv: metadata từng lượt, có đường dẫn và số dòng nguồn để kiểm chứng.
- READ-ME.txt: phương pháp và định nghĩa cột.

Giới hạn:
Phân loại chấm bài tự động theo từ khóa trong prompt của phiên, có thể có lượt phụ trợ. Số lượt không phải số bài hay số request thành công. Cache và totalTokens giữ nguyên theo log, không tự cộng lại theo giả định.
Chi phí trong log có thể là giá quy đổi do phần mềm ghi nhận; chưa đối chiếu với hóa đơn. Có cost âm bất thường ở openrouter/auto, giữ nguyên để truy vết, không dùng cộng tiền thực tế.
Báo cáo chỉ bao phủ dữ liệu còn trên máy, không xác nhận toàn bộ lịch sử tài khoản. Không chứa prompt, nội dung bài sinh viên, thông tin đăng nhập hay API key.
