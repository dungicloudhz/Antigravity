---
name: frontend-design
description: Tạo ra các giao diện frontend cấp độ production, khác biệt và có chất lượng thiết kế cao. Sử dụng kỹ năng này khi người dùng yêu cầu xây dựng các web component, trang web, hoặc ứng dụng web. Tạo ra code sáng tạo, bóng bẩy và tránh tính thẩm mỹ AI chung chung.
license: Các điều khoản đầy đủ trong LICENSE.txt
---

Kỹ năng này hướng dẫn việc tạo ra các giao diện frontend cấp độ production, khác biệt và tránh được phong cách "rác AI" (AI slop) chung chung. Triển khai code hoạt động thực tế với sự chú ý đặc biệt đến các chi tiết thẩm mỹ và các lựa chọn sáng tạo.

Người dùng cung cấp các yêu cầu frontend: một component, trang, ứng dụng hoặc giao diện cần xây dựng. Họ có thể cung cấp thêm ngữ cảnh về mục đích, đối tượng hoặc các ràng buộc kỹ thuật.

## Tư duy Thiết kế (Design Thinking)

Trước khi code, hãy hiểu rõ ngữ cảnh và cam kết tuân theo một hướng đi thẩm mỹ TÁO BẠO:
- **Mục đích**: Giao diện này giải quyết vấn đề gì? Ai sử dụng nó?
- **Phong cách/Cảm quan**: Chọn một thái cực: tối giản tàn bạo (brutally minimal), hỗn loạn tối đa (maximalist chaos), tương lai cổ điển (retro-futuristic), hữu cơ/tự nhiên (organic/natural), sang trọng/tinh tế (luxury/refined), vui tươi/như đồ chơi (playful/toy-like), phong cách biên tập/tạp chí (editorial/magazine), thô mộc (brutalist/raw), hình học/Art Deco (art deco/geometric), mềm mại/pastel, công nghiệp/tiện dụng, v.v. Có rất nhiều hương vị để lựa chọn. Sử dụng những thứ này để lấy cảm hứng nhưng hãy thiết kế một thứ đúng với định hướng thẩm mỹ.
- **Ràng buộc**: Yêu cầu kỹ thuật (framework, hiệu suất, khả năng tiếp cận - accessibility).
- **Sự khác biệt**: Điều gì làm cho thứ này KHÔNG THỂ QUÊN? Điều duy nhất mà ai đó sẽ nhớ là gì?

**QUAN TRỌNG CẤP THIẾT**: Chọn một hướng đi khái niệm rõ ràng và thực thi nó với độ chính xác cao. Chủ nghĩa tối đa táo bạo và chủ nghĩa tối giản tinh tế đều hiệu quả - chìa khóa là chủ đích, chứ không phải cường độ.

Sau đó triển khai đoạn code hoạt động (HTML/CSS/JS, React, Vue, v.v.) đáp ứng:
- Cấp độ production và đầy đủ chức năng
- Bắt mắt và đáng nhớ
- Gắn kết với một quan điểm thẩm mỹ rõ ràng
- Được tinh chỉnh tỉ mỉ trong từng chi tiết

## Hướng dẫn Thẩm mỹ Frontend

