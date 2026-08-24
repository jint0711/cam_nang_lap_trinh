# Tủ Tra Cứu Ngôn Ngữ Lập Trình

Một trang web tĩnh, 1 file duy nhất (`index.html`), giúp sinh viên tra cứu nhanh kiến thức cơ bản về các ngôn ngữ lập trình phổ biến: cú pháp mẫu, ưu/nhược điểm, và link tài liệu chính thức. Không cần backend, không cần build — mở thẳng bằng trình duyệt hoặc host miễn phí bằng GitHub Pages.

## Cách đưa lên GitHub Pages (lấy link dạng `tenban.github.io/...`)

1. **Tạo repo mới trên GitHub**
   - Vào github.com → nút **New** → đặt tên repo (ví dụ `lang-catalog`) → **Create repository**.

2. **Đưa file `index.html` (và `README.md`) lên repo**
   - Cách nhanh nhất (không cần cài Git): trong repo vừa tạo, bấm **Add file → Upload files**, kéo thả file `index.html` vào, rồi **Commit changes**.
   - Hoặc bằng Git trên máy:
     ```
     git init
     git add index.html README.md
     git commit -m "Thêm tủ tra cứu ngôn ngữ lập trình"
     git branch -M main
     git remote add origin https://github.com/<ten-ban>/lang-catalog.git
     git push -u origin main
     ```

3. **Bật GitHub Pages**
   - Vào repo → tab **Settings** → mục **Pages** (bên menu trái).
   - Ở **Source**, chọn nhánh **main** và thư mục **/(root)** → **Save**.

4. **Lấy link**
   - Sau khoảng 1 phút, GitHub sẽ hiện link dạng:
     `https://<ten-ban>.github.io/lang-catalog/`
   - Đó là link chia sẻ cho sinh viên dùng, không cần server riêng.

## Thêm ngôn ngữ mới

Mở `index.html`, tìm mảng `const LANGUAGES = [ ... ]` trong thẻ `<script>`. Copy một object ngôn ngữ có sẵn, dán vào cuối mảng, rồi sửa lại các trường: `name`, `year`, `author`, `category`, `tags`, `callNo`, `tagline`, `pros`, `cons`, `code`, `docs`. Lưu file và tải lại trang — không cần sửa gì khác.

`category` phải là một trong các giá trị đang có ở mảng `CATEGORIES` (`scripting`, `web`, `oop`, `systems`, `mobile`, `data`) để bộ lọc nhãn hoạt động đúng — hoặc bạn có thể thêm nhãn mới vào `CATEGORIES`.
