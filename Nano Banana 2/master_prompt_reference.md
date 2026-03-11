# Nano Banana 2 - Hướng dẫn Tham chiếu Master JSON Prompt

Hướng dẫn này định nghĩa lược đồ JSON tối hậu để tạo prompt cho Nano Banana 2 (Gemini 3.1 Flash) chuyên dùng để kết xuất mô hình tạo ảnh AI. Việc sử dụng định dạng có cấu trúc như thế này sẽ đảm bảo tính ổn định cao, khả năng kiểm soát cực kỳ chi tiết, vận dụng tối đa các chỉ lệnh và thuộc tính chính xác nhất.

## Lược đồ JSON (The JSON Schema)

```json
{
  "prompt": "string - Tự sự mô tả cô đặc cực đại gộp chung chi tiết vật thể chủ đề, y phục trang điểm, bối cảnh môi trường vi mô, tới cả máy và ánh sáng. Khuyến nghị bạn hãy lựa một ngữ từ tả thực hơi mất thẩm mĩ để thúc ép chất thật hơn hẳn ảnh (VD: 'Siêu tả thực cận cảnh trong gương selfie... Phô rõ da biểu bì nam giới chân lông hiện to rõ nét, ửng đỏ nhẹ, mấy chấm tàng nhang thật tí tẹo, vệt mụn đỏ nhạt. Chân thực vô chỉnh trang điểm. Loại Flash thẳng đèn vào máy khiến bóng phản sát da chói mạnh. 85mm lens, f/1.8, ISO 200. Tính tư liệu trần trụi. Nghiêm cấm tuyệt đối bộ AI làm đẹp thêm bớt đi các góc cạnh bất kì trên khung xương thực trên mặt'.)",
  
  "negative_prompt": "string - Danh sách phân chia theo dấu phẩy liệt kê các rào cản cấm (VD: 'blurry, low resolution, distorted face, extra fingers, overexposed, heavy makeup, unrealistic skin, cartoon, CGI, oversaturated colors, anatomy normalization, datasets-average body')",
  
  "settings": {
    "resolution": "string - ví dụ: '1024x1792', '4k'",
    "style": "string - ví dụ: 'photorealistic, documentary realism', 'candid amateur', 'fashion photography, flash photography'",
    "lighting": "string - ví dụ: 'natural golden hour', 'harsh overhead fluorescent', 'direct on-camera flash, high contrast'",
    "camera_angle": "string - ví dụ: 'high-angle arm-extended selfie', 'side profile view'",
    "depth_of_field": "string - ví dụ: 'shallow depth of field', 'deep, infinite focus'",
    "quality": "string - ví dụ: 'high detail, unretouched skin', 'visible film grain, slightly soft'"
  }
}
```

## Làm thế nào để sử dụng Mô hình kép này (Dual Paradigm)

Bây giờ bạn có 2 cách cốt lõi để xây dựng một prompt:

1.  **Đoạn Nén Chữ Trọng tâm (The Dense Narrative - Mô hình V4 Truyền thống):** Hãy sử dụng khối `prompt` dưới dạng văn bản dày đặc (Dense) cho các API / Hệ AI cơ bản chuẩn. **Lớp Học Ngôn ngữ Chuyên sâu (Language Masterclass):** Ứng dụng cụ thể kỹ thuật số chụp máy (`85mm lens, f/2.0, ISO 200`), trực tiếp trần thuật một thứ lỗi nào đấy ('mild redness, light acne marks' - Sắc đỏ, một tí lấm chấm mụn ruồi), làm rõ công dụng của ánh đèn ngay (`creating sharp highlights on skin`), và đồng thời thiết kế nhúng các hiệu lệnh từ chối ngay *trong chính* lời tả mô sinh của hình (`Do not beautify or alter facial features`, `unretouched skin`).
2.  **Lưới Lồng Sâu Gấp khúc (The Deep Grid - Mô hình V3):** Nếu bạn muốn toàn quyền chiếm hữu từng ngóc ngách hệ cơ sở phân ô JSON thành một khuôn khổ phá cấu trúc mạng AI mà nó tạo ra, hãy sắp xếp các giá trị thuộc tính riêng biệt thành khối phân tử đối lập (như camera riêng, ánh sáng riêng rẽ, v.v.).

