---
name: video-to-website
description: Biến một đoạn video thành một trang web cuộn sống động (scroll-driven animated website) cao cấp với GSAP, dựng hình canvas frame rendering, và nghệ thuật múa lượn lớp lớp cho các hoạt ảnh.
---

# Video to Premium Scroll-Driven Website (Biến Video thành Trang Web Cuộn Cao Cấp)

Biến một tập tin video thành một trang web hoạt hình điều khiển bằng thao tác cuộn ngón tay với **đa dạng các hoạt ảnh và sự biên đạo múa nhịp nhàng (animation variety and choreography)** — nhiều kiểu hiệu ứng hoạt ảnh cùng phối hợp làm việc chung với nhau, chứ không phải lặp đi lặp lại một cái hiệu ứng nhàm chán n lần.

## Đầu vào (Input)

Người dùng cung cấp: đường dẫn đến một file video (MP4, MOV, v.v.) và có thể thêm thông tin tự chọn:
- Tên thương hiệu/chủ đề (theme)
- Các cấu trúc text cụ thể mong muốn và nơi chúng nên hiển hiện
- Sở thích về cách phối màu
- Bất kỳ định hướng nghệ thuật/thiết kế đặc biệt nào khác

Nếu user không liệt kê gì cả về mấy tiêu chí này, hãy hỏi ngắn gọn hoặc cứ tự dưng làm theo những khuôn mẫu sáng tạo hợp lý mặc định.

## Bảng Liệt kê Tiêu chuẩn Nghệ thuật Cao cấp (Không được Phép Thương lượng)

1. **Cuộn mượt mà kiểu Lenis (Lenis smooth scroll)** — kiểu cuộn mặc định của web mang cảm giác "trang web vô tri", trong khi Lenis mang lại cảm giác trải nghiệm "cực phê".
2. **Ít nhất 4 kiểu Animation (4+ animation types)** — không bao giờ được phép lặp lại cùng một hiệu ứng bước-vào (entrance animation) nằm liên tiếp kề nhau.
3. **Hiệu ứng trồi lên so le (Staggered reveals)** — nhãn (label) → tiêu đề (heading) → thân bài (body) → Nút kêu gọi (CTA), tuyệt đối không bao giờ chồi lên một cục cùng lúc.
4. **Không chơi trò thẻ kính thủy tinh (No glassmorphism cards)** — Văn bản gõ thẳng lên nền sạch sẽ gọn gàng, thể hiện tính Phân Cấp rạch ròi qua thuộc tính Cỡ Phông/Độ béo/Màu sắc.
5. **Đa dạng về Tọa độ xuất hiện (Direction variety)** — Các thành phần từ từ đi vào theo nhiều hướng ngóc ngách khác nhau (trái, phải, trồi lên lên, to ra quy tụ lại, vén lớp cắt clip).
6. **Background Phủ màn đêm ở chỗ Khay Cấu trúc Thống Kê (Dark overlay for stats)** — Độ mờ opacity 0.88-0.92, đồng hồ điểm số nhảy count dật lên, và đó mới là khoảnh khắc MỘT LẦN DUY NHẤT text được phép nhảy vào canh giữa tâm Center.
7. **Đoàn Tàu Văn Bản chạy dọc Cát Chữ Cuộn (Horizontal text marquee)** — Chí ít phải có một Cụm từ khổng lồ bò lết ngang theo thao tác cuộn (12vw+ trở lên).
8. **Hoạt Hình Nhảy Số (Counter animations)** — toàn bộ số lượng đếm bắt buộc nhẩy từ số 0 đếm đếm lên, đừng bao giờ đứng im phăng phắc như chôn chân.
9. **Kích Thước chữ To Hoành Tráng (Massive typography)** — Thẻ bự Hero dùng 12rem+, Thẻ Đầu mục section dùng 4rem+, cuộn ngang chữ marquee gõ 10vw+.
10. **Giữ Cầm Nút Chuyển Mệnh CTA lại (CTA persists)** — Gọi cờ `data-persist="true"` bắt thằng Section Nút Ấn Cuối cùng dính chặt màn hình, không bao giờ tan biến mất mát nữa.
11. **Giành Sự Trân Trọng Dài Lâu cho Anh Hùng Hero (Hero prominence + generous scroll)** — Khu Hero bắt gọn 20%+ cuộn dài, tính tổng chiều cao lên đến tầm 800vh+ cho toàn bộ 6 khay Section.
12. **CHỈ Canh Chữ 2 Bên Ven Tường (Side-aligned text ONLY)** — Tất thảy phần Tường Trình Chỉ nằm lún chún ở dải 40% Vành Đai ngoài viền (`align-left`/`align-right`), CẤM TUYỆT canh Center Giữa Cột. Ngoại Lệ: Cụm Thống kê trổ tài bệt Full Phủ Lớp Tối Đen Màn như nói ở đoạn trước.
13. **Xé vòng che lộ dạng vòng Tròn Cho Anh Hùng Hero (Circle-wipe hero reveal)** — Màn Hero độc lập đong khung riêng kín nguyên màn hình 100vh. Bảng Vải Canvas lúc này mới chầm chậm lộ ra theo lổ Tròn `clip-path: circle()` đục ngay khi Màn Hero bị cuộn trảy tít mất dạng.
14. **Tốc độ Khung ảnh (Frame speed) từ 1.8 - 2.2** — Quá trình hoạt hình của tấm nền (sản phẩm/video) hoàn toàn ngừng tĩnh xong xuôi khi vạch cuộn đi độ chừng 55%. Dưới mốc rùa bò 1.8 nó mang lại cảm giác cực cực chán nản lề mề.

