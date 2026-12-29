# Tính năng mới đề xuất

Mentor yêu cầu nhóm tự nghĩ thêm tính năng mà các hệ thống tương tự chưa có. **Chưa chọn tính năng nào**, nên chưa đưa vào mindmap.

Hướng chung: bảo vệ người không rành khi mang đồ đi sửa hoặc mua đồ cũ.

Nhóm tìm nhanh trên mạng ngày 28/12/2026, chủ yếu đọc phần giới thiệu, chưa dùng thử. "Chưa tìm thấy" không có nghĩa là chưa ai làm.

| # | Tính năng | Cách dùng | Gần giống nhất đã tìm thấy |
|---|---|---|---|
| 1 | So máy trước và sau khi sửa | Chụp bên trong trước khi giao máy và sau khi nhận lại. Hệ thống chỉ ra linh kiện nào khác | [RepairDesk](https://blog.repairdesk.co/2025/09/02/stop-false-claims-with-pre-post-images-at-your-repair-shop/) giúp tiệm lưu ảnh trước và sau. Chưa tìm thấy bên nào tự so linh kiện |
| 2 | Soi báo giá của tiệm | Chụp tờ báo giá, hệ thống so với BOM và giá tham khảo, chỉ ra mục cao bất thường | [KBB](https://www.kbb.com/repair-replace-car-advisor) làm cho ô tô. Chưa tìm thấy cho đồ điện tử |
| 3 | Ghép máy hỏng | Máy A hỏng màn, máy B cùng model hỏng main: ghép hai người để dùng lại linh kiện | Một [dự án sinh viên](https://devpost.com/software/conuhacks-ewaste) |
| 4 | Soi đồ cũ trước khi mua | So ảnh máy thật với bài đăng bán, chỉ ra chỗ không khớp | Ứng dụng kiểm tra phần cứng. Chưa tìm thấy bên nào so với bài đăng |
| 5 | Nhớ các bước tháo | Chụp mỗi bước tháo, hệ thống nhắc lắp lại theo thứ tự ngược | iFixit có hướng dẫn soạn sẵn. Chưa tìm thấy bên nào ghi theo máy của người dùng |

## Đề xuất: lấy số 1 làm điểm nhấn, số 2 đi kèm

**Lý do**
- Vấn đề có thật ở Việt Nam: [VnExpress](https://vnexpress.net/sua-va-bao-hanh-hang-it-de-bi-luoc-1476141.html) và [VietNamNet](https://vietnamnet.vn/nguy-co-bi-trao-do-ve-benhnbspkhi-sua-pc-i312692.html) từng viết về việc bị tráo linh kiện khi đi sửa.
- Dùng lại nhận diện, đánh số và BOM đã có trong danh sách tính năng.
- Dễ demo: đổi một thanh RAM rồi chụp lại.
- Số 2 có thể giúp có giá sửa thực tế, nếu người dùng đồng ý góp báo giá đã che thông tin cá nhân.

**Giới hạn của số 1**
- Chỉ so được thứ nhìn thấy trên ảnh. Tem có thể bị bóc và dán lại.
- Không phải máy nào người dùng cũng tự mở được, và mở máy có thể ảnh hưởng bảo hành.
- Hệ thống chỉ báo "khác", "giống" hoặc "không nhìn rõ". **Không kết luận tiệm gian lận.**

## Đã có bên làm, không nên coi là ý mới

- Hộ chiếu thiết bị, quét QR xem lịch sử sửa: [Arianee](https://www.arianee.com/en/platform/passport-portal), [Apkudo](https://apkudo.com/post/apkudo-launches-industry-first-digital-device-platform-to-power-trusted-data-and-circular-device-ecosystems).
- Xem linh kiện nào đã thay: [iPhone có sẵn](https://support.apple.com/en-us/HT212878) cho một số bộ phận.
- Chụp đồ hỏng rồi hiện hình bung linh kiện và các bước sửa: dự án hackathon [RePair](https://devpost.com/software/repair-3ev5qf).
- Chụp đồ hỏng để nhận hướng dẫn sửa: nhiều app trên App Store, như [HandyAI](https://apps.apple.com/us/app/-/id6757127198). Một số app còn giới thiệu có ước tính chi phí.
