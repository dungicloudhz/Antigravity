# Tài liệu tham khảo của Skill Builder

Tài liệu tham khảo kỹ thuật đầy đủ dành cho các skill (kỹ năng) của Claude Code. Tài liệu này bao gồm tất cả các trường frontmatter, các mẫu nâng cao, cách truyền đối số, các cách khắc phục sự cố và cách các skill phù hợp với dự án của bạn.

Nguồn: https://code.claude.com/docs/en/skills

---

## Hiểu về CLAUDE.md so với Skills

Đây là khái niệm quan trọng nhất cần hiểu trước khi xây dựng các skill. Nơi bạn đặt các hướng dẫn sẽ quyết định cách Claude sử dụng chúng.

| | CLAUDE.md | Skill |
|---|---|---|
| **Khi nào được tải** | Mọi cuộc trò chuyện, luôn luôn | Chỉ khi được gọi (thông qua `/name` hoặc tự động phát hiện) |
| **Dùng để làm gì** | Các quy tắc, quy ước, ngữ cảnh trên toàn dự án | Luồng công việc, quy trình chuyên biệt cho nhiệm vụ cụ thể |
| **Mối quan tâm về kích thước** | Luôn nằm trong ngữ cảnh, vì vậy hãy giữ nó thật tập trung | Chỉ được tải khi cần, nhưng tốt nhất nên dưới 500 dòng |
| **Ví dụ** | "Sử dụng TypeScript cho tất cả các file", "Chạy test trước khi commit", Các quy ước API | "Tạo một bản tóm tắt PR", "Tạo ghi chú cuộc họp", "Triển khai lên môi trường staging" |

**Quy tắc chung:** Nếu Claude *luôn luôn* phải biết một điều gì đó, hãy đưa nó vào CLAUDE.md. Nếu Claude chỉ cần biết điều đó khi thực hiện một nhiệm vụ cụ thể, hãy biến nó thành một skill.

Các hướng dẫn trong CLAUDE.md vẫn được áp dụng khi một skill đang chạy. Một skill sẽ kế thừa các quy tắc trong dự án của bạn -- nó không ghi đè chúng. Hãy hình dung nó giống như các lớp: CLAUDE.md là lớp cơ sở và skill sẽ thêm các hướng dẫn dành riêng cho nhiệm vụ lên trên lớp đó.

---

## Tài liệu tham khảo về các trường Frontmatter

Tất cả các trường đều là tùy chọn. Chỉ khuyên dùng trường `description`.

| Trường | Bắt buộc | Kiểu dữ liệu | Mặc định | Mô tả |
|-------|----------|------|---------|-------------|
| `name` | Không | chuỗi | Tên của thư mục chứa skill | Tên hiển thị và `/slash-command`. Chỉ dùng chữ cái viết thường, số, dấu gạch ngang chữ. Tối đa 64 ký tự. |
| `description` | Khuyên dùng | chuỗi | đoạn văn đầu tiên của nội dung | Skill này làm gì và khi nào nên sử dụng. Claude sử dụng trường này để đưa ra quyết định tự động gọi. |
| `argument-hint` | Không | chuỗi | none | Gợi ý tự động hoàn thành cho các đối số được mong đợi. Được hiển thị trong menu `/`. Ví dụ: `[issue-number]`, `[filename] [format]` |
| `disable-model-invocation` | Không | boolean | `false` | Khi đặt là `true`, chỉ người dùng mới có thể gọi lệnh skill. Gỡ bỏ hoàn toàn skill khỏi ngữ cảnh của Claude. |
| `user-invocable` | Không | boolean | `true` | Khi đặt là `false`, ẩn skill khỏi menu `/`. Chỉ Claude mới có thể gọi lệnh skill. |
| `allowed-tools` | Không | chuỗi (phân tách bằng dấu phẩy) | tất cả công cụ | Các công cụ có thể sử dụng (không cần dấu nhắc cho phép) khi skill này đang hoạt động. |
| `model` | Không | chuỗi | kế thừa | Model sẽ sử dụng: `sonnet`, `opus`, `haiku`, hoặc bỏ qua để kế thừa từ cấu hình hiện tại. |
| `context` | Không | chuỗi | none | Đặt thành `fork` để chạy trong một ngữ cảnh subagent độc lập. |
| `agent` | Không | chuỗi | `general-purpose` | Loại phụ tá (subagent) khi thiết lập `context: fork` được sử dụng. Tùy chọn: `Explore`, `Plan`, `general-purpose`, hoặc bất kỳ một tên subagent tùy chỉnh nào. |
| `hooks` | Không | đối tượng | none | Các lifecycle hooks trong phạm vi skill này. Xem phần về Hooks ở dưới. |