## Quy Trình (Workflow)

**FFmpeg và FFprobe đã được ghim lệnh sẵn cài đặt yên vị tại `C:\Users\nateh\bin\` và cài vào biến nạp PATH. CẤM CÓ Vọc Vạch CÀI ĐẶT LẠI THÊM GÌ NHÉ.**

### Bước 1: Phân Lọc Chiết Đoán Video

```bash
ffprobe -v error -select_streams v:0 -show_entries stream=width,height,duration,r_frame_rate,nb_frames -of csv=p=0 "<VIDEO_PATH>"
```

Quyết định xem độ phân giải, số giây, Frame Rate, Tổn Frame rate là gì. Quyết luôn:
- **Tốc Số khung ảnh mong muốn bắt rớt Target**: Khoảng 150-300 Khung đủ nuột trải nghiệm Cuộn Scrolling.
  - Video loại Ngắn (<10s): Lấy bằng đúng nguyên nhịp gốc, tối đa độ 300 ngưng thôi.
  - Video Loại Vừa Vừa (10-30s): Tách lấy 10-15fps/giây
  - Video Kiểu Dài (30s+): Tách độ 5-10fps/giây là vừa
- **Kích thước độ Rộng Ảnh (Output resolution)**: Kéo về đúng Aspect_Ratio (tỉ lệ khung hình), Đạp trần kích thước Khóa Dừng Ở Chiều Cỡ 1920px.

### Bước 2: Tách Chiết Thành Lát Khung Hình (Extract Frames)

```bash
mkdir -p frames
ffmpeg -i "<VIDEO_PATH>" -vf "fps=<CALCULATED_FPS>,scale=<WIDTH>:-1" -c:v libwebp -quality 80 "frames/frame_%04d.webp"
```

Khi xong, thử check xem bao Lát Frame bằng lệnh: `ls frames/ | wc -l`

### Bước 3: Dựng Giàn Giáo Thư Mục (Scaffold)

```
project-root/
  index.html
  css/style.css
  js/app.js
  frames/frame_0001.webp ...
