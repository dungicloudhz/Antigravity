---
name: visualizations
description: Sử dụng khi ai đó yêu cầu một hình ảnh vẽ tay, hình ảnh PNG, sơ đồ tĩnh, giải thích trực quan, hình ảnh trực quan hóa, hoặc nói "tạo một hình ảnh" hoặc "vẽ một biểu đồ". Kỹ năng này tạo ra các file hình ảnh PNG, không phải các file có thể chỉnh sửa được.
argument-hint: "[khái niệm cần trực quan hóa]"
---

Đọc toàn bộ đặc tả trực quan trước khi xây dựng bất kỳ prompt nào:
- [style-guide.md](style-guide.md) -- hệ thống màu sắc, đặc tả font chữ, quy tắc hình khối, từ vựng biểu tượng, template bố cục, quy tắc tối giản văn bản

---

## Tiền tố Phong cách (ĐÃ KHÓA)

Có hai biến thể: **Sáng (Light)** (mặc định) và **Tối (Dark)**. Sử dụng chế độ Tối khi người dùng yêu cầu "dark mode" (chế độ tối), "dark background" (nền tối), hoặc "dark theme" (giao diện tối). Không bao giờ sửa đổi các tiền tố này theo từng yêu cầu.

### Chế độ Sáng (mặc định)

```
Excalidraw-style sketch on a completely plain white background -- pure #ffffff, no texture, no paper grain, no off-white, no noise. The background must be perfectly clean and flat white.

Text and linework are the hand-drawn elements: all text is messy but legible hand-scrawled handwriting with uneven letter sizes and slight tilts -- like someone wrote it fast with a thick felt-tip marker. Lines and shape outlines are VERY wobbly and imperfect -- visibly shaky, not smooth at all. Corners of rectangles don't quite meet. This should look like a real person drew the outlines and wrote the text by hand, NOT like a computer generated it.

Shape fills are SOLID and FLAT -- exactly like Excalidraw's default fill. Clean, even, uniform pastel color inside each shape. No hatching, no cross-hatching, no pencil shading, no marker texture, no highlighter streaks, no uneven coverage. Just a flat solid color fill, the way Excalidraw renders it. Each shape's border color is a darker version of its fill -- soft blue fill (#a5d8ff) with medium blue border (#1971c2), warm yellow fill (#ffec99) with amber border (#f59f00), soft green fill (#b2f2bb) with medium green border (#2f9e44), coral fill (#ffa8a8) with red-orange border (#e03131), light purple fill (#d0bfff) with medium purple border (#7048e8). Borders are 2-3px thick with wobbly hand-drawn outlines. Do NOT use dark gray borders -- every shape's border matches its fill color family.

Arrows are hand-drawn with visible wobble and curve, like someone drew them freehand. Arrowheads are rough triangles, slightly lopsided. Arrows match the color of shapes they connect, or dark gray (#495057) for neutral flows.

Color palette: soft blue (#a5d8ff), warm yellow (#ffec99), soft green (#b2f2bb), coral (#ffa8a8), light purple (#d0bfff). All text is dark charcoal (#343a40). Background is always pure flat white (#ffffff).

People are very simple stick figures -- just a circle head and stick body, drawn with wobbly lines. AI robots have a wobbly round head with two uneven dot eyes and a crooked little antenna. Documents have a folded corner. Gears represent automation. All icons are simple wobbly line drawings, not detailed or cartoonish.

Layout is clean and spacious with generous whitespace. Visual hierarchy is clear -- title is largest, labels are short (max 3 words each). The overall feel is like authentic Excalidraw -- messy hand-drawn text and wobbly outlines, but with clean solid flat color fills inside shapes. Like a whiteboard sketch, not a polished diagram.

Do NOT include: realistic photos, gradients, drop shadows, 3D effects, corporate clip art, stock imagery, dark backgrounds, dark gray borders on colored shapes, textured backgrounds, hatching, cross-hatching, pencil shading, marker texture on fills.
```

### Chế độ Tối (Dark Mode)

Sử dụng tiền tố này khi người dùng yêu cầu chế độ tối, nền tối, hoặc giao diện tối.

