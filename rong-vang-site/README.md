# Rồng Vàng Thăng Long – website tĩnh

HTML + CSS + JavaScript thuần, không cần cài đặt gì.

## Cấu trúc
```
rong-vang-site/
├── index.html      # toàn bộ nội dung trang
├── css/style.css   # giao diện + 3 chủ đề màu (light, lacquer, celadon)
├── js/main.js      # hiệu ứng: thanh tiến trình, nghiêng thẻ 3D, đổi chủ đề, menu mobile...
└── images/         # 19 ảnh .webp (tile-* là ô đầu trang, binh-ngo-* và sp-* là sản phẩm)
```

## Chạy thử
- Mở `index.html` bằng trình duyệt, hoặc
- Dùng extension **Live Server** trong VS Code: chuột phải `index.html` → *Open with Live Server*.

## Đưa lên GitHub Pages
1. Tạo repository, tải toàn bộ file lên.
2. *Settings → Pages* → Branch `main`, thư mục `/ (root)` → Save.

## Lưu ý
- Phông chữ lấy từ Google Fonts nên cần có mạng.
- Form liên hệ là bản xem thử (chỉ hiện lời cảm ơn). Muốn nhận tin nhắn thật, nối với Formspree hoặc backend riêng.
- Muốn đổi sản phẩm: sửa trong `index.html` (tên, giá, link) và thay ảnh trong `images/` (giữ nguyên tên file).