```

Cấm Nhúng Bundler đóng gói. Code dạng Chay Trọc Vanilla HTML/CSS/JS + Nhập việm CDN libraries thôi.

### Bước 4: Chế Tác file index.html

Phải bám theo Cấu Trúc Khung Mẫu Này (đúng cái mâm Thứ Khảo Này Nhé):

```html
<!-- 1. CỤC Loader tải Loading: #loader > .loader-brand, #loader-bar, #loader-percent -->
<!-- 2. Cái Thanh Ngàm Header Cố định (Fixed header): .site-header > nav with logo + links -->
<!-- 3. Khu Giao Diện Anh Hùng Hero: .hero-standalone (100vh, nền đúc liền khối rắn, Các câu Thơ Dồn Heading dích chẻ tách chữ words) -->
<!--    Gồm những hạt: .section-label, .hero-heading (từng từ phải bọc bằng spans), .hero-tagline -->
<!--    Biểu tượng Vạch cuộn với Mũi mũi -->
<!-- 4. Vùng Vẽ Canvas: .canvas-wrap > canvas#canvas (Khóa Đứng Fixed, trùm full phủ cổng viewport màn hình) -->
<!-- 5. Tấm Rèm Phủ Đen (Dark overlay): #dark-overlay (Kẹp Fixed, Phủ Kín, Không cho chuột chọt qua pointer-events:none) -->
<!-- 6. Phên Viết Chạy Ngang (Marquee(s)): .marquee-wrap > .marquee-text (Dính fixed, 12vw font chữ đại mập) -->
<!-- 7. Khu Bầu Cuộn Lăn (Scroll container): #scroll-container (đặt kích cao 800vh+) -->
<!--    Các Khoang Cấu Khối Nội dung cùng mang data-enter, data-leave, data-animation -->
<!--    Khu Thống Kê Điểm Số với bọn .stat-number[data-value][data-decimals] -->
<!--    Vùng Điểm Kiện Nút Bấm Gọi (CTA section) đi với tem vĩnh sinh data-persist="true" -->
```

Ví dụ dán Cục Mẫu Mục Nội dung (Content section):
```html
<section class="scroll-section section-content align-left"
         data-enter="22" data-leave="38" data-animation="slide-left">
  <div class="section-inner">
    <span class="section-label">002 / Feature</span>
    <h2 class="section-heading">Feature Headline</h2>
    <p class="section-body">Description text here.</p>
  </div>
</section>
```

Ví dụ Thẻ Mâm Điểm Số (Stats):
```html
<section class="scroll-section section-stats"
         data-enter="54" data-leave="72" data-animation="stagger-up">
  <div class="stats-grid">
    <div class="stat">
      <span class="stat-number" data-value="24" data-decimals="0">0</span>
      <span class="stat-suffix">hrs</span>
      <span class="stat-label">Cold retention</span>
    </div>
  </div>
</section>
```

Khảm Bộ thư Viện Trợ Chiến (scripts) dưới cùng cái đáy thẻ body (Theo trình chuẩn mực này nha):
```html
<script src="https://cdn.jsdelivr.net/npm/lenis@1/dist/lenis.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/gsap@3/dist/gsap.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/gsap@3/dist/ScrollTrigger.min.js"></script>
<script src="js/app.js"></script>
```

### Bước 5: Bơm Thẩm Mỹ vào Cốt Mã css/style.css

Lôi nguyên cả bộ **kỹ năng frontend-design (Thiết kế thẩm mỹ mâm ngoài)** vào để đánh bật tính sáng tạo độc đáo khác lạ nha. Đây là chốt mã Cơ Cấu Toán Kỹ Thuật:

```css
:root {
  --bg-light: #f5f3f0;
  --bg-dark: #111111;
  --text-on-light: #1a1a1a;
  --text-on-dark: #f0ede8;
  --font-display: '[DISPLAY FONT]', sans-serif;
  --font-body: '[BODY FONT]', sans-serif;
}

