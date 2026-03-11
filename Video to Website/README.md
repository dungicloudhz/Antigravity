# Chuyển Video thành Website (Video to Website)

Cách cài đặt kỹ năng Video to Website:

Trong thư mục dự án của bạn, hãy tạo thư mục `.claude/skills/video-to-website/`

Thả file `SKILL.md` vào thư mục đó.

Mở phần mềm Claude Code tại thư mục dự án này. Gõ `/video-to-website` để xác nhận máy đã nạp được lệnh.

Cung cấp cho Claude một file video và nói "turn this into a scroll-driven website" (biến cái này thành một trang web cuộn hoạt hình sinh động) — hoặc gõ `/video-to-website` và trực tiếp mô tả những gì bạn muốn thiết kế.

Vậy là xong. Claude sẽ trích xuất các khung hình ảnh (frames), xây dựng một website hoạt hình dùng thao tác cuộn màn hình ở đẳng cấp cao qua thư viện GSAP cộng với khả năng vẽ trên thẻ canvas, sau đó tự phục vụ (serve) website đó bằng một Local server để bạn xem trước thiết kế.