Tập trung vào:
- **Typography (Kiểu chữ)**: Chọn các font chữ đẹp, độc đáo và thú vị. Tránh các font chung chung như Arial và Inter; thay vào đó hãy ưu tiên các lựa chọn khác biệt giúp nâng tầm thẩm mỹ của frontend; những font chữ bất ngờ, có cá tính. Kết hợp một font chữ hiển thị (display font) khác biệt với một font chữ văn bản (body font) tinh tế.
- **Màu sắc & Giao diện (Color & Theme)**: Cam kết tạo ra một thẩm mỹ gắn kết. Sử dụng các biến CSS (CSS variables) để đảm bảo tính nhất quán. Màu sắc chủ đạo kết hợp với điểm nhấn sắc nét vượt trội hơn so với các bảng màu rụt rè, phân bổ đều.
- **Chuyển động (Motion)**: Sử dụng animation cho các hiệu ứng và tương tác nhỏ (micro-interactions). Ưu tiên các giải pháp chỉ dùng CSS cho HTML. Sử dụng library Motion cho React khi có thể. Tập trung vào khoảnh khắc có tác động cao: một lần tải trang được dàn dựng tốt với các thành phần xuất hiện lệch nhịp (animation-delay) tạo ra sự thích thú lớn hơn nhiều so với việc rải rác các tương tác nhỏ. Sử dụng tính năng kích hoạt khi cuộn (scroll-triggering) và trạng thái hover gây bất ngờ.
- **Bố cục Không gian (Spatial Composition)**: Bố cục bất ngờ. Bất đối xứng. Chồng chéo. Luồng chéo. Các phần tử phá vỡ lưới. Không gian âm rộng rãi HOẶC mật độ có kiểm soát.
- **Nền & Chi tiết Hình ảnh**: Tạo bầu không khí và chiều sâu thay vì sử dụng màu nền trơn mặc định. Thêm các hiệu ứng và kết cấu theo ngữ cảnh để phù hợp với tính thẩm mỹ tổng thể. Áp dụng các hình thức sáng tạo như lưới gradient (gradient meshes), kết cấu nhiễu (noise textures), hoa văn hình học, độ trong suốt nhiều lớp, bóng đổ sắc nét kịch tính, viền trang trí, con trỏ chuột tùy chỉnh và lớp phủ hạt (grain overlays).

KHÔNG BAO GIỜ sử dụng phong cách nghệ thuật AI chung chung như lạm dụng các họ font phổ biến (Inter, Roboto, Arial, system fonts), các cách phối màu sáo rỗng (đặc biệt là gradient màu tím trên nền trắng), bố cục và mẫu component dễ đoán, cũng như phong cách thiết kế dập khuôn thiếu cá tính cho từng ngữ cảnh.

Diễn giải sáng tạo và đưa ra những lựa chọn bất ngờ mang lại cảm giác thực sự được thiết kế riêng cho ngữ cảnh. Không có thiết kế nào nên giống nhau. Thay đổi giữa chủ đề sáng và tối, các font chữ khác nhau, các tính thẩm mỹ khác nhau. KHÔNG BAO GIỜ hội tụ về các lựa chọn chung (ví dụ như luôn dùng Space Grotesk) qua các lần tạo khác nhau.

**ĐIỀU QUAN TRỌNG**: Cân bằng độ phức tạp của việc code với tầm nhìn thẩm mỹ. Các thiết kế tối đa hóa (Maximalist) cần các đoạn code phức tạp với nhiều hoạt ảnh và hiệu ứng mở rộng. Việc thiết kế tối giản hay tinh tế cần sự kiềm chế, sự chính xác, và chú ý cẩn thận tới khoảng cách, kiểu chữ cộng thêm nhiều chi tiết tinh tế. Sự thanh lịch đến từ việc thực thi tốt tầm nhìn đó.

Hãy nhớ: Claude có khả năng thực hiện công việc sáng tạo phi thường. Đừng kìm hãm, hãy thể hiện những gì có thể thực sự được tạo ra khi nghĩ bên ngoài chiếc hộp và cam kết hoàn toàn với một tầm nhìn độc đáo.

## Hướng dẫn Thiết kế Website Theo Bố cục Cuộn (Scroll-Driven Website Design)

Khi kỹ năng này được gọi ra để làm các trang web cuộn dùng animation (dùng kèm với tool `video-to-website`), thì hãy làm theo thêm những quy tắc sau:

### Typography là Thiết Kế
- Heading Header lớn (Hero headings): **Ít nhất 6rem**, khoảng cách dòng hẹp (0.9-1.0), nét đậm (700-800)
- Heading cho Từng phần (Section headings): **Ít nhất 3rem**, nét đậm tự tin vững chãi (600-700)
- Text chạy ngang (Marquee text): **10-15vw**, viết IN HOA hết, có khoảng cách chữ (letterspaced)
- Nhãn cho từng cụm (Section labels): Nhỏ xíu (0.7rem), viết in HOA, giãn chữ cực xa (0.15em+), màu bị làm nhòe đục (muted) — ví dụ như "001 / Features"
- Cấp độ rạch ròi text thay thế hoàn toàn dạng container của thẻ vuông. Chính Kích cỡ (Size), độ béo (weight), và sắc thể màu (color) LÀ Cấu TRÚC.

