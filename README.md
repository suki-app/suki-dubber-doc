<p align="center">
  <img src="docs/images/suki-dubber-logo.png" alt="Suki-Dubber" width="120">
</p>

<h1 align="center">Suki-Dubber</h1>

<p align="center">
  <strong>Giải pháp tự động hoá quét kênh, tải video &amp; dịch lồng tiếng AI đa nền tảng (Douyin, TikTok, YouTube, Facebook Reels, Bilibili, Weibo, Hongguo).</strong>
</p>

<table align="center">
  <tr>
    <td align="center" width="260">
      <img src="https://img.shields.io/badge/Windows-10%20%2F%2011-0078D4?style=flat-square&logo=windows11&logoColor=white" alt="Windows 10/11"><br>
      <strong>Suki-Dubber cho Windows</strong><br>
      <sub>64-bit · Bộ cài đặt EXE</sub><br><br>
      <a href="https://github.com/suki-app/suki-dubber-doc/releases/download/v1.0.0/Suki-Dubber-Setup-v1.0.0.exe"><img src="https://img.shields.io/badge/TẢI_BẢN_CÀI-0078D4?style=for-the-badge&logo=windows11&logoColor=white" alt="Tải bản cài Suki-Dubber cho Windows"></a>
    </td>
    <td align="center" width="260">
      <img src="https://img.shields.io/badge/macOS-Apple%20Silicon-10B981?style=flat-square&logo=apple&logoColor=white" alt="macOS Apple Silicon"><br>
      <strong>Suki-Dubber cho Mac</strong><br>
      <sub>M1 · M2 · M3 · M4</sub><br><br>
      <a href="https://github.com/suki-app/suki-dubber-doc/releases/download/v1.0.0/Suki-Dubber-macOS-_v1.0.0_arm64.dmg"><img src="https://img.shields.io/badge/TẢI_BẢN_CÀI-10B981?style=for-the-badge&logo=apple&logoColor=white" alt="Tải bản cài Suki-Dubber cho Apple Silicon"></a>
    </td>
    <td align="center" width="260">
      <img src="https://img.shields.io/badge/macOS-Intel-5B5BD6?style=flat-square&logo=intel&logoColor=white" alt="macOS Intel"><br>
      <strong>Suki-Dubber cho Mac</strong><br>
      <sub>Intel · x86_64</sub><br><br>
      <img src="https://img.shields.io/badge/BẢN_DEMO-SẮP_PHÁT_HÀNH-6B7280?style=for-the-badge&logo=intel&logoColor=white" alt="Bản Intel sắp phát hành">
    </td>
  </tr>
</table>

<p align="center">
  <a href="README_EN.md">English</a>
  ·
  <a href="https://github.com/suki-app/suki-dubber-doc/releases/latest">Phiên bản mới nhất</a>
  ·
  <a href="#cài-đặt--kích-hoạt">Cài đặt &amp; Kích hoạt</a>
  ·
  <a href="#hướng-dẫn-sử-dụng">Hướng dẫn sử dụng</a>
  ·
  <a href="#khắc-phục-sự-cố">Khắc phục sự cố</a>
</p>

> Phiên bản hiện tại: **Suki-Dubber 1.0.0**. Suki-Dubber là ứng dụng desktop **miễn phí chính chủ** dành cho Windows và macOS (nghiêm cấm mọi hành vi mua bán lại), hỗ trợ tự động hoá hoàn toàn quy trình quét kênh, tải video chất lượng cao và chuyển ngữ, lồng tiếng bằng trí tuệ nhân tạo.

---

## Tổng quan

**Suki-Dubber** giải quyết bài toán chuyển ngữ video đa ngôn ngữ (tiếng Trung, tiếng Anh, tiếng Hàn, tiếng Nhật...) sang tiếng Việt một cách tự động, giữ trọn vẹn chất lượng hình ảnh gốc và âm hưởng nhạc nền sống động. Ứng dụng tích hợp các mô hình AI tiên tiến (OpenAI Whisper, Microsoft Edge-TTS, Google Gemini) vào giao diện hiện đại hỗ trợ cả chế độ **Sáng / Tối** và **Dạng lưới (Grid) / Dạng danh sách (List)**.

### Các nền tảng & tính năng cốt lõi