Khi bạn đẩy data JSON cho phía **Kie.ai API**, bạn cần ráp gọn tất cả lựa chọn vào bên trong một hệ JSON chủ chốt duy nhất (đúng như trong kiến trúc tự sự đặc này) và đưa toàn bộ đóng gói dữ liệu chuỗi (stringified payload) làm lệnh vào thuộc tính `input.prompt`!
{
  "task": "string - Mục tiêu sơ khởi (VD:'sports_selfie_collage', 'single_macro_portrait')",
  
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
    "compression_artifacts": "boolean - đặt bằng true nếu cố gắng giả lập file UGC",
    "dynamic_range": "string - ví dụ: 'limited', 'hdr_capable'",
    "white_balance": "string - ví dụ: 'slightly_warm', 'cool_fluorescent'",
    "lens_imperfections": [
      "array of strings - ví dụ: 'subtle chromatic aberration', 'minor lens distortion', 'vignetting'"
    ]
  },

  "subject": {
    "identity": "string - Khóa danh tính để nhận diện thống nhất.",
    "appearance": {
      "gender_or_type": "string",
      "age_or_condition": "string",
      "ethnicity_or_origin": "string",
      "skin_texture": "string - Cực kỳ cụ thể, ví dụ: 'realistic, visible pores, natural imperfections'",
      "hair": "string - ví dụ: 'natural blonde, tied back in sporty ponytail'",
      "makeup": "string - ví dụ: 'minimal, natural, slightly flushed from activity'",
      "expression": "string - ví dụ: 'casual confident smile, candid selfie energy'"
    },
    "outfit": {
      "type": "string - ví dụ: 'sporty', 'casual streetwear'",
      "top": "string - ví dụ: 'athletic sports bra'",
      "bottom": "string - ví dụ: 'high-waisted leggings'",
      "colors": "string - ví dụ: 'neutral or soft sporty tones'"
    }
  },

  "multi_panel_layout": {
    "grid_panels": [
      {
        "panel": "string - ví dụ: 'top_left', 'full_frame' (nếu không phải dạng grid)",
        "pose": "string - ví dụ: 'slight upward selfie angle, relaxed smile'",
        "action": "string - ví dụ: 'holding phone with one hand, casual posture'"
      }
    ]
  },

  "environment": {
    "location": "string - ví dụ: 'gym or outdoor sports area'",
    "background": "string - Phía sau có cái gì (ví dụ: 'blurred gym equipment')",
    "lighting": {
      "type": "string - ví dụ: 'natural or overhead gym lighting', 'harsh direct sunlight'",
      "quality": "string - ví dụ: 'uneven, realistic, non-studio', 'high-contrast dramatic'"
    }
  },

  "embedded_text_and_overlays": {
    "text": "string (tuỳ chọn)",
    "location": "string (tuỳ chọn)"
  },

  "structural_preservation": {
    "preservation_rules": [
      "array of strings - ví dụ: 'Tỷ lệ vật lý cụ thể buộc phải được gìn giữ tuyệt đối (Exact physical proportions must be preserved)'"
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
    "no_professional_retouching": "boolean - thường là true đối với phong thái siêu thực cực đoan",
    "no_studio_lighting": "boolean - nên là true cho các dòng candid tự diễn ngẫu hứng",
    "no_ai_beauty_filters": "boolean - mặc định LUÔN là true để làm triệt tiêu chất nhựa giả búp bê của AI",
    "no_high_end_camera_look": "boolean - true để ép dòng máy rẻ tiền như camera trước"
  },

  "negative_prompt": {
    "forbidden_elements": [
      "array of strings - Lực lượng lớn các thẻ Tag chắn thuật AI mặc định cần chặn họng hoàn toàn. Ví dụ danh mục chắn ngang: 'anatomy normalization', 'body proportion averaging', 'dataset-average female anatomy', 'wide-angle distortion not in reference', 'lens compression not in reference', 'cropping that removes volume', 'depth flattening', 'mirror selfies', 'reflections', 'beautification filters', 'skin smoothing', 'plastic skin', 'airbrushed texture', 'stylized realism', 'editorial fashion proportions'."
    ]
  }
}
```

## Cách Tận Dụng Khuôn Mẫu (Template) Này

Hướng dẫn tham chiếu này được thiết kế để tạo ra các **hình ảnh có tính thực tế siêu thực (hyper-realistic) và cấu trúc ổn định**. Khi soạn prompts cho Nano Banana 2:

1. **Hiển vĩ (Granular), không phải vô hình dung (Vague):** Không được nói cộc lốc là "Một phụ nữ (A woman)". Bạn phải tận dụng cái rổ `character_or_object_details` để băm vụn tính cụ thể việc ánh sáng khúc xạ trên da ở chỗ nào, quần áo làm bằng nỉ ra sao, chi tiết kết dính xước trên vi phân vân gỗ, mụn thịt,...
2. **Khóa Đèn và Máy (Lock the Camera and Light):** Các nhiếp ảnh phong cách thực luôn nhờ vật lý. Hãy ép ngay thông số `lens` (ví dụ: "90mm macro"), góc ngắm qua `camera.height`, và chiếu thẳng chiều ánh sáng bởi `lighting.direction`.
3. **Dùng tới chốt chặn bảo hộ cấu trúc hình hài (`structural_preservation`):** Giả sử bạn đang muốn gìn giữ dáng cơ thể mập ú thật phì nhưng lại sợ hệ thống làm chuẩn hóa đẹp lại, thì chặn khối block này là nơi báo động cho bot khỏi trung bình hoá ra số đo người hoàn hảo.
4. **Viết dày cho Rào Chắn Phủ Định (`negative_prompt`):** Để loại bỏ "chứng hình nhựa AI (AI Look)", hãy liệt kê rõ "khử làm mịn nhựa (plastic skin)", "không thẩm thấu nhãn da (beautification filters)" và "hủy bỏ tỷ lệ thân hoàn mĩ (anatomy normalization)".
5. **Trừ Bỏ Đặc Trưng Không Chứa Tới (Drop Unused Fields):** Nếu đang tạo núi cảnh (landscape), xin hãy vứt rọ thư mục `pose_and_action` sang bên. File code JSON của bạn chỉ hiển hiện mấy khay ô dành cho chính đối tượng liên quan.

## Các Cách Áp Dụng Điển Hình Nhất Cho Việc Prompt Nano Banana 2

1.  **Dùng Cổng Gắn Định Nhận Diện Nhất Quán:** Mượn ô đánh tag tên `character_consistency_tags` để xác quyết danh xưng cho nhân dáng cụ thể nào, nếu bạn muốn dùng nhiều chu kỳ xuất ảnh chung khuôn mặt góc nhìn sau.
2.  **Khả Năng Chèn Hiển Chữ Số Học:** Nano Banana rất tài cán đối với tính việc in được ký tự. Nên bạn cứ đòi chèn rõ chữ viết bảng hiệu ở thư mục `text_elements`.
3.  **Chi Tiết Cấu Trúc Siêu Cực:** Tính chất mạnh mẽ của chúng nằm tại bề mặt kết cấu vật lý và khả năng chụp mẫu thực. Hãy khai thác mảng phong cảnh trong `style_and_rendering` (ví dụ: "Film gai nổi, hiển thị cực vi nang lỗ chân lông").
4.  **Tập Trung Cao Điểm Chủ Trọng:** Mặc dù lượng code Json đủ để cho cực khối dữ liệu, hãy bắt đầu tạo thử phần trung tâm quan trọng rồi hãy gắn lá, phụ kiện lắt rắt sau. (Chủ quan + Nguồn sáng + Vị phong thái).
5.  **Dùng Công Trình Tiến Bước:** Bạn lấy file nền tảng xuất cái ban đầu, duyệt sơ kết luận, sau đụng chẻ vài tham số ví dụ như `camera_angle` hay `lighting_style` rồi cứ tiếp tục. Vậy là an tâm và tiến độ cao.