---

## Ma trận kiểm soát sự kiện gọi lệnh

Cách thức `disable-model-invocation` và `user-invocable` tương tác với nhau:

| Frontmatter | Người dùng có thể gọi không? | Claude có thể gọi không? | Khi nào được tải vào ngữ cảnh |
|-------------|------------------|--------------------|--------------------------|
| (mặc định -- bỏ qua cả hai) | Có | Có | Trường description luôn nằm trong ngữ cảnh. Toàn bộ skill được tải ra khi lệnh được gọi. |
| `disable-model-invocation: true` | Có | Không | Trường description KHÔNG nằm trong ngữ cảnh. Toàn bộ skill tải khi người dùng thực hiện lệnh gọi. |
| `user-invocable: false` | Không | Có | Trường description luôn nằm trong ngữ cảnh. Toàn bộ skill tải khi Claude tiến hành gọi lệnh. |

Một số điểm tinh tế:
- `user-invocable` chỉ kiểm soát hiển thị trong menu `/`, CHỨ KHÔNG kiểm soát công cụ Skill. Để chặn Claude gọi lập trình, hãy sử dụng `disable-model-invocation: true`.
- `disable-model-invocation: true` là hạn chế gắt gao nhất. Nó xóa hoàn toàn skill khỏi ngữ cảnh của Claude VÀ ngăn chăn việc truy cập bằng công cụ Skill.

---

## Thay thế chuỗi (String Substitutions)

Các biến (placeholder) có thể sử dụng trong phần nội dung của skill:

| Biến | Mô tả | Ví dụ |
|----------|-------------|---------|
| `$ARGUMENTS` | Tất cả các đối số được truyền khi gọi lệnh skill | `/fix-issue 123` -> `$ARGUMENTS` = `123` |
| `$ARGUMENTS[N]` | Một đối số cụ thể thông qua chỉ mục bắt đầu từ 0 | `$ARGUMENTS[0]` = đối số đầu tiên |
| `$N` | Kiểu viết tắt của `$ARGUMENTS[N]` | `$0` = đối số đầu tiên, `$1` = đối số thứ hai |
| `${CLAUDE_SESSION_ID}` | ID của session hiện tại | Hữu ích cho phần các logs, các file liên quan tới session |

**Hành vi tự động dự phòng (fallback):** Nếu không tìm thấy biến `$ARGUMENTS` ở bất cứ đâu trong phần nội dung của skill, hệ thống sẽ tự động ghép các đối số đó vào sau dưới dạng `ARGUMENTS: <value>` ở phía cuối.

**Ví dụ khi sử dụng theo vị trí đối số (positional):**

```yaml
---
name: migrate-component
description: Migrate a component from one framework to another
argument-hint: [component] [from-framework] [to-framework]
---

Migrate the $0 component from $1 to $2.
Preserve all existing behavior and tests.
```

Khi bạn chạy `/migrate-component SearchBar React Vue` hệ thống sẽ thay thế `$0` bằng `SearchBar`, `$1` bằng `React`, và `$2` bằng `Vue`.

---

## Vị trí lưu trữ Skill

Nơi bạn lưu trữ skill sẽ xác định những ai có thể sử dụng nó:

| Vị trí | Đường dẫn | Áp dụng cho | Uu tiên |
|----------|------|------------|----------|
| Nền tảng Doanh nghiệp | Managed settings | Khắp người dùng trong một đơn vị tổ chức | Cao nhất |
| Cá nhân | `~/.claude/skills/<name>/SKILL.md` | Mọi project của bạn | Cao |
| Project (Dự án) | `.claude/skills/<name>/SKILL.md` | Chỉ áp dụng trong cái project này | Vừa |
| Plugin | `<plugin>/skills/<name>/SKILL.md` | Chỉ nơi Plugin này đang được dùng | Thấp nhất |

Khi có các skill có tên gọi giống nhau ở trong các tệp khác, các cấp độ ưu tiên mà cao hơn sẽ có ưu thế để hoạt động. Đặc biệt là những plugin skills thường được kết hợp với một dạng `plugin-name:skill-name` thế nên nó không có khả năng xảy ra va chạm.

**Hỗ trợ Monorepo:** Khi thực hiện thao tác đổi file ở một thư mục dưới, Claude Code tự tìm các thư mục có định dạng `.claude/skills/` sâu trong nó (e.g., `packages/frontend/.claude/skills/`).

**Thư mục mở rộng:** Ngoài ra, đối với bất kỳ Skill nào mà đã thiết lập trong định dạng `.claude/skills/` trong `--add-dir` sẽ tự động lên trực tiếp cùng với những tính năng làm mới live.

---

## Hướng dẫn cú pháp `allowed-tools`

Trường `allowed-tools` dùng để hạn chế những loại công cụ mà Claude sử dụng nhưng không giới hạn số hiển thị cho phép. Bạn hãy nhớ là cái setup "quy định cho phép toàn cầu" (global) đã có như hiện tại, nó sẽ cứ luôn hoạt động như một lớp nền của tùy chọn này.

**Cú pháp cơ bản -- dùng liệt kê cách nhau bởi dấu phẩy:**

```yaml
allowed-tools: Read, Grep, Glob
```

Claude có thể tự do dùng các công cụ này, tất cả các công cụ còn lại sẽ tự hỏi yêu cầu xác nhận hành vi dùng nó trước đã.

**Các quy luật giới hạn với mẫu Glob (Dấu hoa thị):**

```yaml
allowed-tools: Bash(git *), Bash(npm test), Read
```

Ví dụ bên trên cái cụm glob ở trong giới hạn đi kèm cái ngoặc nó sẽ kiểm soát lọc Claude ra khi nó tìm cớ gì trong file:

| Mẫu quy tắc (Pattern) | Dùng được những gì? |
|---------|---------------|
| `Bash` | Có thể dùng bất cứ chuỗi bash (không giới hạn gì thêm) |
| `Bash(git *)` | Nếu cụm đầu từ đó là `git` (i.e. `git status`, `git diff`) |
| `Bash(npm test)` | Khi gõ là bắt buộc chuẩn đúng cấu trúc `npm test` thôi |
| `Bash(python scripts/*)` | Cái này dùng gọi script `python` về toàn bộ những file dưới mục `scripts/` này |
| `Read` | Nhìn trộm những trang/tập tin này (Cũng không bị giới hạn thêm gì nữa) |

**Các mẫu hay gặp chung:**

```yaml
# Skill chỉ-được-đọc-thôi (ngăn lại mọi tác vụ gây sửa file)
allowed-tools: Read, Grep, Glob

# Chỉ cho phép lệnh đã được xác nhận:
allowed-tools: Bash(git status), Bash(git diff), Read

# Nếu muốn lấy tài nguyên mạng (web access tools) cần:
allowed-tools: WebSearch, WebFetch

# Cũng có quyền để đọc file cũng như gọi định dạng chạy lệnh của nó:
allowed-tools: Read, Glob, Bash(python scripts/analyze.py *)
```

**Lưu ý:** `allowed-tools` thực tế chỉ thêm các tính năng vào hành vi sự việc mà hệ thống *tự động-phê duyệt*, dựa trên khung sườn mà cho phép của dự án có sẵn. Việc thay cái này không bỏ đi phần đã bật được hệ thống.

---

