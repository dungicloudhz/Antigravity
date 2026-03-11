---
name: excalidraw-diagram
description: Sử dụng khi ai đó yêu cầu vẽ một biểu đồ, tạo một sơ đồ Excalidraw, hoặc xây dựng một biểu đồ có thể chỉnh sửa. Đây là kỹ năng mặc định cho tất cả các yêu cầu về sơ đồ.
---

## Quy trình làm việc (Workflow)

### Bước 1: Hiểu yêu cầu
Trước khi tạo bất cứ thứ gì, hãy đảm bảo bạn biết:
- Họ đang muốn vẽ sơ đồ cho khái niệm hay hệ thống nào?
- Các thành phần hoặc phần chính là gì?
- Luồng hoặc mối quan hệ giữa chúng là gì?

Nếu yêu cầu chung chung (ví dụ: "vẽ sơ đồ của Docker"), hãy hỏi 1-2 câu hỏi làm rõ:
- Khía cạnh cụ thể nào? (kiến trúc, mạng, volumes, v.v.)
- Mức độ chi tiết ra sao? (tổng quan cấp cao hay chi tiết bên trong)

### Bước 2: Nghiên cứu nếu cần
Nếu bạn không tự tin về độ chính xác kỹ thuật của khái niệm, hãy nghiên cứu nó trước khi vẽ sơ đồ. Xác minh:
- Tên các thành phần và mối quan hệ chính xác
- Phân cấp và lồng nhau chuẩn xác
- Hướng của luồng dữ liệu chính xác

### Bước 3: Lên kế hoạch bố cục
Trước khi viết bất kỳ file JSON nào, hãy phác thảo bố cục trong đầu:
- Các phần chính là gì? (từ trái sang phải hoặc từ trên xuống dưới)
- Cái gì nằm gọn trong cái gì?
- Các mũi tên kết nối những gì với những gì?

Viết kế hoạch cho các phần:
```
[Section A: w=170] --40px gap-- [Section B: w=170] --40px gap-- [Section C: w=640]
```

### Bước 4: Tạo các phần tử
Xây dựng các phần tử theo thứ tự:
1. Các hộp bên ngoài / các container trước
2. Văn bản tiêu đề của luồng/phần
3. Các phần tử lồng nhau (từ trên xuống dưới trong mỗi phần)
4. Mũi tên và nhãn mũi tên cuối cùng

### Bước 5: Lưu và bàn giao
1. Lưu thành `[concept-slug].excalidraw` trong thư mục hiện tại
2. Hiển thị toàn bộ file JSON trong một khối mã (code block) để người dùng có thể sao chép trực tiếp
3. Mô tả ngắn gọn sơ đồ hiển thị cái gì và mỗi vùng màu đại diện cho điều gì
4. Nói cho người dùng cách để sử dụng file này:

> **Cách xem và chỉnh sửa sơ đồ của bạn:**
> - Đi tới excalidraw.com (miễn phí, không cần tài khoản)
> - Tùy chọn A: Nhấn vào menu (biểu tượng hamburger ở góc trên bên trái) > "Open" > chọn file `.excalidraw`
> - Tùy chọn B: Sao chép khối mã JSON ở trên, mở excalidraw.com, và dán nó bằng Ctrl+V / Cmd+V
> - Mọi phần tử đều có thể chỉnh sửa hoàn toàn -- kéo để di chuyển, nắm vào các điểm (handles) để đổi kích cỡ, nhấp đúp để chỉnh sửa văn bản

### Bước 6: Xử lý phản hồi
Nếu người dùng yêu cầu thay đổi:
- Dịch chuyển một phần tử = cập nhật tọa độ x/y trên phần tử đó + tất cả các phần tử phụ thuộc vào nó
- Thay đổi văn bản = cập nhật cả trường `text` và `originalText`
- Thêm một vùng = chỉ định cho nó một màu mới từ bảng màu, giữ khoảng cách nhất quán
- Nếu một sơ đồ trở nên phức tạp (20+ phần tử), hãy xây dựng theo từng khu vực (section by section) để tránh lỗi tọa độ

---

## Quy tắc Cực kỳ Quan trọng: Độ Tương phản Văn bản

Văn bản bên trong các hình có màu nền phải đọc được. Sử dụng `#1e1e1e` (gần đen) hoặc `#343a40` (xám đậm) cho tất cả văn bản bên trong các hình có màu khối. Không bao giờ sử dụng màu viền (strokeColor) của vùng đó cho văn bản nằm trên nền của nó (ví dụ: chữ màu vàng trên nền vàng là không thể đọc nổi). Chỉ dành strokeColor để dùng cho đường viền các hình và mũi tên thôi.