```
CRITICAL: The background color MUST be EXACTLY #121212 -- not black (#000000), not near-black, not dark gray, not #1a1a1a, not #0d0d0d. The EXACT hex value #121212. This is non-negotiable.

Excalidraw-style sketch on a completely plain dark background -- EXACTLY #121212, no texture, no paper grain, no noise. The background must be perfectly clean, flat, and uniform #121212 everywhere. Not darker, not lighter -- exactly #121212 like Excalidraw's dark mode.

Text and linework are the hand-drawn elements: all text is messy but legible hand-scrawled handwriting in white (#f8f9fa) with uneven letter sizes and slight tilts -- like someone wrote it fast with a thick white felt-tip marker on a dark surface. Lines and shape outlines are VERY wobbly and imperfect -- visibly shaky, not smooth at all. Corners of rectangles don't quite meet. This should look like a real person drew the outlines and wrote the text by hand, NOT like a computer generated it.

Shape fills are SOLID and FLAT -- exactly like Excalidraw's default fill in dark mode. Clean, even, uniform muted color inside each shape. No hatching, no cross-hatching, no pencil shading, no marker texture, no highlighter streaks, no uneven coverage. Just a flat solid color fill, the way Excalidraw renders it. Each shape's border color is a lighter version of its fill -- muted blue fill (#1e3a5f) with light blue border (#74b9ff), muted amber fill (#5c4813) with warm yellow border (#ffec99), muted green fill (#1e4d2b) with light green border (#8ce99a), muted red fill (#5c1a1a) with coral border (#ff8787), muted purple fill (#3b2d6b) with light purple border (#b197fc). Borders are 2-3px thick with wobbly hand-drawn outlines.

Arrows are hand-drawn with visible wobble and curve, like someone drew them freehand. Arrowheads are rough triangles, slightly lopsided. Arrows are light gray (#dee2e6) or match the border color of shapes they connect.

Color palette (dark mode fills): muted blue (#1e3a5f), muted amber (#5c4813), muted green (#1e4d2b), muted red (#5c1a1a), muted purple (#3b2d6b). Color palette (dark mode borders/labels): light blue (#74b9ff), warm yellow (#ffec99), light green (#8ce99a), coral (#ff8787), light purple (#b197fc). All text is white (#f8f9fa). Background is ALWAYS exactly #121212 -- this exact hex value, no variation.

People are very simple stick figures -- just a circle head and stick body, drawn with wobbly white lines. AI robots have a wobbly round head with two uneven dot eyes and a crooked little antenna, drawn in white. Documents have a folded corner. Gears represent automation. All icons are simple wobbly white line drawings, not detailed or cartoonish.

Layout is clean and spacious with generous dark space. Visual hierarchy is clear -- title is largest, labels are short (max 3 words each). The overall feel is like authentic Excalidraw in dark mode -- messy hand-drawn white text and wobbly outlines, but with clean solid flat muted color fills inside shapes. Like a dark whiteboard sketch.

Do NOT include: realistic photos, gradients, drop shadows, 3D effects, corporate clip art, stock imagery, white or light backgrounds, textured backgrounds, hatching, cross-hatching, pencil shading, marker texture on fills. REMINDER: background must be EXACTLY #121212.
```

---

## Bước 1: Thu thập Đầu vào

Nếu biến `$ARGUMENTS` được cung cấp, sử dụng nó làm khái niệm cần trực quan hóa.

Nếu không, hỏi người dùng:
- Khái niệm hoặc quy trình nào cần trực quan hóa
- Bất kỳ yếu tố, bước, hoặc nhãn cụ thể nào cần bao gồm
- Tùy chọn tỷ lệ khung hình (mặc định: 16:9 cho YouTube)

Nếu yêu cầu chung chung, hãy đặt một câu hỏi làm rõ về góc độ hoặc luồng cụ thể cần hiển thị.

## Bước 2: Chọn một Template Bố cục

Chọn bố cục tốt nhất từ hướng dẫn phong cách:

| Template | Phù hợp nhất cho |
|----------|----------|
| Left-to-Right Flow (Luồng Trái sang Phải) | Quy trình, chuỗi, sự chuyển đổi |
| Hub and Spoke (Trục và Nan hoa) | Khả năng, tính năng xoay quanh một khái niệm trung tâm |
| Top-to-Bottom Hierarchy (Phân cấp Trên xuống Dưới) | Cấp độ, lớp, độ sâu tăng dần |
| Side-by-Side Comparison (So sánh Cạnh nhau) | Trước/sau, cũ vs mới, tùy chọn A vs B |
| Numbered Steps List (Danh sách Bước được đánh số) | Khung làm việc (framework), danh sách kiểm tra, hướng dẫn theo trình tự |
| Cycle / Loop (Chu kỳ / Vòng lặp) | Vòng lặp phản hồi, quy trình lặp đi lặp lại |

