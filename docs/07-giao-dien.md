# DeepSnap: chia việc UI/UX và quy ước giao diện chung

Bản đề xuất, 29/12/2026. Hai người đọc, sửa và cùng đồng ý rồi mới vẽ.
Dựa trên [mindmap đề xuất 12 F1, 80 F2](mindmap/de-xuat-top-down.png) ([file XMind](mindmap/de-xuat-top-down.xmind)), bản nháp, chờ mentor duyệt. F1 là nhánh lớn, F2 là mục bên trong. Bản này khác mindmap 11 nhánh đang dùng cho `02-tinh-nang.md`; chốt bản nào thì cập nhật bản kia.

## 1. Hướng làm

- **Lấy chụp ảnh làm trung tâm, không làm kiểu sàn thương mại điện tử.** Mở ra là chụp được ngay. Mua, bán lại chỉ hiện sau khi đã biết món đồ là gì. Trang chủ không bày sản phẩm và quảng cáo giảm giá.
- **Một website, hai cách trình bày.** Điện thoại dùng khi đang đứng trước món đồ: chụp, xác nhận, tìm tiệm, bán đồ cũ. Máy tính dùng khi ngồi xuống làm kỹ: xem BOM, sửa theo hướng dẫn, so giá, quản trị.
- **Chia theo luồng, không chia theo thiết bị.** Mỗi người làm cả bản điện thoại và bản máy tính cho phần của mình: một người phần A, một người phần B.
- Người dùng sửa và mua được trên cả hai thiết bị. Riêng quản trị và nhập hàng trên điện thoại chỉ cần xem.
- **Mở tiếp trên máy tính:** chụp bằng điện thoại, quét QR, xem đúng món đó trên máy tính. Mục này chưa có trong mindmap, đề nghị thêm vào nhánh 7.

## 2. Phần A: chụp và hiểu món đồ

Nhánh 1, 2, 4, 6, 7, 10 và một nửa nhánh 8. Tổng 15 màn hình.

| Mã | Màn hình | Đợt | F2 gồm | Điện thoại | Máy tính |
|---|---|---|---|---|---|
| A01 | Giới thiệu lần đầu | 2 | Giới thiệu lần đầu | 3 màn vuốt ngang, bỏ qua được | 1 khung giới thiệu trên trang chủ |
| A02 | Trang chủ, chụp ảnh | 1 | Chụp ảnh; Quay video; Tải ảnh, video có sẵn; Quét mã vạch, tem nhãn; Cách chụp để thấy linh kiện | Nút chụp to ở giữa, camera toàn màn hình | Ô kéo thả ảnh, kèm mã QR để chụp bằng điện thoại |
| A03 | Chọn món cần tra | 1 | Chọn món cần tra | Chạm vào món trên ảnh | Bấm trên ảnh hoặc chọn ở danh sách bên phải |
| A04 | Xác nhận món | 1 | Nhận diện món đồ; Chọn lại khi nhận sai; Dịch chữ trên ảnh | Vài khả năng dạng thẻ, một nút Đúng rồi | Ảnh bên trái, các khả năng bên phải |
| A05 | Thông tin sản phẩm | 1 | Tên, hãng, model; Thông số, cấu hình; Món tương tự, phiên bản khác; Tài liệu của hãng; Đánh giá, nhận xét | Một cột, thông số thu gọn | Hai cột, thông số hiện đủ dạng bảng |
| A06 | Bóc tách linh kiện (BOM) | 1 | Đánh số trên ảnh; Bảng BOM; Đi sâu từng cụm; Nhắc chụp chỗ thấy linh kiện; Xem số trực tiếp trên camera; Cảnh báo linh kiện không khớp; Linh kiện bên trong | Ảnh ở trên, danh sách số ở dưới | Ảnh bên trái, bảng BOM bên phải; rê chuột vào dòng thì số trên ảnh sáng lên |
| A07 | Thẻ linh kiện (điểm bàn giao) | 1 | Mở thẻ linh kiện | Thẻ trượt lên từ dưới | Khung bên phải, ảnh vẫn nhìn thấy |
| A08 | Hỏi đáp | 2 | Hỏi về món vừa chụp; Hỏi về một linh kiện; Câu hỏi gợi ý; Gửi thêm ảnh | Toàn màn hình, có nút nói | Khung chat bên phải, ảnh bên trái |
| A09 | Hỏi cộng đồng | 3 | Hỏi cộng đồng | Danh sách câu hỏi | Danh sách và nội dung trên cùng màn |
| A10 | Lịch sử, món đã lưu | 2 | Xem lại lịch sử; Lưu món quan tâm | Danh sách thẻ | Lưới thẻ, có bộ lọc |
| A11 | Chia sẻ, xuất file, mở tiếp | 2 | Chia sẻ kết quả; Xuất BOM, báo giá sửa | Bảng chia sẻ của máy; nút Mở tiếp trên máy tính | Xem trước file rồi tải, in |
| A12 | Tài khoản, cài đặt | 2 | Tài khoản; Cài đặt | Danh sách mục | Menu trái, nội dung phải |
| A13 | Trợ giúp | 3 | Câu hỏi thường gặp; Liên hệ, góp ý, báo lỗi | Danh sách mở ra, thu vào | Có ô tìm và mục lục bên trái |
| A14 | Quản trị danh mục, BOM | 3 | Danh mục sản phẩm; BOM và linh kiện | Chỉ xem | Bảng, bộ lọc, form sửa |
| A15 | Quản trị chất lượng, người dùng | 3 | Duyệt báo sai; Thống kê; Người dùng và phân quyền | Chỉ xem | Bảng và biểu đồ |