## Các phương pháp nâng cao (Advanced Patterns)

### Trình chèn Context chủ động

Khi chèn hàm syntax `!`command`` thì mục đích là hệ thống nó sẽ tự giải mã những command phía trên vào dữ liệu rồi thay thế cho cụm bị điền này bên trong file text SKILL của bạn khi chuyển qua Claude.

```yaml
---
name: pr-summary
description: Summarize changes in a pull request
context: fork
agent: Explore
allowed-tools: Bash(gh *)
---

## Pull request context
- PR diff: !`gh pr diff`
- PR comments: !`gh pr view --comments`
- Changed files: !`gh pr diff --name-only`

## Your task
Summarize this pull request...
```

Về cơ bản quy trình lúc thi hành:
1. Toàn bộ lệnh `!`command`` sẽ được thực thi ngay lập tức (trước khi Claude nhìn thấy phần còn lại)
2. Đầu ra sau đó dùng chèn lấy thay thế cho chỗ định vị cũ
3. Rồi thì Claude thu đoạn tài nguyên prompt đó nhận kết quả

Đây gọi là bước tiền xử lý (preprocessing). Claude chỉ quan sát thấy kết quả hiển thị cuối, không thấy nội dung code đâu.

**Nên ứng dụng như thế nào:**
- Đưa kết quả dòng trạng thái Git, tin tức branch, với thông tin nội dung git diff
- Gắn một luồng dữ liệu phản hồi live trực tiếp cho các API
- Đọc nội dung thông báo các biến môi trường (environment variables) hoặc file config.
- Lấy thông tin lấy danh sách dữ liệu các file dự án, hoặc các tham số metadata.

### Thi hành những Subagent trong thư mục Skill (`context: fork`)

Lựa chọn thuộc tính `context: fork` nhằm thi hành tách lẻ skill và độc lập một "dịch vụ tác vụ" (subagent context). Nội dung của mục skill cũng sẽ gán đóng vai trò các prompt giao việc cho subagent này. Subagent này KHÔNG có quyền thấy lịch sử chat hội thoại của 2 bên.

```yaml
---
name: deep-research
description: Research a topic thoroughly
context: fork
agent: Explore
---

Research $ARGUMENTS thoroughly:

1. Find relevant files using Glob and Grep
2. Read and analyze the code
3. Summarize findings with specific file references
```

**Trường hợp NÊN dùng là `context: fork`:**
- Nó phải xử ý công viêc này 1 mình riêng và khép kín, mà nó khỏi cần đọc lịch sử trò chuyện.
- Nó gây quá nhiều đầu ra (output) dài mà lại bị rối mắt và muốn lấy ở ngoài dòng thông tin chính.
- Bởi vậy bạn muốn kiểm soát sự ràng buộc qua một type dùng công cụ.
- Nếu như công việc thì khó thì có phần nặng về tính chất tốn kém tài nguyên (computational), và làm việc với chi phí model yếu hơn cũng xong thì tốt.

**Trường hợp KHÔNG nên lấy chức năng `context: fork`:**
- Ở bên ngoài chứa những hướng dẫn có vẻ (giống API conventions) với "không có chuẩn công việc phải cụ thể". Phụ tá sẽ không hiểu việc cho bạn các kết quả cũng chẳng có ích lợi gì cả.
- Khi tác vụ này đòi tương tác hội thoại trở lại đối với bên thông tin của tác giả User.
- Nó cần hiểu thêm về hoàn cảnh và thông nói trên câu hội thoại lúc bấy giờ.

**Tùy chọn cho Subagent:**
- `Explore` -- Xử lý bởi Haiku, read-only. Thích hợp cho quá trình tra tìm nguyên liệu chuyên sâu, code search.
- `Plan` -- Nó dùng của thông số được thừa kế (inherit model), read-only. Tốt nhất để lập phương pháp tính toán nghiên cứu.
- `general-purpose` -- Chạy Model mà bộ được kế thừa, cho xài tất của tool. Tốt nhất vào để lấy để giải việc với bước đi nhiều tập hợp phức tạp.
- Hay là bạn lập ra thêm với thư mục Agent nào bên trong tính file `.claude/agents/`.