/* Biển chừa cho Chữ lùi biên - Bức tranh Product Mặc Đội Chễm Chệ Giữa Lòng (center) */
.align-left { padding-left: 5vw; padding-right: 55vw; }
.align-right { padding-left: 55vw; padding-right: 5vw; }
.align-left .section-inner,
.align-right .section-inner { max-width: 40vw; }
```

- **Màn Trào Phúng Hero Trùm Tiền Phong**: Cố chèn Hero thành Khung rời 100vh nền Bê Tông đặc khối. Cái khung vẽ Video Canvas trộm Ẩn đi, rồi chỉ trút dần màn áo xé vụn che lộ ra vòng tròn (vùng tròn clip=wipe) chớp qua lúc Màn Hero ngả đầu cuộn đi dần xa.
- **Cuộn dính (Scroll sections)**: Đóng đinh thẻ vị trí `position: absolute` tụ nhốt trong lòng cái bình Scroll container. Cắm rễ ở Ngắt Điểm Đoạn Giữa của khoảnh Vui Đến (enter)/ Xách Lệ Đi (leave), dùng thuật cưa ngang ngả `transform: translateY(-50%)`.
- **Thế Điện Thoại Trẻ Cỏ con Mobile (<768px)**: Tụ đè Chữ Nhanh Xếp Kín Về Giữa Đội Đội Đầu Kín Đôi, Xịt Bồi Nền Phủ màn Đêm để Trợ Khúc chèn. Phá Ngắn cái Kéo Cuộn xuống Độ chừng ~550vh là Vừa ngầu.
- **Đấu Mắt Chữ Thể**: Cấm Tuyệt đối cái Nhạc trò nhúm Dăm Ba `#999` viết Trợ Tánh Lên Nền Giấy Sáng Màu. Hạ gục bằng sắc `#666` làm mốc Tối Thiểu cho Bộ thân bài (body), gọi Ngang bằng `var(--text-on-light)` Tạc Heading Chói Lên.

### Bước 6: Phù Nghệ Mã Cho js/app.js

#### 6a. Lenis Cuộn Êm Dốc Mịn Smooth Scroll (BẮT BUỘC NGẮT)

```js
const lenis = new Lenis({
  duration: 1.2,
  easing: (t) => Math.min(1, 1.001 - Math.pow(2, -10 * t)),
  smoothWheel: true
});
lenis.on("scroll", ScrollTrigger.update);
gsap.ticker.add((time) => lenis.raf(time * 1000));
gsap.ticker.lagSmoothing(0);
```

#### 6b. Bóp Tải Cạn Lát Khung Frame Preloader

Tải Theo Kiểu Hai Miếng: Đút Vào 10 bức Đầu ăn Liền Nuốt Góc Trước Cho nhanh, số Dư Để Mạng Rớt Bữa Kéo Xỉn Nhồi ngầm Sau Cùng. Vặn hiện Kim đồng Đồng Chữ Cho bà Con Ngắm Progress tải. Đóng hộp che Mặt Loader Chỉ Lúc mọi Miếng Ảnh Đã Ẵm Vô Thành Đại Bát!

#### 6c. Biến Điệu Canvas Renderer — Chế Độ Trùm Mền Độn Biên (Padded Cover Mode)

```js
const IMAGE_SCALE = 0.85; // 0.82-0.90 dải êm mềm sweet spot
function drawFrame(index) {
  const img = frames[index];
  if (!img) return;
  const cw = canvas.width, ch = canvas.height;
  const iw = img.naturalWidth, ih = img.naturalHeight;
  const scale = Math.max(cw / iw, ch / ih) * IMAGE_SCALE;
  const dw = iw * scale, dh = ih * scale;
  const dx = (cw - dw) / 2, dy = (ch - dh) / 2;
  ctx.fillStyle = bgColor; // Bắt mạch Lấy Tông Màu Cạnh Viền
  ctx.fillRect(0, 0, cw, ch);
  ctx.drawImage(img, dx, dy, dw, dh);
}
```

- Nhâm nhi (Auto-sample) Sắc Nền Rìa Tông Tự động Quét Vành Ảnh với Độc mã `sampleBgColor()` Cỡ độ Cứ hở 20 Frames.
- Nhúng Bảng Vải Bằng Cọ Thấm Màu Rìa THẬT TRƯỚC LÚC NHƯỜM VẼ MÀU ẢNH TRÙM (lấp đầy miếng biên vắn vệt bị che Đệm Biên viền).
- Nhân Cỡ Độ Dày Nền Rỏ Lên Nghe Rốp Rốp devicePixelRatio Scaling.
- Cho mướn Nhắm: Thuốc đánh vệt Ngả Nhòa gradient vào Biên góc Nhuyễn Nhụi Hơn.

