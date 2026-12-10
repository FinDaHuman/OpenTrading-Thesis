# 09. Đối chiếu yêu cầu

T = trường (AIP491), G = giáo viên (CS-Thesis Template, Harvard guide, file theo dõi đồ án).

| # | Yêu cầu | Nguồn | Đáp ứng ở | Kiểm tra |
|---|---|---|---|---|
| 1 | Bìa: FPT University, tên, nhóm, thành viên, GVHD, mã đề tài, Hanoi và ngày (bìa trường rút gọn; nhóm chốt 09/12/2026 gộp hai bìa thành một) | T | `\ThesisCover` | duyệt PR; bìa gốc: replica 14/14 |
| 2 | Trang tiêu đề: loại báo cáo, câu nộp luận văn, bằng, cơ sở, ngày (đưa vào bìa; trang riêng đã bỏ ngày 09/12/2026) | G | `\ThesisCover` | duyệt PR; trang gốc: replica 77/77 |
| 3 | Project Specification: bỏ theo quyết định của nhóm (10/12/2026), vì trùng nội dung với Abstract và Phần I | G | (không còn) | duyệt PR |
| 4 | Abstract | G | `frontmatter/abstract.tex` | duyệt PR |
| 5 | Table of Contents | T, G | `\TableOfContents` | replica |
| 6 | Acknowledgement; Definition and Acronyms; List of tables; List of figures | T | `frontmatter/` | duyệt PR |
| 7 | Phần I đến VII đúng tên, đúng thứ tự mục (Phần I, III, VI, VII theo review GVHD 10/12/2026) | T, GVHD | `chapters/` | `structure.json` |
| 8 | Introduction, Problem Description | G | I, I.4 | |
| 9 | Review of Literature for Solution | G | III | |
| 10 | Solutions: Algorithm, Validation | G | IV.3, IV.4, V | |
| 11 | Conclusion | T, G | VII | |
| 12 | References kiểu Harvard, xếp theo bảng chữ cái, đủ, chỉ nguồn có cite | T, G | VIII | 46/46, `check.py` |
| 13 | Appendices: Program Code; Other | T, G | IX.1, IX.2 | `structure.json` |
| 14 | Style Normal, Title, Subtitle, Author, H1 đến H3, Figure, Code, Bulleted, Numbered | G | `fptthesis.cls` | replica |
| 15 | Header, footer "N of M", ngày | G | `fptthesis.cls` | `verify_format.py thesis` |
| 16 | Methodology được tùy biến (mục 3, 4 đổi tên vì không huấn luyện mô hình) | T | IV | duyệt PR |
| 17 | 25 đến 35 trang (phạm vi chưa xác nhận) | G | [02-writing.md](02-writing.md) | `verify_format.py thesis`, chỉ cảnh báo |
| 18 | Viết docx hoặc LaTeX, nộp PDF | G | repo này | |
| 19 | Định dạng như bài báo khoa học, thống nhất citation, reference, bảng, hình | G | 03, 04 | `check.py` |
| 20 | Viết việc nhóm làm, việc người khác thì cite | G | [02-writing.md](02-writing.md) | duyệt PR |
| 21 | Time plan: việc đã hoàn thành/dự kiến, tên `2026FALL_Group`, tối đa 2 trang A4 | G | `admin/time-plan` | `thesis.py admin` |
| 22 | Biên bản làm việc GVHD và nhóm, Excel, mỗi tuần một sheet | T | `admin/minutes` | duyệt PR |