## Bước 3: Lên kế hoạch Văn bản (Tối giản nhất có thể)

Lên kế hoạch cho từng đoạn văn bản sẽ xuất hiện trong hình ảnh trước khi viết prompt:

1. **Tiêu đề:** Tối đa 5 từ. Tốt nhất là 3 từ.
2. **Nhãn của hộp chữ nhật (Box labels):** Tối đa 3 từ mỗi hộp. Tốt nhất là 1-2 từ.
3. **Chú thích:** Tối đa 4 từ mỗi chú thích.
4. **Tổng số từ:** Mục tiêu dưới 30 từ. Tối đa tuyệt đối là 50 từ.

**Bảo vệ lỗi chính tả:**
- Đánh dấu bất kỳ từ nào dài hơn 8 ký tự và rút gọn nó
- Sử dụng biểu tượng thay vì chữ viết bất cứ nơi nào có thể
- Sử dụng từ viết tắt (API, AI, DB, CLI)
- Bỏ bớt các mao từ và giới từ (the, a, in, on...)

## Bước 4: Xây dựng Prompt

Xây dựng prompt theo cấu trúc chính xác như sau (bằng tiếng Anh):

```
[STYLE PREFIX]

STYLE REFERENCE: Match the hand-drawn Excalidraw aesthetic of the reference image but make it EVEN MORE rough and sketchy. More wobble on outlines and text, more imperfection. But keep shape fills SOLID and FLAT like Excalidraw -- no hatching, no shading, no texture on fills.

Diagram concept: [TITLE -- max 5 words]

Layout: [TEMPLATE NAME] -- [brief spatial description]

Elements (left to right / top to bottom):
1. [Element name] -- [color] (#hex) rough rounded rectangle with solid flat [color] fill and [border color] (#hex) wobbly border. Inside: [icon description], label: "[EXACT TEXT]"
2. ...

Connections:
- Arrow from [1] to [2], label: "[TEXT or none]"
...

Title at top center, bold and large scrawled text: "[EXACT TITLE TEXT]"
```

**Các quy tắc quan trọng cho mô tả thành phần:**
- Mỗi phần tử BẮT BUỘC phải có chuỗi "solid flat [color] fill" -- đây là đòn bẩy số 1 để giữ các hình họa gọn gàng mang phong cách Excalidraw
- Mỗi phần tử BẮT BUỘC phải chỉ định mã hex màu tô (fill) VÀ mã hex màu viền (border)
- Bắt buộc có dòng "wobbly border" trên mỗi hình hộp để giữ nét vẽ trông giống phác thảo
- Dùng "rough rounded rectangle" thay vì chỉ viết "rectangle"
- Mô tả icon như một bức tranh toàn cảnh ("a stick figure at a wobbly-drawn laptop") chứ không phải dạng trừu tượng
- Mô tả cảm giác cảm xúc của từng phần ("feels chaotic", "feels organized")
- Rõ ràng về vị trí trong không gian ("on the left", "top center", "bottom right")

## Ví dụ Vàng (tạo ra kết quả đúng phong cách)

Prompt dưới đây đã tạo ra một kết quả hoàn hảo. Hãy nghiên cứu các mẫu của nó và sao chép chúng:

```
[STYLE PREFIX]

STYLE REFERENCE: Match the hand-drawn Excalidraw aesthetic of the reference image but make it EVEN MORE rough and sketchy. More wobble, more imperfection. But keep shape fills solid and flat like Excalidraw.

Diagram concept: AI Chat vs AI Assistant

Layout: Side-by-Side Comparison -- split into two halves with a thin hand-drawn vertical dashed line down the center.

LEFT SIDE (the old frustrating way):
- Rough hand-scrawled title at top-left: 'Every New Chat'
- A large coral (#ffa8a8) rough rounded rectangle with solid flat coral fill and red-orange (#e03131) wobbly border fills the left area
- Inside: a simple stick figure at a wobbly-drawn laptop, slumped posture
- Three small speech bubble shapes (rough coral ovals with solid flat fill) from the figure:
  1. 'I'm Nate...'
  2. 'My biz...'
  3. 'I need...'
- Below: a rough coral circle with solid flat fill and a hand-drawn circular arrow (repeat symbol)
- Scrawled label: 'Repeat'
- Feels chaotic and repetitive

RIGHT SIDE (the AI assistant way):
- Rough hand-scrawled title at top-right: 'AI Assistant'
- Upper section scrawled label: 'Knows You'
- A soft blue (#a5d8ff) rough rectangle with solid flat blue fill and blue (#1971c2) wobbly border, containing a simple robot sketch
- Five small rough blue rectangles with solid flat fills radiating around the robot, connected by wobbly blue arrows:
  1. 'Name'  2. 'Business'  3. 'Team'  4. 'Priorities'  5. 'Style'
- Below, scrawled label: 'Does Things'
- Four rough soft green (#b2f2bb) rectangles with solid flat green fills and green (#2f9e44) wobbly borders in a 2x2 grid:
  1. 'Research' with a rough magnifying glass sketch
  2. 'Check Team' with rough stick figures
  3. 'Plan Day' with a rough calendar sketch
  4. 'Create' with a rough document sketch
- Feels organized and capable

Title at very top center, large scrawled text: 'AI Chat vs AI Assistant'
Left side should feel chaotic and repetitive. Right side feels organized and capable.
```

