# Bài 1. 12 chức năng cốt lõi của Claude Code và cài VSCode để bắt đầu dự án

> Khoá Vibe Coding: không rành công nghệ vẫn code được · Thời gian đọc: khoảng 15 phút · Thực hành: 30 phút

## Học xong bài này, bạn sẽ

- Hiểu Claude Code là gì và khác gì so với trò chuyện với AI trên trình duyệt.
- Biết 12 chức năng cốt lõi, mỗi chức năng dùng vào việc gì, gõ gì để dùng.
- Cài xong VSCode và Claude Code trên máy của mình.
- Mở dự án đầu tiên và giao việc đầu tiên cho AI.

## Cần chuẩn bị

- Máy Mac hoặc Windows, có mạng.
- Tài khoản Claude gói Pro trở lên (hoặc khoá API, thầy sẽ hướng dẫn riêng nếu cần).
- Khoảng 30 phút không bị làm phiền.

---

## Phần 1. Claude Code là gì?

Khi trò chuyện với AI trên trình duyệt (ChatGPT, Claude.ai…), bạn hỏi, AI trả lời ra một đoạn mã, rồi **bạn** phải tự chép đoạn mã đó vào đúng file, tự chạy thử, lỗi thì lại chép lỗi gửi AI. Bạn là người chạy việc vặt.

**Claude Code** là trợ lý lập trình chạy ngay trên máy của bạn. Nó tự làm những việc vặt đó:

- tự đọc cả thư mục dự án để hiểu đang có gì;
- tự sửa, tự tạo file;
- tự chạy lệnh (chạy thử, kiểm tra lỗi, cài thư viện…).

Bạn chỉ cần nói yêu cầu bằng tiếng Việt, AI làm, **bạn duyệt**.

> **Ví dụ đời thường:** bạn là chủ nhà, Claude Code là người thợ giỏi. Bạn nói muốn gì, thợ tự lấy đồ nghề ra làm, xong thì bạn nghiệm thu. Bạn không cần biết cầm bay trát vữa, nhưng phải biết mình muốn ngôi nhà ra sao và biết kiểm tra thợ làm có đúng không.

Cả khoá học này xoay quanh một kỹ năng duy nhất: **làm chủ nhà giỏi**, tức là biết giao việc rõ ràng và biết nghiệm thu.

---

## Phần 2. 12 chức năng cốt lõi

Bảng tra nhanh, chi tiết từng chức năng ở ngay bên dưới:

| # | Chức năng | Gõ / bấm gì |
|---|---|---|
| 1 | Giao việc bằng lời nói thường | Gõ yêu cầu bằng tiếng Việt, `@tên-file` để chỉ đúng file |
| 2 | CLAUDE.md: trí nhớ của dự án | `/init`, `/memory` |
| 3 | Chế độ lập kế hoạch | `Shift + Tab` |
| 4 | Chế độ quyền | `Shift + Tab`, `/permissions` |
| 5 | Lệnh có sẵn | `/help`, `/model`, `/clear`, `/compact` |
| 6 | Lệnh và kỹ năng tự tạo | `.claude/commands/`, `.claude/skills/` |
| 7 | Trợ lý con | `/agents`, `.claude/agents/` |
| 8 | Hooks: việc tự động chạy kèm | `/hooks`, `.claude/settings.json` |
| 9 | MCP: cắm thêm công cụ | `claude mcp add`, `/mcp` |
| 10 | Quản lý phiên làm việc | `claude -c`, `claude -r`, `/resume` |
| 11 | Quay lại như cũ | `Esc` hai lần, `/rewind` |
| 12 | Chạy tự động và làm trong VSCode | `claude -p "…"`, tiện ích Claude Code |

### 1. Giao việc bằng lời nói thường

Bạn gõ yêu cầu y như nói với đồng nghiệp. Claude Code tự tìm file liên quan, đề xuất cách sửa rồi sửa.

- Câu giao việc mẫu: *"Thêm nút Đăng xuất ở góc phải trên cùng của trang chủ, màu xám, bấm vào thì quay về trang đăng nhập."*
- Muốn chỉ đúng file, gõ `@` rồi chọn tên file, ví dụ: *"Sửa @client/src/app.jsx cho chữ tiêu đề to hơn."*
- Muốn dừng AI giữa chừng: bấm `Esc`.

