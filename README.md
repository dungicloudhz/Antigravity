# Tổng hợp Bộ Kỹ năng (Skills) của Antigravity

Dự án này chứa một bộ sưu tập các Kỹ năng (Skills) nâng cao dành cho Claude Code, được thiết kế để tự động hóa và nâng cao chất lượng trong nhiều lĩnh vực: từ tạo hình ảnh nghệ thuật, vẽ sơ đồ kỹ thuật, cho đến thiết kế frontend và xây dựng kiến trúc các kỹ năng mới.

Tất cả các file `.md` trong dự án đã được dịch hoàn toàn sang tiếng Việt để thuận tiện cho việc tham khảo và sử dụng. Dưới đây là tóm tắt nội dung chính của từng thư mục kỹ năng:

## 1. Excalidraw Style Images
Kỹ năng cho phép AI (thông qua Nano Banana API) tạo ra các hình ảnh PNG mang phong cách vẽ tay/phác thảo đặc trưng của Excalidraw. 
- Sử dụng các "tiền tố phong cách" (style prefixes) được khóa tĩnh để đảm bảo nét vẽ nguệch ngoạc, màu nền trơn (solid flat fill) và không gian chân thực như bảng trắng thực sự.
- Tự động thay đổi màu sắc hệ thống dựa trên khái niệm Light Mode và Dark Mode.

## 2. Excalidraw Diagrams
Kỹ năng dùng để tự động thiết kế và tạo file sơ đồ định dạng JSON (`.excalidraw`) có thể bóc tách và chỉnh sửa trực tiếp trên trang web Excalidraw.
- Hệ thống hóa chặt chẽ các quy chuẩn về tổ chức: lồng ghép hình hộp, hệ thống bảng màu theo luồng (Input: Xanh dương, Process: Vàng, Output: Xanh lá), và hệ thống tỷ lệ/khoảng trống padding.

## 3. Nano Banana 2 (Image Generation Master)
Đây là "bảo bối" thiết kế Prompt dưới dạng JSON cấu trúc cao (Dense Narrative Format) để điều khiển mô hình tạo ảnh Nano Banana 2 (Gemini 3.1 Flash).
- Tập trung tuyệt đối vào nhiếp ảnh siêu chân thực, kiểm soát vật lý ánh sáng, thông số máy ảnh (focal length, ISO, khẩu độ), và kết cấu vật liệu siêu vi (macro-textures).
- Giải quyết triệt để "căn bệnh phong cách AI" bằng bộ cấu trúc phủ định (negative prompt) đồ sộ và các lệnh chặn làm mịn da (plastic skin).

## 4. Nate is Frontend Design
Kỹ năng dẫn dắt tư duy thiết kế Web / Frontend ở một đẳng cấp đặc biệt (production-grade), nhằm xóa bỏ tận gốc các bản thiết kế chung chung nhàm chán sinh ra bởi AI.
- Đặt ra nguyên tắc lựa chọn Font chữ sắc sảo, hệ thống màu sắc có chính phụ rõ ràng, kết cấu hoạt ảnh phi đối xứng, và tư duy thẩm mỹ không khoan nhượng.
- Cấm cực đoan những mảng miếng như thẻ kính thủy tinh (glassmorphism) hay màu sắc quá bão hòa nếu nó làm hỏng đi chiều sâu và chức năng thực sự.

## 5. Cỗ Máy Tạo Kỹ Năng (Skill Builder)
Bộ sách giáo khoa và công cụ tạo ra các kỹ năng (Skills) khác cho Claude Code. 
- Cung cấp kiến trúc tiêu chuẩn (Frontmatter, Context, Workflow) để viết một `.claude/skills/SKILL.md` hiệu quả.
- Kèm theo bộ quy trình Khảo sát Khám phá (Discovery Interview) nhằm phỏng vấn người dùng tạo skill, tự động hóa bằng cách nhúng các kịch bản chạy vòng ngoài (Sub-agents, dynamic bash scripts injections).

## 6. Video to Website (Video to Premium Scroll-Driven Website)
Một kỹ năng đáng kinh ngạc có khả năng biến 1 đoạn video thành một thiết kế Website Single-Page cuộn hoạt hình cực kỳ hiện đại.
- Quy trình tích hợp chạy thuật toán `ffmpeg` để xắt gọt video thành hàng trăm Frame ảnh, sau đó render chúng lên Canvas để tạo hiệu ứng video tua theo cú cuộn chuột.
- Áp dụng các phương pháp thiết kế hàng đầu: Lenis smooth scroll, GSAP staggered text animations, typography siêu to (Massive text), màn rèm phủ đen, và hiệu ứng cuộn rạch xé vòng tròn màn hình (circle-wipe).

---
*README này cung cấp cái nhìn toàn cảnh về bộ não và tài nguyên đang có. Để sử dụng bất kỳ kỹ năng nào, vui lòng đi vào từng thư mục hoặc chuyển các file `SKILL.md` tương ứng vào thư mục `.claude/skills/` của dự án bạn đang làm việc.*