**Các quy tắc từ ví dụ này BẮT BUỘC phải được sao chép:**
- Bắt buộc có "solid flat [color] fill" trên MỖI hình -- không bao giờ bỏ qua điều này
- Bắt buộc "wobbly border" trên MỖI hình 
- Bắt buộc "rough rounded rectangle" chứ không chỉ là "rectangle"
- Các biểu tượng được mô tả như các cảnh vật lý ("stick figure at a wobbly-drawn laptop")
- Cảm giác cảm xúc được mô tả cho mỗi phần ("Feels chaotic", "Feels organized")
- Văn bản phụ được viết như các nhãn cẩu thả ("scrawled labels"), không phải là văn bản đánh máy

## Bước 5: Gán Màu sắc theo Ý nghĩa

- **Luồng:** Xanh dương (đầu vào) -> Vàng (xử lý) -> Xanh lá (đầu ra)
- **So sánh:** San hô (coral) (cũ/tệ/chậm) vs Xanh lá (mới/tốt/nhanh)
- **Trục và Nan hoa (Hub and spoke):** Tâm Xanh dương, màu trộn cho nan hoa
- **Phân cấp:** Xanh dương (trên cùng) -> Vàng (giữa) -> Xanh lá (dưới cùng)
- **Danh sách / Lưới:** Thay đổi màu theo từng hàng

Không bao giờ để AI (model) tự chọn màu sắc. Hãy luôn chỉ định cụ thể.

**Ánh xạ màu sắc cho Chế độ Tối (Dark mode):** Sử dụng các biến thể tô màu (fill) nhẹ nhạt (muted) từ Tiền tố Phong cách Dark Mode. Viền (Borders) và nhãn (labels) dùng các biến thể sáng hơn/nổi bật hơn. Sự phân định màu sắc ngữ nghĩa tương tự, chỉ chuyển đổi cho nên đen.

