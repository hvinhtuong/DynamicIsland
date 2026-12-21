# AGENTS.md

## Quy trình cập nhật mã nguồn

- Đọc hướng dẫn dự án, kiểm tra repository, remote, nhánh và `git status`. Đồng bộ an toàn khi phù hợp; giữ nguyên thay đổi đang làm của người dùng.
- Chỉ thực hiện công việc được yêu cầu, kiểm tra diff và chạy kiểm thử phù hợp. Ghi rõ giới hạn kiểm thử; không commit secret, dữ liệu cá nhân hoặc tệp sinh ra ngoài phạm vi yêu cầu.
- Khi người dùng yêu cầu cập nhật GitHub, commit các thay đổi liên quan với thông điệp rõ ràng và push thông thường lên nhánh phù hợp, kể cả nhánh mặc định nếu được phép. Không bắt buộc tạo Issue, nhánh phụ, PR hoặc review cho mọi thay đổi; chỉ dùng khi thực sự có ích hoặc được yêu cầu. Tôn trọng branch protection; không force-push.
- Nếu cần duyệt preview trước, không push/merge/deploy/release phần thay đổi đó cho đến khi được phép. Không thay đổi production, license hoặc bảo mật ngoài yêu cầu.
- Cập nhật tài liệu bàn giao khi cần; xác minh và báo kết quả commit, kiểm thử và việc còn lại. Ưu tiên quy trình đơn giản, tiết kiệm thời gian và tài nguyên.