---

## Nguyên tắc Thiết kế

**Màu sắc kể câu chuyện:** Một màu cho mỗi khu vực logic. Mọi thứ trong khu vực "đầu vào" (input) có màu xanh dương. Mọi thứ trong khu vực "đầu ra" (output) có màu xanh lá cây. Người xem nên hiểu cấu trúc trước khi đọc bất kỳ chữ nào.

**Lồng ghép hiển thị sự bao hàm (containment):** Nếu X nằm trong Y, hộp của X được vẽ bên trong hộp của Y với khoảng cách padding nhất quán. Tọa độ là tọa độ tuyệt đối, không phải tương đối: `child_x = parent_x + padding`.

**Nhãn nên ngắn gọn:** 2-5 từ trên mỗi nhãn. Những giải thích dài hơn trở thành các ghi chú/chú thích (annotations) với kích thước fontSize nhỏ hơn và màu nhạt hơn (`#868e96`).

**Khoảng trắng là cấu trúc:** Khoảng trống tối thiểu 15px giữa các phần tử anh em (cùng cấp). Tối thiểu 40px giữa các phần chính.

**Mũi tên mang ý đồ:** Tô màu mũi tên sao cho khớp với mục đích. Dán nhãn mọi mũi tên nếu mục đích của nó không đủ rõ ràng.

---

## Hệ thống Bố cục (Layout)

Luôn luôn lên kế hoạch tọa độ trước khi viết file JSON.

1. Xác định các phần chính (trái-sang-phải hoặc trên-xuống-dưới)
2. Chỉ định chiều rộng cố định và tọa độ x bắt đầu cho mỗi phần
3. Tính toán các khoảng trống (gaps): 40-60px giữa các phần chính, 15-25px giữa các phần tử anh em
4. Làm việc từ trên xuống dưới trong mỗi phần: `next_y = current_y + current_height + gap`

**Quy tắc khoảng cách (Padding):**
- Hộp bên ngoài đến nhãn bên trong: offset khoảng 8-10px từ đỉnh
- Hộp bên ngoài đến hộp được lồng vào: 10-15px bù đắp cho tất cả các chiều (viền bao quanh)
- Phần tử anh em (cùng cấp): cách nhau 10-15px

**Thủ thuật cho chiều rộng văn bản:** Đặt chiều rộng văn bản = chiều rộng hộp chứa nó. Văn bản sẽ tự động căn giữa khi có thuộc tính `textAlign: "center"`.

**Nhãn cho mũi tên:** Đặt nó như các đoạn văn bản tách biệt, ở vị trí cao hơn tâm của trục y mũi tên khoảng 20-25px, độ rộng và x khớp với mũi tên.

**Ví dụ Toán học Tọa độ:**
```
Section A: x=30,  w=170  -> right edge = 200
Gap:                        40px
Section B: x=240, w=170  -> right edge = 410
Gap:                        40px
Section C: x=450, w=600  -> right edge = 1050
```

---

## Hệ Thống Màu

| Vùng (Zone) | Dùng cho | Màu Viền (strokeColor) | Màu Nền (backgroundColor) |
|------|---------|-------------|-----------------|
| Xanh dương (Blue) | Đầu vào, nguồn, dịch vụ external | `#1971c2` | `#e7f5ff` |
| Vàng (Yellow) | Chuyển đổi dữ liệu, xử lý | `#f59f00` | `#fff9db` |
| Xanh lá (Green) | Đầu ra, containers, thành công (success) | `#2f9e44` | `#d3f9d8` |
| Tím (Purple) | Lớp dùng chung (shared layers), cơ sở hạ tầng | `#862e9c` | `#f3d9fa` |
| Đỏ (Red) | Host OS, cảnh báo, lỗi | `#c92a2a` | `#ffe3e3` |
| Xám (Gray) | Phần cứng, các container trung tính | `#495057` | `#f8f9fa` |

Cho các biến/vùng lồng nhau, hãy thay đổi độ sáng vùng màu như sau:
- Mức ngoài cùng: sáng nhất (ví dụ: `#d3f9d8`)
- Mức bên trong: trung bình (ví dụ: `#8ce99a`)
- Lồng sâu nhất: cận trung bình (ví dụ: `#b2f2bb`)

