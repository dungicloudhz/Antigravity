
- name: skill-builder
- description: Sử dụng khi tạo mới các kỹ năng (skills), tối ưu hóa các kỹ năng hiện có, hoặc kiểm toán (audit) chất lượng kỹ năng. Hướng dẫn phát triển kỹ năng tuân theo các thực tiễn tốt nhất chính thức của Claude Code.
---

## Kỹ năng này làm gì

Hướng dẫn việc tạo và tối ưu hóa các kỹ năng trong Claude Code theo các thực tiễn tốt nhất chính thức. Sử dụng kỹ năng này bất cứ khi nào:

- Xây dựng một kỹ năng mới từ đầu
- Tối ưu hóa hoặc kiểm toán một kỹ năng hiện có
- Quyết định về các tính năng nâng cao (thực thi subagent, hooks, ngữ cảnh động, v.v.)
- Gỡ lỗi một kỹ năng không hoạt động chính xác

Để xem tài liệu tham khảo kỹ thuật đầy đủ về tất cả các trường frontmatter, các design pattern nâng cao, và cách khắc phục sự cố, hãy xem [reference.md](reference.md).

## Khởi đầu Nhanh: Một Kỹ năng là gì?

Một kỹ năng là một tập hợp các hướng dẫn có thể tái sử dụng nhằm cho Claude Code biết cách xử lý một tác vụ cụ thể. Các kỹ năng nằm trong đường dẫn `.claude/skills/[skill-name]/SKILL.md` bên trong dự án của bạn. Khi bạn gõ `/skill-name` hoặc mô tả những gì bạn cần bằng ngôn ngữ tự nhiên, Claude tải các chỉ dẫn của kỹ năng và tuân theo chúng.

Hãy coi các kỹ năng như là SOP (Quy trình thao tác chuẩn) cho Claude. Thay vì phải giải thích lại toàn bộ workflow (quy trình làm việc) trong mỗi cuộc trò chuyện, bạn viết nó một lần và gọi (invoke) nó mãi mãi.

**Cách chúng hoạt động đằng sau hậu trường (under the hood):**
- Những hướng dẫn trong file `CLAUDE.md` của dự án của bạn luôn được tải, trong mọi cuộc trò chuyện
- Phần *mô tả (descriptions)* của kỹ năng (từ frontmatter) luôn được tải để Claude biết những gì đang có sẵn
- Toàn bộ nội dung của kỹ năng chỉ được tải khi kỹ năng đó thực sự được gọi
- Khi đã được tải, Claude sẽ làm theo các mệnh lệnh của kỹ năng đó trong khi đó vẫn tuân thủ các quy tắc trong `CLAUDE.md` của bạn

---

## Chế độ 1: Xây dựng một Kỹ năng Mới

Khi xây dựng một kỹ năng mới, hãy chạy **Khảo sát Khám phá (Discovery Interview)** trước. KHÔNG bắt đầu viết file cho đến khi bước khám phá hoàn tất.

### Khảo sát Khám phá (Discovery Interview)

Đặt câu hỏi bằng cách sử dụng công cụ AskUserQuestion, mỗi lần một vòng. Mỗi vòng bao hàm một chủ đề. Chuyển sang vòng tiếp theo chỉ sau khi người dùng trả lời. Cứ tiếp tục cho đến khi bạn chắc chắn 95% rằng bạn đã hiểu rõ kỹ năng để có thể xây dựng nó mà không cần làm rõ thêm điều gì.

**Vòng 1: Mục tiêu & Tên gọi**
*Lý do: Một mục tiêu rõ ràng sẽ tránh cho scope/phạm vi bị phình to (scope creep). Tên gọi sẽ trở thành lệnh `/slash-command`, do đó nó cần dễ nhớ và cụ thể.*

- Kỹ năng này làm gì? Nó giải quyết vấn đề gì hoặc nó tự động hóa workflow nào?
- Nên đặt tên nó là gì? (Đề xuất một tên dựa trên câu trả lời của họ -- viết thường, có dấu gạch ngang, tối đa 64 ký tự)

