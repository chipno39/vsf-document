# Tính năng mới đề xuất

Mentor yêu cầu nhóm tự nghĩ thêm tính năng mà các hệ thống tương tự chưa có. **Chưa chọn tính năng nào**, nên chưa đưa vào mindmap 11 nhánh. [Mindmap đề xuất](mindmap/de-xuat-top-down.png) đã đặt thử số 1 (nhánh 5) và số 7 (nhánh 12) để xem.

Hướng chung: **đi cùng món đồ suốt vòng đời**, từ lúc định mua, lúc hỏng, lúc sửa đến lúc bỏ đi, và bảo vệ người không rành ở từng bước.

| Lúc nào | Người dùng lo gì | Tính năng |
|---|---|---|
| Trước khi mua | Mua nhầm đồ kém, đồ khai sai | 4. Soi đồ cũ, 8. Chi phí về sau |
| Khi hỏng | Mua linh kiện về mà vẫn không chạy, bị báo giá cao | 6. Thử linh kiện trước khi mua, 2. Soi báo giá |
| Khi sửa | Bị tráo linh kiện, tháo ra không lắp lại được | 1. So trước và sau, 5. Nhớ các bước tháo |
| Khi bỏ đi | Bán xác máy bị ép giá | 7. Rã máy tính giá, 3. Ghép máy hỏng |

Nhóm tìm nhanh trên mạng ngày 28 và 29/12/2026, chủ yếu đọc phần giới thiệu, chưa dùng thử. "Chưa tìm thấy" không có nghĩa là chưa ai làm.

