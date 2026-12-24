# Phát hành OTA máy phun sơn

Khi hoàn tất bản firmware mới theo yêu cầu cho **máy phun sơn PRO 03, MKS DLC32 V2.1 + TS35, flash 8 MB**, thực hiện phát hành trên nhánh `main` trong cùng lượt làm việc.

- Bản chung đặt cặp OTA ở `MAYPHUNSON/`. Khi yêu cầu ghi rõ mã khách, dùng `MAYPHUNSON/khach-hang/<mã>/` cho đúng mã đó. Mã gồm 1–12 chữ số, giữ nguyên số 0 ở đầu.
- Kiểm tra bản build, mã `MAYPHUNSONCONG_DLC32_TS35_8MB`, phiên bản tăng, số byte và SHA-256. Dùng `firmware.bin` OTA và `manifest.txt` từ cùng bản build.
- Sao lưu cặp đang phục vụ tại kênh được chọn vào `backup/V<phiên-bản>/` bên trong kênh đó. Xác minh bản sao trước khi thay. Với mã mới, kênh chưa có file để sao lưu.
- Đăng cả hai file trong cùng commit. Sau đó tải lại từ GitHub Raw và đối chiếu SHA-256.

Khi người dùng yêu cầu giữ riêng bản thử hoặc chỉ bàn về mã nguồn, thực hiện theo yêu cầu đó.