**Vòng 2: Kích hoạt (Trigger)**
*Lý do: Trường `description` là cách mà Claude quyết định xem có nên tải kỹ năng của bạn hay không. Những từ khóa kích hoạt tồi tệ đồng nghĩa với việc Claude không bao giờ sử dụng nó. Quá chung chung sẽ khiến Claude phát hỏa tải nó lung tung (khi mà bạn không muốn gọi nó).*

- Ai đó sẽ nói gì để gọi kỹ năng này hoạt động (trigger)? (Nhận 2-3 cụm từ/ngôn ngữ tự nhiên)
- Nó chỉ nên dành cho người dùng (`/slash-command`), cho phép Claude tự động gọi, hay cả hai?
- Nó có chấp nhận các đối số truyền vào (arguments) không? Nếu có, là cái gì? (ví dụ: một chủ đề, một URL, một đường dẫn file)

**Vòng 3: Quy trình Từng Bước**
*Lý do: Claude làm theo hướng dẫn theo đúng nghĩa đen. Các bước mơ hồ tạo ra kết quả mập mờ. Các bước cụ thể tạo ra kết quả nhất quán mỗi lần được gọi.*

- Hãy dẫn tôi đi qua chính xác những gì sẽ xảy ra từ khi kích hoạt đến đầu ra. Bước 1 là gì? Bước 2 là gì? Tiếp tục...
- Cho mỗi bước: Claude tự làm trực tiếp, hay cần ủy quyền cho một subagent/script khác?
- Cần có cuộc hội thoại hai chiều (chuyện trò với user) hay nó chỉ là một tác vụ bắn-và-nhờ-quên (fire-and-forget)?

**Vòng 4: Đầu vào, Đầu ra & Phụ thuộc**
*Lý do: Các kỹ năng mà không chỉ định rõ nơi tìm đầu vào hoặc nơi lưu giữ đầu ra thì cho ra kết quả thiếu nhất quán. Bắt gọn cái này lại sẽ giúp kỹ năng thành thật cậy.*

- Những đầu vào (inputs) nào mà kỹ năng cần? (Files, API responses, user arguments, live data)
- Nó sản sinh (outputs) ra gì? (Files, nội dung text, hay dữ liệu định dạng - structured data) Các kết quả đầu ra này đi tới đâu?
- Phải chăng nó cần APIs, scripts, hay nhóm tools external nào? Đó là những cái nào?
- Nó cần files, hướng dẫn hệ layout style-guides, hình mẫu thử hay examples gì không?

**Vòng 5: Điểm Tựa (Guardrails) & Các Trường Hợp Ngoại Vi (Edge Cases)**
*Lý do: Skill mà chưa có rào chặn sẽ hay sinh hành vi ngoài kịch bản - Lỗi format, tốn tiền gọi API oan uổng, hoặc hành vi nào đó bạn đã cấm.*

- Chuyện xấu nào có thể xảy ra? Cái modes bị failure (lỗi hệ thống) hay gặp nhất là gì?
- Skill này NÊN KHÔNG làm việc gì? Đâu là giới hạn cứng rắn?
- Việc chi phí sử dụng/ cost có bị bận tâm ko? (API Calls, chi phí AI dùng render, vân vân.)
- Bất kì cái Constraints xếp đặt, cản trở theo lộ trình nào? ("buộc phải chạy Test Script X, rồi mới bắt tay chọc cho Y chạy")

**Vòng 6: Chốt Kết (Confirmation)**
*Lý do: Rút và lọc sạch được lỗi hiểu sai của nhau ở bước này sẽ tiết kiệm hằng sa số phút sửa đổi ở tương lai.*

Hết tất cả các Vòng trên, bạn tiến hành đúc thành biên bản để hồi báo lại User nghe, ở dạng sau thưa:

```
## Tổng hợp Skill: [Tên gọi dán liền]

**Mục Đích (Goal):** [chỉ 1 câu đơn]
**Khẩu Quyết Chạy (Trigger):** Lệnh `/name` VÀ [những cụm ngữ cảnh natural language phrases]
**Thuộc Tính Biến Gắn (Arguments):** [những gì truyền được vô, hoặc "none/không có"]

**Quy Trình Chạy (Process):**
1. [Bước thực thi]
2. [Bước thực thi]
...

**Đầu Vào Mới Đầu (Inputs):** [thứ chi dùng để đọc/làm nguồn gốc]
**Đầu Ra Tận Cùng (Outputs):** [sản phẩm cọp đẻ + Nơi đổ vỏ]
**Hệ Sinh Thái (Dependencies):** [APIs, Lệnh Scripts cục bộ, Agents lính con, File rác cặn]
**Thần Hộ Mệnh (Guardrails):** [thứ nào đi sai hướng, thứ nào cấm đụng chạm]
```

Bấm nút hỏi User: "Thế là đủ hết thẩy chưa ạ? Chị/anh muốn thêm thắt chỗ nào không?". Chỉ được nhấc tay làm Tool Lập Trình Skill khi User vỗ ngực bằng lòng.

**Bỏ quả các Round dư thừa:** Còn lỡ mới vô phòng mà Đại Lý (User) xả ra ngay toàn bộ yêu cầu rất đủ, thấu đáp ngay những Vòng 1, 3, 5 rồi. Đừng điên rồ mà hỏi đi hỏi lại. Qua rào nhanh thôi.

### Giai đoạn Xây dựng (Build Phase)

Sau khi khám phá xong xuôi, hãy đi vào setup/xây file theo các phân công:

**Bước 1: Chọn cái Hình Thể Mẫu Thức Skill (Choose the skill type)**

- **Task skills (Phổ thông Nhất)** giao 1 lô lốc công việc, bước số này, tới số kia rõ ràng. Nổ bằng `/name` hoặc cụm text chát tự nhiên. Ví dụ cơ: Lập Báo cáo Báo Chí, Trích Xuất PR Code, Build Nhanh Code Lên Server (Deploy).
- **Reference skills** châm nhớt, chọc ngoáy kiến thức nằm lòng để Claude biết áp dụng lên cách xây bài, không phát sinh làm thực thể rõ. Thí dụ nhãn khoa: Quy ước Coding (conventions), Lề lối dùng cổng API (APIs patterns), Sách style-guides.

**Bước 2: Nắn nót Bìa Frontmatter (Cài Đặt Cốt Lõi)**

Tranh thủ dán bìa cài tham số đã tra ở Giao Đoàn Đầu (discovery mode) nha:

- `name` -- Bắt buộc giống tên Thư mục (directory name). Chữ cái viết thường (lowercase), gạch nối (hyphens ngang -), MAX nhét lố 64 ký tự.
- `description` -- Cứ bám vào dạng bài: "Sử dụng khi có ai đó yêu cầu [Action], [Action], hoặc [Hành Động Khác nữa]". Kẹp chặt tự vựng/natural keywords ở cái lúc người ta nói dạo Trigger phía trên vô.
- `disable-model-invocation: true` -- Nếu nó tiêu tiền mướn API hay phá hoại đẻ file độc lên máy. Khóa cái họng, bắt Claude không dám tự biên tự diễn bung cái skill này xả rác nữa.
- `argument-hint` -- Tạo Cận Nghĩa chữ mờ hiện lên trên bảng `/` menu lúc vừa bấm, báo hiệu điền gì vào đây (Ví dụ: `[URL]` hay `[File_Name]`).
- `context: fork` + `agent` -- Ép con Skill này vào hệ máy lồng khép kín (subagent context), ko thèm lịch sử chat dồn dập nữa thưa các sếp.
- `model` -- Có yêu cầu đặc trị xài Mô Hình Cấp Độ nào không?
- `allowed-tools` -- Cái Skill này phải mang đồ cụ tool nào mới đánh thạo việc.

Nhớ kỹ điền đúng cần. Chớ để tràn lan mà hư bộ mã nha.

Bảng matrix chuẩn cho toàn bộ frontmatter, hẵng vào xem lén [reference.md](reference.md).

**Bước 3: Ghi Khắc Nội Dung Mã Tính Cách Hướng Dẫn Kỹ Năng (Content writing)**

