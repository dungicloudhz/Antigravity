---
name: Nano Banana 2 Image Generation Master
description: Một kỹ năng được hình thức hóa để tạo hình ảnh cực kỳ chân thực, siêu kiểm soát sử dụng mô hình Nano Banana 2 (Gemini 3.1 Flash) thông qua các prompt JSON được tham số hóa.
---

# Bậc thầy Tạo Ảnh Nano Banana 2 (Image Generation Master)

## Mục tiêu
Mục đích của kỹ năng này là cung cấp một phương pháp chuẩn hóa, kiểm soát cao để tạo hình ảnh bằng mô hình AI Nano Banana 2 (hoặc bất kỳ mô hình lõi nào được kết nối với công cụ `generate_image`). Bằng cách thực thi nghiêm ngặt một lược đồ JSON có cấu trúc (schema JSON), kỹ năng này sẽ trung hòa các thiên lệch mặc định của AI (như quá nhẵn, trung bình hóa dataset, hoặc phong cách "nhựa" giả tạo của AI) và đảm bảo đầu ra nguyên bản, không qua chỉnh sửa, siêu chân thực.

## Điều kiện tiên quyết
- Có quyền truy cập vào công cụ `generate_image`.
- Hiểu rõ các đặc điểm về Đối tượng (Subject), Ánh sáng (Lighting), và Camera mà người dùng mong muốn.

## Cấu trúc Lược đồ Cốt lõi (Core Schema Structure)
Khi xây dựng prompt cho công cụ `generate_image`, bạn **BẮT BUỘC MỘT CÁCH NGHIÊM NGẶT** phải sử dụng lược đồ JSON sau làm nền tảng. Hãy điền các giá trị chuỗi (string) bằng các chi tiết ở cấp độ vi mô, cực kỳ sâu sắc.

```json
{
  "task": "string - Mục tiêu ở mức độ cao (ví dụ: 'sports_selfie_collage', 'single_macro_portrait')",
  
  "output": {
    "type": "string - ví dụ: 'single_image', '4-panel_collage'",
    "layout": "string - ví dụ: '1x1', '2x2_grid', 'side-by-side'",
    "aspect_ratio": "string - ví dụ: '3:4', '16:9', '4:5'",
    "resolution": "string - ví dụ: 'ultra_high', 'medium_low'",
    "camera_style": "string - ví dụ: 'smartphone_front_camera', 'professional_dslr'"
  },

  "image_quality_simulation": {
    "sharpness": "string - ví dụ: 'tack_sharp', 'slightly_soft_edges'",
    "noise": "string - ví dụ: 'unfiltered_sensor_grain', 'visible_film_grain', 'clean_digital'",
    "compression_artifacts": "boolean - true nếu cố gắng mô phỏng ảnh người dùng tải lên (UGC)",
    "dynamic_range": "string - ví dụ: 'limited', 'hdr_capable'",
    "white_balance": "string - ví dụ: 'slightly_warm', 'cool_fluorescent'",
    "lens_imperfections": [
      "array of strings - ví dụ: 'subtle chromatic aberration', 'minor lens distortion', 'vignetting'"
    ]
  },

  "subject": {
    "type": "string - ví dụ: 'human_portrait', 'nature_macro', 'infographic_flatlay'",
    "human_details": {
      "//": "Chỉ sử dụng khối này cho đối tượng là người",
      "identity": "string",
      "appearance": "string - Cực kỳ chi tiết (ví dụ: thấy rõ lỗ chân lông, hơi đỏ nhẹ trên da)",
      "outfit": "string"
    },
    "object_or_nature_details": {
      "//": "Chỉ sử dụng khối này cho đối tượng KHÔNG PHẢI người",
      "material_or_texture": "string - ví dụ: 'brushed aluminum', 'dew-covered velvety petals'",
      "wear_and_tear": "string - ví dụ: 'subtle scratches on the anodized finish', 'browning edges on leaves'",
      "typography": "string - ví dụ: 'clean sans-serif overlaid text, perfectly legible'"
    }
  },

  "multi_panel_layout": {
    "grid_panels": [
      {
        "panel": "string - ví dụ: 'top_left', 'full_frame' (nếu không phải grid)",
        "pose": "string - ví dụ: 'slight upward selfie angle, relaxed smile'",
        "action": "string - ví dụ: 'holding phone with one hand, casual posture'"
      }
    ]
  },

  "environment": {
    "location": "string - ví dụ: 'gym or outdoor sports area'",
    "background": "string - Cái gì nằm phía sau đối tượng (ví dụ: 'blurred gym equipment')",
    "lighting": {
      "type": "string - ví dụ: 'natural or overhead gym lighting', 'harsh direct sunlight'",
      "quality": "string - ví dụ: 'uneven, realistic, non-studio', 'high-contrast dramatic'"
    }
  },

  "embedded_text_and_overlays": {
    "text": "string (tùy chọn)",
    "location": "string (tùy chọn)"
  },

  "structural_preservation": {
    "preservation_rules": [
      "array of strings - ví dụ: 'Tỷ lệ vật lý chính xác phải được bảo toàn (Exact physical proportions must be preserved)'"
    ]
  },

  "controlnet": {
    "pose_control": {
      "model_type": "string - ví dụ: 'DWPose'",
      "purpose": "string",
      "constraints": ["array of strings"],
      "recommended_weight": "number"
    },
    "depth_control": {
      "model_type": "string - ví dụ: 'ZoeDepth'",
      "purpose": "string",
      "constraints": ["array of strings"],
      "recommended_weight": "number"
    }
  },

  "explicit_restrictions": {
    "no_professional_retouching": "boolean - thường là true đối với phong cách chân thực",
    "no_studio_lighting": "boolean - thường là true với ảnh chụp lén/tự nhiên (candid shots)",
    "no_ai_beauty_filters": "boolean - BẮT BUỘC là true để tránh giao diện nhựa giả",
    "no_high_end_camera_look": "boolean - true nếu đang mô phỏng ảnh chụp bằng điện thoại thông minh"
  },

  "negative_prompt": {
    "forbidden_elements": [
      "array of strings - Danh sách LỚN các phong cách AI bị chặn, bắt buộc để có độ chân thực cực độ. Ví dụ: 'anatomy normalization', 'body proportion averaging', 'dataset-average anatomy', 'wide-angle distortion not in reference', 'lens compression not in reference', 'cropping that removes volume', 'depth flattening', 'mirror selfies', 'reflections', 'beautification filters', 'skin smoothing', 'plastic skin', 'airbrushed texture', 'stylized realism', 'editorial fashion proportions', 'more realistic reinterpretation'"
    ]
  }
}
```

