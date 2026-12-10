# Mi — kiến trúc đang chạy thật

## Cập nhật 2026-12-10 (đọc trước)

Kiểm kê: [G:\Projects\reports\audit-20261210](../../reports/audit-20261210/README.md).

- **Mi Javis 2 (đang chạy):** OpenClaw trên C: — gateway `127.0.0.1:18789`, Telegram, model local Ollama `11435`. Cấu hình `C:\Users\liemdo\.openclaw\openclaw.json`. MCP `mi-javis` = `C:\Users\liemdo\AppData\Local\OpenClaw\mi-javis-migration\bridge.py`, đọc kết nối (Gmail, Drive, Asana, GitHub) từ runtime Mi 1 bên dưới.
- **Mã nguồn Mi Javis 2:** repo `mi-core-openclaw`. Bản làm việc ở `C:\Users\liemdo\.codex\worktrees\mi-javis-2\mi-core-openclaw` (nhánh `codex/mi-javis-2`). Bản tham chiếu trên G: là `G:\Projects\Mi-Javis-2`. Candidate chạy ở `28789`.
- **Runtime Mi 1:** `C:\Users\liemdo\AppData\Local\Mi\MI015-NTFS-Standby\Jarvis\.mi-local` — KHÔNG phải `G:\Projects\Jarvis\.mi-local` (ở G: chỉ còn `models/`). G: là exFAT nên runtime phải ở C:. Ngày 10/12 các cổng 4001–8782 đều tắt, task `Mi Autostart` Disabled — **owner xác nhận tắt có chủ ý** (Mi Javis 2 trên OpenClaw thay thế).
- **API gateway cho IDE:** `C:\Users\liemdo\antigravity-gateway-x\agent-coding-api-keys`, cổng `3456`, tự bật qua Startup `antigravity-gateway.vbs`.

Phần dưới là trạng thái 2026-11-13, đường dẫn `.mi-local` trong đó đã lỗi thời.

---

Hệ đang chạy (11/2026) nằm ở `G:\Projects\Jarvis\.mi-local`. Các thư mục `server/`, `mi-core/`, `services/` ở gốc là mã nguồn cũ/phụ; **không có tiến trình nào chạy từ đó** (đã kiểm tra danh sách tiến trình). `CLAUDE.md` ở gốc mô tả kiến trúc mi-core cũ (WhatsApp, PM2), không phải hệ này.

## Tiến trình và cổng (chỉ 127.0.0.1)
| Cổng | Thành phần | Script |
|---|---|---|
| 4001 | Web UI + API tác vụ (cần session + CSRF) | `scripts/unified_app.py` |
| 4002 | Mi server (node, kèm Python AI service + Ollama) | `unified/apps/mi/server/dist/index.js` (qua `mi_guard.cjs`) |
| 8765 | Gateway công cụ (`/tool`, `/v1/chat/completions`) | `scripts/agent.py serve` |
| 8771 | Desktop worker | `scripts/mi_desktop_worker.py` |
| 8782 | Xem trước website | `scripts/website_preview_server.py` |
| 11435 | Ollama (qwen3:8b, qwen3:4b, qwen3-vl:2b-instruct) | `runtime/` |
| 8188 | ComfyUI/FLUX tạo ảnh (bật theo yêu cầu, chạy CPU, ~30 phút/ảnh) | `content_image_provider.py` |

Telegram bot (`Micore_bot`) chạy bên trong UI app; chỉ một owner, duyệt hành động chỉ qua UI cục bộ.

## Khởi động / dừng
- Tự động khi đăng nhập: Scheduled Task **Mi Autostart** (Start-Mi-Background.vbs + scheduler).
- Tay: `Start-Mi.cmd`, `Stop-Mi.cmd`.
- Gỡ các task Mi thêm: `powershell -File .mi-local\scripts\Register-MiDaily.ps1 -Remove`.

## Việc chạy hằng ngày
- **Mi Daily Digest** (Scheduled Task, 08:00, chạy bù nếu máy tắt): `scripts/daily_digest.py --send`.
  - Đọc: task trong Mi (SQLite chỉ đọc), Asana, Gmail (qua gateway + grant đọc `operator-read-grant.json`).
  - Gửi: Telegram của owner. Nguồn lỗi được ghi rõ "LỖI", không bỏ qua.
  - Bản lưu: `.mi-local/workspace/daily/YYYY-MM-DD.md`.
- Scheduler của Mi (`scheduler.py`): chỉ chạy job đọc **file nguồn trong workspace**; hiện 0 job.

## Dữ liệu và an toàn
- Task: `unified/data/tasks.sqlite` (trạng thái `needs_review` là cuối, không có cách đóng).
- Kết nối Google: `config/google-accounts/personal/{gmail(send),gmailread}` — mã hóa DPAPI. Nối lại: `Connect-Gmail.cmd` KHÔNG đủ cho đọc inbox; dùng `scripts/begin_gmail_inbox_setup.py` (gmailread).
- Gửi mail: `gmail_prepare` rồi `gmail_send`, mỗi bước cần owner duyệt trong UI (hết hạn sau 300 giây).
- Sao lưu code chưa commit: nhánh `backup/uncommitted-20261113`.

## Việc còn mở
- Job dọn dẹp định kỳ (cache, job coding cũ); cách "đã xem" cho task needs_review.
- 4 job `runtime/coding-jobs` được giữ vì thuộc task đang chờ owner xem đề xuất.