Lập khung viết cho Skill Nhóm Nhiệm Vụ (Task Skills) đàng hoàng:
1. **Bối cảnh hiện thực (Context/Nền Vấn Đề)** -- File nào rớ, APIs nào câu móc, kiến thức cơ sở (Reference) phải nạp.
2. **Quy Trình Thứ Lớp Định Cứng (Step-by-step workflow)** -- Các bước lên số Thứ tự. Từng bước bắt buộc dạy Claude Code rõ ràng những gì PHẢI lội làm.
3. **Khuôn Mẫu Bằng Báo Cáo Đầu Ra (Output format)** -- Phân biệt diện mạo cái đích đến. Đút thêm khung xương Templates, Paths/Địa Điểm Chứa.
4. **Ghi Chú Yếu Huynh (Notes)** -- Nhắc nhở, ràn cấm (Constraints), không làm cái quỷ này cái quỷ nọ.

Quy định Pháp Chế để sống Dai:
- Phải giữ độ ngắn tờ giầy SKILL.md DƯỚI 500 vòng chữ. Mang mấy cái quy chế lằng nhằng rậm rặc sang file Document lề riêng trong cùng nhánh ấy.
- Tung giá trị `$ARGUMENTS` hoặc `$N` nếu bắt buộc có tham số tiêm từ bên ngoài.
- Ảo diệu: Gọi `!`command`` (lệnh Bash Console) đổ giá trị thô thay chỗ cái ký hiêu luôn (Context động - Preprocessing).
- Dăn dò dặn dò khi mướn thằng Đệ Sub-Agent -- Ghi kỹ là phải nói câu mớm lệnh thế nào cơ!
- Chốt trọn rành rẽ TỌA ĐỘ VỊ TRÍ đường link files (Đầu vào, Bãi chứa Output ném đi đâu, Tools và Resources Files).

**Bước 4: Nêm Nếm Công Căn Bản/Tài Liệu Đính Kèm (Thêm file phụ thuộc - Add supporting files)**

Tài liệu văn chương mô tả lề riêng biệt hoặc mã python Scripts trợ giúp hẵng đút ngay cạnh kề file chính SKILL.md. Chích cái mã Reference ở lòng file SKILL.md sang bên đó để Claude nó định chuẩn nó đằng sau cái gì nó đọc! Lưu ý cái đính kèm không có TỰ TRÀN qua Context (NOT loaded automatically). Phải chỉ ngón trỏ nó mới tải! Bưng mắt tới trang [reference.md](reference.md) xem hướng dẫn nhé thưa bạn.

**Bước 5: Thêu dệt bộ CLAUDE.md Của Hệ Dự Án (Nền chung - Document Project)**

Ngăn tủ CLAUDE.md là kho não Bộ Cốt (Brain-Stem) mà thằng Claude nào qua bước chào hỏi cũng vào tra soát đầu tiên mỗi Conversation. Xong việc Lập Skill rồi, chạy qua bên đó ghi tóm tắt "Gia đình ta tự nhiên giờ có món công cụ vĩ đại này hỷ":

- Mã/Tên mặt chữ chát cái Tool (`/slash-command`)
- Câu hót gì mà sập bẫy lòi Skill này ra (Trigger phrases)
- Trích tréo nhỏ lại cái Tính Chất Năng Nổ (Skill) này
- Ổ Đầu Ra quăng vứt đâu đấy. (nếu nó đẻ file ra máy)

Việc này chưa bao giờ bị liệt vào chế tài Bắt Buộc, Cơ mà châm mồi cho bạn và cả hệ quy mô đội thợ khác rõ ràng làm chủ Hệ Sinh Thái Môi Trường Dự Án nhé sếp!

**Bước 6: Khảo Chứng Mã Bạo Thử Nghiệm Ngay! (Testing)**

Đừng quên đánh giá cả hai kênh Đòi Gọi Gọi (Invocation methods):

1. **Kiểu Hô Đòi Thường Tình Cõi Trần (Natural Language)** -- Nói bải gì nghe cũng bùi bùi vào khuôn như Description ghi ấy. Coi thằng cu Claude sập ngàm vồ mở (load skill) Tool lên hay không?
   - Kép Đứt cái dây? Tới và vá lại cái câu description (Phần miêu tả cho đúng bộ nhận dạng của Claude Code)
   - Thử tiếp dăm ba lần cho trơn tru nhé
