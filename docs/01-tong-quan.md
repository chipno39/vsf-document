# Tổng quan

Bản nháp ngày 29/12/2026.

## 1. Vấn đề

Phần này là nhận định của nhóm, chưa khảo sát người dùng.

- Người không rành thường không biết món đồ mình cầm là model nào, bên trong có gì.
- Khi hỏng, họ khó biết nên sửa hay mua mới, và báo giá của tiệm có hợp lý không.
- Thông tin nằm rải rác: tra tên một nơi, tìm giá một nơi, xem cách sửa một nơi khác.

## 2. Người dùng

| Nhóm | Họ cần gì |
|---|---|
| Người không rành kỹ thuật | Chụp là biết món gì, giá bao nhiêu, sửa có đáng không |
| Người thích tự sửa | Danh sách linh kiện, mã đúng, cách tháo lắp, cảnh báo an toàn |
| Người muốn mua linh kiện | Mua đúng món lắp vừa, biết ai bán, đổi trả được |
| Cửa hàng, tiệm sửa (đối tác) | Có thêm khách, trả % hoa hồng khi bán được |
| Quản trị viên | Giữ dữ liệu sản phẩm, linh kiện, giá luôn đúng |

## 3. Yêu cầu mentor đã đưa ra

- Nhận diện **mọi thứ**, không chỉ PC.
- Chụp bên ngoài thì biết là gì. Chụp bên trong thì biết từng thứ có trong ảnh.
- Ảnh có nhiều vật thì đánh số, bấm vào từng số để xem chi tiết.
- Chi tiết gồm cách sửa, cấu hình, hướng dẫn sử dụng, sản phẩm tương tự có giá.
- Mỗi loại sản phẩm có những kiểu thông tin riêng.
- Có BOM (Bill of Materials, bảng kê linh kiện) và chi phí gồm cả tiền công.
- Có hướng dẫn người dùng.
- Có ứng dụng AI.
- Có bán hàng: DeepSnap mua hàng từ nguồn khác rồi bán lại, hoặc đối tác bán và DeepSnap lấy % hoa hồng.

## 4. Luồng chính

1. Người dùng chụp hoặc tải ảnh lên.
2. Hệ thống khoanh và đánh số các món, đưa ra kết quả hoặc vài khả năng.
3. Người dùng chọn đúng món, sửa nếu nhận sai.
4. Hệ thống hiện thông tin, cấu hình và BOM.
5. Người dùng bấm vào một linh kiện để xem giá, cách sửa, nơi mua.
6. Người dùng mua luôn, từ DeepSnap hoặc từ đối tác. Chi tiết: [mô hình bán hàng](05-mo-hinh-ban-hang.md).

## 5. Phạm vi đề xuất

"Mọi thứ" áp dụng cho **nhận diện**. BOM, sửa chữa và giá cần dữ liệu riêng cho từng model, nên đi từng loại.

| Mức | Loại đồ | Có gì |
|---|---|---|
| Đầy đủ | Laptop/PC và điện thoại, vài model trước | Nhận diện, cấu hình, BOM, giá, chi phí sửa |
| Cơ bản | Mọi loại khác | Tên, mô tả ngắn, link tìm thêm |
| Để sau | Xe cộ | Làm đầy đủ khi hai loại đầu đã chạy tốt |

Bản đầu tiên nên là một đường đi trọn vẹn: chụp ảnh → nhận diện, sửa nếu sai → thông tin → BOM có đánh số → giá linh kiện và tiền công → mở link mua ở đối tác.

## 6. Rủi ro

| Rủi ro | Cách giảm |
|---|---|
| AI nhận sai model, nhất là khi chỉ nhìn hình dáng | Đọc tem nhãn, đưa vài khả năng, người dùng xác nhận |
| Ảnh bên trong máy thật rối hơn ảnh minh họa | Thử trên ảnh thật trước khi thiết kế database |
| Không có sẵn BOM cho mọi model | Bắt đầu với vài model, ghi rõ phần nào chưa có dữ liệu |
| Giá thay đổi liên tục | Ghi ngày cập nhật, về sau đối tác tự gửi giá |
| Hướng dẫn sửa sai gây nguy hiểm (điện, pin) | Chỉ dẫn nguồn tin cậy, luôn có cảnh báo an toàn |
| Nhận sai mã nên bán sai hàng | Khách xác nhận model, kiểm tra lắp vừa trước khi đặt mua |
| Khách nghi hệ thống khuyên mua để ăn hoa hồng | Xếp theo giá, ghi rõ khi có hoa hồng |
| Phạm vi quá lớn so với 2 người | Chốt bản đầu tiên thật nhỏ |
