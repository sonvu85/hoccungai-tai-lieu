# Tài liệu chủ đề - HọcCùngAI

Bộ đồ nghề đi kèm khoá **Vibe Coding kèm 1:1** của HọcCùngAI. Tải về, chép vào dự án của bạn,
rồi làm theo trang **Quy trình** trong app học.

| Thư mục | Dùng để làm gì |
|---|---|
| [`.claude/`](.claude) | Bộ quy tắc cho Claude Code: nói tiếng Việt dễ hiểu, không tự xoá đồ, không lộ mật khẩu, ghi tài liệu đúng chỗ |
| [`du-an-mau/`](du-an-mau) | Hồ sơ dự án mẫu: 5 tờ giấy cần có trước và trong khi làm app (ý tưởng, mô tả, kế hoạch, kiểm thử, nhật ký) |
| [`bai-giang/`](bai-giang) | Bài giảng dạng chữ, đọc lại sau buổi học (đang có bài 1) |

## Cách dùng trong 3 bước

1. Bấm nút xanh **Code → Download ZIP** ở trên, giải nén ra.
2. Chép cả thư mục `.claude` và file `du-an-mau/CLAUDE.md` vào thư mục dự án của bạn
   (file `CLAUDE.md` để ở ngoài cùng). Chép thư mục `du-an-mau/docs` thành `docs` trong dự án.
3. Mở dự án bằng VS Code, bật Claude Code và gõ:

   ```
   Đọc CLAUDE.md và docs/intent.md rồi hỏi tôi những chỗ còn thiếu trước khi viết code.
   ```

## Thư mục `.claude` có gì

- `rules/giao-tiep.md` - Claude trả lời tiếng Việt đời thường, hỏi dạng trắc nghiệm khi cần bạn quyết.
- `rules/an-toan.md` - không xoá/ghi đè khi chưa hỏi, không đưa mật khẩu vào code, sao lưu trước khi đụng dữ liệu thật.
- `rules/tai-lieu.md` - tài liệu nằm gọn trong `docs/`, cập nhật kế hoạch khi làm xong việc.
- `rules/kiem-thu.md` - chưa chạy thử thì chưa được nói "xong".
- `commands/bat-dau.md` - gõ `/bat-dau` để Claude dẫn bạn đi từ ý tưởng tới kế hoạch.
- `commands/bao-loi.md` - gõ `/bao-loi` khi gặp lỗi, Claude đi đủ 7 bước tìm gốc rễ rồi mới sửa.

## Thuê máy chủ

Khi tới bước đưa app lên mạng, lớp dùng máy chủ ảo (VPS) của iNET: <https://inet.vn>.
Chọn gói nhỏ nhất là đủ cho app học tập.

---
Tài liệu do HọcCùngAI soạn, được dùng thoải mái cho việc học.
