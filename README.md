# Nghe Sách Cùng Luna — bản web GitHub Pages (đã sửa, cache v16)

Gói này có đúng 6 file nằm phẳng ở gốc repo, không có thư mục `assets/`:

- `index.html`
- `manifest.json`
- `sw.js`
- `icon-192.png`
- `icon-512.png`
- `README.md`

## Cách ghi đè repo

1. Giải nén `nghe-sach-cung-luna-github.zip`.
2. Vào repo GitHub Pages của app (Nghe-sach-cung-Linh), chọn **Add file → Upload files**.
3. Kéo thả cả 6 file trên vào **gốc repo** (không kéo vào thư mục con), rồi **Commit changes** để ghi đè bản cũ.
4. Nếu repo cũ còn thư mục `assets/` chứa icon cũ thì có thể xoá thư mục đó; bản mới không dùng nữa.
5. Chờ GitHub Pages cập nhật xong rồi mở lại trang; nếu điện thoại còn giữ bản cũ, đóng hẳn tab/app rồi mở lại (cache mới là v16).

## Ba lỗi đã sửa trong bản này

1. **Nạp sách từ điện thoại:** bộ chọn file hiện mọi file (`accept="*/*"`), app tự nhận diện định dạng thật của sách (EPUB/PDF/DOCX/TXT/PRC/MOBI…) theo nội dung file, không phụ thuộc đuôi file/máy báo sai.
2. **Đọc mượt hơn:** cải thiện nhịp đọc để giảm khựng/giật giữa các đoạn.
3. **Phiên âm tên riêng tiếng Anh:** giọng Việt đọc tên riêng theo phiên âm (ví dụ Sherlock Holmes → Sơ-lốc Hôm, Harry Potter → He-ri Pót-tơ); có thể tự thêm tên riêng theo mẫu trong app.

Nút cài app (PWA) vẫn giữ nguyên. Sách và vị trí nghe dở vẫn nằm trong trình duyệt/app như trước, ghi đè file không xoá thư viện.