| # | Tính năng | Cách dùng | Gần giống nhất đã tìm thấy |
|---|---|---|---|
| 1 | So máy trước và sau khi sửa | Chụp bên trong trước khi giao máy và sau khi nhận lại. Hệ thống chỉ ra linh kiện nào khác | [RepairDesk](https://blog.repairdesk.co/2025/09/02/stop-false-claims-with-pre-post-images-at-your-repair-shop/) giúp tiệm lưu ảnh trước và sau. Chưa tìm thấy bên nào tự so linh kiện |
| 2 | Soi báo giá của tiệm | Chụp tờ báo giá, hệ thống so với BOM và giá tham khảo, chỉ ra mục cao bất thường | [KBB](https://www.kbb.com/repair-replace-car-advisor) làm cho ô tô. Chưa tìm thấy cho đồ điện tử |
| 3 | Ghép máy hỏng | Máy A hỏng màn, máy B cùng model hỏng main: ghép hai người để dùng lại linh kiện | Một [dự án sinh viên](https://devpost.com/software/conuhacks-ewaste) |
| 4 | Soi đồ cũ trước khi mua | So ảnh máy thật với bài đăng bán, chỉ ra chỗ không khớp | Ứng dụng kiểm tra phần cứng. Chưa tìm thấy bên nào so với bài đăng |
| 5 | Nhớ các bước tháo | Chụp mỗi bước tháo, hệ thống nhắc lắp lại theo thứ tự ngược | iFixit có hướng dẫn soạn sẵn. Chưa tìm thấy bên nào ghi theo máy của người dùng |
| 6 | Thử linh kiện trước khi mua | Mượn món còn tốt ở đối tác, đặt cọc, cắm thử. Máy chạy lại thì mới mua | Thợ vẫn dùng cách [thay thử món còn tốt](https://forum.digikey.com/t/part-failure-vertification-a-b-a-swap-method/701). Chưa tìm thấy dịch vụ cho người dùng mượn |
| 7 | Rã máy tính giá | Chụp máy hỏng, đánh dấu món còn tốt. Hệ thống so bán cả xác với bán từng món | [Chợ Tốt](https://www.chotot.com/kinh-nghiem/ban-xac-laptop-bao-nhieu-tien.html) có bài về giá xác laptop. Chưa tìm thấy công cụ tính theo từng món |
| 8 | Chi phí về sau | Trước khi mua, xem model này hay hỏng gì, thay hết bao nhiêu | [Which?](https://www.which.co.uk/news/article/buy-it-to-last-tech-brands-aiJfY2U8WYBI) có khảo sát độ bền. Chưa tìm thấy bên gắn với giá thay linh kiện ở Việt Nam |

## Đề xuất: số 1 và số 7 làm điểm nhấn, số 2 đi kèm

| # | Mới lạ | Dễ demo | Cần thêm gì |
|---|---|---|---|
| 1. So trước và sau khi sửa | Cao | Dễ | Ảnh thật bên trong máy |
| 7. Rã máy tính giá | Cao | Dễ | Giá linh kiện cũ, nhập tay cho vài model |
| 2. Soi báo giá | Vừa | Dễ | Giá sửa tham khảo |
| 4. Soi đồ cũ | Vừa | Vừa | Bài đăng bán để so |
| 6. Thử linh kiện | Cao | Khó | Đối tác cho mượn, quy định đặt cọc |
| 8. Chi phí về sau | Vừa | Khó | Dữ liệu hỏng hóc theo model |
| 5. Nhớ các bước tháo | Vừa | Vừa | Thử khi tháo máy thật |
| 3. Ghép máy hỏng | Vừa | Khó | Phải có đông người dùng |

### Số 7: rã máy tính giá

- Nối với bán hàng: DeepSnap hoặc đối tác mua lại món còn tốt, thành **nguồn hàng linh kiện đã qua sử dụng**.
- Cách tính: tổng giá món còn tốt, trừ công tháo và phí bán, rồi so với giá bán cả xác.
- Dùng lại BOM và bảng giá, phần tính do code làm, không cần AI.
- **Giới hạn:** ảnh không cho biết linh kiện còn chạy hay không, nên giá chỉ là ước tính đến khi được kiểm tra. Phải nhắc xóa dữ liệu, đăng xuất tài khoản, và không mua máy không rõ nguồn gốc. Pin cũ phải xử lý riêng.

### Số 1: so máy trước và sau khi sửa

**Lý do**

- Báo chí từng viết về việc bị tráo linh kiện khi đi sửa: [VnExpress](https://vnexpress.net/sua-va-bao-hanh-hang-it-de-bi-luoc-1476141.html) và [VietNamNet](https://vietnamnet.vn/nguy-co-bi-trao-do-ve-benhnbspkhi-sua-pc-i312692.html). Hai bài này đã cũ (2006 và 2008), nên phải hỏi người dùng thật trước khi dựa vào.
- Dùng lại nhận diện, đánh số và BOM đã có trong danh sách tính năng.
- Dễ demo: đổi một thanh RAM rồi chụp lại.
- Số 2 có thể giúp có giá sửa thực tế, nếu người dùng đồng ý góp báo giá đã che thông tin cá nhân.

**Giới hạn**

- Chỉ so được thứ nhìn thấy trên ảnh. Tem có thể bị bóc và dán lại.
- Không phải máy nào người dùng cũng tự mở được, và mở máy có thể ảnh hưởng bảo hành.
- Hệ thống chỉ báo "khác", "giống" hoặc "không nhìn rõ". **Không kết luận tiệm gian lận.**

### Số 6: nếu làm thì chỉ cho mượn món cắm rời

RAM, SSD, sạc. Không cho mượn nguồn, mainboard hay pin, vì máy đang chập có thể làm hỏng luôn món mượn.

## Đã có bên làm, không nên coi là ý mới

- **Gần hệ thống của nhóm nhất: [FixBot của iFixit](https://www.ifixit.com/go/fixbot).** Chụp ảnh là nhận ra thiết bị, đoán lỗi, tìm linh kiện, chỉ cách thay, có hướng dẫn bằng giọng nói. Phải chuẩn bị câu trả lời "khác gì FixBot?".
- Đăng ảnh để nhiều nơi báo giá: [Quote It](https://apps.apple.com/app/id1460305884), [Bark](https://www.bark.com/en/gb/phone-or-tablet-repair).
- Chụp món gãy rồi tạo file in 3D: [Polycam](https://bgr.com/2159751/free-app-duplicates-anything-with-3d-printer-polycam/), [Meshy](https://www.meshy.ai/tutorials/how-to-3d-print-car-parts).
- Hộ chiếu thiết bị, quét QR xem lịch sử sửa: [Arianee](https://www.arianee.com/en/platform/passport-portal), [Apkudo](https://apkudo.com/post/apkudo-launches-industry-first-digital-device-platform-to-power-trusted-data-and-circular-device-ecosystems).
- Xem linh kiện nào đã thay: [iPhone có sẵn](https://support.apple.com/en-us/HT212878) cho một số bộ phận.
- Chụp đồ hỏng rồi hiện hình bung linh kiện và các bước sửa: dự án hackathon [RePair](https://devpost.com/software/repair-3ev5qf).
- Chụp đồ hỏng để nhận hướng dẫn sửa: nhiều app trên App Store, như [HandyAI](https://apps.apple.com/us/app/-/id6757127198). Một số app còn giới thiệu có ước tính chi phí.
