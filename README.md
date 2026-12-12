# Quan trắc (Node.js) — triển khai trên BotKeep Cloud

Phiên bản Node.js hoàn chỉnh của ứng dụng thu thập số liệu quan trắc thủy văn Vrain và Buôn Kuốp, lưu SQLite, giao diện web Express và xuất Excel streaming — giữ nguyên giao diện và đầy đủ tính năng từ bản Python, tối ưu để chạy 24/7 trên **[BotKeep Cloud](https://botkeep.cloud/app)**.

## 1. Kiến trúc hệ thống

- `index.js` — Điểm khởi động chính: khởi tạo CSDL SQLite, mở web server Express (`0.0.0.0`), kích hoạt bộ lập lịch cron tích hợp (`Asia/Ho_Chi_Minh`) và tắt an toàn khi nhận `SIGINT`/`SIGTERM`.
- `src/web.js` — Web API + phục vụ tài nguyên tĩnh (`public/`): `/health`, `/api/summary`, `/api/matrix`, `/api/rows`, `/api/series`, `/api/stations`, `/api/filters`, `/api/runs`, `/export.xlsx`, `/`.
- `src/collectors/vrain.js` & `src/collectors/buonkuop.js` — Thu thập dữ liệu Vrain (JSON) và Buôn Kuốp (HTML), giữ mốc đầu giờ nguyên vẹn, phân biệt thiếu số liệu / `0` mm / đặt lại bộ đếm.
- `src/db.js` — Hỗ trợ `node:sqlite` tích hợp sẵn trên Node 22.5+/24 và tự động dùng `better-sqlite3` nếu chạy trên Node 20; giữ nguyên schema tương thích chéo với bản Python.
- `src/queries.js` — Truy vấn phân trang SQL theo nhóm trạm–chỉ tiêu, giữ quy tắc hiển thị mẫu KTTV đúng `:00` trên web.
- `src/excel.js` & `src/export-daily.js` — Xuất Excel streaming qua `exceljs`, giữ nguyên mẫu gốc 15 phút, tự tách sheet `_2`, `_3` khi vượt 16.384 cột, ngăn công thức giả và xóa file tạm sau khi tải.
- `src/scheduler.js` — Lịch tự động thu thập mỗi giờ (phút `05`) và xuất Excel hàng ngày (`00:15` giờ Việt Nam), tránh chạy chồng lấn.
- `public/` — Giao diện web tĩnh (`index.html`, `app.css`, `app.js`, font & icon cục bộ).

## 2. Triển khai lên BotKeep Cloud (`https://botkeep.cloud/app`)

1. **Tạo ứng dụng mới** trong bảng điều khiển BotKeep Cloud và chọn runtime **Node.js** (khuyến nghị **Node.js 22** hoặc **24 LTS**; hỗ trợ từ **Node.js 20+**).
2. **Đưa mã nguồn lên server** (kết nối repository Git hoặc tải mã nguồn lên, không cần tải `node_modules/` hay `data/`).
3. **Cấu hình chạy:**
   - **Startup / Main file:** `index.js`
   - **Start command:**
     ```bash
     npm install && npm start
     ```
     *(Nếu panel của bạn tự chạy `npm install` ở bước build, chỉ cần Start command là `npm start` hoặc `node index.js`.)*
4. **Cổng kết nối (Port):** ứng dụng tự đọc `process.env.SERVER_PORT || process.env.PORT || process.env.QUANTRAC_PORT || 8088` và lắng nghe trên `0.0.0.0`, tương thích sẵn với cơ chế cấp cổng động của BotKeep Cloud.
5. **Biến môi trường (Environment Variables — tùy chọn):**

| Biến | Mặc định | Ý nghĩa |
| --- | --- | --- |
| `SERVER_PORT` / `PORT` | `8088` | Cổng HTTP (do BotKeep Cloud tự cấp) |
| `QUANTRAC_USER` | *(trống)* | Tên đăng nhập HTTP Basic Auth (khuyến nghị đặt cùng `QUANTRAC_PASS` khi mở công khai) |
| `QUANTRAC_PASS` | *(trống)* | Mật khẩu HTTP Basic Auth |
| `VRAIN_PROVINCE_FILTER` | *(trống)* | Lọc tỉnh Vrain, phân cách bằng dấu phẩy (ví dụ `Đắk Lắk,Đắk Nông`) |
| `QUANTRAC_DATA` | `./data` | Thư mục lưu `quantrac.db`, `excel/` và `exports/` |
| `QUANTRAC_SCHEDULER` | `true` | Bật/tắt cron thu thập & xuất Excel tích hợp (`true`/`false`) |
| `QUANTRAC_COLLECT_ON_START` | `if-empty` | Tự thu thập ngay khi khởi động: `if-empty` (khi DB trống), `true`, hoặc `false` |
| `QUANTRAC_COLLECT_CRON` | `5 * * * *` | Lịch cron thu thập theo giờ Việt Nam (`Asia/Ho_Chi_Minh`) |
| `QUANTRAC_DAILY_EXPORT` | `true` | Bật/tắt tự xuất Excel ngày hôm qua vào `data/excel/` |
| `QUANTRAC_EXPORT_CRON` | `15 0 * * *` | Lịch cron xuất Excel hàng ngày (`00:15` giờ Việt Nam) |
| `QUANTRAC_RETENTION_DAYS` | `0` | Số ngày giữ dữ liệu (`0` = giữ mãi) |

### Lưu ý vận hành trên BotKeep Cloud

- Khi chạy lần đầu với CSDL trống (`QUANTRAC_COLLECT_ON_START=if-empty`), ứng dụng tự chạy một lượt thu thập nền sau khi mở cổng web nên trang vẫn phản hồi `/health` ngay lập tức. Với Vrain, cần thêm lượt thu thập ở giờ tiếp theo để tính được `rain_mm`.
- Dữ liệu SQLite (`data/quantrac.db`) và file Excel lưu ngày (`data/excel/`) được lưu trực tiếp trên ổ đĩa container. Hãy sao lưu định kỳ `data/quantrac.db` nếu chuyển hoặc tạo lại slot container.
- Nếu mở web công khai, hãy đặt cả `QUANTRAC_USER` và `QUANTRAC_PASS` trong phần Environment Variables của BotKeep Cloud.

## 3. Chạy cục bộ và CLI

```bash
cd quantrac-node
npm install
npm start
```

Mở trình duyệt tại `http://127.0.0.1:8088/`.

Thu thập và xuất Excel thủ công qua CLI:

```bash
npm run collect
node src/collect.js --source vrain --prune
npm run export:daily
node src/export-daily.js 2026-12-06
```

## 4. Kiểm thử

```bash
npm test
for f in index.js src/*.js src/collectors/*.js public/app.js tests/*.js; do node --check "$f" || exit 1; done
```

Kiểm thử trình duyệt thật trên Chromium (tùy chọn, dùng Playwright):

```bash
TMPDIR=/tmp uv run --no-project --with-requirements ../quantrac/requirements-dev.txt --with playwright python -B tests/browser_smoke.py
```