#### 6d. Châm Ngòi Cho Ảnh Cuộn Theo Dòng Cát Bình Scroll (Frame-to-Scroll Binding)

```js
const FRAME_SPEED = 2.0; // 1.8-2.2, Cao thì Hoạt Hình Trôi qua cho Xong Ớm sơ rợ Sớm Đoan hơn.
ScrollTrigger.create({
  trigger: scrollContainer,
  start: "top top",
  end: "bottom bottom",
  scrub: true,
  onUpdate: (self) => {
    const accelerated = Math.min(self.progress * FRAME_SPEED, 1);
    const index = Math.min(Math.floor(accelerated * FRAME_COUNT), FRAME_COUNT - 1);
    if (index !== currentFrame) {
      currentFrame = index;
      requestAnimationFrame(() => drawFrame(currentFrame));
    }
  }
});
```

#### 6e. Lính Thổi Các Pháo Cứ Điểm Từng Cụm (Section Animation System)

Từng đứa Nhỏ đọc tem Trĩ Đáo `data-animation` và bợ Món Quà Rơi Vào Khung hình Theo Lối Nào Ngộ Ra Khác Nhau Dị Biệt. Những Miếng có Tem `data-persist="true"` Đứng Rễ Tại Chỗ Và Sút Quyền Ko Buông Hình Biến Đi Ẩn Nhè. Đè Các Trụ Lô Cốt Tuyệt đối Chết ở Lộ Nước giữa Cái Hòn Miếng Ra Của (enter/leave range) Xẻ `translateY(-50%)`.

```js
function setupSectionAnimation(section) {
  const type = section.dataset.animation;
  const persist = section.dataset.persist === "true";
  const enter = parseFloat(section.dataset.enter) / 100;
  const leave = parseFloat(section.dataset.leave) / 100;
  const children = section.querySelectorAll(
    ".section-label, .section-heading, .section-body, .section-note, .cta-button, .stat"
  );

  const tl = gsap.timeline({ paused: true });

  switch (type) {
    case "fade-up":
      tl.from(children, { y: 50, opacity: 0, stagger: 0.12, duration: 0.9, ease: "power3.out" });
      break;
    case "slide-left":
      tl.from(children, { x: -80, opacity: 0, stagger: 0.14, duration: 0.9, ease: "power3.out" });
      break;
    case "slide-right":
      tl.from(children, { x: 80, opacity: 0, stagger: 0.14, duration: 0.9, ease: "power3.out" });
      break;
    case "scale-up":
      tl.from(children, { scale: 0.85, opacity: 0, stagger: 0.12, duration: 1.0, ease: "power2.out" });
      break;
    case "rotate-in":
      tl.from(children, { y: 40, rotation: 3, opacity: 0, stagger: 0.1, duration: 0.9, ease: "power3.out" });
      break;
    case "stagger-up":
      tl.from(children, { y: 60, opacity: 0, stagger: 0.15, duration: 0.8, ease: "power3.out" });
      break;
    case "clip-reveal":
      tl.from(children, { clipPath: "inset(100% 0 0 0)", opacity: 0, stagger: 0.15, duration: 1.2, ease: "power4.inOut" });
      break;
  }

  // Play/Cua Lại Tùy Mức Chạy Cuộn của ScrollTrigger (Theo Vạch Điểm Tịch).
  // Nếu Mà Chủng Tử Cương Quyết Persist thì Đừng Quắp Đầu Re-verse Kéo Nữa nếu nó Phọt qua Giáp Dấu Kẻ Cuối (Leave_point)
}
```

#### 6f. Các Con Số Múa (Counter Animations)

```js
document.querySelectorAll(".stat-number").forEach(el => {
  const target = parseFloat(el.dataset.value);
  const decimals = parseInt(el.dataset.decimals || "0");
  gsap.from(el, {
    textContent: 0,
    duration: 2,
    ease: "power1.out",
    snap: { textContent: decimals === 0 ? 1 : 0.01 },
    scrollTrigger: { trigger: el.closest(".scroll-section"), start: "top 70%", toggleActions: "play none none reverse" }
  });
});
```