## 3. Phần B: sửa, mua và bán

Nhánh 3, 5, 9, 11, 12 và một nửa nhánh 8. Tổng 15 màn hình.

| Mã | Màn hình | Đợt | F2 gồm | Điện thoại | Máy tính |
|---|---|---|---|---|---|
| B01 | Nơi bán, so giá | 1 | Xem nơi bán; So sánh giá; Lọc loại hàng; Mở link mua; Theo dõi giá; Khuyến mãi, mã giảm giá | Thẻ từng nơi bán, rẻ nhất ở trên | Bảng nhiều cột, bộ lọc bên trái |
| B02 | Giỏ hàng, thanh toán | 2 | Mua ngay trên hệ thống | Từng bước một màn | Form bên trái, tóm tắt đơn bên phải |
| B03 | Đơn hàng | 2 | Theo dõi đơn hàng | Danh sách, dòng trạng thái | Bảng đơn và chi tiết |
| B04 | Tìm món hỏng | 2 | Tìm món hỏng | Chụp chỗ hỏng, chọn triệu chứng | Tải ảnh, form triệu chứng đầy đủ |
| B05 | Chi phí và lựa chọn | 1 | Chi phí sửa ước tính; Nên sửa hay mua mới | 3 thẻ: tự sửa, ra tiệm, mua mới | 3 cột so cạnh nhau |
| B06 | Hướng dẫn sửa từng bước | 1 | Hướng dẫn sửa | Mỗi màn một bước, chữ to, nút Tiếp lớn | Danh sách bước bên trái, ảnh lớn ở giữa, dụng cụ và cảnh báo bên phải |
| B07 | Tìm tiệm, đặt lịch | 2 | Tìm tiệm sửa gần; Đặt lịch, gọi thợ | Danh sách và bản đồ, nút gọi | Bản đồ lớn, bảng so tiền công |
| B08 | Theo dõi sửa chữa | 2 | Theo dõi tiến độ sửa; So ảnh trước và sau khi sửa; Bảo hành, khiếu nại | Dòng trạng thái, chụp ảnh sau khi sửa | Hai ảnh lớn đặt cạnh nhau |
| B09 | Định giá đồ cũ | 2 | Chụp để định giá; So các cách bán; Chọn người mua | Chụp rồi hiện giá tạm tính | So các cách bán dạng cột |
| B10 | Giao dịch thu mua | 2 | Chuẩn bị trước khi bán; Giao nhận và kiểm tra; Xác minh nguồn gốc | Danh sách việc cần đánh dấu | Danh sách việc và trạng thái giao dịch |
| B11 | Đối tác: hồ sơ, bảng giá | 3 | Hồ sơ cửa hàng, tiệm sửa; Đăng giá và tình trạng hàng; Đăng tiền công sửa | Sửa nhanh giá, còn hàng | Bảng nhập nhiều dòng |
| B12 | Đối tác: yêu cầu của khách | 3 | Nhận yêu cầu, báo giá; Xem lượt quan tâm | Thông báo, trả lời nhanh | Danh sách yêu cầu và biểu đồ |
| B13 | Quản trị giá, đơn hàng | 3 | Giá, nơi bán, tiền công; Đơn hàng và đối soát | Chỉ xem | Bảng, bộ lọc, form sửa |
| B14 | Quản trị duyệt nội dung | 3 | Link hướng dẫn sửa; Duyệt đối tác; Kiểm duyệt đánh giá, hỏi đáp | Chỉ xem | Danh sách chờ duyệt và nội dung |
| B15 | Nhập hàng, bán lại | 3 | Nguồn hàng; Cách nhập hàng; Tính giá bán; Xử lý đơn, giao hàng; Đổi trả, bảo hành; Phân loại sau khi mua | Chỉ xem | Bảng, form nhập hàng |

