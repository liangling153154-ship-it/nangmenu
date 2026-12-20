# DESIGN.md — Hệ Thống Nhận Diện Nâng Cafe

Tài liệu này khóa hệ thống thị giác thực tế của **Nâng Cafe** (trích xuất trực tiếp từ logo gốc `assets/logo-nang-cafe.jpg`, `assets/logo-nang-cafe.png`, bộ menu `menu-signature.html`, `dashboard.html` và bộ hoa văn `assets/patterns/`).

## 1. Tinh thần thẩm mỹ (Visual World)

**Vỏ bọc mộc mạc – Lõi trải nghiệm hiện đại – Tinh thần bản địa Cao Bằng.**

- Nền chủ đạo là sắc ấm tự nhiên của **giấy dó / đất trình tường** (`#F5EAE0`, `#F4EEE3`, `#EDE0C8`), tương phản rõ rệt với khối **xanh cổ vịt trầm** (`#0B4A53` / `#083036`) của núi rừng và dòng sông Hiến.
- Điểm nhấn duy nhất mang sắc ấm là **cam đất / terracotta** (`#FAAA6D` trên logo gốc, `#F2A05C` trên ấn phẩm) gợi nhắc mái ngói âm dương, vòm mặt trời mọc trên dấu mũ chữ `â`, đi cùng **vàng đồng** (`#B07B3E` / `#E5B978`) cho kẻ mảnh và họa tiết thổ cẩm Tày – Nùng.

## 2. Hệ màu chuẩn (Color Tokens)

### Màu thương hiệu cốt lõi (trích từ Logo & Menu)

| Vai trò | Token | HEX | RGB | CMYK (ước lượng in) | Ứng dụng |
|---|---|---|---|---|---|
| Xanh Cổ Vịt Logo (Primary) | `--nang-teal-logo` | `#0B4A53` | `11, 74, 83` | `87, 11, 0, 67` | Nền logo gốc, chữ logo bản dương bản, in 1 màu ly nhựa |
| Xanh Cổ Vịt Sâu (Signature) | `--nang-teal-deep` | `#083036` | `8, 48, 54` | `85, 11, 0, 79` | Nền đảo sắc Tờ Special, trang bìa, vùng tối chủ đạo |
| Xanh Cổ Vịt Đậm (Ink/UI) | `--nang-teal-dark` | `#0B3D44` | `11, 61, 68` | `84, 10, 0, 73` | Tiêu đề chính trên nền giấy kem, nút hành động chính |
| Cam Đất Logo (Terracotta Light) | `--nang-terracotta-logo` | `#FAAA6D` | `250, 170, 109` | `0, 32, 56, 2` | Dấu vòm chữ `â` và chữ `CAFE'` trên nền xanh cổ vịt |
| Cam Nâng (Accent) | `--nang-orange` | `#F2A05C` | `242, 160, 92` | `0, 34, 62, 5` | Điểm nhấn chương mục, dấu chấm mục, chi tiết trang trí trên nền tối |
| Cam Đất Đậm (Warm Accent) | `--nang-terracotta-ink` | `#8A4512` | `138, 69, 18` | `0, 50, 87, 46` | Chữ/icon điểm nhấn ấm có tương phản cao (6.2:1) trên nền kem |

### Màu nền trung tính & kim loại ấm

| Vai trò | Token | HEX | RGB | CMYK (ước lượng in) | Ứng dụng |
|---|---|---|---|---|---|
| Kem Ngà Giấy (Paper) | `--nang-cream` | `#F5EAE0` | `245, 234, 224` | `0, 4, 9, 4` | Thẻ món, nền ly giấy, chữ chính trên nền teal sâu |
| Nền Studio Ấm (Canvas) | `--nang-canvas` | `#F4EEE3` | `244, 238, 227` | `0, 2, 7, 4` | Nền trang web, tài liệu kỹ thuật số |
| Bề Mặt Sáng (Surface) | `--nang-surface` | `#FBF8F2` | `251, 248, 242` | `0, 1, 4, 2` | Bề mặt thẻ nội dung, thanh điều hướng |
| Ngà Ấm In Ấn (Warm Ivory) | `--nang-ivory` | `#EDE0C8` | `237, 224, 200` | `0, 5, 16, 7` | Nền 3 tờ A4 thường trực với họa tiết dệt chìm |
| Vàng Đồng Sáng (Gold Light) | `--nang-gold-light` | `#E5B978` | `229, 185, 120` | `0, 19, 48, 10` | Hoa văn Hồi Văn Mặt Địu, đường kẻ mảnh và chữ phụ trên nền teal |
| Vàng Đồng Trầm (Gold) | `--nang-gold` | `#B07B3E` | `176, 123, 62` | `0, 30, 65, 31` | Hoa văn dập chìm trên giấy kem, viền tinh tế |

### Màu chữ & tương phản (WCAG AA/AAA)