#### 6g. Đèn Rọi Biển Văn Bảng Ngang (Horizontal Text Marquee)

```js
document.querySelectorAll(".marquee-wrap").forEach(el => {
  const speed = parseFloat(el.dataset.scrollSpeed) || -25;
  gsap.to(el.querySelector(".marquee-text"), {
    xPercent: speed,
    ease: "none",
    scrollTrigger: { trigger: scrollContainer, start: "top top", end: "bottom bottom", scrub: true }
  });
  // Biến Hình Fade Ngợp Ánh Đèn (marquee fade in/out) dựa vô Khoảng lăn mây Cuộn scroll lấy phép Ngả Áo Mờ transitions opacity mà đánh.
});
```

#### 6h. Tấm Voan Trùm Đen Phủ Mờ Cõi Tịch (Dark Overlay)

```js
function initDarkOverlay(enter, leave) {
  const overlay = document.getElementById("dark-overlay");
  const fadeRange = 0.04;
  ScrollTrigger.create({
    trigger: scrollContainer,
    start: "top top",
    end: "bottom bottom",
    scrub: true,
    onUpdate: (self) => {
      const p = self.progress;
      let opacity = 0;
      if (p >= enter - fadeRange && p <= enter) opacity = (p - (enter - fadeRange)) / fadeRange;
      else if (p > enter && p < leave) opacity = 0.9;
      else if (p >= leave && p <= leave + fadeRange) opacity = 0.9 * (1 - (p - leave) / fadeRange);
      overlay.style.opacity = opacity;
    }
  });
}
```

#### 6i. Kỹ Xảo Kéo Vén Lộ Rèm Mâm Tròn Tái Sinh Hero (Circle-Wipe Hero Reveal)

```js
function initHeroTransition() {
  ScrollTrigger.create({
    trigger: scrollContainer,
    start: "top top",
    end: "bottom bottom",
    scrub: true,
    onUpdate: (self) => {
      const p = self.progress;
      // Tráng Hero Bay Màu Biến Lụn Khi Máy Lăn Cuộn Cuộn Sinh
      heroSection.style.opacity = Math.max(0, 1 - p * 15);
      // Giật Dãn Tàn Tật Khuôn Tấm rèm Biến Dịch Clip-Path Hình Tròn Tán
      const wipeProgress = Math.min(1, Math.max(0, (p - 0.01) / 0.06));
      const radius = wipeProgress * 75; // 0% tiến Ra Biên Ngoại 75% độ lớn Trủng Cục viewport
      canvasWrap.style.clipPath = `circle(${radius}% at 50% 50%)`;
    }
  });
}
```

### Bước 7: Kháng Lệnh Thí Sát (Test)

1. Giáng Phá Khúc Địa Nội Vi (Serve local): Chạy `npx serve .` (hay `python -m http.server 8000`)
2. Rút Rã Cuộn Thắng Trôi Suôn (Scroll through fully) — Kiểm Điểm Sát Sao Lỗi Thể Loại Animation (Section Chồng Nối Không Trùng Nhau Đểu Đểu)
3. Điểm Chuẩn Các Hạng Nữ Trang: Lenis Trượt Kênh Ngang Mịn, Hàng Khung Load Cát Video Trọn Bộ Nuột Nà, Tàu bay Trượt Stagger Múa Dòng Vào Dập Dìu, Đầu Xe Ma-Kí Lượn Đâm Sầm Marquee, Đám Chữ Chạy Count Up Nút Nút Nhẩy Nhót Nhịp Cần, Bóng Ma Ẩn Ảnh Trùm Tắt Gọn Gập Phủ Khởi Rã Nửa, Và Quả Cốt Vét CTA Khẳng Hiện Vĩnh Cửu Phút Cuối Nhất!.

## Trạm Ký Quyết Loại Cốt Animation Bật Gọi Mhanh (Animation Types Quick Reference)

