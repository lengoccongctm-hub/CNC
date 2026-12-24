# Phát hành OTA máy phun sơn

Khi hoàn tất một bản firmware mới theo yêu cầu cho máy phun sơn PRO 03 (MKS DLC32 V2.1 + TS35, flash 8 MB), đưa hai file OTA lên `lengoccongctm-hub/CNC`, nhánh `main`, thư mục `MAYPHUNSON` trong cùng lượt làm việc. Chủ dự án đã yêu cầu tự thực hiện bước phát hành cho các bản tiếp theo.

1. Xác nhận build thành công. Lấy `firmware.bin` OTA và `manifest.txt` từ cùng bản build. Kiểm tra mã `MAYPHUNSONCONG_DLC32_TS35_8MB`, phiên bản tăng, số byte và SHA-256.
2. Sao lưu cặp file đang phục vụ OTA vào `MAYPHUNSON/backup/V<phiên-bản-hiện-tại>/`. Kiểm tra bản sao lưu có đúng nội dung trên `main` trước khi thay.
3. Đăng `firmware.bin` và `manifest.txt` tại `MAYPHUNSON/` trong cùng một commit. Tải lại hai file từ GitHub Raw và kiểm tra SHA-256. Báo đường dẫn cho người dùng để họ chọn cập nhật trên TS35.

Áp dụng cho bản hoàn tất của đúng dòng máy này. Nếu người dùng yêu cầu giữ riêng bản thử hoặc chỉ bàn về mã nguồn, thực hiện theo yêu cầu đó.
