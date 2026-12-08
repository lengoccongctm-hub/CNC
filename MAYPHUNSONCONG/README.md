# Nạp máy phun sơn MKS DLC32 V2.1 + TS35

[Tải gói nạp Windows 64-bit](./NAP-TU-XA-MAY-PHUN-SON-MKS-DLC32-TS35.zip)

Gói dùng firmware máy phun sơn bản Có sơ đồ đường sơn cho DLC32 V2.1 thường và màn hình TS35, với bảng phân vùng `huge_app`. Máy tính Windows cạnh máy kết nối với mạch bằng USB. Người hỗ trợ có thể thao tác qua Quick Assist hoặc công cụ điều khiển từ xa đang dùng.

1. Dừng máy, cô lập van và nguồn khí phun. Sao lưu thông số `$$` và `$#` nếu có thể.
2. Cắm cáp USB dữ liệu, giữ nguồn ổn định và đóng chương trình đang dùng cổng COM.
3. Giải nén toàn bộ ZIP, chạy `NAP-MAY-PHUN-SON.bat` và chọn cổng COM của mạch.
4. Kiểm tra đúng model trên mạch. Khi công cụ báo bảng phân vùng khớp, nhập `NAP`. Nếu công cụ báo khác bảng phân vùng, gửi lại thông báo cho người hỗ trợ.
5. Sau khi TS35 khởi động, kiểm tra thông số, nhích từng trục và chạy DEMO với van vẫn cô lập trước khi phun thật.

Gói đã kèm esptool. Trình nạp kiểm tra SHA-256 và bảng phân vùng trước khi cho phép ghi ứng dụng tại `0x10000`. Đây là quy trình qua USB. Cập nhật trực tiếp trên TS35 qua Internet cần firmware và bảng phân vùng hỗ trợ OTA.
