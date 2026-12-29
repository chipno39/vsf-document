# Mô hình bán hàng

Bản nháp ngày 29/12/2026. Người dùng chụp ảnh, tìm ra món đồ hoặc linh kiện, rồi **mua luôn** trên DeepSnap. Có hai cách bán.

## 1. Hai cách bán

| | A. Tự bán | B. Đối tác bán |
|---|---|---|
| Cách làm | DeepSnap mua hàng từ nguồn khác rồi bán lại | Đối tác bán, DeepSnap nhận % hoa hồng |
| Ai chịu trách nhiệm với khách | DeepSnap | Đối tác, DeepSnap hỗ trợ khiếu nại |
| Tiền thu được | Giá bán trừ giá nhập và chi phí | Giá đơn × tỷ lệ hoa hồng |
| Việc phải làm | Tìm nguồn, thu tiền, giao hàng, đổi trả, bảo hành | Tìm đối tác, chuyển khách hoặc đơn, đối soát |
| Rủi ro lớn nhất | Hàng tồn, giao sai món, lỗ khi đổi trả | Hoa hồng thấp, đối tác giao hàng kém |

Mỗi cách có hai mức:

- **A1. Có đơn mới nhập:** khách đặt rồi mới mua từ nguồn. Không cần kho, nhưng khách phải chờ và giá nhập có thể đổi.
- **A2. Nhập sẵn:** giữ sẵn món bán chạy như pin, RAM, SSD. Giao nhanh, nhưng cần vốn và kho.
- **B1. Dẫn link:** mở trang đối tác, có đơn thì nhận hoa hồng (tiếp thị liên kết).
- **B2. Bán ngay trên DeepSnap:** đối tác đăng hàng, khách đặt và trả tiền trên DeepSnap.

## 2. Luồng mua hàng

1. Khách chụp ảnh, hệ thống nhận ra món.
2. **Khách xác nhận đúng model.** Với linh kiện, hệ thống kiểm tra có lắp vừa máy không.
3. Hệ thống hiện các nơi bán, ghi rõ "DeepSnap bán" hay "Đối tác bán", kèm giá và ngày cập nhật.
4. Khách chọn và đặt mua.
   - DeepSnap bán: tạo đơn, nhập hàng nếu chưa có sẵn, giao cho khách.
   - Đối tác bán: mở trang đối tác (B1) hoặc chuyển đơn cho họ (B2).
5. Khách nhận hàng. Hết hạn đổi trả thì mới tính hoa hồng hoặc tiền lãi.

Bước 2 là bắt buộc: AI nhận sai một chữ trong mã linh kiện là giao sai hàng, và người chịu chi phí đổi trả là bên bán.

## 3. Ví dụ tính tiền

Các con số là **giả định** để hiểu cách tính. Món đồ giá 1.000.000đ:

| | A. Tự bán | B. Hoa hồng 3% |
|---|---|---|
| Khách trả | 1.000.000đ | 1.000.000đ cho đối tác |
| Giá nhập | 850.000đ | 0đ |
| Giao hàng, phí thanh toán, dự phòng đổi trả | 70.000đ | 0đ |
| **Còn lại** | **80.000đ** | **30.000đ** |

## 4. Mức hoa hồng tham khảo

Hoa hồng đồ công nghệ thường thấp, nên không nên coi là nguồn thu lớn lúc đầu.

| Chương trình | Mức | Nguồn |
|---|---|---|
| Shopee, máy tính và laptop | 5,4% khách mới, 1,1% khách cũ | [Bài của Sforum](https://cellphones.com.vn/sforum/shopee-affiliate), không phải bảng chính thức |
| Lazada | Hoa hồng gốc cao nhất 100.000đ khi trên 300 đơn mỗi tháng, 30.000đ khi ít hơn | [Lazada](https://www.lazada.vn/blog/cap-nhat-hoa-hong-goc-lazada-affiliates/), áp dụng từ 25/06/2024, có thể đã đổi |

Đối tác ký trực tiếp có thể thỏa thuận mức khác. Tiệm sửa có thể trả hoa hồng theo tiền công, nhóm chưa hỏi tiệm nào.

## 5. Quy định cần biết

Theo Điều 14 [Luật Thương mại điện tử 2025](https://ketoananpha.vn/luat-thuong-mai-dien-tu), hiệu lực từ 01/07/2026. Đây là cách nhóm tự đọc, không phải ý kiến pháp lý.

| Cách bán | Yêu cầu trước khi vận hành |
|---|---|
| A. Tự bán, có đặt hàng trực tuyến | Phải **thông báo** với cơ quan nhà nước |
| B2. Đối tác bán ngay trên DeepSnap | Phải là **pháp nhân** và **đăng ký**; phải xác thực người bán |
| B1. Dẫn link | Phải minh bạch về vai trò, đường dẫn, mã giới thiệu ([Bộ Công Thương](https://moit.gov.vn/tin-tuc/bo-cong-thuong-pho-bien-luat-thuong-mai-dien-tu-va-nghi-dinh-so-248-2026-nd-cp.html)). Có thuộc diện đăng ký không: chưa rõ |

Bản demo với dữ liệu giả lập, không thu tiền thật, là cách an toàn trong thời gian thực tập.

## 6. Giữ lòng tin của khách

DeepSnap vừa tư vấn vừa kiếm tiền từ việc bán, nên dễ bị nghi là khuyên mua để ăn hoa hồng. Đề xuất:

- Xếp nơi bán theo giá và tình trạng hàng, không ưu tiên hàng DeepSnap bán hay đối tác trả hoa hồng cao.
- Ghi rõ khi DeepSnap được nhận hoa hồng.
- Phần "nên sửa hay mua mới" tính bằng chi phí, không tính đến lợi nhuận của DeepSnap.

## 7. Thứ tự làm đề xuất (chưa chốt)

1. **B1. Dẫn link đối tác:** ít việc nhất, chạy được ngay cả khi chưa có hàng.
2. **A1. Có đơn mới nhập**, cho vài linh kiện phổ biến của laptop và điện thoại.
3. **B2. Đối tác bán trên DeepSnap**, khi đã có đối tác và đủ điều kiện pháp lý.
4. **A2. Nhập sẵn**, khi biết món nào bán chạy.