- Trên nền kem/sáng (`#F5EAE0`, `#FBF8F2`): chữ chính `--nang-ink` (`#112D32`, >11:1), chữ phụ `--nang-ink-muted` (`#545D5A`, >5.8:1), chữ ấm `--nang-ink-warm` (`#61584D`, >5.6:1).
- Trên nền teal sâu (`#083036`, `#0B4A53`): chữ chính `--nang-cream` (`#F5EAE0`, >10.4:1), đoạn dẫn `--nang-paper-soft` (`#E0D5C3`, >8.3:1), nhãn vàng sáng `--nang-gold-light` (`#E5B978`, >6.9:1).
- Tuyệt đối không dùng xám lạnh thuần (`#666`, `#888`) trên nền kem hoặc nền teal; luôn pha sắc ấm từ nền.

### Màu chất liệu không gian & bao bì (Tham chiếu vật lý)

- **Đất Trình Tường:** `#C7A377` (tường vách đất, giấy Kraft sáng)
- **Giấy Kraft Nâu:** `#B8966E` (đai giữ nhiệt, túi mang đi)
- **Chàm Tày – Nùng:** `#1B3B4B` (vải nhuộm chàm lót ly, túi vải lưu niệm)

## 3. Hệ thống Logo

| Tệp tài nguyên | Phiên bản | Khi nào sử dụng |
|---|---|---|
| `assets/logo-nang-cafe.jpg` | Logo hộp nền Xanh Cổ Vịt (`#0B4A53`) | Biển hiệu, avatar mạng xã hội, bảng menu B3, ảnh đại diện |
| `assets/logo-nang-cafe.png` | Logo dương bản (chữ `#0B4A53` + vòm & `CAFE'` `#FAAA6D`, nền trong suốt) | Ly giấy màu kem ngà, bao bì sáng màu, tài liệu in trên nền sáng |
| `assets/logo-nang-cafe-reverse.png` | Logo âm bản (chữ trắng kem + vòm & `CAFE'` `#FAAA6D`, nền trong suốt) | Tờ Special nền `#083036`, cốc gốm men xanh đậm, bìa tối màu |

**Quy tắc giải phẫu & khoảng trống an toàn:**
- Khoảng trống tối thiểu quanh logo bằng **chiều cao chữ `CAFE'`** ở cả bốn phía.
- Trên ly giấy mang đi: chiều ngang logo chiếm **35% – 40%** bề rộng mặt trước ly để giữ khoảng thở tinh tế.
- Không kéo dãn tỉ lệ, không tách rời dấu vòm chữ `â` khỏi chữ `Nâng` khi dùng làm logo chính (chỉ trích xuất vòm làm họa tiết đồ họa bổ trợ độc lập).

## 4. Hệ chữ (Typography — đầy đủ dấu tiếng Việt)

- **Display / Tiêu đề cảm xúc:** `Fraunces` (fallback `Source Serif 4`, Georgia, serif) — trọng lượng 500–700, giàu hơi thở thủ công ấm áp.
- **Editorial Serif / Dẫn chuyện:** `Source Serif 4` — dùng cho câu chuyện thương hiệu, manifesto, mô tả sản phẩm và trích dẫn.
- **UI / Nội dung chính:** `Be Vietnam Pro` — trọng lượng 400–700, thiết kế tối ưu riêng cho dấu tiếng Việt sắc nét ở cả kích thước nhỏ và tiêu đề.
- **Số liệu / Chỉ mục:** `Bitter` hoặc `Be Vietnam Pro` với `font-variant-numeric: tabular-nums`.

## 5. Hệ họa tiết & Minh họa (Graphic Elements)

1. **`assets/patterns/tay-nung-01-hoa-thi-duong-dai.svg`** — Hoa Thị Đương Đại (hoa tám cánh thổ cẩm Tày – Nùng, dùng cho bao bì hộp quà, túi cà phê rang xay).
2. **`assets/patterns/tay-nung-02-song-thoi-det.svg`** — Sóng Thoi Dệt Chìm (đang dùng trên 3 tờ Menu A4 nền ngà `#EDE0C8`).
3. **`assets/patterns/tay-nung-03-hoi-van-mat-diu-gold.svg`** / **`tay-nung-03-hoi-van-mat-diu.svg`** — Hồi Văn Mặt Địu Cổ Điển (đang dùng trên Tờ Special nền `#083036` nét vàng `#E5B978`).
4. **`assets/patterns/nang-vom-ngoi-am-duong.svg`** — Dải Vòm Chữ `â` & Sóng Mái Ngói Âm Dương / Dòng Sông Hiến (line-art chạy quanh đáy ly, đai giữ nhiệt Cup Sleeve và khắc laser lót ly gỗ/tre).
5. **`assets/sketch-nang-new.png`** — Tranh ký họa nét nhà trình tường Nâng Cafe (mái ngói âm dương, bậc đá, hiên gỗ, chậu cây và chú mèo) dùng cho postcard, menu, mặt sau bao bì.

## 6. Nguyên tắc bề mặt & in ấn

- **Màn hình số:** Độ rộng đoạn văn đọc 62–72 ký tự; tùy biến `::selection` (nền `#F2A05C`, chữ `#0B3D44`), thanh cuộn mảnh sắc teal, `:focus-visible` rõ nét.
- **In ấn thực tế:** Luôn in thử mẫu đối chiếu màu giữa **giấy nhám / kraft** và **nhựa trong PET/PP** do độ thấm mực làm sắc `#0B4A53` và `#FAAA6D` biến thiên khác nhau trên từng vật liệu.
