# Ngày 1 — Bài Tập & Phản Ánh
## Nền Tảng LLM API | Phiếu Thực Hành

**Thời lượng:** 1:30 giờ  
**Cấu trúc:** Lập trình cốt lõi (60 phút) → Bài tập mở rộng (30 phút)

---

## Phần 1 — Lập Trình Cốt Lõi (0:00–1:00)

Chạy các ví dụ trong Google Colab tại: https://colab.research.google.com/drive/172zCiXpLr1FEXMRCAbmZoqTrKiSkUERm?usp=sharing

Triển khai tất cả TODO trong `template.py`. Chạy `pytest tests/` để kiểm tra tiến độ.

**Điểm kiểm tra:** Sau khi hoàn thành 4 nhiệm vụ, chạy:
```bash
python template.py
```
Bạn sẽ thấy output so sánh phản hồi của GPT-4o và GPT-4o-mini.

---

## Phần 2 — Bài Tập Mở Rộng (1:00–1:30)

### Bài tập 2.1 — Độ Nhạy Của Temperature
Gọi `call_openai` với các giá trị temperature 0.0, 0.5, 1.0 và 1.5 sử dụng prompt **"Hãy kể cho tôi một sự thật thú vị về Việt Nam."**

**Bạn nhận thấy quy luật gì qua bốn phản hồi?** (2–3 câu)
> Khi temperature tăng từ 0.0 lên 1.5, câu trả lời thường đa dạng và "bay" hơn, có thể dùng từ ngữ sáng tạo hơn. Ở mức thấp (0.0), phản hồi ổn định, lặp lại gần giống nhau giữa các lần gọi. Ở mức cao (1.0–1.5), nội dung thú vị hơn nhưng cũng dễ kém nhất quán hoặc có chi tiết ít chắc chắn hơn.

**Bạn sẽ đặt temperature bao nhiêu cho chatbot hỗ trợ khách hàng, và tại sao?**
> Mình sẽ đặt khoảng **0.2–0.3** (thường chọn 0.2) để ưu tiên độ ổn định và tính nhất quán. Chatbot hỗ trợ khách hàng cần trả lời rõ ràng, đúng chính sách, ít "sáng tác" thêm thông tin.

---

### Bài tập 2.2 — Đánh Đổi Chi Phí
Xem xét kịch bản: 10.000 người dùng hoạt động mỗi ngày, mỗi người thực hiện 3 lần gọi API, mỗi lần trung bình ~350 token.

**Ước tính xem GPT-4o đắt hơn GPT-4o-mini bao nhiêu lần cho workload này:**
> Tổng token/ngày: 10.000 x 3 x 350 = **10.500.000 token** (10.500 đơn vị 1K token).  
> Chi phí GPT-4o: 10.500 x 0.010 = **$105/ngày**.  
> Chi phí GPT-4o-mini: 10.500 x 0.0006 = **$6.3/ngày**.  
> Vậy GPT-4o đắt hơn khoảng **16.7 lần** so với GPT-4o-mini.

**Mô tả một trường hợp mà chi phí cao hơn của GPT-4o là xứng đáng, và một trường hợp GPT-4o-mini là lựa chọn tốt hơn:**
> GPT-4o đáng tiền khi cần chất lượng lập luận cao và độ chính xác quan trọng, ví dụ trợ lý phân tích hợp đồng hoặc xử lý yêu cầu phức tạp nhiều bước.  
> GPT-4o-mini phù hợp hơn cho tác vụ khối lượng lớn, yêu cầu nhanh và rẻ như chatbot FAQ, phân loại ticket cơ bản, hoặc tóm tắt ngắn hàng loạt.

---

### Bài tập 2.3 — Trải Nghiệm Người Dùng với Streaming
**Streaming quan trọng nhất trong trường hợp nào, và khi nào thì non-streaming lại phù hợp hơn?** (1 đoạn văn)
> Streaming quan trọng nhất khi người dùng đang chờ phản hồi trực tiếp trong giao diện chat, đặc biệt với câu trả lời dài hoặc độ trễ cao, vì cảm giác "đang được phản hồi" giúp trải nghiệm mượt và giảm sốt ruột. Ngược lại, non-streaming phù hợp khi cần xử lý hậu trường (batch jobs, webhook, tự động hóa), hoặc khi UI chỉ cần kết quả cuối cùng hoàn chỉnh để hiển thị/lưu trữ một lần.


## Danh Sách Kiểm Tra Nộp Bài
- [ ] Tất cả tests pass: `pytest tests/ -v`
- [ ] `call_openai` đã triển khai và kiểm thử
- [ ] `call_openai_mini` đã triển khai và kiểm thử
- [ ] `compare_models` đã triển khai và kiểm thử
- [ ] `streaming_chatbot` đã triển khai và kiểm thử
- [ ] `retry_with_backoff` đã triển khai và kiểm thử
- [ ] `batch_compare` đã triển khai và kiểm thử
- [ ] `format_comparison_table` đã triển khai và kiểm thử
- [ ] `exercises.md` đã điền đầy đủ
- [ ] Sao chép bài làm vào folder `solution` và đặt tên theo quy định 
