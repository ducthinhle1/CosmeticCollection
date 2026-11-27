# CosmeticCollection — Tủ Mỹ Phẩm 💄

PWA ghi lại mỹ phẩm đã mua: ngày mua, giá, ngày mở nắp, hạn dùng sau khi mở (PAO), và báo trước những món sắp hết hạn. Không cần tài khoản, chạy được khi không có mạng, dữ liệu nằm ngay trên máy người dùng.

## Tính năng
- **Tìm sản phẩm như Collectr:** gõ tên hoặc thương hiệu, chọn kết quả là form tự điền tên, thương hiệu, loại, ảnh (và PAO nếu có); món đã từng mua hiện ở mục “Trong tủ của em” để mua lại nhanh
- **Quét mã vạch** bằng camera (BarcodeDetector trên Android Chrome, ZXing cho iPhone), hoặc gõ dãy số mã vạch
- Thêm / sửa / xoá (có hoàn tác) từng món: tên, thương hiệu, loại, giá ($ hoặc ₫), ngày mua, nơi mua, ảnh, có hợp da không, có mua lại không, ghi chú
- Tự tính hạn dùng = min(ngày mở nắp + PAO, HSD in trên hộp), kèm thanh đếm ngược; món còn ≤ 30 ngày được ghim lên đầu
- Tìm kiếm, lọc theo trạng thái / loại, sắp xếp
- Thống kê chi tiêu tháng / năm, số món theo loại
- Sao lưu và khôi phục bằng file `.json` (kèm ảnh)
- Cài lên màn hình chính, chạy offline (service worker)

## Cấu trúc
```
index.html              # Toàn bộ app (HTML + CSS + JS thuần, không cần build)
manifest.webmanifest    # Thông tin để cài app
sw.js                   # Service worker cho chế độ offline
icons/                  # Icon app
vendor/                 # ZXing 0.21.3 (quét mã vạch, chỉ tải khi bấm Quét)
```

## Chạy thử trên máy
```bash
python3 -m http.server 8000
# mở http://localhost:8000
```
(Service worker chỉ chạy qua `http://localhost` hoặc `https://`, không chạy khi mở file trực tiếp.)

## Deploy miễn phí

### Cách A: GitHub Pages
1. Tạo repo mới trên GitHub, ví dụ `CosmeticCollection`, rồi push toàn bộ thư mục này lên:
   ```bash
   git init && git add . && git commit -m "Tủ Mỹ Phẩm PWA"
   git branch -M main
   git remote add origin https://github.com/ducthinhle1/CosmeticCollection.git
   git push -u origin main
   ```
2. Vào repo → **Settings → Pages** → Source: **Deploy from a branch** → Branch: `main` / `(root)` → Save.
3. Đợi 1–2 phút, app có ở `https://ducthinhle1.github.io/CosmeticCollection/`.

### Cách B: Vercel
1. Push code lên GitHub như trên.
2. Vào vercel.com → **Add New → Project** → chọn repo → Framework Preset: **Other** → Deploy.
3. App có ở `https://tu-my-pham.vercel.app` (hoặc tên tương tự).

## Cài lên điện thoại
- **iPhone:** mở link bằng **Safari** → nút Chia sẻ → **Thêm vào MH chính**.
- **Android:** mở bằng Chrome → menu ⋮ → **Cài đặt ứng dụng** / **Thêm vào màn hình chính**.

> Trên iPhone, nên mở app từ icon ngoài màn hình chính. Safari có thể tự xoá dữ liệu của trang web nếu 7 ngày không mở, còn app đã thêm vào màn hình chính thì không bị.

## Cập nhật app
Mỗi lần sửa `index.html`, đổi `CACHE = 'tu-my-pham-v1'` trong `sw.js` thành `v2`, `v3`… rồi push. Điện thoại sẽ nhận bản mới ở lần mở sau. Dữ liệu cũ vẫn giữ nguyên.

## Nguồn dữ liệu sản phẩm
Tìm kiếm dùng API công khai của [Open Beauty Facts](https://world.openbeautyfacts.org) (không cần API key):
- Tìm theo tên: `GET /cgi/search.pl?search_terms=...&search_simple=1&action=process&json=1`
- Tra mã vạch: `GET /api/v2/product/<barcode>.json`

Giới hạn khoảng 10 lượt tìm/phút nên app tự giãn cách các lần tìm ≥ 6,5 giây và cache kết quả. Dữ liệu do cộng đồng đóng góp: nước hoa và skincare khá đầy đủ, đồ trang điểm (son, má…) của các hãng Sephora/Ulta còn thiếu nhiều.

## Lưu ý về dữ liệu
- Dữ liệu lưu trong `localStorage` của trình duyệt (key `mtc_local`), khoảng 5 MB, đủ cho vài trăm món có ảnh.
- Mỗi máy là một bộ sưu tập riêng. Đổi máy thì dùng **Sao lưu → Tải file sao lưu**, rồi **Mở file sao lưu** trên máy mới.

## Hướng phát triển
- Đồng bộ nhiều máy: Supabase (Auth + Postgres + Storage cho ảnh), đăng nhập bằng Google
- Chuyển ảnh sang IndexedDB để không bị giới hạn 5 MB
- Đóng góp sản phẩm tự nhập ngược lại cho Open Beauty Facts
- Nhắc hết hạn bằng push notification
- Viết lại bằng Next.js + TypeScript nếu cần mở rộng