**Mẹo:** yêu cầu tốt có đủ 3 ý: **ở đâu** (trang nào, góc nào), **trông thế nào** (màu, chữ), **bấm vào thì sao**. Câu "làm cho đẹp hơn" sẽ cho kết quả may rủi.

### 2. CLAUDE.md: trí nhớ của dự án

Mỗi lần mở phiên mới, AI không nhớ gì lần trước. File `CLAUDE.md` đặt ở thư mục gốc dự án giống **cuốn sổ tay để sẵn trên bàn thợ**: mỗi lần vào làm, thợ đọc lại luật chơi riêng của nhà này.

- Gõ `/init`: AI tự đọc dự án và viết bản đầu tiên. Bạn đọc lại, sửa cho đúng ý.
- Gõ `/memory` để mở ra sửa bất cứ lúc nào.
- Nên ghi những thứ như: *"Luôn trả lời bằng tiếng Việt"*, *"Chạy kiểm thử trước khi báo xong"*, *"Không sửa file .env"*.

Trang HọcCùngAI của lớp mình cũng có một file `CLAUDE.md`, trong đó ghi: chủ dự án không rành kỹ thuật, trả lời tiếng Việt đời thường, luôn sao lưu dữ liệu trước khi đụng vào máy chủ… Nhờ vậy lần nào AI vào làm cũng nhớ các luật này.

### 3. Chế độ lập kế hoạch (Plan mode)

Việc lớn thì đừng để AI lao vào sửa ngay. Bấm `Shift + Tab` để chuyển sang **chế độ kế hoạch**: AI chỉ đọc và viết kế hoạch từng bước, chưa đụng vào file nào. Bạn đọc, sửa chỗ chưa ổn, đồng ý rồi AI mới làm.

> Giống xem bản vẽ trước khi cho thợ đập tường.

Nên dùng khi: thêm cả một chức năng mới, sửa nhiều file một lúc, hoặc bạn chưa chắc AI hiểu đúng ý.

### 4. Chế độ quyền: AI được tự làm tới đâu

Bạn quyết định AI được tự ý tới mức nào. Bấm `Shift + Tab` nhiều lần để đổi qua lại các chế độ, tên chế độ hiện ở dưới ô gõ:

- **Mặc định:** hỏi bạn trước khi sửa file hay chạy lệnh. Người mới nên dùng chế độ này.
- **Chấp nhận sửa (accept edits):** tự sửa file, vẫn hỏi khi chạy lệnh.
- **Kế hoạch (plan):** chỉ đọc và lập kế hoạch (chức năng 3).

Với việc an toàn lặp đi lặp lại như chạy kiểm thử, gõ `/permissions` để cho phép hẳn, khỏi phải bấm đồng ý mỗi lần.

**Nguyên tắc:** việc càng khó quay lại (xoá dữ liệu, đưa lên máy chủ thật, gửi tiền) thì càng phải để AI hỏi trước.

### 5. Các lệnh gạch chéo có sẵn

Gõ dấu `/` là hiện danh sách lệnh. 4 lệnh dùng nhiều nhất:

| Lệnh | Dùng khi |
|---|---|
| `/help` | Quên lệnh, muốn xem hướng dẫn |
| `/model` | Đổi mô hình AI (mạnh hơn cho việc khó, nhanh hơn cho việc dễ) |
| `/clear` | Chuyển sang việc khác hẳn, muốn bắt đầu lại từ đầu |
| `/compact` | Cuộc trò chuyện quá dài, AI bắt đầu "lú": tóm gọn lại mà vẫn giữ ý chính |

### 6. Lệnh và kỹ năng tự tạo

Việc gì làm đi làm lại, hãy đóng gói thành **lệnh riêng**. Bạn viết các bước bằng tiếng Việt vào một file:

- `.claude/commands/deploy.md` → từ nay gõ `/deploy` là AI làm đúng các bước trong file đó.
- **Kỹ năng (skill)** là một thư mục trong `.claude/skills/`, có file `SKILL.md` mô tả cách làm một loại việc. Khác lệnh ở chỗ: AI **tự nhận ra** khi nào cần dùng, bạn không phải gõ.

