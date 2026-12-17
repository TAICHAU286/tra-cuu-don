# Tra cứu đơn và báo cáo sản xuất

Trang web tĩnh (GitHub Pages) đọc số liệu từ Supabase sau khi đăng nhập bằng email.

- `index.html`: toàn bộ giao diện.
- `config.js`: địa chỉ Supabase và khoá Publishable (khoá này công khai được, quyền xem do Supabase kiểm soát).
- `vendor/supabase-js-2.120.1.js`: thư viện Supabase, để sẵn trong kho thay vì tải từ CDN.

Repo này không chứa số liệu. Số liệu nằm trong Supabase, do Apps Script trong Google Sheet gửi sang.
Không bao giờ đưa khoá Secret (sb_secret_…) hay service_role vào repo này.

Bảo mật: `index.html` có Content-Security-Policy chỉ cho chạy đúng đoạn script của trang và chỉ gọi tới
địa chỉ Supabase trong `config.js`. Khi sửa đoạn script trong `index.html` hoặc đổi dự án Supabase,
phải tính lại mã sha256 trong thẻ Content-Security-Policy, nếu không trang sẽ không chạy.
