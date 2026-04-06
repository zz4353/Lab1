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
> *Temperature càng cao, câu trả lời càng đa dạng và sáng tạo. ở temperature = 0.0, câu trả lời gần như ko thay đổi (nó vẫn có thể thay đổi... chạy nhiều lần sẽ nhận thấy trường hợp này)*

**Bạn sẽ đặt temperature bao nhiêu cho chatbot hỗ trợ khách hàng, và tại sao?**
> *Đặt temperature=0. Hỗ trợ khách hàng cần sự nhất quán*

---

### Bài tập 2.2 — Đánh Đổi Chi Phí
Xem xét kịch bản: 10.000 người dùng hoạt động mỗi ngày, mỗi người thực hiện 3 lần gọi API, mỗi lần trung bình ~350 token.

**Ước tính xem GPT-4o đắt hơn GPT-4o-mini bao nhiêu lần cho workload này:**
> *Dựa trên giá cả trong file template.py, khoảng 16.7 lần*

**Mô tả một trường hợp mà chi phí cao hơn của GPT-4o là xứng đáng, và một trường hợp GPT-4o-mini là lựa chọn tốt hơn:**
> *Với trường hợp tư vấn pháp luật, độ chính xác quan trọng hơn tốc độ -> Sử dụng GPT-4o là xứng đáng. Với trường hợp format lại file json chẳng hạn, gpt-4o-mini làm khá tốt việc này và tương đương GPT-4o. Lúc này thì sử dụng GPT-4o-mini để tiết kiệm chi phí*

---

### Bài tập 2.3 — Trải Nghiệm Người Dùng với Streaming
**Streaming quan trọng nhất trong trường hợp nào, và khi nào thì non-streaming lại phù hợp hơn?** (1 đoạn văn)
> *Streaming quan trong bài toán làm chatbot trả lời người dùng, người dùng cần cảm giác phản hồi nhanh chóng. non-streaming phù hợp cho bài toán như trích xuất json,...*


## Danh Sách Kiểm Tra Nộp Bài
- [X] Tất cả tests pass: `pytest tests/ -v`
- [X] `call_openai` đã triển khai và kiểm thử
- [X] `call_openai_mini` đã triển khai và kiểm thử
- [X] `compare_models` đã triển khai và kiểm thử
- [X] `streaming_chatbot` đã triển khai và kiểm thử
- [X] `retry_with_backoff` đã triển khai và kiểm thử
- [X] `batch_compare` đã triển khai và kiểm thử
- [X] `format_comparison_table` đã triển khai và kiểm thử
- [X] `exercises.md` đã điền đầy đủ
- [X] Sao chép bài làm vào folder `solution` và đặt tên theo quy định 
