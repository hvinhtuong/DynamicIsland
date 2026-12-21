# AGENTS.md

## Quy trình GitHub cho Codex và các công cụ AI

Áp dụng khi thực hiện công việc được chủ repository yêu cầu. Mục tiêu là phát triển có thể truy vết, kiểm thử và review thực chất; không tối ưu số liệu bằng hoạt động giả.

### Trước khi thay đổi
- Đọc AGENTS.md, README, tài liệu bàn giao và hướng dẫn ở các thư mục liên quan. Xác nhận đúng repository, remote và nhánh mặc định (không mặc định là main).
- Kiểm tra git status; cập nhật an toàn bằng fetch/pull --ff-only trên nhánh phù hợp khi không làm mất công việc đang dở. Không reset, ghi đè thay đổi của người dùng hay force-push.
- Tìm Issue/PR hiện có để tránh trùng lặp. Với tính năng, lỗi hoặc công việc đáng kể, tạo Issue thực tế nếu chưa có và Issues được bật: mục tiêu, phạm vi và tiêu chí nghiệm thu. Với chỉnh sửa tài liệu nhỏ, có thể dùng PR trực tiếp nếu Issue riêng không có giá trị.

### Thực hiện và kiểm thử
- Tạo nhánh từ nhánh mặc định mới nhất, ví dụ feature/<ten>, fix/<ten>, docs/<ten>, chore/<ten>. Không push trực tiếp lên nhánh mặc định, trừ trường hợp bootstrap repo trống hoặc chủ repo cho phép rõ ràng.
- Gom thay đổi liên quan thành commit mạch lạc; thông điệp rõ mục đích. Không tách commit vô nghĩa, tạo Issue/PR trống hoặc sửa thời gian/tác giả để tăng biểu đồ đóng góp.
- Kiểm tra git diff, chạy build/test/lint thích hợp, kiểm tra tác động bảo mật, tương thích và dữ liệu; ghi rõ kiểm thử chưa chạy. Không commit secret, API token, dữ liệu riêng tư hay artifact ngoài phạm vi yêu cầu.
- Cập nhật tài liệu bàn giao liên quan, nếu có. Push nhánh công việc và mở PR vào nhánh mặc định với tóm tắt, thay đổi, kết quả test, rủi ro và bước xác minh; liên kết Issue thật bằng Fixes #N hoặc Closes #N nếu phù hợp.

### Review, merge và xác minh
- Tự kiểm tra toàn bộ diff trước khi PR; yêu cầu reviewer có thẩm quyền khi có cộng tác viên phù hợp. Thực hiện review trung thực trên PR của người khác khi thật sự có nhiệm vụ review; không tự approve PR của mình, giả mạo reviewer hoặc tạo review vô nghĩa. Ghi nhận kết quả kiểm tra của AI là self-review, không phải phê duyệt độc lập.
- Đợi kiểm thử bắt buộc và xử lý phản hồi thực tế. Merge (ưu tiên squash nếu repo hỗ trợ và phù hợp) chỉ khi thay đổi đã được kiểm tra và chủ repo đã cho phép merge nội dung đó. Không vượt branch protection/required checks.
- Nếu chủ repo yêu cầu preview, giữ thay đổi cục bộ hoặc trên nhánh/PR theo phạm vi cho phép; không push khi được yêu cầu chờ duyệt trước khi push, không merge/deploy/release trước khi được duyệt. Không thay đổi cấu hình production, license hoặc bảo mật ngoài yêu cầu.
- Sau merge, xác minh thay đổi trên nhánh mặc định; báo liên kết Issue/PR, commit, test, giới hạn và trạng thái deploy nếu có. Đồng bộ bằng git pull --ff-only trên các máy làm việc khi nhánh sạch.
- GitHub Activity overview (Commits, Issues, Pull requests, Code review) nên cân đối tự nhiên nhờ công việc thật. Không đặt quota/tỷ lệ cố định; không tạo hoạt động hàng loạt chỉ vì biểu đồ, không mượn danh tính hoặc giả danh tác giả. Việc ghi nhận đóng góp phụ thuộc GitHub và danh tính xác thực.