Ví dụ thật của lớp: HọcCùngAI có sẵn lệnh `/business-flow`. Bạn kể một quy trình bằng lời, AI viết lại thành tài liệu quy trình chuẩn.

### 7. Trợ lý con (subagents)

Việc lớn có thể chia cho nhiều **trợ lý con** chạy song song. Mỗi trợ lý một vai: một bạn chuyên kiểm thử, một bạn soi bảo mật, một bạn lo giao diện. Kết quả gom về trợ lý chính.

- Gõ `/agents` để xem và tạo trợ lý con. Mỗi trợ lý là một file trong `.claude/agents/`.
- Lợi ích: cuộc trò chuyện chính luôn gọn, không bị ngập trong chi tiết.

> Giống chủ thầu chia việc cho thợ điện, thợ nước, thợ sơn cùng làm, rồi chỉ báo lại kết quả cho bạn.

### 8. Hooks: việc tự động chạy kèm

**Hook** là lệnh cài sẵn, tự chạy **trước hoặc sau** mỗi hành động của AI, không cần ai nhắc.

- Ví dụ 1: mỗi lần AI sửa file xong → tự định dạng lại mã cho gọn.
- Ví dụ 2: chặn hẳn không cho AI mở file chứa mật khẩu.
- Gõ `/hooks` để cài; cấu hình nằm trong `.claude/settings.json`.

Hook là **hàng rào an toàn**: AI có quên luật thì hàng rào vẫn chặn.

### 9. MCP: nối AI với công cụ bên ngoài

**MCP** là cách cắm thêm "phụ kiện" cho AI: cho AI điều khiển trình duyệt để tự mở trang web kiểm tra, đọc kho mã trên GitHub, tra cơ sở dữ liệu…

- Thêm bằng lệnh: `claude mcp add <tên> <địa chỉ hoặc lệnh của công cụ>` (mỗi công cụ ghi sẵn câu lệnh trong hướng dẫn của nó).
- Gõ `/mcp` để xem đang cắm những gì, công cụ nào đang chạy.

Bài 5 sẽ thực hành kỹ phần này.

### 10. Quản lý phiên làm việc

Mỗi lần trò chuyện với Claude Code là một **phiên**. Hôm qua làm dở, hôm nay làm tiếp:

| Gõ | Tác dụng |
|---|---|
| `claude -c` | Mở lại phiên gần nhất |
| `claude -r` hoặc `/resume` | Chọn lại một phiên cũ trong danh sách |
| `/compact` | Tóm gọn phiên quá dài |

### 11. Quay lại như cũ (checkpoint)

Claude Code tự lưu mốc trước mỗi lần sửa. AI sửa sai hướng? Bấm `Esc` **hai lần** hoặc gõ `/rewind`, chọn thời điểm muốn quay về.

Lưu ý: mốc này chỉ để "lùi nhanh" trong lúc làm. Với những mốc quan trọng (xong một chức năng), hãy lưu bằng **Git** (bài 3 học kỹ) để không bao giờ mất.

### 12. Chạy tự động và làm việc trong VSCode

- `claude -p "yêu cầu"`: hỏi một câu, nhận kết quả ngay, không mở giao diện trò chuyện. Tiện để ghép vào các quy trình tự động.
- **Tiện ích Claude Code trong VSCode:** trò chuyện ngay bên cạnh code, thấy file nào AI vừa sửa, sửa dòng nào, bấm đồng ý hay từ chối từng chỗ. Đây là **môi trường làm việc chính của cả khoá học**.

---

## Phần 3. Cài đặt (làm theo từng bước)

### Bước 1. Cài VSCode

1. Vào trang **code.visualstudio.com**, bấm nút tải về (trang tự nhận máy Mac hay Windows).
2. Mac: mở file vừa tải, kéo **Visual Studio Code** vào thư mục **Applications**. Windows: chạy file cài, bấm **Next** đến hết, nhớ tích ô **"Add to PATH"**.
3. Mở VSCode lên, thấy màn hình chào là xong.

### Bước 2. Cài Claude Code