| Loai Nước | Khởi Căn Thể Địa Hình (Initial State) | Đi Tựu Ngã Khách Tới (Animate To) | Trường Đọa Gian Trú (Duration) |
|------|--------------|-----------|----------|
| `fade-up` | y:50, opacity:0 | y:0, opacity:1 | 0.9s |
| `slide-left` | x:-80, opacity:0 | x:0, opacity:1 | 0.9s |
| `slide-right` | x:80, opacity:0 | x:0, opacity:1 | 0.9s |
| `scale-up` | scale:0.85, opacity:0 | scale:1, opacity:1 | 1.0s |
| `rotate-in` | y:40, rotation:3, opacity:0 | y:0, rotation:0, opacity:1 | 0.9s |
| `stagger-up` | y:60, opacity:0 | y:0, opacity:1 | 0.8s |
| `clip-reveal` | clipPath:inset(100% 0 0 0) | clipPath:inset(0% 0 0 0) | 1.2s |

Thảy Tất tần Tật mâm Nước Chữ Căn Sử Dụng thuật Stagger Rải Réo (0.1-0.15s) Mẫu Mượt Vát `power3.out` (Bớt Nhóm mâm Phủ Phóng `scale-up`: Sài độ `power2.out`, Cục Bóc Cào Lột Ngược `clip-reveal`: Phập Cốt Đâm Toạc `power4.inOut`).

## Rác Rưởi Phản Nghịch - Kẻ Thù Thảm Họa Tộc Code Cần Chủng Diệt (Anti-Patterns)

- **Tráo Bài Gài Ảnh (Cycling feature cards) Đè Pin Nhét Trụ Lỗ (pinned section)** — Ai Lại Cấy Cái Ách Sống Nghèo Khổ Bằng Khúc Kẽo Kẹt Rẹt Rẹt Cho Mỗi Dòng Trụ Vội Cuộn Rất Nhanh Xong Xóa Cho Vội, Thần Cổ Bắt Ép Cho Cả 1 Mảnh 8-10% Tầm Khu Scroll Dày Sụ Cho Đám Tính Năng Phô Rương Riêng 1 Đòn Animation Giải.
- **Kỹ Xảo Che Tuyết Chết (Pure cover mode)** (Áo Mặc Max Thừa Cỡ Hàm `Math.max` Mức độ Điểm Tỉ 1.0) — Cấm Đục Chồng Vọng Header Cửa, Xài Mả Hệ Môn Ô Tầm Tỉ Số Điểm Ô Trục Trúng Chỗ `IMAGE_SCALE` = 0.82-0.90 Nà Này.
- **Đóng Ốp Chặn Rào Khép Sát Hình Màn Hiển Chiếu Khung Viền Rỗng Căn Không Lấp Tường Đủ Nhép Mép Chờ (Pure contain mode `Math.min`)** — Ép Thế sẽ Cấu Móc Xơ Rìa Border Bo Góc Không Làm Dính Viền.
- **Tốc Biểu Tróc Hình Khung Đi Lạc Khớp Lệch Trùng FRAME_SPEED < 1.8** — Quá Xệ Chậm Đuể Rối Oằn Cơ Ngón, Cấm Luôn. Phải 1.8-2.2
- **Tướng Rào Anh Hùng Đai Vượt Chỉnh Lấn Dành Bãi Kẽ Hero < 20% scroll range** — Chưa Mịp Nhìn Chưa Tới Mặt Chảo Cảm Nhận Phân Tiết Lấn Nốt Tràng Ấn.
- **Tuồng Đuôi Ngựa Khớp Kéo Khóc Gọi Bạn Phép Cũ Cứ Tái Xong Là Đắp Nhập Lặp (Same animation for consecutive sections)** — Hễ Mới Có Màn Múa Này Trình Bày Ra Thi Cầm Trịnh Giáp Không Được Lấy Bản Củi Tóc Cái Thứ Cũ Vào Đoạn Theo Kéo Sát Gáy!
- **Đội Hình Gàn Cột Ngắn Đủ Tội Cắn Càn (Wide centered grids over canvas)** — Tự Bỏ Và Trải Kéo Ngang Đúc Dàn Trải Cho Quắp Xuống Vệ Đàng Tràng Vuốt Chái Cột Ngoại Ô Khu Vành Lớn (40% side zone).
- **Hành Khoang Thể Hẹp Bé Đoạn Scroll height < 800vh** Dành Chi Trả Tựa Nhẩm Chỗ Điền Thêm Đủ Ngang 6 Sections — Mọi Đứt Vịn Trôi Bể Tất, Chật Quá!!!