## 4. Điểm bàn giao: thẻ linh kiện (A07)

Phần A kết thúc ở thẻ này. Phần B bắt đầu từ ba nút **Sửa**, **Mua**, **Bán lại** trên thẻ. Hai người vẽ thẻ này cùng nhau.

Thẻ luôn có đủ:

- Số trên ảnh và ảnh cắt của linh kiện
- Tên, hãng, model, số lượng
- Trạng thái: "AI đoán" hoặc "Bạn đã xác nhận"
- Giá tham khảo, kèm nguồn và ngày cập nhật
- Cảnh báo, nếu linh kiện không khớp cấu hình
- Bốn mục: thông tin, nơi mua, cách sửa, sản phẩm tương tự

Linh kiện mới ở trạng thái "AI đoán" thì phải xác nhận trước khi mua, đặt sửa hoặc bán.

## 5. Quy ước chung để hai phần giống nhau

### 5.1 Khung màn hình

| | Điện thoại | Máy tính |
|---|---|---|
| Khổ vẽ | 390 x 844 | 1440 x 900 |
| Áp dụng khi | Rộng dưới 1024 px | Từ 1024 px |
| Lề hai bên | 16 px | Nội dung rộng tối đa 1200 px, căn giữa |
| Menu | Thanh dưới, 5 mục: Trang chủ, Lịch sử, **Chụp**, Đơn và lịch hẹn, Tài khoản | Thanh trên, cùng 5 mục và cùng thứ tự; nút Chụp đổi thành Tải ảnh |
| Chi tiết mở ở đâu | Thẻ trượt lên từ dưới | Khung bên phải, rộng 400 px |
| Nút chính | Dưới cùng, rộng hết màn | Góc phải dưới của khung nội dung |

Trang đối tác và quản trị trên máy tính dùng menu dọc bên trái.

### 5.2 Màu

| Dùng cho | Mã màu |
|---|---|
| Nút chính, link, mục đang chọn | `#0F766E`, chữ trắng |
| Số đánh trên ảnh | Nền `#F5B301`, chữ `#1D2433` |
| Chữ chính | `#1D2433` |
| Chữ phụ | `#475067` |
| Nền trang, nền thẻ | `#F5F7F8`, `#FFFFFF` |
| Viền | `#D9DEE5` |
| Thành công | `#15803D` |
| Cảnh báo | Nền `#FFF6D6`, chữ `#7A4B00` |
| Lỗi, xóa | `#B42318` |

Mỗi màu một nghĩa. Vàng đậm chỉ dùng cho số trên ảnh. Trạng thái luôn có chữ hoặc biểu tượng đi kèm, không chỉ dùng màu.

### 5.3 Chữ, khoảng cách, bo góc

- Font: **Be Vietnam Pro** cho toàn bộ.
- Cỡ chữ: 28 tiêu đề trang, 20 tiêu đề mục, 16 nội dung, 14 chữ phụ. Không dùng cỡ nhỏ hơn 14.
- Khoảng cách chỉ dùng: 4, 8, 12, 16, 24, 32, 48 px.
- Bo góc: 8 px cho nút và ô nhập, 12 px cho thẻ, 16 px cho khung trượt.
- Nút cao 48 px. Vùng chạm trên điện thoại không nhỏ hơn 44 x 44 px.
- Biểu tượng: một bộ duy nhất, đề xuất **Lucide**, nét 2 px.

### 5.4 Thành phần vẽ một lần, dùng lại

| Thành phần | Ai vẽ bản gốc |
|---|---|
| Nút (chính, phụ, xóa), ô nhập, ô chọn | Người làm phần B |
| Thẻ nơi bán, thẻ tiệm sửa, dòng trạng thái | Người làm phần B |
| Bảng, bộ lọc, phân trang | Người làm phần B |
| Thanh menu điện thoại, thanh menu máy tính | Người làm phần A |
| Số trên ảnh, khung ảnh có đánh số | Người làm phần A |
| Khung trượt, khung bên phải, thông báo | Người làm phần A |
| Thẻ linh kiện | Cả hai |