1. Trong VSCode, bấm biểu tượng **Tiện ích (Extensions)** ở thanh bên trái (hình 4 ô vuông), hoặc bấm `Cmd + Shift + X` (Mac) / `Ctrl + Shift + X` (Windows).
2. Gõ **Claude Code** vào ô tìm kiếm, chọn tiện ích của hãng **Anthropic**, bấm **Install**.
3. Cài xong, thanh bên có thêm biểu tượng Claude. Bấm vào, chọn **đăng nhập bằng tài khoản Claude**, trình duyệt mở ra, bạn đăng nhập và bấm đồng ý.

Muốn dùng Claude Code ngay trong cửa sổ dòng lệnh (Terminal): thầy sẽ gửi câu lệnh cài trong nhóm lớp. Trên Windows cần cài thêm **Git for Windows** (git-scm.com) trước.

### Bước 3. Tạo thư mục dự án đầu tiên

1. Tạo một thư mục trống, ví dụ `du-an-dau-tien` trên Desktop.
2. Trong VSCode: **File → Open Folder…** → chọn thư mục đó.
3. Nếu VSCode hỏi *"Do you trust the authors…?"* (bạn có tin thư mục này không), chọn **Yes, I trust** vì đây là thư mục của chính bạn.

### Bước 4. Giao việc đầu tiên

Mở khung Claude, gõ:

> *Tạo một trang web giới thiệu bản thân tên là gioi-thieu.html, màu tím, có tên tôi là [tên bạn] và 3 sở thích: đọc sách, nghe nhạc, đi du lịch.*

Khoảng 20-30 giây sau, Claude Code báo xong. Ở cột bên trái xuất hiện file `gioi-thieu.html`. Bấm chuột phải vào file → **Reveal in Finder / File Explorer** → mở bằng trình duyệt để xem trang web của bạn.

Thấy chưa ưng? Gõ tiếp: *"Đổi nền sang màu trắng, chữ tiêu đề màu tím, thêm ảnh đại diện tròn ở đầu trang."*

### Bước 5. Tạo trí nhớ cho dự án

Gõ `/init`. AI tạo file `CLAUDE.md`. Mở ra đọc, thêm một dòng: *"Luôn trả lời bằng tiếng Việt, giải thích dễ hiểu."*

---

## Phần 4. Lỗi hay gặp

| Gặp chuyện gì | Cách xử lý |
|---|---|
| Không thấy biểu tượng Claude sau khi cài | Tắt VSCode mở lại. Vẫn không thấy: vào Extensions kiểm tra tiện ích đã **Enable** chưa |
| Đăng nhập xong vẫn báo chưa đăng nhập | Kiểm tra gói Claude đã là Pro trở lên; đăng xuất rồi đăng nhập lại |
| AI cứ hỏi "cho phép không?" liên tục | Bình thường với người mới. Quen rồi thì đổi sang chế độ chấp nhận sửa (chức năng 4) |
| AI sửa lung tung | Bấm `Esc` để dừng, `Esc` hai lần để quay lại. Lần sau dùng chế độ kế hoạch trước |
| AI trả lời bằng tiếng Anh | Thêm dòng "Luôn trả lời bằng tiếng Việt" vào `CLAUDE.md` |
| Cuộc trò chuyện dài, AI làm sai nhiều | Gõ `/compact`, hoặc `/clear` để bắt đầu lại cho việc mới |

---

## Phần 5. Bài tập về nhà

1. Cài xong VSCode và tiện ích Claude Code.
2. Tạo thư mục dự án, dùng `/init` để tạo `CLAUDE.md`, thêm ít nhất 2 luật của riêng bạn.
3. Giao 1 việc nhỏ (trang giới thiệu bản thân, hoặc trang thực đơn quán cà phê tưởng tượng), rồi sửa thêm ít nhất 2 lần bằng lời.
4. Thử bấm `Esc` hai lần để quay lại một lần sửa.
5. Chụp màn hình kết quả gửi thầy.

---

## Nhớ nhanh

- Claude Code = thợ giỏi chạy trên máy bạn. Bạn là chủ nhà: **giao việc rõ, nghiệm thu kỹ**.
- Việc lớn: `Shift + Tab` lập kế hoạch trước. Sai: `Esc Esc` quay lại.
- Luật của dự án ghi vào `CLAUDE.md`. Việc lặp lại đóng gói thành lệnh riêng.
- Bài sau: tổ chức thư mục `.claude` cho gọn và chọn công nghệ cho dự án thật.
