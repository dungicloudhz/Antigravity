# Excalidraw Style Images

Cách cài đặt kỹ năng Excalidraw Visuals:

Kỹ năng này cho phép Claude tạo hình ảnh PNG theo phong cách vẽ tay Excalidraw cho bạn. Chi phí khoảng $0.02-0.09 cho mỗi hình ảnh.

Đăng ký tại kie.ai và lấy khóa API của bạn từ phần cài đặt tài khoản.

Sao chép toàn bộ nội dung của thư mục này vào thư mục gốc dự án Claude Code của bạn. Cấu trúc thư mục đã được sắp xếp sẵn để phù hợp với cấu trúc dự án thực tế, nên bạn chỉ cần sao chép và dán.

Tạo một file `.env` trong thư mục gốc dự án của bạn (hoặc thêm vào file hiện có) với dòng sau:

```
KIE_AI_API_KEY=your-key-here
```

Đảm bảo rằng bạn đã cài đặt Node.js (phiên bản 18+).

Mở Claude Code trong dự án đó. Yêu cầu "tạo cho tôi một hình ảnh excalidraw về..." và mô tả những gì bạn muốn.

Vậy là xong. Claude sẽ đặt các câu hỏi làm rõ nếu cần, xây dựng một prompt có cấu trúc, tạo hình ảnh và lưu file PNG vào dự án của bạn.