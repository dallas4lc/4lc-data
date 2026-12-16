# Dữ liệu 4LC

Dữ liệu dùng chung cho app **Four-leaf Clover IT Support** (thuộc GitHub Project *Tool IT Support 4LC*).
Mỗi lần mở, app tải các file này về, nên sửa ở đây là mọi máy đang dùng app đều nhận.

| File | Nội dung |
|---|---|
| `data/catalog.json` | Danh sách phần mềm của mục **Download** |
| `data/groups.json` | Thứ tự các nhóm phần mềm của **Download** (sửa bằng nút **Quản lý nhóm** trong app) |
| `data/kb.json` | Kho kinh nghiệm sửa lỗi của mục **4LC** (danh mục hãng › phần mềm › lỗi) |

Cách sửa dễ nhất: bật **Chế độ Admin** trong app rồi thêm/sửa trực tiếp, bấm Lưu là app tự cập nhật file ở đây.
Sửa tay trên GitHub cũng được, nhưng phải giữ đúng định dạng JSON.

## catalog.json (mỗi phần mềm)

```jsonc
{
  "id": "chrome",                  // mã ngắn, không trùng
  "name": "Google Chrome",
  "category": "Trình duyệt",       // nhóm (chip lọc)
  "description": "Trình duyệt web của Google",
  "short": "Ch",                   // chữ trên ô icon
  "color": "#1A73E8",              // màu ô icon
  "downloadUrl": "https://...",    // link tải, nên là link bản mới nhất
  "homepage": "https://...",       // trang chủ / trang tải
  "wingetId": "Google.Chrome",     // có thì hiện nút Cài tự động (mã Microsoft Store như 9NKSQGP7F2NH cũng được)
  "silentUrl": "https://...",      // bộ cài im lặng dự phòng (.exe/.msi), hoặc "github:chủ/repo/mẫu-*.msi"
  "silentArgs": "/S",              // tham số cài im lặng cho file .exe
  "popular": true                  // hiện ở Phần mềm hay dùng
}
```

## groups.json

Danh sách tên nhóm theo thứ tự hiện trong app. Nhóm có phần mềm mà chưa có trong file này sẽ xếp cuối.

```json
["Trình duyệt", "Văn phòng", "Tiếng Việt", "Liên lạc", "Hỗ trợ", "Tiện ích"]
```

## kb.json

```jsonc
{
  "vendors": [ { "name": "Microsoft Office", "short": "MS", "color": "#E8590C", "software": ["Word", "Excel"] } ],
  "entries": [
    {
      "id": "excel-protected-view",
      "vendor": "Microsoft Office",
      "software": "Excel",
      "title": "Tên lỗi",
      "symptoms": ["..."], "causes": ["..."], "steps": ["Bước 1", "Bước 2"],
      "experience": "Kinh nghiệm riêng",
      "tags": ["tu khoa"],
      "fixScript": "PowerShell sửa tự động (tuỳ chọn)",
      "requiresReboot": false
    }
  ]
}
```
