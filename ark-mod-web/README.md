# ARK Mod Info - Web Viewer

Giao diện web tĩnh để tra cứu thông tin mod ARK: Survival Evolved từ Steam Workshop. Chạy được trực tiếp trên **GitHub Pages**.

## 🚀 Deploy lên GitHub Pages (3 phút)

### 1. Tạo repository mới
```bash
# Clone hoặc tạo repo mới
git clone https://github.com/<username>/ark-mod-web
cd ark-mod-web
```

### 2. Copy files
Copy toàn bộ nội dung thư mục `ark-mod-web` vào repo:
```
ark-mod-web/
├── index.html              # Giao diện chính
├── .github/
│   └── workflows/
│       └── update-mod-data.yml  # Auto-fetch mod data
└── README.md
```

### 3. Cấu hình GitHub Pages
1. Vào **Settings** → **Pages**
2. **Source**: `Deploy from a branch`
3. **Branch**: `main` / `root`
4. Save → URL sẽ là `https://<username>.github.io/ark-mod-web/`

### 4. Thêm Steam API Key (bắt buộc)
Vào **Settings** → **Secrets and variables** → **Actions** → **New repository secret**:
| Name | Value |
|------|-------|
| `STEAM_API_KEY` | `D938DD20132712261908637347EF1EF4` (key của bạn) |

### 5. Chạy workflow lần đầu
1. Vào tab **Actions**
2. Chọn **Update Mod Data** → **Run workflow**
3. Nhập mod IDs (ví dụ: `731604991,895711211,3850418147`)
4. **Run workflow**

Workflow sẽ:
- Gọi Steam API từ server GitHub (không bị CORS)
- Lưu kết quả vào `data/mods.json`
- Commit tự động
- Cập nhật hàng tuần (schedule)

---

## 🎯 Cách dùng

### Trực tiếp trên web
Truy cập `https://<username>.github.io/ark-mod-web/`

1. Nhập Mod ID (cách nhau bằng dấu phẩy, khoảng trắng, hoặc xuống dòng)
2. Chọn **Dùng CORS Proxy** (mặc định bật) - dùng `allorigins.win` để vượt CORS
3. Chọn **Ưu tiên cache local** - lưu vào localStorage 24h
4. Nhấn **Tra cứu**

### Tính năng
- ✅ Xem tên, dung lượng, ngày cập nhật, version, tags
- ✅ Hiển thị ảnh preview từ Workshop
- ✅ Mô tả mod (nếu có)
- ✅ Link trực tiếp đến Steam Workshop
- ✅ Copy Mod ID một click
- ✅ Dark/Light mode tự động
- ✅ Responsive mobile
- ✅ Cache localStorage 24h
- ✅ Fallback: load từ `data/mods.json` nếu API fail

---

## 🔧 Tùy chỉnh

### Thêm mod mặc định
Sửa trong `index.html` (dòng ~400):
```javascript
// Demo mods on load
handleSearch(); // Bỏ comment để auto-load
```

Hoặc thêm vào `modInput.value` mặc định:
```html
<input ... value="731604991,895711211,3850418147">
```

### Thay đổi CORS Proxy
Sửa biến `CORS_PROXY` trong script:
```javascript
const CORS_PROXY = 'https://api.allorigins.win/raw?url=';
// Hoặc proxy khác: https://corsproxy.io/?url=, https://thingproxy.freeboard.io/fetch/
```

### Tự host (không cần GitHub Pages)
Chạy server tĩnh bất kỳ:
```bash
npx serve .
# hoặc
python -m http.server 8000
# hoặc
php -S localhost:8000
```

---

## 📦 Cấu trúc dữ liệu (data/mods.json)

```json
{
  "updated_at": "2026-12-04T15:30:00Z",
  "mods": [
    {
      "mod_id": "731604991",
      "name": "Structures Plus (S+)",
      "description": "Mod description...",
      "size_bytes": 60998180,
      "size_mb": 58.17,
      "last_updated": "2023-04-05T09:02:50",
      "version": "1.0",
      "preview_image": "https://images.steamusercontent.com/...",
      "tags": ["Mod", "Structures", "Rebalancing"],
      "workshop_url": "https://steamcommunity.com/sharedfiles/filedetails/?id=731604991"
    }
  ]
}
```

---

## ⚠️ Lưu ý

| Vấn đề | Giải pháp |
|--------|-----------|
| **CORS Error** | Bật "Dùng CORS Proxy" (mặc định) |
| **Proxy chậm/fail** | Thử tắt proxy (chỉ chạy local), hoặc đổi proxy |
| **Rate limit** | Dùng GitHub Action update (không giới hạn) |
| **Mod không tìm thấy** | Kiểm tra ID, mod có thể private/bị xóa |

---

## 📄 License

MIT - Tự do sử dụng, sửa đổi, phân phối.

Dựa trên logic từ [ARK Server Manager](https://github.com/Bletch1971/ServerManagers).