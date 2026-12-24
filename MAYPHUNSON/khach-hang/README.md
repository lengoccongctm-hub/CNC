# OTA theo mã khách

Từ V12, trên TS35 mở **Máy phun sơn → Cài đặt → Cập nhật firmware → Đổi mã khách**. Nhập 1–12 chữ số. Ví dụ mã `001` đọc cặp `001/manifest.txt` và `001/firmware.bin` tại thư mục này. Mã trống chọn bản chung từ `MAYPHUNSON/`. Khi mã đã nhập chưa có kênh phát hành, màn hình báo **Mã khách chưa có bản OTA**.

Đặt cả hai file trong cùng commit cho đúng mã. Phiên bản phải cao hơn bản đang chạy trên máy. Trong công cụ đóng gói PlatformIO, dùng `tao_goi_phat_hanh.py` với đối số `--customer-code 001` để tạo đúng cấu trúc thư mục. Chỉ dùng mã số trong kho công khai.
