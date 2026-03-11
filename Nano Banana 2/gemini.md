# Nano Banana 2 - Công cụ Quản lý Dự án Gemini

Tài liệu này theo dõi tiến trình của chúng tôi, các tài sản được tạo và các script tùy chỉnh cho dự án tạo hình ảnh Nano Banana 2 bằng Anti-Gravity và Gemini 3.1 Pro.

## Cấu trúc Dự án

Việc **luôn giữ cho prompt và hình ảnh được ngăn nắp** trong thư mục dự án là cực kỳ quan trọng.

- `/images/` - Tất cả các hình ảnh được tạo ra phải được lưu tại đây. Hãy phân loại chúng theo thư mục nếu cần thiết.
- `/prompts/` - Các cấu hình JSON prompt đã lưu tương ứng với các hình ảnh được tạo phải được cất giữ ở đây.
- `/scripts/` - Các script tiện ích để xử lý hàng loạt, tương tác API, hoặc tạo lập các prompt.
- `master_prompt_reference.md` - Hướng dẫn và lược đồ JSON đã tổng hợp (Sắp được tạo ra).

## Quy trình Làm việc Tạo Hình ảnh

Bất cứ khi nào người dùng yêu cầu tạo hình ảnh, bạn phải sử dụng **kỹ năng tạo hình ảnh Nano Banana**. 

1. Sử dụng kỹ năng để tạo hình ảnh dựa trên yêu cầu của người dùng.
2. Lưu hình ảnh đích vào thư mục con phân loại chính xác bên trong thư mục `/images/` (ví dụ: `/images/infographics/`). **Nếu không xác định được danh mục cụ thể, hãy lưu nó vào `/images/miscellaneous/`.** Điều này là bắt buộc đối với mọi lần tạo.
3. Lưu cấu hình prompt tương ứng vào thư mục `/prompts/`, phản chiếu đúng theo thư mục con chính xác đã được áp dụng cho hình (ví dụ: `/prompts/infographics/` hoặc `/prompts/miscellaneous/`).
4. **Xử lý Song song:** Khi bạn đang tạo nhiều ảnh cùng lúc, bạn BẮT BUỘC phải thực thi các lệnh generate một cách song song nhằm tránh lãng phí thời gian.

## Giai đoạn Hiện tại: Xác thực Lược đồ (Schema Validation)

**Mục tiêu:** Tạo các hình ảnh thử nghiệm phức tạp bằng lược đồ JSON mới thiết kế để xác nhận tính hiệu quả của nó. Đảm bảo mọi đầu ra được nộp vào danh mục thật chính xác theo đúng cấu trúc dự án.

## Nhật ký Các File Thực thi (Scripts Log)

| Tên Script | Mục đích | Trạng thái |
|-------------|---------|--------|
| `generate_kie.py` | Python Script gọi Kie.ai API, kiểm tra tiến tới kết thúc quá trình lấy file về an toàn | Đang hoạt động |
