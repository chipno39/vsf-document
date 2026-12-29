# Câu hỏi và quyết định

## 1. Cần hỏi mentor

| # | Câu hỏi | Vì sao cần biết |
|---|---|---|
| 1 | Tên DeepSnap đã được chưa? | Tên trước mentor chưa ưng |
| 2 | Nhận diện mọi thứ, còn BOM, giá, sửa chữa làm kỹ cho laptop/PC và điện thoại trước được không? | Quyết định lượng dữ liệu phải chuẩn bị |
| 3 | BOM là mọi bộ phận trong máy, hay chỉ món cần mua để sửa kèm tiền công? | Hai cách cần dữ liệu khác nhau |
| 4 | Bán hàng là làm thật hay demo với dữ liệu giả lập? | Ảnh hưởng thanh toán, pháp lý và nguồn dữ liệu |
| 5 | "Hướng dẫn người dùng" là hướng dẫn dùng hệ thống, hay hướng dẫn tự sửa đồ? | Đang làm cả hai, xem [bản nháp](06-huong-dan-nguoi-dung.md) |
| 6 | Hạn cuối của dự án là ngày nào? | Quyết định bản đầu tiên lớn đến đâu |

## 2. Chờ quyết định trong nhóm

| # | Việc | Đề xuất |
|---|---|---|
| 1 | Tên hệ thống | DeepSnap. Chưa thấy app nhận diện đồ vật nào trùng tên. Đã có [thư viện DeepSNAP của Stanford](https://github.com/snap-stanford/deepsnap) và công ty phần mềm [Deepsnap Softech](https://softwarefinder.com/software-development/deepsnap-softech), tên miền deepsnap.com đã có người đăng ký. Chưa tra nhãn hiệu |
| 2 | Tính năng mới | So máy trước và sau khi sửa, rã máy tính giá, kèm soi báo giá. Xem [tính năng mới](03-tinh-nang-moi.md) |
| 3 | Thứ tự làm hai cách bán | Dẫn link đối tác trước, rồi có đơn mới nhập. Xem [mô hình bán hàng](05-mo-hinh-ban-hang.md) |
| 4 | Ý nghĩa dấu (*) | Có phải là "làm sau" không? |
| 5 | Lịch sử có giữ ảnh không | Quy tắc cũ cấm lưu ảnh khách. Có thể chỉ lưu kết quả, hoặc giữ ảnh trên máy người dùng |
| 6 | AI trả lời câu hỏi | Quy tắc cũ chỉ cho AI đọc ảnh và viết lại lời giải thích. Câu "có lắp vừa không" vẫn nên do code kiểm tra |
| 7 | Nguồn giá | Quy tắc cũ là nhập tay, không dùng bot. Về sau đối tác tự gửi giá |

## 3. Nguồn dữ liệu và giấy phép

Dự án ban đầu là phi thương mại. Nay có bán hàng và hoa hồng, nên phải xin phép hoặc trả phí trước khi dùng các nguồn này trong bản bán thật.

| Nguồn | Dùng cho | Điều kiện |
|---|---|---|
| [iFixit API](https://www.ifixit.com/Developers) | Hướng dẫn sửa | Miễn phí khi phi thương mại, phải [ghi nguồn](https://www.ifixit.com/Info/Licensing). Thương mại từ 100 USD mỗi tháng. Không được dùng để huấn luyện AI |
| [BuildCores OpenDB](https://github.com/buildcores/buildcores-open-db) | Thông số linh kiện PC | CC BY-NC-SA 4.0, phải ghi nguồn. Thương mại phải xin phép. Không có giá |

## 4. Đã quyết định

| Ngày | Quyết định |
|---|---|
| 29/12/2026 | Chuyển tài liệu sang repo này. Hoàn thiện tài liệu xong mới viết code |
| 29/12/2026 | Hệ thống có bán hàng, theo hai cách: tự mua về bán lại, và đối tác bán để lấy % hoa hồng |
| 29/12/2026 | Cấu hình là một nhánh riêng, tách khỏi thông tin sản phẩm |