- 🌍 **Hỗ trợ 7 nền tảng + Video có sẵn trên máy:**
  - **YouTube** (Video, Shorts, quét kênh)
  - **TikTok** (Video không watermark, quét kênh & trình duyệt xác minh tích hợp)
  - **Douyin (抖音)** (Video gốc, quét kênh qua `sec_uid` & trình duyệt tích hợp)
  - **Facebook Reels** (Tải từng Reel và quét danh sách Reels qua trình duyệt tích hợp)
  - **Bilibili** (Quét kênh tự retry khi gặp giới hạn `412`, tải video 1080p & tự động bật cửa sổ đăng nhập lưu cookie khi cần)
  - **Weibo** (Quét kênh và tải video dài trực tiếp)
  - **Hongguo (红果短剧)** (Quét danh sách tập & tải các tập MP4 công khai)
  - **Video có sẵn trên máy** (`.mp4`, `.mov`, `.mkv`)
- 🔎 **Quét kênh hàng loạt thông minh:** Nhập link kênh/trang, chọn số lượng video muốn lấy và lọc theo **Mới nhất** hoặc **Nhiều lượt xem nhất**, xem trước danh sách trước khi chạy.
- 🏷️ **Tự động dịch tiêu đề video sang tiếng Việt:** Tiêu đề gốc (tiếng Trung, Anh...) trên thẻ Grid và bảng danh sách được tự động dịch sang tiếng Việt giúp dễ quản lý (di chuột để xem tiêu đề nguyên bản).
- ⚡ **Kiến trúc xử lý 2 giai đoạn (Producer-Consumer):** Tải ngầm song song qua nhiều luồng mạng ➔ Lồng tiếng tuần tự theo hàng đợi qua đa luồng AI, hiển thị tiến trình chi tiết từng phần trăm (`0% → 100%`).
- 🎙️ **Bóc tách lời thoại chuẩn xác (OpenAI Whisper):** Tự động nhận diện ngôn ngữ và mốc thời gian (*timestamps*) chính xác. Tự động phát hiện video chỉ có nhạc nền (`Không có thoại`).
- 🌐 **Dịch thuật linh hoạt (Miễn phí hoặc Gemini AI):**
  - Mặc định dùng **Google Dịch miễn phí 100%** không cần API Key.
  - Tuỳ chọn nhập **Google Gemini API Key** (`gemini-2.5-flash` / `gemini-2.0-flash`) để bản dịch tự nhiên, sát ngữ cảnh và giàu cảm xúc hơn.
- 🔊 **Lồng tiếng AI tự nhiên & Khớp thời lượng (Edge-TTS):** Nhiều giọng đọc truyền cảm (*Hoài My*, *Nam Minh*, *Chị Google*...), tuỳ chỉnh Tông giọng (*Pitch*), Tốc độ (*Speed*), có cơ chế tự động thử lại và dự phòng chống rớt câu thoại, kèm thuật toán *Time-Stretching* khớp nhịp nói gốc và giữ nguyên nhạc nền gốc (BGM).
- 🖥️ **Không gian làm việc linh hoạt:** Chuyển đổi nhanh **Grid View / List View**, thu gọn sidebar, chạy lại riêng các mục lỗi (**Chạy lỗi**), chạy các mục đánh dấu (**Chạy chọn**), trình phát xem trước tích hợp, cùng nút truy cập nhanh **SukiMail**, **SukiFlow** và **Donate** (4 mức cà phê VietQR).

<p align="center">
  <img src="docs/images/main-ui.png" alt="Giao diện chính Suki-Dubber (Grid View)" width="100%">
</p>

---

## Mục lục