2. **Triệu Hồi Thẳng Thắn Lệnh Kép Tiếng Mán (Direct /slash-command)** -- Oánh lệnh `/skill-name` và phang cho nó Tham Khảo Ảo Cục
   - So kè `$ARGUMENTS` chăng hoặc `$N` coi đẻ con có lành lặn chắp nối không
   - Soi Output nhổ vỏ vô Máng đúng chỗ đã dặn dò!
3. **Các Kiếp Rải Lỗi Căng Sức Phạt Lỗi (Edge Cases)** -- Truyền Lệnh Rỗng, Truyền Tham Chiếu Đứt, Thử quăng linh tinh đủ mầu bạt ngàn loạn xị Ngầu.
4. **Vỏ Căn Quá Bộ Bự (Character Budget)** -- Ối giời ôi nhiều chiêu môn võ (Skills) quá sếp? Nhảy tới `/context` xem lén liệu cái skill trần nhôm của đại vương có bị Đuổi về cửa trước vì QUÁ DÀI không (Char Limits = max dung lưởng. Đọc bên [reference.md](reference.md)).

Gặp Cú Sốc (Bugs v.v...) thì phi sang mục Khắc Phục Lỗi trong [reference.md](reference.md).

### Bản Đúc Mẫu Hoàn Bích (Complete Example)

Bên dưới đây chính là Cái Bản Mẫu SKILL trọn tóm xù xì cơ cực đơn giản dành để Mượn Vẫn Khởi Sự Đầu! Tha về ốm xài thử nào:

**File Khởi Nghĩa:** `.claude/skills/meeting-notes/SKILL.md`

```yaml
---
name: meeting-notes
description: Dùng tới lúc anh nào đòi rút lại biên soạn Biên Bản Họp, Lược sơ cái cuộc hội nghị, hay in format đẹp bộ lưu niệm Giao Bang.
argument-hint: [Bàn Về Cái Chủ Đề Gì đấy hay Ngày Tháng Cũng được]
---

## Môn Công Này Ra Đòn Điểm Chi: (What this does)

Ép lấy thô kệch nháp meeting xong chắt thành bài summary bọc gói quy trình (action items).

## Thứ Lớp Làm Việc (Steps)

1. Gạ gẫm thằng cu user vứt cục giấy nháp bừa bãi hoặc xin cái Path Link tới chỗ lưu của ổng bả!
2. Phanh Phui thây cái nháp của chúng ra để Móc Gỡ (Extract) ba cái tinh hoa này:
   - **Thành Phần Bồi Thẩm (Attendees)** -- Có đứa nào vác mặt vô phòng
   - **Lời Giao Chốt (Key decisions)** -- Cả bọn thống kê chốt hạ ván ngửa gì rồi?
   - **Xắn Tay Hành Quyết (Action items)** -- Kẻ nào đang rớt Món Nợ gì? Thời chốt Deadline bao giờ thưa chúa công!
   - **Tội Nghi Tăm Tối (Open Questions)** -- Câu Mắc Mớ Không Ai thèm Giải Ơi Ơi.
3. Kẹp vô Khuôn rập In Bản (Output Template) Dưới Này Cho Đóng Kiện:
4. Nếu Tờ Giấy Lệnh `$ARGUMENTS` được trổ vô (gửi gắm), xài nó gán luôn Chức Tiêu Đề Của Cuộc Họp Nha (Meeting Title) bằng mọi giá. Lỡ không có cái Lệnh đút này thì Cầm Đầu Bắt Cóc Nội Dung đoán cái Chủ Đề Luôn cho lẹ.

## Phôi Mẫu Đầu Ra Cuối Đời (Output Template)

# Buổi Hội Bang Cử: [Title / Chức Danh Vụ Họp]
**Niên Giám Khởi Sự:** [ngày Tháng Nếu mò có thể, Kháng cự Không Báo Cáo Gì Hết nếu bị giấu lẹm "Not Specified"]
**Nhân Khẩu:** [Danh sách phếch phẩy chia rời]

## Tựu Trung Giao Kết (Key Decisions)
- [Giao Kết/ Quyết Nghị]

## Phân Phát Chiến Sự Công (Action Items)
- [ ] [Kẻ Rán Đòn/ Person]: [Gánh Nợ / Task] (Mốc Đóng Trại (due) : [Kỳ Hạn / Date hoặc Điền "TBD chờ Phân xử sau"])

## Hồ Nghi Cầm Trong Vũng Lầy (Open Questions)
- [Lời Ẩn Ý (question)]

## Khắc Cốt Ghi Tâm Trải Thế (Notes)

- Viết súc tích súc sinh dồn nén ngắn gọn cho Tôi Nhờ. Dẹp việc phóng bút vẽ bậy Thêm Thắt lời bình.
- Ngỡ như Bản Thô Cục Họp quá Đụt Ngắn, Trống mờ mù loà để nặn Bóp Sinh Hành động Vụ (action Items). Dừng lại Dũ Báo Động đỏ Gừn cho Users ngay, Khỏi Chế Tầm Bậy Tạo Rác Đẩy Bừa!
```