---

## Kích cỡ Font Chữ (Typography Scale)

| Vai trò | fontSize | fontFamily |
|------|----------|------------|
| Diagram title (Tiêu đề biểu đồ) | 32-36 | 1 (Virgil) |
| Section header (Tiêu đề bộ phận) | 20-24 | 1 |
| Element label (Nhãn phần tử) | 16-18 | 1 |
| Annotation (Ghi chú) | 14-15 | 1 |
| Small note (Ghi chú nhỏ xíu) | 12-13 | 1 |
| Code label (Nhãn mã code) | 14-16 | 3 (Cascadia) |

Chiều rộng (width) văn bản = Chiều rộng hộp chứa (parent). Tọa độ x/y của text bù thêm khoảng 8-10px so với x/y của hộp chứa tạo khoảng padding.

---

## Lược Đồ (Schema) Các Phần Tử

Mỗi thành phần cần những dữ liệu gốc này. Không được phép bỏ xót tiêu chuẩn nào cả.

### Schema Rễ/Cơ Bản (Dành tất cả phần tử)
```json
{
  "id": "unique-string",
  "type": "rectangle|ellipse|diamond|arrow|line|text|freedraw",
  "x": 0, "y": 0,
  "width": 100, "height": 50,
  "angle": 0,
  "strokeColor": "#1e1e1e",
  "backgroundColor": "transparent",
  "fillStyle": "solid",
  "strokeWidth": 2,
  "strokeStyle": "solid",
  "roughness": 1,
  "opacity": 100,
  "groupIds": [],
  "frameId": null,
  "roundness": null,
  "boundElements": [],
  "updated": 1,
  "link": null,
  "locked": false
}
```

### Text (chữ) fields (thêm vào lớp Base ở trên)
```json
{
  "text": "Label text",
  "fontSize": 16,
  "fontFamily": 1,
  "textAlign": "center",
  "verticalAlign": "top",
  "containerId": null,
  "originalText": "Label text",
  "lineHeight": 1.25
}
```

### Schema Mũi tên (Arrows) (thêm vào Base)
```json
{
  "points": [[0, 0], [100, 0]],
  "lastCommittedPoint": null,
  "startBinding": null,
  "endBinding": null,
  "startArrowhead": null,
  "endArrowhead": "arrow"
}
```

### Giá trị Chìa khóa (Key values)
- **fontFamily:** 1 = Virgil (vẽ tay, mặc định), 2 = Helvetica, 3 = Cascadia (monospace, đơn cỡ)
- **roughness:** 0 = mượt mà, 1 = hơi thô (cảm giác đặc trưng của Excalidraw), 2 = cực thô ráp
- **fillStyle:** `"solid"` với các biểu đồ gọn gàng, `"hachure"` (kiểu nét gạch gạch truyền thống của Excalidraw)
- **roundness:** `null` = góc vuông góc nhọn, `{"type": 3}` = Hình chữ nhật bo góc, `{"type": 2}` = Mũi tên cong
- **strokeStyle:** `"solid"`, `"dashed"` (các đường đứt ngoãn kết nối tùy chọn), `"dotted"`

---

## Các Mẫu Phổ Biến

### Hộp được dán nhãn (Labeled box)
```
[Rect: x, y, w, h]
[Title text: x, y+10, w, fontSize=18]
[Subtitle: x, y+38, w, fontSize=14, strokeColor=#868e96]
```

### Nested container (Vùng chứa bị lồng vào nhau)
```
[Host rect: x=0, y=0, w=640, h=500]
[Host label: x=0, y=10, w=640]
[Item 1: x=15, y=50, w=190, h=200]
[Item 2: x=225, y=50, w=190, h=200]
[Item 3: x=435, y=50, w=190, h=200]
```

### Mũi tên và nhãn dán
```
[Arrow: x=start_x, y=mid_y, width=gap_width, points=[[0,0],[gap_width,0]]]
[Label: x=start_x, y=mid_y-25, width=gap_width, textAlign=center]
```

---

## Wrapper Chuẩn JSON

Mọi biểu đồ sẽ sử dụng lớp vỏ (shell) này:
```json
{
  "type": "excalidraw",
  "version": 2,
  "source": "https://excalidraw.com",
  "elements": [ ... ],
  "appState": {
    "gridSize": null,
    "viewBackgroundColor": "#ffffff"
  },
  "files": {}
}
```
