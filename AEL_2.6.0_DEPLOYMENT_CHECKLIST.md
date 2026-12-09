# AEL Research 2.6.0 – Checklist triển khai staging

## Trước khi cập nhật
- [ ] Sao lưu mã Apps Script, Google Sheet và frontend đang chạy.
- [ ] Xác nhận đây là đúng dự án Apps Script và đúng Google Sheet hiện tại.
- [ ] Ghi lại URL Web App `/exec` và các Script Properties đang dùng.

## Backend
- [ ] Cập nhật `AEL_2.6.0_Code.gs` trong cùng Apps Script project.
- [ ] Không xóa Script Properties; kiểm tra `TEACHER_KEY`, `GEMINI_KEY`, `MODEL` và các thuộc tính hiện có.
- [ ] Deploy thành phiên bản Web App mới, giữ URL `/exec` hiện hành.

## Frontend
- [ ] Giải nén `AEL_2.6.0_Frontend.zip`.
- [ ] Kiểm tra `frontend/js/config.js` trỏ đúng URL Apps Script `/exec` hiện hành.
- [ ] Triển khai thư mục `frontend/` lên Cloudflare Pages theo quy trình hiện tại.

## Kiểm thử staging
- [ ] Đăng nhập thử TN1, TN2 và ĐC.
- [ ] TN1/TN2: kiểm tra AI Coach có Guided và Free Conversation.
- [ ] Kiểm tra đủ 8 chủ đề Guided.
- [ ] Kiểm tra gửi tin nhắn, nhận phản hồi, đổi vai trò nếu có, đọc phản hồi và nhận dạng giọng nói trên thiết bị thực tế.
- [ ] Kiểm tra Events/AI_Log ghi nhận chủ đề và chế độ.
- [ ] Xác nhận ĐC tiếp tục bị giới hạn theo cấu hình nghiên cứu.
- [ ] Kiểm tra các trang học kế thừa 2.5.9 không bị ảnh hưởng.

## Lưu ý
- Không import đè `AEL2026_Sheet_2.5.8.xlsx` lên Google Sheet đang vận hành.
- Chỉ triển khai chính thức sau khi staging được kiểm tra và người phụ trách chấp thuận.
- Không dùng dữ liệu demo làm dữ liệu nghiên cứu thật.
