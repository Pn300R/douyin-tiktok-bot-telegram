<div align="center">

# 🎬 Douyin & TikTok Video Downloader Bot

### Telegram Bot tải video không watermark từ Douyin 🇨🇳 & TikTok 🌍

[![Go](https://img.shields.io/badge/Go-1.21+-00ADD8?style=for-the-badge&logo=go&logoColor=white)](https://golang.org)
[![Telegram](https://img.shields.io/badge/Telegram-Bot-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)](https://core.telegram.org/bots)
[![Platform](https://img.shields.io/badge/Platform-Windows-0078D6?style=for-the-badge&logo=windows&logoColor=white)](https://www.microsoft.com/windows)
[![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE)

---

**Gửi link** → **Nhận video HD không watermark** → **Nhanh & Tự động**

</div>

---

## ✨ Tính năng nổi bật

| Tính năng | Mô tả |
|:---:|---|
| 📥 **Download không watermark** | Tải video Douyin & TikTok chất lượng cao, xóa watermark tự động |
| 👑 **Hệ thống Admin** | Nhiều admin, phân quyền rõ ràng |
| 👤 **Quản lý Member** | Tự động cấp lượt, theo dõi sử dụng |
| 🎫 **Giới hạn lượt** | Mặc định 10 lượt/ngày, admin thêm lượt linh hoạt |
| 🚫 **Ban System** | Ban user vi phạm 24h |
| ⏳ **Hàng chờ thông minh** | Tối đa 5 download đồng thời, tự xếp hàng |
| 🔄 **Auto Reset** | Tự động reset lượt mỗi ngày lúc 00:00 |
| 💾 **Lưu trữ riêng biệt** | File admin & member tách biệt, dễ quản lý |

---

## 🚀 Cài đặt & Sử dụng

### Bước 1: Tải về

```bash
git clone https://github.com/YOUR_USERNAME/douyin-tiktok-bot.git
cd douyin-tiktok-bot
```

### Bước 2: Lấy Bot Token & Chat ID

| Thông tin | Cách lấy |
|---|---|
| **Bot Token** | Chat với [@BotFather](https://t.me/BotFather) → `/newbot` → copy token |
| **Admin Chat ID** | Chat với [@userinfobot](https://t.me/userinfobot) → copy ID |

### Bước 3: Cấu hình

Mở file `config.json` và điền thông tin:

```json
{
    "bot_token": "1234567890:ABCdefGhIjKlMnOpQrStUvWxYz",
    "admin_id": 123456789
}
```

> ⚠️ **Lưu ý:** `admin_id` phải là **số**, không có dấu ngoặc kép

### Bước 4: Chạy Bot

```bash
douyin_bot.exe
```

Khi thấy dòng `Bot da san sang: @your_bot` là bot đã hoạt động! 🎉

---

## 🤖 Hướng dẫn lệnh chi tiết

### 📌 Lệnh chung (tất cả user)

<details>
<summary><b>/start</b> — Xem menu & hướng dẫn</summary>

Hiển thị menu khác nhau tùy theo quyền:
- **Admin**: Hiện đầy đủ lệnh quản lý + download
- **Member**: Hiện hướng dẫn gửi link + số lượt còn lại

```
User:  /start
Bot:   🎬 Video Downloader Bot
       🎫 Lượt còn lại: 10
       📊 Mặc định: 10 lượt/ngày
```
</details>

<details>
<summary><b>/me</b> — Xem lượt còn lại</summary>

Kiểm tra số lượt tải còn lại trong ngày.

```
User:  /me
Bot:   🎫 Lượt còn lại: 7
       📊 Mặc định: 10 lượt/ngày
       🔄 Reset lúc 00:00 mỗi ngày
```

Admin sẽ thấy:
```
Bot:   👑 Admin — Không giới hạn lượt!
```
</details>

---

### 👑 Lệnh Admin (chỉ admin mới dùng được)

> ⚠️ Member sử dụng lệnh admin sẽ nhận thông báo: `⛔ Lệnh chỉ dành cho admin.`

<details>
<summary><b>/add admin &lt;ID&gt;</b> — Thêm admin mới</summary>

Thêm một user làm admin. Admin có **không giới hạn lượt** và có thể dùng mọi lệnh quản lý.

```
Admin:  /add admin 123456789
Bot:    ✅ Đã thêm admin!
        👑 User ID: 123456789
        🔑 Role: Admin
```

**Lưu ý:**
- User được thăng admin sẽ bị xóa khỏi danh sách member
- Admin được lưu vào file `admins.json`
- Admin chính (trong `config.json`) không thể bị xóa
</details>

<details>
<summary><b>/add &lt;ID&gt; &lt;số_lượt&gt;</b> — Thêm lượt cho user</summary>

Cộng thêm lượt tải cho một user. Nếu user chưa tồn tại, tự động tạo mới.

```
Admin:  /add 987654321 50
Bot:    ✅ Thành công!
        👤 User ID: 987654321
        ➕ Thêm: 50 lượt
        🎫 Tổng hiện tại: 60 lượt
```

**Các cách dùng:**
| Lệnh | Kết quả |
|---|---|
| `/add 123456789 50` | Thêm 50 lượt cho user |
| `/add 123456789 100` | Thêm 100 lượt cho user |
| `/add 123456789` | Thêm user mới (0 lượt extra, có 10 lượt mặc định) |

**Lưu ý:**
- Lượt được cộng thêm vào số lượt hiện tại
- Khi sang ngày mới, lượt sẽ reset về 10 (lượt bonus không giữ lại)
</details>

<details>
<summary><b>/ban &lt;ID&gt;</b> — Ban user 1 ngày</summary>

Cấm user sử dụng bot trong 24 giờ. User bị ban sẽ không thể gửi link hay dùng lệnh.

```
Admin:  /ban 111222333
Bot:    🚫 Đã ban user!
        👤 User ID: 111222333
        ⏰ Hết ban: 2026-05-24 07:55:00
```

**Khi user bị ban cố sử dụng bot:**
```
User:  /start
Bot:   🚫 Bạn đang bị ban!
       ⏰ Hết ban: 2026-05-24 07:55:00
```

**Lưu ý:**
- Không thể ban admin
- Hết 24h tự động mở ban
- Lượt bị reset về 0 khi bị ban
</details>

<details>
<summary><b>/del &lt;ID&gt;</b> — Xóa user</summary>

Xóa hoàn toàn user khỏi hệ thống (admin hoặc member).

```
Admin:  /del 111222333
Bot:    ✅ Đã xóa user 111222333
```

**Lưu ý:**
- User bị xóa sẽ được tạo lại tự động khi gửi link (với 10 lượt mặc định)
- Không thể xóa admin chính (trong `config.json`)
</details>

<details>
<summary><b>/users</b> — Xem danh sách user</summary>

Hiển thị tất cả admin và member, bao gồm số lượt và trạng thái ban.

```
Admin:  /users
Bot:    🎬 User use Video download ————————

        👑 admin user:
        5826322023
        123456789

        👤 member user:
        987654321 | 🎫 10 lượt
        111222333 | 🎫 5 lượt 🚫 BANNED

        📊 4 user | Mặc định: 10 lượt/ngày
```
</details>

---

### 💡 Tải video

Chỉ cần **copy link** từ Douyin hoặc TikTok rồi **gửi vào bot**:

```
https://v.douyin.com/iYxxxxxx/
https://vm.tiktok.com/ZMxxxxxxx/
https://www.tiktok.com/@user/video/1234567890
```

**Flow tải video:**
```
1️⃣  User gửi link
2️⃣  Bot phân tích link (Douyin / TikTok)
3️⃣  Bot lấy video không watermark
4️⃣  Bot tải video về server
5️⃣  Bot gửi video cho user
6️⃣  Trừ 1 lượt (member) / Không trừ (admin)
7️⃣  Xóa file tạm trên server
```

---

## 📊 Hệ thống lượt & Hàng chờ

```
┌─────────────────────────────────────────┐
│  👤 Mỗi user  →  10 lượt / ngày        │
│  👑 Admin     →  Không giới hạn         │
│  🔄 Reset     →  00:00 mỗi ngày        │
│  ➕ Bonus     →  Admin /add thêm lượt   │
│  ⏳ Đồng thời →  Tối đa 5 user         │
│  📥 Hàng chờ  →  Tự động xử lý         │
└─────────────────────────────────────────┘
```

---

## 📁 Cấu trúc file

```
📂 douyin-tiktok-bot/
├── 🤖 douyin_bot.exe      # File chạy bot
├── ⚙️ config.json          # Cấu hình (token + admin ID)
├── 👑 admins.json          # Danh sách admin (tự tạo khi chạy)
├── 👤 members.json         # Danh sách member (tự tạo khi chạy)
└── 📁 temp_videos/         # Video tạm (tự tạo, tự xóa)
```

---

## 🔗 Nền tảng hỗ trợ

<table>
<tr>
<td align="center" width="50%">

### 🇨🇳 Douyin (抖音)

- `https://v.douyin.com/...`
- `https://www.douyin.com/video/...`

</td>
<td align="center" width="50%">

### 🌍 TikTok

- `https://vm.tiktok.com/...`
- `https://vt.tiktok.com/...`
- `https://www.tiktok.com/@user/video/...`

</td>
</tr>
</table>

---

## ❓ FAQ

<details>
<summary><b>Bot không chạy?</b></summary>

- Kiểm tra `config.json` đã điền đúng token và admin ID chưa
- `admin_id` phải là số, không có dấu ngoặc kép
- Token phải đúng format: `1234567890:ABCxxx...`
</details>

<details>
<summary><b>Không tải được video?</b></summary>

- Video có thể bị riêng tư hoặc đã bị xóa
- Kiểm tra link có đúng format không
- Video > 50MB sẽ không gửi được qua Telegram
</details>

<details>
<summary><b>Làm sao biết Chat ID?</b></summary>

Chat với [@userinfobot](https://t.me/userinfobot) trên Telegram, bot sẽ gửi lại ID của bạn.
</details>

---

## 📞 Liên hệ & Hỗ trợ

<div align="center">

[![Telegram](https://img.shields.io/badge/Telegram-@Pn300R-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/Pn300R)

**Mọi thắc mắc xin liên hệ qua Telegram**

</div>

---

## 📄 License

```
MIT License - Tự do sử dụng, chỉnh sửa và phân phối
```

<div align="center">

**⭐ Nếu thấy hữu ích, hãy cho repo một Star nhé! ⭐**

</div>
