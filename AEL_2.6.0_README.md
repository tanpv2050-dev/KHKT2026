# AEL Research 2.6.0 – Guided Speaking & Personalized Conversation

## Mục tiêu
Nâng cấp riêng mô-đun AI Coach từ trò chuyện tự do thành môi trường luyện nói có định hướng, đồng thời vẫn giữ chế độ trò chuyện tự do.

## Nội dung mới
- 8 chủ đề: Introducing Myself; Family and Friends; My Hobbies; Daily Routines; Food and Healthy Choices; Learning and School Life; Our Environment; Travel and Places.
- Hai chế độ: Theo chủ đề (Guided) và Trò chuyện tự do (Free Conversation).
- AI duy trì vai trò bạn học hoặc giáo viên tiếng Anh thân thiện; đặt từng câu hỏi ngắn, phản hồi nhẹ nhàng và điều chỉnh độ dài câu theo mức học hiện tại.
- Giữ nhập văn bản, nhận dạng giọng nói trình duyệt, đọc câu trả lời AI và báo lỗi.
- Ghi nhận tên chủ đề/chế độ trong Events và AI_Log hiện có; không thêm Sheet mới.
- TN1 và TN2 cùng dùng AI Coach; ĐC tiếp tục bị chặn theo cấu hình hiện hành.

## Thành phần gói
- `AEL_2.6.0_Code.gs`: backend cập nhật từ 2.5.8; giữ nguyên các API và cấu trúc dữ liệu trước đó.
- `AEL_2.6.0_Frontend.zip`: frontend 2.6.0; chỉ thay giao diện và luồng AI Coach, các trang học khác kế thừa 2.5.9.
- `AEL2026_Sheet_2.5.8.xlsx`: mẫu cấu trúc dữ liệu hiện có, không cần import lại.

## Cài đặt an toàn
1. Sao lưu Apps Script, Google Sheet và frontend đang chạy.
2. Trong cùng Apps Script project hiện tại, cập nhật mã bằng `AEL_2.6.0_Code.gs`; không xóa Script Properties, không tạo dự án mới.
3. Kiểm tra `TEACHER_KEY`, `GEMINI_KEY`, `MODEL` và các thuộc tính đang dùng vẫn được giữ nguyên.
4. Deploy Apps Script Web App thành phiên bản mới; giữ nguyên URL `/exec`.
5. Giải nén frontend 2.6.0 và triển khai lên Cloudflare Pages. Giữ nguyên URL Apps Script trong `frontend/js/config.js`.
6. Không import đè workbook Excel lên Google Sheet đang chạy. Workbook đi kèm chỉ là bản tham chiếu cấu trúc.
7. Kiểm thử staging bằng tài khoản TN1, TN2 và DC trước khi triển khai chính thức.

## Kiểm thử đã thực hiện trong gói
- Kiểm tra cú pháp JavaScript backend bằng Node.js.
- Kiểm tra cú pháp script nội tuyến của `coach.html`.
- Kiểm tra ID giao diện không trùng lặp.
- Kiểm tra ZIP integrity.

## Chưa xác nhận
- Chưa chạy browser end-to-end trên Cloudflare Pages và Apps Script đang hoạt động.
- Chưa kiểm thử phản hồi Gemini thực tế, micro trên thiết bị người học, hoặc tải đồng thời.
- Chưa đánh giá độ tin cậy của rubric Speaking; AI Coach không tự chấm điểm chính thức.
- Nội dung chủ đề và lời nhắc AI cần giáo viên rà soát trong giai đoạn staging.

**Trạng thái:** Staging candidate – chưa tuyên bố production-ready hoặc đã triển khai.