---

## Chế Độ Cảnh Cáo & Audits (Mode 2: Định Hạt Sát Hạch / Audit)

Lôi nguyên Bảng Rút Xương Hồi Tâm này mà Lặp đi lặp Lại để Đoán Số Mệnh Kiểm Tra Lỗi Hệ Môn Phái/Skill Đang Chạy! PHẢI LUÔN LUÔN đọc và Nạp cái File Mã đó trước chứ. Và Cấm chỉ việc điền V check [x] hoành thành khi Lỗi Chưa Chẩn Trị.

### Vạch Mặt Tiền Quản Bìa (Frontmatter Audit)

- [ ] `name` có khớp chính thức vỏ Ngoài folder (directory name) không cái đã
- [ ] `description` Ngửi xem cái hương liệu Động Từ Mô Tả có phải hàng Thiên Tạo (mấy cụm hay nói) lúc Thường Dân gọi nhờ đút lác làm phép thuật Skills Không?
- [ ] `description` có cụ thể chặn việc Mở Toang bậy bạ vì Chung Chung (false-positive) chưa? Khung Đủ Chạm Chữ gọi Mở Chưa? (Catch real bounds)?
- [ ] Lệ `disable-model-invocation: true` Có tròng vô gáy khi Mã Skill đòi Điểu Khiển Tác Động Gây Nguy Nạn API/Bóp file sửa code (Side Effects)?
- [ ] `argument-hint` nhỡ có truyền biến Lệnh Bắt Số `$ARGUMENTS` `/name` thì có hiện Hướng dẫn Chưa hả?
- [ ] Đè rào `allowed-tools` NẾU NHƯ KHÔNG MUỐN nó mang Nguyên Rổ Tools Nhà Ra Tung Cước Bừa!
- [ ] Buộc Lệnh Gậy Răn Đe `context: fork` (tách ly) Hết vào đây nếu Lệnh tự Tái Sinh Ra Quá Nhiều Output Thô Đè nặng đầu AI của mâm trên!
- [ ] Mã Biến Chế CPU `model` Không Trượt Ra Khỏi Cứu Cánh "Đã có Kịch Đường Nêu" Chưa?
- [ ] Không rác thừa Khung File! Tắt mấy mã thừa Bìa Frontmatter không đáng có!

### Bóc Trần Nội Đạo (Content Audit)

- [ ] Lượng Tờ Lót SKILL.md bị Cấm lột lố vệt dài 500 vòng Dòng kẽ. Đi Tụ Khí tài liệu qua nhà Vách Kế Lân Cận (Reference/Supporting docs Files).
- [ ] Workflow từng nấc chia bước Rạch Ròi từng gáo Nước Mắt, bằng số dập Đầu (Dùng riêng cho Loại Hình Task Skill).
- [ ] Đóng Thuyền Khuôn Output Nắm bằng Tay qua bộ template/mẫu thử.
- [ ] Đánh đấm chỉ Rõ Địa Danh (Đường Dẫn Files Mọi Địa Cầu).
- [ ] Sai Bảo Quản Vệ Đệ Tử Lính Lác Bằng Răn Câu Chấp Nhập Prompt Chỉ Lệnh Vào Nhỏ Từng Răng Từng Tóc Mới Nên Thân Giao Cấu (Cho Lệnh mướn Lính Thợ).
- [ ] Có Đống Kinh Giáng Ma Lục Ghi Chú (Notes) Xua Đuổi Chặn Lỗi Giao Chướng Điên Của Trẻ Trâu Điên Hề/Rì Vù (Edge-cases) hay Tuyệt Đối Cấm làm bóp méo Quá Đáng?
- [ ] Có vứt đi Hướng Dẫn Kéo Bố Cáo "Hãy làm Tốt", Thay Cốt Tỷ Tỉ "Làm cái quái Gì Chính Xác Cho tui Nhờ!".
- [ ] Thay Biến Giá Cả Của Nhấp `$ARGUMENTS`, `$N` vào Mắt Thường Nơi Trống Có Cung Hiến Input Phạt Mã!