## Lối Vạch Sắc Biên Quỷ Quái Hình Dao Cắt Clip-Path (Clip-Path Variations)

- Căng Tròn Rạch Mở (Circle reveal): `circle(0% at 50% 50%)` → `circle(75% at 50% 50%)`
- Gạt Gươm Rẹt Bén Từ Cạnh Trái Vuốt Mép (Wipe from left): `inset(0 100% 0 0)` → `inset(0 0% 0 0)`
- Lau Điểm Nhấc Nẹp Vẩy Lên Đất Phía Đáy Thủng Lưới (Wipe from bottom): `inset(100% 0 0 0)` → `inset(0% 0 0 0)`
- Chạm Bát Giác Định Hướng Đóng Sập Cuối Đời Tà Diễn (Custom polygon): `polygon(50% 0%, 50% 0%, 50% 100%, 50% 100%)` → `polygon(0% 0%, 100% 0%, 100% 100%, 0% 100%)`

## Dò Mìn Đoán Cách Mò Trạm Nghẽn Trị Bịnh Hóc (Troubleshooting)

- **Ảnh Không Nhả Vô (Frames not loading)**: Lỗi Ép Phục Vụ Địa Khí (Serve HTTP). Tránh Dùng Đòn Chạy Bộ `file://` ném qua URL Chrome Bịp.
- **Rồ Khực Khục Ho Phản Độn Trườn (Choppy scrolling)**: Bốc Phén Giá Tiêm Scrub Tăng Khí (`scrub` value), Cưa Tớt Rác Frame Giảm Chút Xuống Lệ (Reduce Frame count).
- **Bạc Bạch Dương Nước Đốm Chớp Flashes (White flashes)**: Tại Khung Đốc Đi Sớm Che Rèm. Bắt Rằng Tất Cả Cỏ Dại Khung Cọ Trọn Ổ Thì Mới Di Dời Gạch Tiêu Bật Che Cửa Khóa Cẩu Lộ Lọc Nước Thể Cục Mịch Ổ Loader Bọc Ngoài Đi!
- **Bảng Trắng Nhỉ Điểm Xé Đốm Ngờ Vực Blur Đi Hình Canvas Cầu Hình (Blurry canvas)**: Mã Hóa Nẹp Đóng devicePixelRatio Dành Che Thủng Lô Cấu Phổ Tỏa Ra Hình Scale Lồng Khuôn To Canvas Dimensions Liền Tay!
- **Chọi Đá Lenis Chế Cổ (Lenis conflicts)**: Nắm Co Ngay Liền Chuỗi Thuộc Đoạn Rắn Câu Dây Nối Nợ Đời `lenis.on("scroll", ScrollTrigger.update)` Hết Tiền Không Vậy!
- **Vòng Đo Bộ Lưỡi Liềm Nhất Đếm Số Giả Trâu Điên Bỏ (Counters not animating)**: Mất Xác Cái Ngón Triệu Thuộc Biến Data `data-value` Rồi. Bấm Nhanh Chạy Bờ Chớp Điểm Decimals Ẵm Cân Cho Đều Vào Cột Nhịp.
- **Lụt Cạn Ốm Kính Cho Gạch Chéo Sóng Ở Mobile Thiết Điện Thuộc Điện Giả Nho Lẻ Thể Phách (Memory issues on mobile)**: Hảm Frame Đoạt Giải Rút Về < 150 Bảng Nén Rì Rập Hình. Đập Cỡ Ngót Resize Nét Thép Còn 1280px Nửa Đường Cuống Cho Bo!