- [Cài đặt & Kích hoạt](#cài-đặt--kích-hoạt)
  - [Yêu cầu hệ thống](#yêu-cầu-hệ-thống)
  - [Cài đặt trên Windows](#hướng-dẫn-cài-đặt-trên-windows)
  - [Cài đặt trên macOS](#hướng-dẫn-cài-đặt-trên-macos)
  - [Kích hoạt Key miễn phí theo Mã máy](#kích-hoạt-key-miễn-phí-theo-mã-máy)
- [Hướng dẫn sử dụng](#hướng-dẫn-sử-dụng)
  - [1. Nạp video (3 chế độ)](#1-nạp-video-vào-hệ-thống-3-chế-độ)
  - [2. Cấu hình dịch thuật, Giọng đọc & Cài đặt](#2-cấu-hình-dịch-thuật-giọng-đọc--cài-đặt)
  - [3. Kiểm soát tiến trình & Chế độ Grid / List](#3-kiểm-soát-tiến-trình--chế-độ-grid--list)
  - [4. Đăng nhập trình duyệt tích hợp (Bilibili, Douyin, Facebook, TikTok)](#4-đăng-nhập-trình-duyệt-tích-hợp)
  - [5. Xem trước & Mở thư mục thành phẩm](#5-xem-trước--mở-thư-mục-thành-phẩm)
  - [6. Nhật ký hệ thống (Logs)](#6-nhật-ký-hệ-thống-logs)
- [Dữ liệu và quyền riêng tư](#dữ-liệu-và-quyền-riêng-tư)
- [Khắc phục sự cố](#khắc-phục-sự-cố)

---

## Cài đặt & Kích hoạt

### Yêu cầu hệ thống

| Nền tảng | Phiên bản đề xuất | Gói cài đặt |
|---|---|---|
| Windows | Windows 10/11 64-bit | `Suki-Dubber-Setup-v1.0.0.exe` |
| macOS Apple Silicon | macOS 12 (Monterey) trở lên | `SukiDubber_macOS_v1.0.0_arm64.dmg` |
| macOS Intel | macOS 12 trở lên | Sắp phát hành |

> Bản cài đặt chính thức đã đóng gói đầy đủ **FFmpeg 7.0 static**, **Whisper**, **yt-dlp** và các thư viện cần thiết (có kèm file `Huong_Dan_Cai_Dat.txt` bên trong file DMG). Người dùng không cần tự cài Python hay FFmpeg.

### Hướng dẫn cài đặt trên Windows

1. Bấm nút **Tải bản cài cho Windows** ở đầu trang để tải `Suki-Dubber-Setup-v1.0.0.exe`.
2. Mở file cài đặt vừa tải về và tiến hành cài đặt theo hướng dẫn.
3. Khởi chạy **Suki-Dubber** từ Start Menu hoặc biểu tượng ngoài Desktop.
4. *Lưu ý:* Nếu Windows SmartScreen hiện thông báo bảo vệ, bấm **More info** → chọn **Run anyway**.

### Hướng dẫn cài đặt trên macOS

1. Tải bộ cài `SukiDubber_macOS_v1.0.0_arm64.dmg`.
2. Mở file DMG và kéo biểu tượng **Suki-Dubber.app** vào thư mục **Applications**.
3. Ở lần khởi chạy đầu tiên, chuột phải vào ứng dụng chọn **Open** → bấm **Open**.
4. Nếu macOS hiển thị thông báo ứng dụng từ nhà phát triển chưa được xác thực, vào **Cài đặt hệ thống (System Settings) → Quyền riêng tư & Bảo mật (Privacy & Security)** và chọn **Vẫn mở (Open Anyway)**.

Nếu macOS báo ứng dụng bị cách ly (Gatekeeper), mở Terminal và chạy:
```bash
xattr -cr "/Applications/Suki-Dubber.app"
```

### Kích hoạt Key miễn phí theo Mã máy

Để hạn chế việc sao chép và đem ứng dụng miễn phí đi bán lại, Suki-Dubber sử dụng cơ chế **Key kích hoạt offline gắn theo Mã máy** (chỉ cần nhập 1 lần):

1. Mở **Suki-Dubber** lần đầu → hộp thoại **Kích hoạt Suki-Dubber** hiện ra kèm **Mã máy** của bạn (dạng `SUKI-XXXX-XXXX-XXXX`).
2. Bấm nút **Copy mã máy** và gửi cho tác giả để nhận **Key kích hoạt miễn phí**.
3. Dán Key nhận được (dạng `SUKI1.xxxx.yyyy`) vào ô **Key kích hoạt** → bấm **Kích hoạt & Mở App**.
4. Các lần mở tiếp theo app sẽ tự động vào thẳng giao diện chính mà không cần internet để xác thực lại.

---

## Hướng dẫn sử dụng

### 1. Nạp video vào hệ thống (3 chế độ)

Suki-Dubber hỗ trợ 3 tab nạp nguồn ở cột bên trái:

- **Tải từ kênh:** Dán link kênh/trang (**YouTube**, **TikTok**, **Douyin** dạng `https://www.douyin.com/user/MS4wLjAB...`, **Facebook Reels**, **Bilibili** `space.bilibili.com/...`, **Weibo** `weibo.com/u/...`, **Hongguo** `hongguoduanju.com/player/...`), chọn **Số lượng** và **Lọc theo** (*Mới nhất* / *Nhiều lượt xem*) rồi bấm **Quét trước**.
- **Tải từ link:** Dán trực tiếp một hoặc nhiều link video lẻ (mỗi dòng 1 link).
- **Video có sẵn:** Chọn thư mục chứa các file video offline `.mp4`, `.mov`, `.mkv` trên máy.

<p align="center">
  <img src="docs/images/channel-douyin.png" alt="Quét kênh và tải lồng tiếng Douyin" width="100%">
</p>

<p align="center">
  <img src="docs/images/channel-weibo.png" alt="Quét kênh Weibo và tự động dịch tiêu đề" width="100%">
</p>

<p align="center">
  <img src="docs/images/channel-bilibili.png" alt="Quét kênh và tải video Bilibili" width="100%">
</p>

### 2. Cấu hình dịch thuật, Giọng đọc & Cài đặt

Ở thanh công cụ bên trái:
- **Chế độ lưu & Thư mục cha:** Tự động tạo thư mục theo từng đợt (`Job_YYYYMMDD_HHMMSS`) hoặc lưu chung vào thư mục chỉ định.
- **Giọng đọc tiếng Việt:** Chọn giọng đọc AI (*Hoài My*, *Nam Minh*, *Chị Google*...) và bấm nút loa kế bên để nghe thử mẫu giọng.
- **Ngôn ngữ gốc:** Chọn ngôn ngữ nguồn hoặc để **Tự động nhận diện**.
- **Tông giọng (Pitch) & Tốc độ đọc (Speed):** Điều chỉnh cao độ và tốc độ giọng đọc linh hoạt.
- **Giữ nhạc nền gốc (BGM) & Số luồng chạy đồng thời:** Tách giữ nhạc nền gốc và chọn số luồng AI chạy song song (khuyến nghị 2 luồng).

Trong hộp thoại **⚙ Cài đặt** (góc trên bên phải):
- **Ngôn ngữ hiển thị:** Tuỳ chọn ngôn ngữ giao diện.
- **Google Gemini API Key *(Tuỳ chọn)*:** Có sẵn đường dẫn mở nhanh tới **Google AI Studio (`aistudio.google.com/apikey`)** để lấy key miễn phí. Nếu bạn để trống, app vẫn tải và lồng tiếng bình thường bằng **Google Dịch miễn phí**.
- **Trình duyệt & Cookie:** Chọn trình duyệt (`Auto`, Chrome, Edge, Firefox, Brave) hoặc file `cookies.txt` để vượt xác minh bot khi cần.

<p align="center">
  <img src="docs/images/setting-dialog.png" alt="Cài đặt hệ thống" width="60%">
</p>

### 3. Kiểm soát tiến trình & Chế độ Grid / List

- Bấm nút **Chuyển đổi Grid / List** (ngay bên trái nút **Chạy lỗi**) để chuyển qua lại giữa chế độ **Thẻ lưới trực quan có ảnh bìa** và **Bảng chi tiết**.
- Các nút điều khiển nhanh trên thanh tiêu đề danh sách:
  - **Chạy lỗi:** Chạy lại riêng các video gặp lỗi (nếu đã tải xong chỉ chạy lại bước lồng tiếng).
  - **Chạy chọn:** Chỉ xử lý các video bạn tích chọn checkbox.
  - **Xoá / Xoá hết:** Dọn dẹp nhanh danh sách tác vụ.
- Cột **Tải** và **Lồng tiếng** hiển thị tiến trình trực tiếp: `Chờ lượt`, `5% – 95%`, `100%`, `Không có thoại` (video chỉ có nhạc nền), hoặc `Lỗi`.
- Có thể bấm nút **Thu gọn sidebar** để mở rộng 100% không gian làm việc.

<p align="center">
  <img src="docs/images/sidebar-collapsed.png" alt="Thu gọn thanh điều khiển" width="100%">
</p>

### 4. Đăng nhập trình duyệt tích hợp

Với các nền tảng có cơ chế chống bot hoặc yêu cầu đăng nhập phiên (**Bilibili**, **Douyin**, **Facebook Reels**, **TikTok**):
- Khi nền tảng yêu cầu xác minh/đăng nhập, Suki-Dubber sẽ **tự động mở cửa sổ trình duyệt tích hợp**.
- Bạn chỉ cần đăng nhập (hoặc kéo CAPTCHA) **1 lần** ngay trong cửa sổ đó — ứng dụng sẽ tự lưu phiên cookie cục bộ và **tự động tiếp tục quét/tải** ở các lần sau.

### 5. Xem trước & Mở thư mục thành phẩm

- Ngay khi tải xong hoặc lồng tiếng xong, nút **Thư mục** và nút **Play** ở từng thẻ/dòng sẽ sáng lên.
- Bấm **Play** để mở trình phát video tích hợp của Suki-Dubber (hỗ trợ điều khiển tua, tắt/mở tiếng, mở nhanh **Thư mục** hoặc **Trình phát ngoài**).

<p align="center">
  <img src="docs/images/video-player.png" alt="Trình xem trước video tích hợp" width="85%">
</p>

### 6. Nhật ký hệ thống (Logs)

Bấm nút **Logs** trên thanh tiêu đề để xem chi tiết từng bước AI đang xử lý (tải về, Whisper nhận diện lời thoại, dịch thuật, Edge-TTS, trộn FFmpeg). Có thể bấm *Sao chép Logs* để gửi hỗ trợ khi cần.

<p align="center">
  <img src="docs/images/logs-dialog.png" alt="Nhật ký hoạt động" width="75%">
</p>

---

## Dữ liệu và quyền riêng tư

- **Xử lý cục bộ trên máy:** Nhận diện giọng nói Whisper, xử lý âm thanh/video FFmpeg và xác thực License Key Ed25519 diễn ra 100% cục bộ trên máy tính của bạn.
- **Lưu trữ bảo mật cục bộ:** Google Gemini API Key, License Key và phiên cookie trình duyệt tích hợp chỉ được lưu trên máy cá nhân (`QSettings` / `~/.suki_dubber/`), không bao giờ gửi về máy chủ của bên thứ ba.
- **Không lưu trữ video người dùng:** Ứng dụng không tải lên hay thu thập video của bạn lên bất kỳ máy chủ đám mây nào.

---

## Khắc phục sự cố

### 1. Bilibili báo lỗi `403 Forbidden` hoặc `412`
- **Cách xử lý:** App sẽ tự động retry khi gặp `412` và tự mở cửa sổ đăng nhập Bilibili nếu cần cookie (`SESSDATA`). Chỉ cần đăng nhập 1 lần trong cửa sổ đó, app sẽ lưu cookie và tự tải lại ở chất lượng cao (1080p).

### 2. Douyin báo yêu cầu `sec_uid` hoặc hiện cửa sổ xác minh
- **Link kênh Douyin:** Bắt buộc dùng URL đầy đủ có `MS4wLjAB...` (dạng `https://www.douyin.com/user/MS4wLjAB...`, lấy bằng cách mở trang cá nhân trên web Douyin và copy thanh địa chỉ).
- **Video Douyin:** Nếu video yêu cầu xác minh CAPTCHA/đăng nhập, cửa sổ trình duyệt Douyin sẽ tự mở để bạn thao tác, xong app tự tiếp tục tải.

### 3. Video hiển thị trạng thái `Không có thoại` hoặc bài đăng dạng ảnh (slideshow)
- **Giải thích:** Các bài TikTok Photo Mode (slide ảnh) không có luồng video hoặc các Reel chỉ có nhạc nền/hình ảnh tĩnh không chứa giọng nói người sẽ được app nhận diện và bỏ qua lồng tiếng để tiết kiệm thời gian xử lý.

### 4. macOS báo ứng dụng bị hỏng hoặc không mở được (Gatekeeper)
- Mở **Terminal** và chạy lệnh:
  ```bash
  xattr -cr "/Applications/Suki-Dubber.app"
  ```
- Sau đó mở lại ứng dụng bình thường.

---

<p align="center">
  Được phát triển với tình yêu bởi đội ngũ <strong>SukiFlow / Suki-Dubber Team</strong> 🐿️<br>
  Hệ sinh thái: <a href="https://github.com/suki-app/sukimail-doc">SukiMail</a> · <a href="https://github.com/suki-app/sukiflow-doc">SukiFlow</a>
</p>
