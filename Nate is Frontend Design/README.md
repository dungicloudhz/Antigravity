# Nano Banana 2

Cách cài đặt kỹ năng tạo ảnh Nano Banana Images:

Kỹ năng này cho phép trợ lý AI lập trình của bạn tạo ra các hình ảnh Nano Banana dựa trên prompt chuẩn JSON. Chi phí khoảng $0.04-0.09 mỗi hình ảnh.

Đăng ký tại kie.ai và lấy khóa API của bạn từ phần cài đặt tài khoản.

Sao chép nội dung của thư mục này vào thư mục gốc dự án của bạn. Cấu trúc thư mục đã phản ánh chính xác vị trí mọi thứ cần đưa tới, nên bạn chỉ cần copy và paste. Dưới đây là những gì có bên trong:

.claude/skills/nano-banana-images/
    SKILL.md
gemini.md
master_prompt_reference.md
scripts/
    generate_key.py
    get_key_image.py

Tạo một file .env trong thư mục gốc dự án của bạn (hoặc thêm vào file hiện có) với dòng này:

KIE_AI_API_KEY=your-key-here

Đảm bảo rằng bạn đã cài đặt Python.

Mở công cụ lập trình AI của bạn (Claude Code, Cursor, Windsurf, v.v.) trong dự án đó. Hãy yêu cầu nó "tạo cho tôi một hình ảnh nano banana về..." và mô tả những gì bạn muốn.

Nếu bạn đang sử dụng Claude Code, nó sẽ tự động nhận diện kỹ năng này. Nếu bạn sử dụng một công cụ khác, hãy trỏ nó tới file SKILL.md để nó biết cách sử dụng kỹ năng. Bạn có thể làm điều này bằng cách tham chiếu file này trong prompt của bạn hoặc thêm nó vào phần bộ quy tắc/hướng dẫn (rules/instructions) của dự án.

Vậy là xong. Trợ lý AI của bạn sẽ đưa ra các câu hỏi làm rõ nếu cần, xây dựng một prompt có cấu trúc, tạo hình ảnh và lưu file PNG vào dự án của bạn.
