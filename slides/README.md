# Slide bảo vệ

Slide của nhóm G11 cho buổi bảo vệ lần 1 (AIP491), viết bằng LaTeX Beamer, khung 16:9.

## Build

Cần TeX Live 2026 (XeLaTeX, biber, latexmk) và các gói `sourcesans`, `firamath`, `fira` (`tlmgr install sourcesans firamath fira`).

```
cd slides
latexmk
```

| File ra | Dùng để |
|---|---|
| `build/slides/slides.pdf` | Trình chiếu và nộp; `python tools/thesis.py submit EVENT build/slides/slides.pdf` đặt tên `Slide.pdf` |
| `build/slides/slides-notes.pdf` | Tập nói: slide bên trái, gạch đầu dòng tiếng Việt bên phải |

## Cách làm slide

- **Số lượng và thời gian:** khoảng 15 slide chính, nói khoảng 16 phút trong khung 20–25 phút. Chi tiết để ở slide dự phòng sau phần tài liệu tham khảo.
- **Nội dung mỗi slide:** một ý. Tiêu đề ngắn. Chữ ít, vì lời nói mang phần còn lại.
- **Màu:** cam chỉ dành cho phần của nhóm; mọi thứ khác màu xám. Không khung trang trí, không dải màu, không ô "takeaway".
- **Trích dẫn:** chỉ đặt ở slide có con số hoặc ý của người khác. Một dòng nhỏ ở cuối slide, hoặc ngay sau câu. Danh mục đầy đủ ở slide References.
- **Số liệu:** khớp thesis. Mã bằng chứng (E..) nằm trong ghi chú người nói.
- **Ảnh giao diện:** dựng từ khung hình thật do renderer OpenTUI xuất ra, không chụp màn hình.
  - `/context` và form `/nho`: OpenTrading 0.5.3, chạy cục bộ với mạng bị chặn, nên không gọi model hay máy chủ dữ liệu nào.
  - Câu hỏi và lời gọi `stock_screener`: lấy từ bản ghi Demo 3 (0.5.1).
  - Không có đường dẫn máy cá nhân trong ảnh.
- **Sơ đồ và biểu đồ:** vẽ bằng diagrams.net. Nguồn ở `figures/src/slides/*.drawio`, bản xuất PDF ở `figures/slides/`.
  - Font là Source Sans 3. Máy xuất lại phải cài font này, nếu không chữ sẽ đổi sang font khác.
  - Lệnh xuất: `draw.io --export --format pdf --crop -o figures/slides/<tên>.pdf figures/src/slides/<tên>.drawio`.
- **Logo:** `figures/fpt-university-logo.png`, tải từ haitrieu.com ngày 09/12/2026. Logo thuộc Đại học FPT.

## Người nói

| Slide | Nội dung | Người nói |
|---|---|---|
| 1–6 | Mở đầu, lĩnh vực, ví dụ lỗi thật, ba vấn đề, giả thuyết, hệ thống hiện có | Trung |
| 7–9 | Nhóm thêm gì, tính toán và truy vết số, model thấy gì | Tuấn |
| 10 | Memory | Hiếu |
| 11–15 | Dữ liệu, benchmark, kết quả, kết luận | Long |
| 16 | Demo, 10–15 phút, tính riêng | Tuấn |