**Làm cách nào Subagents và các kỹ năng kết nối cho 2 chiều:**

| Cách thức | Hệ Thống System prompt | Nhiệm vụ Task | Được cùng Nạp vào tải thêm |
|----------|---------------|------|------------|
| Của bên nhóm SKILL qua có thêm thông biến với giá `context: fork` | Từ nhóm thuộc loại agent | Nội dung từ SKILL.md| Cùng CLAUDE.md |
| Ở loại Subagent lại đi thi định với tên là `skills`| Của nội dung cho chính dạng Markdown Subagent | Nhận gửi (delegation message) uỷ nhiệm chuyển tay qua Claude qua.| Preload load tải lên với Skill thiết và CLAUDE.md |

### Các file tài nguyên đi kèm

File Skill mang khả năng được cung cho kết nối cho rất nhiều nhánh file trong cả folder của nó. Giữ cho nội dung SKILL.md dưới 500 các dòng nội dung, để dịch qua tham chiếu vào những nơi thư mục chi tiết khác. 

```
my-skill/
  SKILL.md              # Nội dung tham chiều chính (Bắt buộc, <500 dòng)
  reference.md          # Các tài liệu chuyên chi tiết
  scripts/
    helper.py           # Kịch bản dòng code utility tiện
```

Nêu ở vào trong chỗ tham quan bên nội dung bằng SKILL.md nha sẽ báo lại thêm với cho Claude đi xem đã tồn tại nha. Mà ở dòng tài liệu cung KHÔNG lấy khi vừa mới được mở lệnh - Này hệ tính tự tra cho việc sau.

### Hooks ở trong các Skill Frontmatter

Báo cung báo cho mấy mẫu hệ cấu hình bằng Hooks Frontmatter. Nhưng cũng chỉ báo định trong một Skill để nó khi tung cho chạy sự xuất hiện của.

```yaml
---
name: safe-editor
description: Edit files with automatic linting
hooks:
  PreToolUse:
    - matcher: "Bash"
      hooks:
        - type: command
          command: "./scripts/validate-command.sh"
  PostToolUse:
    - matcher: "Edit|Write"
      hooks:
        - type: command
          command: "./scripts/run-linter.sh"
---
```

**Hỗ trợ hook events có tại mục settings skills này là:**

| Sự Event | Dữ Liệu Lọc đầu Matcher | Khi Lúc Thi Hành Vậy? |
|-------|---------------|---------------|
| `PreToolUse` | Tên tool của công cụ | Trước ở phía lúc bạn công lấy công cụ tool |
| `PostToolUse` | Tên tool của công cụ | Khi mới giải ra thông qua sử dung tool của skill |
| `Stop` | (Không có ) | Việc dừng chạy tính ngừng kết lại hết hoạt quá ở Skill (Cho vào giá Runtime). |

Các dòng Hook command cho thu phần định thiết JSON báo input bằng chuẩn qua stdin dùng vào thuộc với tool. Ở phần kiểm trả về 0 = được phép ra lệnh (allow), khi thoát mã số là 2 (exit code 2) thì cản chăn (block).

### Hiển thị Hình Ảnh trực quan (Kịch bản đính kèm - Bundled Scripts)

Kỹ năng skill mang theo bó kết những đoạn kịch bản về sinh biểu mẫu như hình minh (HTML, images, charts). Nó nới mức kiểm chức năng khỏi giới hạn số dòng Claude từ mỗi chữ.

```yaml
---
name: codebase-visualizer
description: Generate an interactive tree visualization of your codebase
allowed-tools: Bash(python *)
---

# Codebase Visualizer

Run the visualization script:

```bash
python ~/.claude/skills/codebase-visualizer/scripts/visualize.py .
```
```

Đoạn trình của lệnh mang vai diễn xử cấp hướng cho cái phân làm mạnh tay xử cho thành tác vụ việc của chuỗi lệnh đó. Hệ phương pháp theo tính với bộ sự phân các test (Dependency / coverage report) sinh cái hàm API hiển bảng.