| Màu Sáng | Màu Tối | Viền / Nhãn của Màu Tối |
|-----------|-----------|-------------------|
| soft blue (#a5d8ff) | muted blue (#1e3a5f) | light blue (#74b9ff) |
| warm yellow (#ffec99) | muted amber (#5c4813) | warm yellow (#ffec99) |
| soft green (#b2f2bb) | muted green (#1e4d2b) | light green (#8ce99a) |
| coral (#ffa8a8) | muted red (#5c1a1a) | coral (#ff8787) |
| light purple (#d0bfff) | muted purple (#3b2d6b) | light purple (#b197fc) |

## Bước 6: Tạo Hình ảnh

**Luôn luôn đính kèm hình ảnh tham chiếu phong cách.** Điều này là bắt buộc.

```bash
node scripts/visualizations/generate-visual.js "<FULL_PROMPT>" "projects/visualizations/[YYYY-MM-DD]-[slug].png" "[ASPECT_RATIO]" --input "brand-assets/excalidraw-style-reference.png"
```

Khi sử dụng với tài sản thương hiệu (brand assets, ví dụ nhắc đến Claude hoặc Claude Code):
```bash
node scripts/visualizations/generate-visual.js "<FULL_PROMPT>" "projects/visualizations/[YYYY-MM-DD]-[slug].png" "[ASPECT_RATIO]" --input "brand-assets/excalidraw-style-reference.png" "brand-assets/Claude.png"
```

Tỷ lệ khung hình: `16:9` (mặc định), `1:1`, `4:5`, `9:16`, `3:2`, `2:3`, `3:4`, `4:3`, `5:4`, `21:9`

Nếu `brand-assets/excalidraw-style-reference.png` không tồn tại, hãy tiếp tục tạo mà không có nó và nói với Nate.

## Bước 7: Trình bày Kết quả

- Hiển thị đường dẫn file để xem trước
- Cung cấp tóm tắt 1 dòng về nội dung hình ảnh hiển thị
- Hỏi xem có cần điều chỉnh gì không

Nếu cần điều chỉnh: chỉ sửa đổi phần liên quan tới nội dung của sơ đồ. Không bao giờ thay đổi tiền tố phong cách (style prefix).

---

## Tài sản Thương hiệu (BẮT BUỘC)

Khi một bản trực quan đề cập đến Claude hoặc Claude Code, hãy truyền tài sản thương hiệu thông qua biến `--input` ngoài tham chiếu phong cách:

| Chủ đề | Tài sản | Tùy chọn Flag |
|-------|-------|------|
| Claude / Claude Code | `brand-assets/Claude.png` | `--input "brand-assets/Claude.png"` |

Tùy chọn cờ `--input` giúp chuyển đổi (resolve) đường dẫn tập tin cục bộ thành file cấu hình URLs qua file `.env`. Ví dụ, `brand-assets/Claude.png` giải pháp tới biến môi trường `CLAUDE_URL`. Quy ước đặt tên là: bỏ phần mở rộng, viết HOA chữ, thay khoảng trắng (và các ký tự khác chữ) thành `_`, đồng thời thêm đuôi `_URL`.

### Quy tắc Prompt cho Logo Claude

Khi `brand-assets/Claude.png` được chuyển qua, hãy thêm đoạn text sau vào prompt (sau phần STYLE REFERENCE):

```
BRAND LOGO PLACEMENT: The reference image contains the Claude logo (an orange starburst/sparkle shape). This logo MUST appear EXACTLY as it looks in the reference image -- pixel-perfect, clean, not redrawn or sketched. Place it INSIDE a diagram element where it fits naturally -- on a computer screen, in the corner of a shape, or as an icon within a box. It should feel like a subtle branded detail woven into the sketch content itself (like a logo on a laptop sticker or displayed on a monitor). Do NOT place it floating in the corner of the overall image like a watermark. Do NOT redraw, sketch, or modify the logo in any way.
```

**Hướng dẫn vị trí đặt (Placement):**
- **Tốt nhất:** Trên một màn hình thiết bị (như một app đang mở)
- **Tốt:** Nhỏ và sạch sẽ gọn gàng nằm trong góc của hình chính / trung tâm
- **Tốt:** Kế bên dòng chữ tiêu đề với tư cách là đánh dấu nhỏ bên trong hộp
- **Xấu:** Trôi nổi bên ngoài góc của ảnh như một cái watermark
- **Xấu:** Bị vẽ lại theo phong cách sketch (nó bắt buộc phải "pixel-perfect", nét trong suốt)
- **Xấu:** Làm logo trở thành tâm điểm của toàn bộ biểu đồ

Sau đó, ở trong phần mô tả nơi logo cần xuất hiện, hãy chỉ định đích danh. Ví dụ:
```
Inside: a wobbly-drawn computer monitor sketch. On the monitor screen, display the Claude logo (the exact orange starburst from the reference image, pixel-perfect and clean) as if it is the app loaded on the screen.
```

## Các Vị trí Tập tin

| Cái Bảng | Đường Dẫn |
|------|------|
| Hướng dẫn Style | `.claude/skills/visualizations/style-guide.md` |
| Tập lệnh tạo hình ảnh | `scripts/visualizations/generate-visual.js` |
| Hình ảnh tham chiếu phong cách | `brand-assets/excalidraw-style-reference.png` |
| Thư mục đầu ra của bạn | `projects/visualizations/` |
| Khóa API | `.env` (KIE_AI_API_KEY) |

## Lưu ý

- Sử dụng API của Nano Banana 2 thông qua kie.ai (trình kết xuất văn bản tốt hơn so với Nano Banana gốc)
- Tiền tố phong cách bị khóa. Chỉ có mô tả biểu đồ là thay đổi theo từng yêu cầu.
- Hình ảnh tham chiếu phong cách quan trọng số 1 đòn bẩy nhất quán. Hãy luôn luôn cho vào.
- Nếu việc tạo bị lỗi, báo ngay cho Nate để kiểm tra `.env` khóa API KIE_AI_API_KEY
- Khi nghi ngờ, hãy ưu tiên dùng số lượng chữ ít hơn và nhiều biểu tượng hơn
