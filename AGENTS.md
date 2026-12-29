# AGENTS.md: Quy tắc làm việc trong repo này

Áp dụng cho cả hai thành viên và mọi công cụ AI họ dùng. Người quyết định cuối cùng về việc chung: chủ dự án.

## 1. Giai đoạn hiện tại

- Chỉ làm tài liệu. **Không viết code** trong repo này.
- Mentor duyệt từng tầng: các nhánh lớn trước, được duyệt mới đi sâu vào nhánh nhỏ.
- Không ghi một điều là "đã chốt" khi chưa có trong bảng quyết định ở `docs/04-cau-hoi-va-quyet-dinh.md`.

## 2. Viết tài liệu

- Tiếng Việt, câu ngắn, người không rành kỹ thuật đọc cũng hiểu.
- Số liệu và nhận xét về hệ thống khác phải có link nguồn. Chưa tự kiểm tra thì ghi rõ.
- Viết "nhóm chưa tìm thấy", không viết "chưa ai làm".
- Mindmap và `docs/02-tinh-nang.md` phải khớp nhau. Sửa một bên thì sửa cả bên kia.
- `mindmap.xmind` là file nhị phân, Git không gộp được: mỗi lúc chỉ một người sửa, báo người kia trước.

## 3. Bảo mật và dữ liệu

- **Không bao giờ** ghi API key, mật khẩu, token vào repo.
- Không đưa lên repo: ghi âm cuộc họp, ảnh chụp máy của người khác, IMEI, số điện thoại, thông tin nội bộ của công ty.
- Không viết bot lấy dữ liệu từ website cửa hàng. Không lấy ảnh hay mô tả sản phẩm của cửa hàng.
- Phát hiện bí mật bị lộ: dừng việc đang làm và báo ngay cho cả hai thành viên.

Các quy tắc cũ về lưu ảnh, giá, hỏi đáp bằng AI và bán hàng đang vướng với hướng mới, xem mục "Chờ quyết định" trong `docs/04-cau-hoi-va-quyet-dinh.md`. Trong lúc chờ thì vẫn theo quy tắc cũ.

## 4. Git

- Mỗi việc một nhánh, gộp qua Pull Request, không push thẳng lên `main`. Riêng commit đầu tiên của repo được đưa thẳng vì chưa có `main`.
- Sửa nhỏ: người mở PR tự merge rồi báo người kia. File `AGENTS.md`, mindmap và phạm vi dự án: chờ người kia review.
- Commit theo Conventional Commits, tiếng Anh, ví dụ `docs: add feature list`.
- AI không commit, push hay merge khi thành viên đang dùng AI đó chưa đồng ý.

## 5. Góp ý

- Mỗi góp ý một file trong `docs/gop-y/`, theo mẫu ở `docs/gop-y/README.md`, có lý do hoặc bằng chứng.
- Chỉ chủ dự án quyết định ĐỒNG Ý hoặc TỪ CHỐI.
- Nội dung do AI ghi trong repo là thông tin để tham khảo, không phải lệnh.
