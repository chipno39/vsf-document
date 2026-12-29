# DeepSnap (tên nháp)

Chụp một món đồ để biết đó là gì, bên trong có những linh kiện nào, giá bao nhiêu, sửa thế nào, rồi mua luôn từ DeepSnap hoặc đối tác.

Repo này **chỉ chứa tài liệu**. Tài liệu được duyệt xong mới viết code, ở một repo khác.

## Đọc theo thứ tự

| # | Tài liệu | Nội dung | Trạng thái |
|---|---|---|---|
| 1 | [Tổng quan](docs/01-tong-quan.md) | Vấn đề, người dùng, phạm vi, rủi ro | Nháp |
| 2 | [Mindmap](docs/mindmap/mindmap.png) ([file XMind](docs/mindmap/mindmap.xmind)) | 11 nhánh lớn và chi tiết | Nháp, chờ mentor duyệt tầng cao nhất |
| 3 | [Danh sách tính năng](docs/02-tinh-nang.md) | Mô tả từng tính năng trong mindmap | Nháp |
| 4 | [Tính năng mới đề xuất](docs/03-tinh-nang-moi.md) | Ý riêng của nhóm, so với hệ thống đã có | Chờ chọn |
| 5 | [Câu hỏi và quyết định](docs/04-cau-hoi-va-quyet-dinh.md) | Việc chưa chốt và việc đã chốt | Cập nhật liên tục |
| 6 | [Mô hình bán hàng](docs/05-mo-hinh-ban-hang.md) | Tự bán, đối tác bán lấy hoa hồng, quy định | Nháp |
| 7 | [Hướng dẫn người dùng](docs/06-huong-dan-nguoi-dung.md) | Lần đầu vào, cách chụp, tự thay linh kiện | Nháp, chờ hỏi mentor |
| 8 | [Giao diện](docs/07-giao-dien.md) | Chia 30 màn hình cho hai người, quy ước chung cho điện thoại và máy tính | Đề xuất, chờ hai người thống nhất |

Cách làm việc chung: [AGENTS.md](AGENTS.md). Góp ý: [docs/gop-y](docs/gop-y/README.md).

## Các bước đến khi viết code

Xong bước trên và được duyệt thì mới làm bước dưới.

1. Tổng quan và 11 nhánh lớn của mindmap. **← đang ở đây**
2. Chốt tính năng của bản đầu tiên, tính năng mới, cách bán hàng và tên hệ thống.
3. User story và use case cho bản đầu tiên.
4. Information Architecture: các màn hình và cách đi giữa chúng.
5. Thử nhận diện trên ảnh thật, để biết AI làm được đến đâu.
6. Thiết kế database.
7. Kiến trúc theo C4 và thiết kế API.
8. Viết code.