Không tự vẽ lại thành phần đã có. Cần kiểu mới thì hỏi người giữ bản gốc.

### 5.5 Từ dùng trên màn hình

| Dùng | Không dùng |
|---|---|
| Linh kiện | Phụ tùng, bộ phận, component |
| Món đồ | Vật thể, thiết bị, sản phẩm (khi nói về đồ của người dùng) |
| Danh sách linh kiện (BOM) | Chỉ ghi BOM |
| Tiệm sửa | Cửa hàng sửa chữa, trung tâm |
| Nơi bán | Shop, nhà cung cấp |
| Giá tham khảo | Giá, giá chuẩn |
| Tiền công | Phí dịch vụ, labor cost |
| Bán lại | Thanh lý, thu mua (với người dùng) |

Gọi người dùng là "bạn". Tên nút là động từ: Chụp ảnh, Xác nhận, Xem nơi bán. Tiền viết `1.250.000đ`, ngày viết `29/12/2026`.

### 5.6 Trạng thái mà màn hình nào cũng phải có

1. **Đang tải:** khung xám đúng hình nội dung.
2. **Chưa có gì:** một câu giải thích và một nút để làm tiếp.
3. **Lỗi:** nói chuyện gì xảy ra và cách xử lý, có nút Thử lại.
4. **AI chưa chắc:** đưa vài khả năng để chọn, không khẳng định.
5. **Bình thường:** có dữ liệu mẫu.

### 5.7 Dữ liệu mẫu chung

Cả hai vẽ cùng một ví dụ: **một chiếc laptop đã mở nắp đáy, có 5 linh kiện đánh số**.

1. Pin
2. RAM
3. SSD
4. Quạt tản nhiệt
5. Card Wi-Fi

Kịch bản: quạt kêu to, cần thay quạt. Giá trong bản vẽ là số ví dụ và phải ghi chữ "giá ví dụ". Ảnh dùng ảnh tự chụp hoặc ảnh được phép dùng, che số seri.

### 5.8 Đặt tên khung vẽ

`Mã_TênMàn_ThiếtBị_TrạngThái`, ví dụ `A06_BOM_DienThoai_BinhThuong`, `B01_SoGia_MayTinh_Loi`.

## 6. Cách làm chung

- **Một file thiết kế duy nhất trên Figma** (chủ dự án chọn ngày 29/12/2026), để trong nhóm chung chứ không để trong Drafts, gồm 3 trang (bản miễn phí của Figma giới hạn 3 trang mỗi file): Quy ước chung và luồng chính, Phần A, Phần B.
- Đổi màu, chữ hoặc thành phần chung: báo người kia trước, sửa ở trang đầu tiên, không sửa riêng trong màn của mình.
- Bất đồng thì chủ dự án quyết định.
- Vẽ khung xám trước, hai người đồng ý bố cục rồi mới tô màu.

| Đợt | Làm gì | Xong khi |
|---|---|---|
| 0 | Quy ước chung, thành phần gốc, thẻ linh kiện | Cả hai cùng đồng ý |
| 1 | Luồng chính: A02 đến A07, B01, B05, B06, đủ hai thiết bị | Bấm thử được từ Chụp đến Sửa hoặc Mua; mentor đã xem |
| 2 | Phần còn lại của người dùng | Đổi chéo kiểm tra xong |
| 3 | Đối tác, quản trị, nhập hàng, trợ giúp, cộng đồng | Đổi chéo kiểm tra xong |

Trong lúc chờ mentor duyệt mindmap, chỉ làm đợt 0 và khung xám của đợt 1.

## 7. Kiểm tra chéo trước khi coi là xong

- [ ] Có đủ bản điện thoại và bản máy tính
- [ ] Đúng màu, cỡ chữ, khoảng cách ở mục 5
- [ ] Dùng thành phần gốc, không vẽ lại
- [ ] Đúng từ ở mục 5.5
- [ ] Có đủ 5 trạng thái
- [ ] Dùng dữ liệu mẫu chung
- [ ] Đi từ màn của A sang màn của B không thấy khác kiểu
- [ ] Đặt màn điện thoại cạnh màn máy tính vẫn nhận ra cùng một sản phẩm

## 8. Cần hai người chốt trước khi vẽ

1. Cách chia ở mục 2 và 3
2. Màu, font, bộ biểu tượng
3. 5 mục trên menu
4. Ai tạo file Figma (đề xuất: chủ dự án tạo rồi mời thành viên kia)
