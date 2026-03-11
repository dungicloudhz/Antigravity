# Kỹ năng Excalidraw Visuals

Tạo các sơ đồ PNG theo phong cách vẽ tay Excalidraw bằng AI. Chỉ cần mô tả những gì bạn muốn và Claude sẽ xây dựng một prompt có cấu trúc, tạo hình ảnh và lưu nó vào dự án của bạn.

Chi phí khoảng ~$0.02-0.09 mỗi hình ảnh thông qua Nano Banana (kie.ai).

## Cài đặt

### 1. Lấy khóa API của bạn

Đăng ký tại [kie.ai](https://kie.ai) và lấy khóa API của bạn từ trang cài đặt.

### 2. Sao chép các file vào dự án của bạn

Sao chép nội dung của thư mục này vào thư mục gốc dự án Claude Code của bạn. Cấu trúc thư mục phản ánh chính xác vị trí các file cần được đặt:

```
your-project/
  .claude/skills/excalidraw-visuals/
    SKILL.md              <-- hướng dẫn kỹ năng
    style-guide.md        <-- đặc tả phong cách
  scripts/excalidraw-visuals/
    generate-visual.js    <-- script tạo hình ảnh
  brand-assets/
    excalidraw-style-reference.png  <-- hình ảnh tham chiếu phong cách
  .env                    <-- khóa API của bạn (xem bước 3)
```

### 3. Thêm khóa API của bạn

Sao chép `.env.example` thành `.env` trong thư mục gốc dự án của bạn (hoặc thêm dòng này vào `.env` hiện có của bạn):

```
KIE_AI_API_KEY=your-actual-key-here
```

### 4. Đảm bảo Node.js đã được cài đặt

Script tạo hình ảnh chạy trên Node.js. Bất kỳ phiên bản gần đây nào (18+) đều hoạt động.

## Cách sử dụng

Sau khi thiết lập, chỉ cần yêu cầu Claude:

- "Make me an excalidraw visual of how API authentication works"
- "Excalidraw image showing the CI/CD pipeline"
- "Hand-drawn diagram of a RAG system"

Claude sẽ:
1. Đặt các câu hỏi làm rõ nếu cần
2. Chọn một template bố cục
3. Lên kế hoạch cho các nhãn văn bản tối giản
4. Xây dựng một prompt có cấu trúc với tiền tố phong cách (style prefix) bị khóa
5. Tạo hình ảnh và lưu vào `projects/excalidraw-visuals/`

## Tùy chỉnh

### Hình ảnh tham chiếu phong cách
File `excalidraw-style-reference.png` đi kèm xác định phong cách hình ảnh. Để tạo phong cách riêng của bạn:
1. Tạo một hình ảnh bạn thích
2. Lưu nó làm tham chiếu phong cách mới của bạn
3. Thay thế file `brand-assets/excalidraw-style-reference.png`

Tất cả các lần tạo hình ảnh trong tương lai sẽ khớp với tham chiếu mới của bạn.

### Hình ảnh tham chiếu bổ sung
Bạn có thể chuyển logo, ảnh chụp màn hình hoặc các hình ảnh khác vào trình tạo. Claude xử lý việc này tự động khi có liên quan, hoặc bạn có thể yêu cầu: "Bao gồm logo của tôi vào hình ảnh."

### Tỷ lệ khung hình
- `16:9` -- mặc định, tốt cho bài thuyết trình và YouTube
- `1:1` -- vuông, tốt cho mạng xã hội
- `4:5` -- chân dung, tốt cho LinkedIn/Instagram