### Chức Năng Mở Nghĩ Rất Sâu (Ultrathink)

Bộ code hỗ trợ tính Claude của bộ phân tính sâu rộng theo làm thêm kĩ năng đưa mở lấy xử tư việc làm sâu thêm trả trước lệnh ra. Hãy chỉ thiết dùng khi với đoạn được đưa định vào phần bật (báo chữ: `ultrathink` ở bắt kì ở dòng cái skill nào).

**Trường hợp nên lấy xài:**
- Bài tính tìm có rắc độ phức (dạng đa số cấu)
- Sự định về ra quyết cân nhắc phần cấu architecture mang trade-offs (đánh đổi)
- Mấy quy việc về bắt fix cho bug gây rắc có lấy phần để mò theo của gốc ở đầu
- Dạng bất hoạt này mà kiểu cần bắt thằng Claude cần: "Phải Đau Và Trổ Sự Tập Nhanh Tư Tưởng".

**Ví dụ:**
```yaml
---
name: architecture-review
description: Review and critique architecture decisions
---

ultrathink

Review the following codebase architecture...
```

Dòng text để thế nó nằm ở bắt kì thôi -- trong comment, có thêm là phần của đầu câu hoặc nối. 

---

## Truy cập Và Quyền Điều Cài Đặt (Permissions / Access Control)

### Loại Việc Không Cho Truy Xét Claude Access của Skill

Ba đường làm đi để chọn lấy thiết báo chặn gọi Claude's :

**1. Gỡ đi toàn của hàm các skill** cho bằng gỡ chức gọi Skill trong: `/permissions`:
```
# Add to deny rules:
Skill
```

**2.  Định giới báo sự Mở Nhận hay là Chặn của chỉ thiết cái ở trên skills** với dùng cấu có đi rules báo với :
```
# Làm chỉ chọn vài thiết cụ thể (Allow only specific skills)
Skill(commit)
Skill(review-pr *)

# Cản Chặn không mở theo skills cụ thể (Deny specific skills)
Skill(deploy *)
```

Cú Của Lệnh Là : `Skill(name)` Lấy Chuẩn Để So Cho Với Khớp Tên Lệnh Thôi, Lấy `Skill(name *)` Khớp cho cả đoạn lệnh với bao nhiêu các tham số args.

**3. Làm ẩn đi skill không rõ đi cái riêng đó** bởi áp mục trên là `disable-model-invocation: true` ở file khai thuộc frontmatter.

---

## Giải Trừ Vấn Lỗi Hoạt Sự Trục Trặc Chờ (Troubleshooting)

### Việc Skill Chả Hoạt Cho Bạn Tính Thi

Thử Nếu lúc gọi mà Claude Nó Lâu chẳng xài cho gọi:

1. **Check the description** (Check Phân Đi Theo Cho Xét Định Description Nó Rất Nhất Tiết)-- Đã báo chèn chưa từ nào mà cho việc họ User Họ nói được tự mở ? Vì Đây Claude Có lấy từ cho việc báo định tự gọi nhé.
2. **Verify it's visible** (Với Tính Việc Đang Hiện Hình Đang Xem) - Bạn Có Phải Mở Xem Từ Chữ: "Mở có những skill thế này (What skills are available?) " để mà được báo claude nó có quan hay không.
3. **Rephrase your request** (Theo Chọn Báo Rằng Thiết Của Cấu Cái Chữ Khác) -- Trông có khớp cho theo dòng thông đi phần đầu chưa mà mô thế với đó chứ .
4. **Invoke directly** (Nhấn Tạo Luôn Khỏi Cho Gọi Thế Gợi Với Lệnh Cũ) -- Định gán nó `/<tên command báo theo cái slash>` thế định thử luôn tính coi có hoạt như là này cho báo không. 
5. **Check `disable-model-invocation`**-- Có báo lúc báo là: `true` hay được gọi này không ?, của tính không ra lệnh gọi bằng ở việc mở model đâu (auto-invoke bỏ tịt đó). Mà là sẽ được : `/skill-name` thôi à mà cái.