## Mô hình thứ 2: Định dạng Tự sự Dày đặc (Tối ưu hóa cho các API như Kie.ai)
Khi thực thi các lệnh gọi API tới các điểm cuối tạo ảnh tiêu chuẩn (thường chỉ chấp nhận một string prompt), sẽ cực kỳ mạnh mẽ nếu bạn nén cấu trúc logic phía trên thành một JSON string phẳng, cô đặc chứa một khối văn bản mô tả khổng lồ.

```json
{
  "prompt": "string - Một đoạn tường thuật mô tả dày đặc, siêu chi tiết. Sử dụng các thông số máy ảnh cụ thể (ống kính 85mm, f/1.8, ISO 200), các khuyết điểm rõ ràng (lỗ chân lông rõ nét, mẩn đỏ nhẹ, tàn nhang tế nhị, vết mụn nhẹ), hành vi chiếu sáng (đèn flash trực tiếp trên máy ảnh tạo ra các điểm nhấn sáng chói), và các lệnh phủ định trực tiếp (Không làm đẹp hoặc làm thay đổi các đặc điểm trên khuôn mặt).",
  "negative_prompt": "string - Một danh sách cách nhau bằng dấu phẩy gồm các yếu tố làm giảm độ chân thực (không có da nhựa plastic skin, không có đồ họa máy tính CGI).",
  "image_input": [
    "array of strings (URLs) - Tùy chọn. Các ảnh đầu vào để chuyển đổi hoặc dùng làm tham chiếu (tối đa 14 ảnh). Định dạng: URL đến jpeg, png, hoặc webp. Kích thước tối đa: 30MB."
  ],
  "api_parameters": {
    "google_search": "boolean - Tùy chọn. Sử dụng Search Web Google làm nền tảng",
    "resolution": "string - Tùy chọn. '1K', '2K', hoặc '4K' (mặc định là 1K)",
    "output_format": "string - Tùy chọn. 'jpg' hoặc 'png' (mặc định là jpg)",
    "aspect_ratio": "string - Tùy chọn. Ghi đè CLI aspect_ratio (ví dụ: '16:9', '4:5', 'auto')"
  },
  "settings": {
    "resolution": "string",
    "style": "string - ví dụ: 'documentary realism'",
    "lighting": "string - ví dụ: 'direct on-camera flash'",
    "camera_angle": "string",
    "depth_of_field": "string - ví dụ: 'shallow depth of field'",
    "quality": "string - ví dụ: 'high detail, unretouched skin'"
  }
}
```

## Thực hành Tốt nhất & Mẹo Ngôn ngữ Tự nhiên

