# Triển khai AEL Research 2.5.6

## 1. Phạm vi
Tài liệu này áp dụng cho backend có `VER = ael-2.5.6` và `RESEARCH_ALGO = confidence-shadow-1.0`.
AEL 2.5.6 kế thừa nền tảng 2.5.5, bổ sung ghi nhận đối chiếu thuật toán A/B ở chế độ shadow.

## 2. Nâng cấp hệ thống 2.5.5 đang có
1. Sao lưu Google Sheets hiện tại (File → Make a copy hoặc tải XLSX) và lưu bản `Code.gs` đang chạy.
2. Không xóa hoặc tạo lại bảng tính đang có dữ liệu học sinh.
3. Mở Apps Script gắn với đúng Google Sheets hiện tại; thay nội dung backend bằng toàn bộ `Code.gs` 2.5.6.
4. Kiểm tra Script Properties và các khóa cần thiết (`TEACHER_KEY`, `DIARY_KEY` nếu dùng nhật ký, `GEMINI_KEY` nếu bật Gemini). Không đưa khóa bí mật vào mã nguồn, workbook hoặc GitHub.
5. Lưu mã nguồn, kiểm tra quyền triển khai, sau đó tạo phiên bản triển khai mới của Web App. Cập nhật URL ở frontend nếu URL triển khai thay đổi.
6. Chạy checklist staging trước khi cho học sinh sử dụng.

## 3. Các sheet
Backend 2.5.6 dùng các sheet vận hành hiện có và bổ sung `RecCompare` khi luồng ghi so sánh A/B được gọi lần đầu. Header `RecCompare` do backend khai báo:
`ts, comparison_id, id, grp, level, skill, baseline_score, candidate_score, baseline_rank, candidate_rank, confidence, baseline_top, candidate_top, algorithm_version`.

Không tự đổi tên sheet/cột. Nếu muốn chuẩn bị trước, có thể tạo `RecCompare` với đúng 14 header trên. Không tạo thủ công sheet xuất `AEL_RecommendationComparison`; đây là bảng xuất nghiên cứu do chức năng export tạo ra.

## 4. A/B ở chế độ shadow
- A là baseline và tiếp tục quyết định đề xuất học sinh nhận.
- B là candidate, chỉ tính và ghi kết quả đối chiếu.
- B không thay thế A, không tạo nhóm can thiệp thứ tư.
- Các hệ số 6 và 0.25 của B là tham số khởi đầu, chưa được hiệu chuẩn.
- Dữ liệu A/B mô tả mức đồng thuận/khác biệt của khuyến nghị, không chứng minh B làm học sinh tiến bộ hơn.

## 5. Kiểm tra sau triển khai
Kiểm tra đăng nhập giáo viên/học sinh thử, nhóm TN1/TN2/ĐC, bài luyện, Speaking/Writing, Diary, xuất dữ liệu và luồng tạo `RecCompare`. Dùng mã thử riêng, không dùng dữ liệu DEMO làm dữ liệu nghiên cứu.

## 6. Bảo mật và dữ liệu
- Không công khai API key, mật khẩu, token, Script Properties hoặc dữ liệu nhận diện học sinh.
- Repository công khai chỉ chứa mã đã rà soát bí mật và tài liệu đã ẩn danh.
- Giới hạn quyền Google Sheets, Apps Script và Drive theo vai trò.
- Chỉ thu dữ liệu nghiên cứu sau khi hoàn tất phê duyệt/đồng thuận áp dụng.
- Sao lưu trước mọi thay đổi cấu trúc hoặc triển khai.
