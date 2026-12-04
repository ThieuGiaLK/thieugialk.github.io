# ARK Mod Info Viewer - MayChuGameTG.Com

Giao diện web tĩnh để tra cứu thông tin mod **ARK: Survival Evolved** từ **local cache** (workshopcache_346110.json - ~60MB, ~30,000 mods). Hiển thị dạng bảng: **STT | MOD ID | Tên Mod | Xem trên Workshop | Copy SteamID**. Chạy được trực tiếp trên **GitHub Pages** - **không cần API key, không gọi API online**.

## 🚀 Deploy lên GitHub Pages (2 phút)

### 1. Tạo repository mới
```bash
git clone https://github.com/<username>/ark-mod-web
cd ark-mod-web
```

### 2. Cấu trúc thư mục
```
ark-mod-web/
├── index.html                      # Giao diện chính (table layout)
├── data/
│   └── workshopcache_346110.json  # Local cache (~60MB, 29,890 mods)
└── README.md
```

### 3. Cấu hình GitHub Pages
1. **Settings** → **Pages**
2. **Source**: `Deploy from a branch`
3. **Branch**: `main` / `root`
4. Save → URL: `https://<username>.github.io/ark-mod-web/`

### 4. Đẩy code lên GitHub
```bash
git add .
git commit -m "Initial commit: ARK Mod Info Viewer - local cache only"
git push origin main
```

---

## 🎯 Cách dùng

Truy cập `https://<username>.github.io/ark-mod-web/`

1. Nhập Mod ID (cách nhau bằng dấu phẩy, khoảng trắng, hoặc xuống dòng)
2. Nhấn **Tra cứu**
3. Xem kết quả ngay lập tức (offline, instant)

### Bảng kết quả hiển thị:
| Cột | Mô tả |
|-----|-------|
| **STT** | Số thứ tự |
| **MOD ID** | Steam Workshop ID |
| **Tên Mod** | Tên mod (tooltip full name) |
| **Xem trên Workshop** | Link mở Steam Workshop |
| **Copy SteamID** | Copy ID vào clipboard |

### Mod không hợp lệ (hiển thị đỏ - **INVALID**):
- Mod không tồn tại (result ≠ 1)
- Không phải mod ARK (wrong app ID)
- Mod private/bị xóa
- Không tìm thấy trong cache
- Hiển thị badge **INVALID** màu đỏ, dòng nền đỏ nhạt

---

## 🔧 Tính năng SEO & Branding

- **Title**: `ARK Mod Info Viewer - MayChuGameTG.Com`
- **Meta description/keywords**: Tối ưu "ARK mod", "Steam Workshop mod", "ARK server admin", "MayChuGameTG"
- **Open Graph**: Hỗ trợ chia sẻ Facebook/Discord
- **Canonical URL**: Tránh duplicate content
- **Footer**: `code by ThieuGia - MayChuGameTG.Com`

---

## 🔧 Tùy chỉnh

### Thêm mod mặc định
Sửa trong `index.html`:
```javascript
// Bỏ comment dòng sau để auto-load
// handleSearch();
```

Hoặc set default value:
```html
<input ... value="731604991,895711211,3850418147">
```

### Thay đổi file cache
Sửa `CACHE_FILE` trong script:
```javascript
const CACHE_FILE = 'data/workshopcache_346110.json';
// Đổi thành file cache khác nếu cần
```

### Tự host (không cần GitHub Pages)
```bash
npx serve .
# hoặc
python -m http.server 8000
# hoặc
php -S localhost:8000
```

> **Lưu ý**: File cache ~60MB, cần server hỗ trợ serving file lớn. GitHub Pages hỗ trợ tốt.

---

## 📦 Cấu trúc dữ liệu (data/workshopcache_346110.json)

```json
{
  "cached": "2026-12-04T15:30:00Z",
  "total": 29890,
  "publishedfiledetails": [
    {
      "result": 1,
      "publishedfileid": "731604991",
      "title": "Structures Plus (S+)",
      "file_size": 60998180,
      "time_updated": 1680685370,
      "preview_url": "https://images.steamusercontent.com/...",
      "tags": [{"tag": "Mod"}, {"tag": "Structures"}],
      "file_description": "...",
      "app_name": "ARK: Survival Evolved"
    }
  ]
}
```

### Các trường được sử dụng:
- `publishedfileid` → **MOD ID**
- `title` → **Tên Mod**
- `result` (=== 1) → **Valid/Invalid**
- Workshop URL được xây dựng: `https://steamcommunity.com/sharedfiles/filedetails/?id={publishedfileid}`

---

## ⚠️ Lưu ý quan trọng

| Vấn đề | Giải pháp |
|--------|-----------|
| **File cache lớn (60MB)** | GitHub Pages giới hạn 100MB/file, OK. Netlify/Vercel cũng OK. |
| **Mod không tìm thấy** | Kiểm tra ID, mod có thể private/bị xóa, hoặc chưa có trong cache |
| **Cache cũ** | Cần cập nhật `workshopcache_346110.json` thủ công khi muốn data mới |
| **CORS / API** | **Đã loại bỏ hoàn toàn** - chạy 100% offline |

### Cập nhật cache mới (tùy chọn)
Nếu muốn cập nhật cache mới từ Steam:
1. Sử dụng script Python/Node.js gọi `IPublishedFileService/GetDetails/v1` với AppID 346110
2. Lưu kết quả vào `data/workshopcache_346110.json`
3. Commit & push lên GitHub

---

## 📄 License

MIT - Tự do sử dụng, sửa đổi, phân phối.

Dựa trên logic từ [ARK Server Manager](https://github.com/Bletch1971/ServerManagers).

**Branding**: MayChuGameTG.Com | Code by ThieuGia