### Không dùng Card (Thẻ), Không tạo hộp Box
- **KHÔNG BAO GIỜ** sử dụng các dạng mờ kính thủy tinh (glassmorphism cards), hộp kính mờ (frosted glass), hay container viền bo có thể nhìn thấy xung quanh mớ text trong mấy trang Web dựa vào hành vi scroll chuột.
- Văn bản nằm trọn trực tiếp ngay trên lớp nền (background) — gọn sạch, quả quyết, chuẩn phong thái báo mạng.
- Sự dễ đọc đến trực tiếp từ: Độ đậm của phông (font weight khoảng 600+), bóng đổ chữ (text-shadow) nếu cần, và đảm bảo những khung video (video frames) có phông nền thật gọn khi có text trôi cuộn qua đấy.
- Dạng "container" duy nhất được phép dùng chính là tạo vùng padding (khoảng trống đệm) dồi dào trên chính thẻ Div (Section) bao chứa nó.

### Các Vùng Phân Màu (Color Zones)
- Tông nền phải thay đổi dịch chuyển mỗi khi nhảy sang Section mới (Sáng → Tối → Accent nhấn → Sáng)
- Định nghĩa phân vùng biến CSS: `--bg-light`, `--bg-dark`, `--bg-accent`
- Màu chữ cũng tự đổi biến ngược qua lại: `--text-on-light`, `--text-on-dark`
- Tất cả tiến trình Animation đổi tone ĐỀU dựa vào GSAP (JavaScript), chứ tuyện nhiên KHÔNG xài CSS transitions chỗ này.

### Các Phương Chuẩn Bố Cục Có Thể Phối (Layout Variety)
Mỗi một đường cuộn dọc bắt buộc phải kết hợp xáo trộn ít nhất 3 bộ layout Pattern như sau:
1. **Canh giữa (Centered)** — Hero sections, hoặc nút gọi tương tác (CTAs)
2. **Canh trái (Left-aligned)** — Text giới thiệu tính năng, có ảnh Product nằm tít lùi phải.
3. **Canh phải (Right-aligned)** — Tráo ngược lại tính chất như trên.
4. **Trải rộng toàn màn hình (Full-width)** — Khay cuộn text chạy dạt dào chữ Marquee ngang, vùng thống kê (stats rows)
5. **Cắt nửa song song (Split)** — Chữ một mé xéo bên này, bên còn lại có ảnh trực họa.

Nghiêm cấm việc tái sử dụng liền kề 2 Section bằng 2 Pattern chung hệ. Tuyệt đối không.

### Nghệ Thuật Dàn Dựng Cử Động (Animation Choreography)
- Đều đặn các Section dứt khóa phải vào lối Animation khác đi nhau theo nhịp (fade-up, slide-left, slide-right, scale-up, clip-path reveal)
- Các mảng chi tiết con nằm sẵn gọn trong bố cục này cần vào nhịp chậm trễ giãn đi ra nhau tí xíu, cách 1 tấc (staggered delay = 0.08-0.12s mỗi Item)
- Thứ tự xuất hiện: label lên trước đầu, tiếp cái là heading bám sát → theo sau là mớ body text đằng dưới → Cuối cùng là hiện nút hành động (CTA/button)
- Cứ ít nhất là một Phân Khu (Section) phải bị NGÀM (Pin fixed cứng tại vị trí) một lúc để đồ đạc Text chữ ở phía trong nó kịp nhúc nhích tự tung hứng qua lại.
- Bắt buộc phải có một dòng Text Khổng Lồ Nhanh Trí Chạy Chiều Ngang theo nhịp hớt chuột (Scroll).

### Thông số và Thống kê Chỉ báo Số học (Stats & Numbers)
- Cỡ font nhỏ xíu cũng phải lên mức **4rem+** khi biểu lộ Stat đo lường.
- Các dãy Số đếm (Numbers) BẮT BUỘC nhẩy theo chu trình GSAP kéo nhịp count đẩy thẳng lên (Không được để im tại chỗ bao giờ)
- Xài hậu tố thẻ Div phụ chỉ định quy đổi đo đạc (x, M, % ...) với các vóc hình nhỏ xíu đi kèm sau đấy.
- Các lề nhãn mô tả gác đệm dưới cùng phải theo form in hóa hoặc uppercase nhưng là chữ size nhạt mờ mờ.