### Kết Nối Lưu Thông Sinh Khí (Integration Audit)

- [ ] Sổ bạ Dự Án Trọng Yếu Học `CLAUDE.md` đã điểm Danh Em Mới Hay Chưa Cái Lệ Luật Nhà Nước Cơ Bản?
- [ ] Phụ Tá Files Xách Tay Đi Theo phải Bị Nêu Ra Đọc Rõ Link Trong Đơn Xin Viết SKILL.md. Cấm Việc Mồ Côi Đút File Bên Trong Cơ Mà Ko Hề Triệu Gọi Báo Danh Cho Thằng Công Thần Nó Đọc.
- [ ] Mã Hành Y Đòn Vọt (Script Bash / Python scripts) Rà Xóa Hàng Giả Và Khơi Thông File Execution Chạy Kéo Mã! Có Đường truyền Chuẩn xác Tuyệt Hảo Bất Biến Link (Đường Dẫn)!
- [ ] Mật Thư API Kỳ Lôi Cửa Ải (API Keys) Vứt Luôn Đi Cất Giấu Vào Cửa Giếng Sâu Bằng Tệp Tin Môi Trường (ENV_VAR). Tỏ lỏ vạch áo Mật Thư Vào Tờ Mặt Kẻ Cứu Chết Sát Cái file skill này sẽ Vọng Mạng Sạt Lạc Thiên La Bí Cung Cơ Nghiệp Lập Trình. Không Dấu Trơ Ra Ngoài!

### Soán Vương Quyền Năng Hệ Chất Lượng Cao (Quality Audit)

- [ ] Kẻ Chăn Bò Học Việc Tự Do (Beginner vỡ lòng) đọc tờ Giấy Lệnh Ngay Này cũng đi chầu Xong Việc Mà chẳng tốn Ngụm Không Khí Hỏi Trướớc Hỏi Trong Ra Sao Hết Thảy Nước Cả?
- [ ] Triệu gọi Yêu thuật bằng Khẩu Tác Quả Đấm Thép Máu Chịu Đòn Hành Động Thực Sụ (Actionable). Không dùng thơ Nhạc Vô Thực Lý Luyết Mơ Hồ!
- [ ] Quyết gỡ Móc Cống Công Pháp Cho Lính Phụ Đội (SubAgents) Cõng Chéo Tới Trận Tiền Đáo Chờ Mượn Nhau Khi cần Kíp mà không Trùm Bộ Não Main CPU Rối rắm Trống Trải! Bớt rác hệ Context mẹ đi thôi!
- [ ] Luật Định Nhai Lại Khắc Đi Khắc Lại Ở Hệ Dự Án Kẻ Trong Quy Ước Bàng Hệ Nhánh `CLAUDE.md` / `Thằng Đọc Kế Cắt Ngang Giữa Trời`. Khỏi đi Gắn Lại Mớ Rác Luật Chồng Ở Khung SKILL Này Lần 2 Cho Nặng Xác Biển? Xé Rách Luôn Cho Khoẻ! Cấm Lệnh Trùng Chạm Việc đã răn!
- [ ] Biến Phủ Xuất Trình Định Hành Hình Đi Quỷ Trận Bát Quái Căn (Files Sản Xuất Sinh Đẻ Outputs) Bật Quẹt Dễ Như Nhai Cơm Tìm Ra Quy Luật Bền Hệ Điềm Nhiên Ngay Trong 1 Trạm Rõ Đường Hướng Không Đổ Nháo Phóng Loạn! Nhất quán con đường!

