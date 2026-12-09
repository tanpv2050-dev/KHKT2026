# AEL Research 2.6.0 – CHANGELOG

## Phạm vi phát hành
2.6.0 tập trung nâng cấp mô-đun AI Coach thành môi trường luyện nói có định hướng, đồng thời giữ chế độ trò chuyện tự do.

## Thay đổi chính
- Bổ sung Guided Speaking theo 8 chủ đề.
- Giữ Free Conversation.
- Hỗ trợ vai trò AI Coach theo ngữ cảnh bạn học/giáo viên tiếng Anh thân thiện.
- Duy trì nhập văn bản, nhận dạng giọng nói qua trình duyệt và đọc phản hồi.
- Ghi nhận chủ đề/chế độ vào Events và AI_Log hiện có; không thêm Sheet mới.
- TN1 và TN2 cùng được sử dụng AI Coach; ĐC tiếp tục theo cấu hình hiện hành.

## Tính kế thừa
- Backend 2.6.0 được cung cấp trong `AEL_2.6.0_Code.gs`.
- Frontend 2.6.0 được cung cấp trong `AEL_2.6.0_Frontend.zip`; các trang học khác kế thừa giao diện 2.5.9.
- Workbook `AEL2026_Sheet_2.5.8.xlsx` là mẫu cấu trúc dữ liệu tham chiếu, không phải tệp để import đè lên Google Sheet đang chạy.
- Không tạo dự án Apps Script hoặc Google Sheet mới chỉ để cập nhật phiên bản.

## Giới hạn đã biết
Chưa xác nhận browser end-to-end trên môi trường live, Gemini thực tế, micro trên thiết bị người học, tải đồng thời hoặc hiệu quả sư phạm. AI Coach là công cụ luyện tập, không phải công cụ chấm điểm Speaking chính thức.