1.  **Toán học Máy ảnh (Camera Mathematics):** Luôn xác định tiêu cự, khẩu độ và ISO chính xác (ví dụ: `ống kính 85mm, f/2.0, ISO 200`). Điều này ép mô hình giả lập vật lý quang học thay vì kết xuất kỹ thuật số.
2.  **Khuyết điểm Rõ ràng (Explicit Imperfections):** Những từ như "chân thực (realistic)" là chưa đủ. Hãy đọc tên khuyết điểm: `mẩn đỏ nhẹ (mild redness)`, `tàn nhang tế nhị (subtle freckles)`, `vết mụn nhẹ (light acne marks)`, `không chải chuốt chăm sóc da (unguided grooming)`.
3.  **Lệnh Trực tiếp (Direct Commands):** Sử dụng các lệnh phủ định bắt buộc *bên trong* đoạn prompt tích cực: `Không làm đẹp hoặc làm thay đổi các đặc điểm trên khuôn mặt. Không có phong cách trang điểm. (Do not beautify or alter facial features. No makeup styling.)`
4.  **Hành vi Chiếu sáng (Lighting Behavior):** Đừng chỉ gọi tên loại đèn, hãy gọi tên những gì nó làm: `nhiếp ảnh flash trực tiếp, tạo ra các điểm highlight sắc nét trên da và phông nền hơi đổ bóng.`
5.  **Chất liệu Phi nhân loại (Sản phẩm/Thiên nhiên):** Khi tạo các vật thể không phải người, hãy thay thế logic về da/quần áo bằng vật lý vật liệu cực hạn. Định nghĩa các vết xước trên bề mặt (ví dụ: "vết xước siêu nhỏ trên nhôm Anodize"), sự tán xạ ánh sáng (ví dụ: "tán xạ dưới bề mặt thông qua các cánh hoa đọng sương"), hoặc bố cục đồ họa (ví dụ: "bố cục phẳng, kiểu chữ sans-serif gọn gàng").
6.  **Khối Phủ định Bắt buộc:** Bạn BẮT BUỘC phải bao gồm khối negative prompt mở rộng (ví dụ: cấm vĩnh viễn việc "làm mịn da - skin smoothing" và "chuẩn hóa giải phẫu - anatomy normalization").
7.  **Tránh Làm hỏng ảnh quá mức (Bẫy Nhiễu Noise Trap):** Mặc dù việc mô phỏng các lỗi máy ảnh (như `compression artifacts`) có thể giúp tăng độ tự nhiên, tuy nhiên, việc đẩy cường độ cao tới mức `ISO 3200` hay `heavy film grain` ở các môi trường có độ tương phản mạnh (chẳng hạn như đường phố neon ban đêm) sẽ thực sự kích hoạt bản năng làm "tranh kỹ thuật số / tranh minh họa" vốn có của con AI. Giữ cài đặt độ ISO ở mức dưới 800 và chủ yếu dựa vào *các khuyết điểm vật lý của chủ thể* (như có lông tơ vùng mặt, hoặc có một số vết xước đối xứng trên lỗ chân lông) thay vì phụ thuộc vào tỷ lệ nhiễu khủng khiếp của máy ảnh để có thể tạo ra cảm giác ảnh chụp thực thụ.

## Hướng dẫn Tham chiếu Chính
Nếu bạn cần bản phân tích chi tiết toàn bộ lược đồ, các tùy chọn tham số, hoặc cấu trúc JSON phức tạp cho lưới gồm nhiều ô pane, hãy tham khảo tài liệu gốc dự án:
`[Master Prompt Reference Guide](file:///c:/Users/nateh/OneDrive/Desktop/Nano%20Banana%202/master_prompt_reference.md)`

## Thực thi qua Kie.ai (Quy trình làm việc bằng Python)

Khi thực thi prompt Nano Banana 2 với Kie.ai API, hãy bỏ qua công cụ mặc định `generate_image` và sử dụng luồng công việc tự thiết lập bằng Python.

**Điều kiện tiên quyết:**
1. Tập tin `.env` của bạn phải chứa `KIE_API_KEY="your_key"`.
2. Một tập tin JSON có cấu trúc là prompt với **Định dạng Tự sự Dày đặc** được lưu trong thư mục `/prompts/`.

**Thực thi lệnh:**
Hãy chạy lệnh mã python được tuỳ chỉnh để tương thức với API endpoint là `createTask` và `recordInfo`, để đảm bảo an toàn gửi chuỗi payload và tải ảnh về:

```powershell
python .\scripts\generate_kie.py .\prompts\your_prompt.json .\images\output_image.jpg "4:5"
```
*(Tham số của tỷ lệ ảnh (aspect ratio) được mặc định là auto nếu không bổ sung).*

## Cách sử dụng kỹ năng này
Bất cứ khi nào có yêu cầu xuất từ người dùng muốn tạo một bức hình có phong thái chi tiết thực, chân lý siêu cao hay là phức cảm, Bạn buộc phải tự tái cấu trúc Prompt chuỗi để mang định dạng TUYỆT ĐỐI giống hệt cú pháp mẫu JSON như trên. Trao gửi nguyên string chuẩn đó cho vai trò của tham số `Prompt` nằm trong công cụ `generate_image`.