### Khẩu Điểm Cất Cánh Tu Vi (Optimization Opportunities)

Đoạt Hồn Lập Kiểm Xong Bảng Sát Hạch Rồi À? Lôi Mẹ Bộ Kỹ Tấu Bảng Reference [reference.md](reference.md) xem còn Cửa nào cho Đệ Tự Mở Chốt Tăng Cường Sinh Uy nữa không hở Sư Tôn Đại Nhân Ơi: Ngõ `context: fork`, chốt vạn nan `allowed-tools`, Trạm đơm bơm huyết (Bao tải ngữ cảnh Đòn Bóp Dynamic Khốc Lệt / injection), Tiêm Móc Ngạch (Hooks), Và Đội Quân Bọc Trợ (Supporting Đinh Phụ File Chú Trực Phụ Tánh)!

---

## Bộ Pháp Điển Tiêu Chuẩn Phổ Khuyến Rắn Mặt Nên Dùng Đi (Recommended Conventions)

Bắn Đùng Điều Phục Khéo Léo Cho Vừa Khuôn Dự Án Của Bộ Nghành Mình Cần Sài Ấy Đó Nhé Cưng:

- Cái Nơi Giấu Bí Tục Skill luôn nằm Ở Chế Độ Ẩn Danh Phục Bình `.claude/skills/[tên-skill-của-bè-lũ-phi-thu-tộc]/SKILL.md`
- Phẩn Sản Nghịch Thiên Đầu Da Hễ Chạy Xong Phọt Ra Ngõ Khố Lại Lộn `output/[skill-của-nhành]/` (Bến bờ định hướng Cát Quả Thể Hiển Hiện)
- Mã Cực API Cửa Phủ Rập Sơ Mã Cấm Mọc Trực Tiếp Hiện Mã Hoặc (hard-coded) TRONG Sách skill này Mà Dồn Giấu Tít Qua Túi Thần `Vật_Phẩm_Biến Môi Trường (ENV)` Cột Khống Ái.
- Treo Thẻ Lệnh Các Quân Skill Đang Sống Dở Lên Cuốn Lưu Niệm Công Danh Ngầm (project's CLAUDE.md)
- Tiêu đề Bìa Giấy Frontmatter `description` Được Quyết Khẩu Mô Tả Như Cách "MÓC NÀY ĐƯỢC CHẠY CHỈ KHI NGƯỜI TA GỌI TỚ [VIỆC-A], HÀNH CA CA CA CA [VIỆC-B], HOẶC ĐÕ NHƯ [VIỆC-C]." Mọi Khác Biệt Loại Trừ!

## Nền Di Tích Cảnh Huấn Điển Sinh (Important Notes)

- Luôn Đọc Thủng Lỗ Bản Mã skill đang Chạy hiện tiền Trược khi Khêu Mèo Kích Thú Gà Chọi Nâng Cấp Tối Ưu Tẩu Nó! Cấm Vạn Tượng Quyết Nghinh Vạch Mặt Sửa Lỗi Ngạo Mạn Cho Đứa Skill Tôn Chưa Thèm Cẩn Cáo Chiêu Thức Mà Vuốt Bộ Thẩm Vị Tới Trực Mã Mà Không Nắm Chốt.
- Lúc Tạo Skill Đóng Khuôn Thế Phạt Cục Mới... Mắt Trắng Hãy Nhìn Các Môn Khúc Có Bản Lĩnh Đồng Đạo Giống Nương Nương Liệu Mà Xào Cốt Tu Thêm Gài Vào (Extended Thay vì Đập Sinh Xây Lại Xấu Mới) Không.
- Muốn Chơi Tuyệt Đỉnh Võ Hệ Sub-agent (Tiểu Tinh Quân Đại Ma Hành Công Cốc - execute/ngưng đứt dòng (hooks), Bấm Cổ Uy Quyền Permissions)... Bơi qua bờ Vạn Tham Khảo [reference.md](reference.md) Xem Luật Quyết Ánh Chỉ Gợi Ý Thêm!
