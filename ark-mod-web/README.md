# ARK Mod Info Viewer - MayChuGameTG.Com

Giao diện web tĩnh để tra cứu thông tin mod **ARK: Survival Evolved** từ Steam Workshop. Hiển thị dạng bảng: **STT | MOD ID | Tên Mod | Mod Size | Last Update | Xem trên Workshop | Copy SteamID**. Chạy được trực tiếp trên **GitHub Pages**.

## 🚀 Deploy lên GitHub Pages (3 phút)

### 1. Tạo repository mới
```bash
git clone https://github.com/<username>/ark-mod-web
cd ark-mod-web
```

### 2. Copy files
```
ark-mod-web/
├── index.html              # Giao diện chính (table layout)
├── data/
│   └── mods.json           # Data fallback từ GitHub Action
├── .github/workflows/
│   └── update-mod-data.yml # Auto-fetch mod data hàng tuần
└── README.md
```

### 3. Cấu hình GitHub Pages
1. **Settings** → **Pages**
2. **Source**: `Deploy from a branch`
3. **Branch**: `main` / `root`
4. Save → URL: `https://<username>.github.io/ark-mod-web/`

### 4. Thêm Steam API Key (bắt buộc)
**Settings** → **Secrets and variables** → **Actions** → **New repository secret**:
| Name | Value |
|------|-------|
| `STEAM_API_KEY` | `D938DD20132712261908637347EF1EF4` |

### 5. Chạy workflow lần đầu
1. Tab **Actions** → **Update Mod Data** → **Run workflow**
2. Nhập mod IDs: `731604991,895711211,3850418147,3850392920,3850373004`
3. **Run workflow**

Workflow sẽ:
- Gọi Steam API từ server GitHub (không bị CORS)
- Lưu kết quả vào `data/mods.json`
- Commit tự động
- Cập nhật hàng tuần (Chủ nhật 3h UTC)

---

## 🎯 Cách dùng

Truy cập `https://<username>.github.io/ark-mod-web/`

1. Nhập Mod ID (cách nhau bằng dấu phẩy, khoảng trắng, hoặc xuống dòng)
2. **Dùng CORS Proxy** (mặc định bật) - dùng `allorigins.win`
3. **Ưu tiên cache local** - localStorage 24h
4. Nhấn **Tra cứu**

### Bảng kết quả hiển thị:
| Cột | Mô tả |
|-----|-------|
| **STT** | Số thứ tự |
| **MOD ID** | Steam Workshop ID |
| **Tên Mod** | Tên mod (tooltip full name) |
| **Mod Size** | Dung lượng (MB/GB) - highlight xanh |
| **Last Update** | Ngày cập nhật (dd/mm/yyyy) |
| **Xem trên Workshop** | Link mở Steam Workshop |
| **Copy SteamID** | Copy ID vào clipboard |

### Mod không hợp lệ (hiển thị đỏ):
- Mod không tồn tại (result ≠ 1)
- Không phải mod ARK (wrong app ID)
- Mod private/bị xóa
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

### Thay đổi CORS Proxy
```javascript
const CORS_PROXY = 'https://api.allorigins.win/raw?url=';
// Proxy khác: https://corsproxy.io/?url=, https://thingproxy.freeboard.io/fetch/
```

### Tự host (không cần GitHub Pages)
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
      "workshop_url": "https://steamcommunity.com/sharedfiles/filedetails/?id=731604991",
      "is_valid": true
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

**Branding**: MayChuGameTG.Com | Code by ThieuGia