### Khúc Cái Xảy Khi Đang Mở Skill Thi Xảy Ttung Động Làm Khối Tính Quá Nhiễu Chạy

Vấn Tính Nó Mở Dùng Khá Còn Không Ổn Cho Làm Đi Bạn Cứ:

1. **Make the description more specific** (Giới Giỏ Trộn Mô Thành Chỉnh Phân Nó Nhỏ Định Phân Sát) - Bạn Phải Ép Chuỗi Mô Với Lệnh Khung Hoạt Ở Tính Hẹp Kém Theo .
2. **Add `disable-model-invocation: true`**  (Nó Có Tính Chạy) -- Muốn chỉ có mình bấm gõ tay thế tính thôi lệnh bằng thủ thế.

### Đang Thông Khớp Claude Thì Nó Gỡ Hết Mà Mất Có Thấy Những Kỹ Các Skills Đâu.

Các loại giới cho của những skill đang dùng mô cấu load lên để nằm vô context window đó. Rất Đầy những thiết skill được đi gán mà đi vào thế phần (có khi lớn % thì tốn 2% báo phần tính context -  Hay Cho Rơi Mất Mượn Dùng = Của 16000 Các Text Có  Này )
- Báo Gõ Xem : Lệnh Vào Thông  `/context` thấy thì có những đoạn cho gỡ thế excluded mất đấy.
- Fix: Giảm Tối Gọn Tính Đi Định Bằng Các Đầu Đi Text Ngắn Của Có Keyword, Cấu Từ Cho Lựa Gắn Thêm Cái Của Thông Cho Tính Env bằng: `SLASH_COMMAND_TOOL_CHAR_BUDGET` để chèn lệnh cần nha.

### Lúc Bạn Đang Dò Từ Với Báo Mảng Cho Mà Rỗng Của Không Một Có Ích Mở

Sự Subagent Skill trả lấy gì không thế:

- Vì bạn dùng Skill cho với thiết `context: fork` để chứa trong tính quy lệnh với "mẫu hướng". Cho hệ subanent này là cần nội phải có giao tính một tính thi (Prompt Actionable), mà với cái hệ chỉ mang hướng sẽ báo định vô dụng tính gì cho thế.
- Bạn Thiết Chèn Lệnh Với Thông Là : Việc Này: "Hãy Chạy Vào X Thế, Chứ Và Báo X Cho Y Đi".

### Xảy Số Việc Có Arguments Các Biến Mà Nó Mà Bị Mất Substitution

- Xác Minh Nhận : Lấy Náo Thấy Sự Của Cái Chữ : `$ARGUMENTS`, `$N`, Khớp Có Cũng Với: `$ARGUMENTS[N]` Là Coi Với Hiện Xuất Từ Chứ Để Vô Trong Ở Mục Skill Có Đó Không. 
- Mà Nếu Thế Sự Thi Không Định Vậy Cũng Với : ARGUMENTS: <value> Cắt Thích Ở Ở Dư Từ Báo Kết Tẩy Định Tách FallBack Khúc Cối 
- Sự Việc Cái Gán Khúc Arguments Lẻ Có : Space-Deli Tách Mấy Việc Khúc Khoảng Với Trống Có Để Làm Split Báo Việc Đứt (Thế Lên Khi Rách Khi Nào Đó).

---

## Báo Thiết Đốc Từ File Mở Related Nào

- **Skills main docs:** https://code.claude.com/docs/en/skills
- **Subagents:** https://code.claude.com/docs/en/sub-agents
- **Hooks:** https://code.claude.com/docs/en/hooks
- **Plugins:** https://code.claude.com/docs/en/plugins
- **Memory (CLAUDE.md):** https://code.claude.com/docs/en/memory
- **Permissions:** https://code.claude.com/docs/en/permissions
- **Interactive mode:** https://code.claude.com/docs/en/interactive-mode
