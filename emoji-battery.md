# Emoji Battery — Asset Generation Prompts

Tài liệu này là **nguồn chân lý duy nhất** cho việc tạo asset `emoji` / `battery` bằng AI.
Bất kỳ ai (người hoặc AI agent) khi generate, duyệt, hay upload asset lên CDN đều **phải** tuân theo.

Nguyên tắc cốt lõi: **hình học do renderer quyết định, không do thẩm mỹ quyết định.**
Một ảnh đẹp nhưng sai hình học là ảnh hỏng — nó sẽ hiển thị sai mức pin trên status bar.

> **Bối cảnh:** catalog cũ (898 design trên `bblcdn.b-cdn.net/emoji-battery/`) có 2 vấn đề đã đo được:
> 254 design (28%) chứa IP bên thứ ba, và **94% asset `battery` sai hình học** nên hiển thị sai mức pin.
> Tài liệu này tồn tại để bộ asset mới không lặp lại cả hai.

---

## 1. Ràng buộc từ renderer

Đây là phần **không được thương lượng**. Mọi prompt bên dưới đều dẫn xuất từ đây.

Overlay vẽ 3 lớp bitmap độc lập trong `OverlayBatteryView.drawBatteryCell()`:

| Lớp | Asset | Cách vẽ |
|---|---|---|
| Vỏ pin rỗng | `battery` | Vẽ **toàn bộ** bitmap ở `alpha = 110` |
| Phần đã sạc | `battery` | Vẽ **đè** phần `level%` ở `alpha = 255`, cắt theo trục bitmap |
| Nhân vật | `emoji` | Vẽ đè full alpha, căn giữa, **không bị cắt** |

Code thực thi:

```kotlin
// OverlayBatteryView.kt — drawBatteryCell()
bmpPaint.alpha = 110
canvas.drawBitmap(fb, Rect(0, 0, fb.width, fb.height), RectF(left, top, right, bot), bmpPaint)
if (frac > 0.001f) {
    bmpPaint.alpha = 255
    val srcTop = (fb.height * (1f - frac)).toInt().coerceIn(0, fb.height - 1)
    val destTop = bot - drawH * frac
    canvas.drawBitmap(fb, Rect(0, srcTop, fb.width, fb.height), RectF(left, destTop, right, bot), bmpPaint)
}
```

Bốn hệ quả bắt buộc phải nhớ:

1. **Phép cắt tính theo mép bitmap, không theo hình vẽ bên trong.**
   Nếu viên pin chỉ chiếm 60% chiều cao ảnh và hở 40% phía trên, thì ở mức pin 60% trở lên
   toàn bộ viên pin đã sáng hết — người dùng không bao giờ thấy mức pin thật.
   → **Hình phải chạm mép canvas theo trục fill.**

2. **Không có ảnh riêng cho từng mức pin.** Chỉ 1 ảnh duy nhất bị cắt động.
   → Mọi chi tiết phụ thuộc vị trí (chữ, số, icon nhỏ trong lòng pin) sẽ bị cắt đôi.

3. **Bóng đổ nằm ngoài thân pin sẽ bị cắt ngang và lộ ranh giới.**
   → Cấm mọi loại shadow, reflection, glow lan ra ngoài silhouette.

4. **Tỉ lệ hiển thị lấy từ tỉ lệ bitmap** (`drawW = drawH * bmp.width / bmp.height`).
   Canvas vuông với hình nhỏ ở giữa → viên pin hiển thị bé và đẩy các icon status bar khác dạt ra.
   → **Luôn tight-crop.**

### 1.1. `fill_direction`

Renderer gốc chỉ cắt theo trục Y từ dưới lên. Sau khi thêm trường `fill_direction` vào manifest,
bốn hướng được hỗ trợ. Entry không khai báo thì mặc định `up` (tương thích ngược).

> ⚠️ **Điều kiện tiên quyết:** `fill_direction` **chưa được cài đặt** trong `OverlayBatteryView`.
> Cho tới khi patch renderer (§1.2), **chỉ được generate `up`** — asset `right`/`left`/`down`
> sẽ hiển thị sai vì vẫn bị cắt theo trục Y.

| `fill_direction` | Canvas | Tight-crop chạm mép | Fill chạy từ | Dùng cho |
|---|---|---|---|---|
| `up` | 768×1536 (1:2) | trên **và** dưới | đáy → đỉnh | Pin đứng, chai, ly, ống nghiệm |
| `right` | 1536×768 (2:1) | trái **và** phải | trái → phải | Pin nằm ngang (giống pin hệ thống) |
| `left` | 1536×768 (2:1) | trái **và** phải | phải → trái | Bản đối xứng gương của `right` |
| `down` | 768×1536 (1:2) | trên **và** dưới | đỉnh → đáy | Nến cháy, đồng hồ cát, kem tan |

### 1.2. Patch renderer để mở khoá 4 hướng

Khoảng 20 dòng, tổng quát hoá phép cắt hiện có. Thêm vào `OverlayBatteryView.kt`:

```kotlin
enum class FillDirection { UP, DOWN, LEFT, RIGHT }

/**
 * Trả về cặp (srcRect, dstRect) cho phần đã sạc [frac] của [bmp],
 * vẽ vừa khít vào [dst] theo hướng đổ [dir].
 */
private fun fillRects(
    bmp: Bitmap, dst: RectF, frac: Float, dir: FillDirection
): Pair<Rect, RectF> {
    val f = frac.coerceIn(0f, 1f)
    val w = bmp.width
    val h = bmp.height
    return when (dir) {
        FillDirection.UP -> {
            val cut = (h * (1f - f)).toInt().coerceIn(0, h - 1)
            Rect(0, cut, w, h) to
                RectF(dst.left, dst.bottom - dst.height() * f, dst.right, dst.bottom)
        }
        FillDirection.DOWN -> {
            val cut = (h * f).toInt().coerceIn(1, h)
            Rect(0, 0, w, cut) to
                RectF(dst.left, dst.top, dst.right, dst.top + dst.height() * f)
        }
        FillDirection.RIGHT -> {
            val cut = (w * f).toInt().coerceIn(1, w)
            Rect(0, 0, cut, h) to
                RectF(dst.left, dst.top, dst.left + dst.width() * f, dst.bottom)
        }
        FillDirection.LEFT -> {
            val cut = (w * (1f - f)).toInt().coerceIn(0, w - 1)
            Rect(cut, 0, w, h) to
                RectF(dst.right - dst.width() * f, dst.top, dst.right, dst.bottom)
        }
    }
}
```

Chỗ gọi trong `drawBatteryCell()` gọn lại còn:

```kotlin
bmpPaint.alpha = 110
canvas.drawBitmap(fb, Rect(0, 0, fb.width, fb.height), dstRect, bmpPaint)
if (frac > 0.001f) {
    bmpPaint.alpha = 255
    val (src, dst) = fillRects(fb, dstRect, frac, fillDirection)
    canvas.drawBitmap(fb, src, dst, bmpPaint)
}
bmpPaint.alpha = 255
```

Lợi ích phụ: patch này **cứu được phần lớn catalog cũ**. 94% asset hiện tại là pin nằm ngang
đang render sai; gắn `fill_direction: "right"` và tight-crop lại là chúng chạy đúng,
không cần generate lại từ đầu.

### 1.3. Phương án tốt hơn (cân nhắc khi có thời gian)

Cách hiện tại vẽ **toàn bộ** ảnh ở `alpha = 110`, nên cả đường viền lẫn vỏ đều bạc màu khi pin thấp.
Phương án chuẩn hơn là **tách `battery` thành 2 asset**: `battery_frame` (vỏ, luôn vẽ `alpha = 255`)
và `battery_fill` (phần năng lượng, mới là thứ bị cắt). Vỏ luôn sắc nét, chỉ phần fill thay đổi —
đây là cách các widget pin thương mại làm.

Chi phí: thêm 1 key trong JSON, thêm 1 `Bitmap` trong `OverlayBatteryView`, và mỗi design tốn thêm
1 lần gọi API generate.

| Phương án | Đổi code | Đa dạng hình | Chất lượng hiển thị |
|---|---|---|---|
| Giữ nguyên | 0 | Thấp (chỉ dọc) | Như hiện tại |
| **`fill_direction` (§1.2)** | ~20 dòng | Cao (4 hướng) | Như hiện tại |
| Tách frame + fill | ~40 dòng | Cao | Tốt hơn rõ rệt |

Khuyến nghị: **làm §1.2 trước**, tách frame + fill khi có thời gian.

---

## 2. Bộ asset cho mỗi design

Mỗi design gồm 4 file. **Chỉ 2 file đầu được generate bằng AI**, 2 file sau sinh bằng script.

| Key | Kích thước | Nguồn | Vai trò |
|---|---|---|---|
| `battery` | Theo `fill_direction` (§1.1) | **AI generate** | Vỏ + phần fill, bị cắt động theo % pin |
| `emoji` | 1024×1024 | **AI generate** | Nhân vật rời, vẽ đè, không bị cắt |
| `photo` | 1080×1080 | **Script composite** | Ảnh preview trong grid |
| `thumbnail` | 200×200 | **Script resize** | Ảnh chip nhỏ |

**Tuyệt đối không generate `photo` bằng AI.** Nếu ảnh preview do AI vẽ mà khác với thứ overlay thực sự
dựng ra thì user sẽ thấy "preview một đằng, hiện lên một nẻo". Composite bằng script đảm bảo khớp 100%.

Định dạng xuất: **WebP lossless**. Catalog cũ dùng PNG-8 ~80KB/file; WebP thường xuống ~20KB.
`BitmapFactory` và Coil đều decode WebP tốt, không cần đổi code.

---

## 3. Quy tắc an toàn IP (bắt buộc)

Vi phạm bất kỳ mục nào dưới đây là **loại thẳng**, không cần bàn.

1. **Không nhân vật có bản quyền.** Không Sanrio, Pokémon, Disney, Nintendo, anime, game, phim.
   Kể cả khi đã đổi nét vẽ — copyright bảo hộ *biểu đạt hình ảnh*, không bảo hộ cái tên.

2. **Không đổi tên để né.** `Naruto` → `Noruta` **không có tác dụng**. Nó không giảm rủi ro copyright,
   và tạo bằng chứng cố ý (willful infringement) làm mức bồi thường tăng gấp 5 lần.

3. **Không người thật.** Không cầu thủ, idol, diễn viên, streamer — kể cả ảnh do AI vẽ.
   Quyền hình ảnh cá nhân không quan tâm ảnh được tạo ra bằng cách nào.

4. **Không trademark sự kiện / tổ chức.** World Cup, Olympic, tên CLB, logo giải đấu, quốc kỳ gắn giải.

5. **Không dùng tên IP trong metadata.** Không đặt tên category, tên file, `name`, hay keyword store
   là tên IP. Trademark áp dụng cho metadata mạnh hơn cả cho hình ảnh.

6. **Không có chữ trong ảnh.** Ngoài lý do hình học (§1), chữ còn dễ vô tình tạo ra trademark.

### 3.1. Cách chuyển chủ đề rủi ro thành chủ đề an toàn

Nguyên tắc: giữ **cảm giác**, bỏ **danh tính**. Phong cách nghệ thuật không được bảo hộ; nhân vật thì có.

| Yêu cầu gốc | ❌ Sai | ✅ Đúng |
|---|---|---|
| "Pack Messi" | Mặt Messi, áo số 10, tên "Messi"/"Messy" | Pack **"Football GOAT"**: dê chibi đeo băng đội trưởng, bóng có mặt cười, cúp vàng |
| "Pack Hello Kitty" | Mèo trắng nơ đỏ | Pack **"Pastel Pals"**: mèo chibi mặt 2 chấm, khăn quàng lavender, không nơ |
| "Pack Naruto" | Tóc vàng dựng, râu mèo, băng trán lá, đồ cam-đen | Pack **"Shadow Runner"**: ninja chibi tóc nâu buộc đuôi, khăn trơn, đồ xanh rêu |
| "Pack BTS" | Chân dung idol | Pack **"Stage Lights"**: micro, tai nghe, lightstick, note nhạc có mặt |

Phép thử trước khi generate: *bỏ hết chữ đi, đưa ảnh cho người lạ — họ có gọi được tên một nhân vật
có sẵn không?* Nếu có thì thiết kế lại.

---

## 4. Style preamble (khoá 1 lần, dùng cho mọi prompt)

Đây là thứ quyết định cả pack có nhìn đồng bộ hay không. **Viết một lần, khoá lại, không sửa giữa chừng.**
Prepend nguyên văn vào mọi prompt ở §6–§8.

```
STYLE: Kawaii chibi sticker art. Thick uniform outline 6px in dark charcoal
(#3A3245), flat cel shading with exactly two tones per surface plus one soft
rim light from the top-left. Pastel palette: lavender, mint, peach, cream.
Glossy vinyl-sticker finish with a single specular highlight. Clean
vector-like edges, no texture noise, no gradient mesh, no photorealism,
no 3D render. Bold readable silhouette that stays legible at 24x24 pixels.

ORIGINALITY: Original character design. Do NOT reference, resemble, or evoke
any existing franchise character, mascot, brand, logo, or real person.

NEGATIVE: text, letters, numbers, watermark, signature, logo, brand mark,
drop shadow, ground shadow, reflection, background, frame, border,
photorealistic, copyrighted character, celebrity likeness.
```

Muốn pack theo mùa (Halloween, Giáng sinh) thì **chỉ đổi bảng màu** trong dòng `Pastel palette:`,
giữ nguyên mọi thứ còn lại.

---

## 5. Prompt 0 — Nở chủ đề thành danh sách concept

Chạy bằng model text (Gemini 3 Pro / GPT) **trước** khi generate ảnh. Bước này vừa sinh ý tưởng
vừa là cổng lọc IP đầu tiên.

```
I am building an ORIGINAL battery-widget sticker pack about: "{topic}".

Generate {N} design concepts. Each concept = one character + one matching
battery vessel motif.

HARD CONSTRAINTS:
- Every character must be an ORIGINAL design. Do not reference, resemble,
  or evoke any existing franchise character, mascot, logo, or real person.
- If "{topic}" names a real person or a copyrighted character, do NOT depict
  them. Instead translate the topic into generic symbolic elements
  (animals, objects, professions, colors) associated with the theme, and say
  so in ip_risk_note.
- Each character must read clearly at 24x24 pixels: bold silhouette,
  max 4 colors, no thin details under 3px.
- The battery vessel must have a near-constant cross-section along its fill
  axis, so that low charge levels remain visible.

Output a JSON array. Each element:
{
  "id":                 "slug-kebab-case",
  "display_name":       "short, no IP names",
  "character_prompt":   "one sentence describing the character's appearance",
  "vessel_prompt":      "one sentence describing the battery vessel",
  "fill_direction":     "up" | "right" | "left" | "down",
  "fill_color":         "plain english color name",
  "ip_risk_note":       "why this is safe, or what you replaced"
}
```

Đọc `ip_risk_note` và tự quyết. Đừng tin mù quáng.

---

## 6. Prompt A — Asset `emoji` (nhân vật rời)

```
{STYLE_PREAMBLE}

SUBJECT: {character_prompt}

COMPOSITION:
- One single character, centered, facing the viewer, cheerful expression.
- Tightly cropped: the character fills 96% of the frame with only a 2%
  transparent margin on every side.
- Upright, roughly symmetrical pose. No props extending beyond the
  character silhouette. No base, no platform, no pedestal.
- No shadow of any kind. Fully transparent background, clean alpha channel.

OUTPUT: 1024x1024, square, PNG with transparency.
```

Ràng buộc riêng của lớp này: nhân vật được vẽ ở `emojiSizeDp` mặc định **24dp** (dải 12–40dp)
trên status bar cao ~24–28dp. Nghĩa là nhân vật hiển thị **to hơn viên pin khoảng 1.3–1.4 lần**
và đè lên nó. Vì vậy silhouette phải gọn và đặc — chi tiết mảnh dưới 3px sẽ biến mất hoàn toàn.

---

## 7. Prompt B — Asset `battery`

Khối `STYLE` và `NEGATIVE` giữ nguyên. **Chỉ khối GEOMETRY đổi theo `fill_direction`.**

### 7.1. `fill_direction: "up"` — mặc định

```
{STYLE_PREAMBLE}

SUBJECT: A {vessel_prompt} that acts as a battery gauge, themed around {theme}.

CRITICAL GEOMETRY — follow exactly:
- The object stands UPRIGHT and is centered horizontally.
- Its topmost point TOUCHES the very top edge of the canvas.
- Its bottommost point TOUCHES the very bottom edge of the canvas.
- The object spans 100% of the canvas height, edge to edge, with zero
  vertical padding.
- Its interior is filled from bottom to top with a smooth continuous
  VERTICAL gradient in {fill_color}, uniform along its whole height — no
  bubbles, no floating objects, no icons, no sparkles inside the fill.
- The silhouette must be widest near the bottom, or of constant width.
  Avoid shapes that taper sharply at the bottom: at low charge levels the
  lit area would become invisible.
- No text, no numbers, no percent sign, no lightning bolt.
- No drop shadow, no ground shadow, no reflection, no background.
- Fully transparent background, clean alpha channel.

OUTPUT: 768x1536, aspect ratio 1:2, PNG with transparency.
```

### 7.2. `fill_direction: "right"` — pin nằm ngang

```
{STYLE_PREAMBLE}

SUBJECT: A horizontal {vessel_prompt} that acts as a battery gauge,
themed around {theme}.

CRITICAL GEOMETRY — follow exactly:
- The object lies HORIZONTALLY and is centered vertically.
- Its leftmost point TOUCHES the very left edge of the canvas.
- Its rightmost point TOUCHES the very right edge of the canvas.
- The object spans 100% of the canvas width, edge to edge, with zero
  horizontal padding.
- Its interior is filled from left to right with a smooth continuous
  HORIZONTAL gradient in {fill_color}, uniform along its whole length — no
  bubbles, no floating objects, no icons inside the fill.
- The silhouette height must stay roughly constant along its length.
  Avoid shapes that taper sharply at the left end: at low charge levels the
  lit area would become invisible.
- If it has a terminal nub or cap, place it at the RIGHT end.
- No text, no numbers, no percent sign, no lightning bolt.
- No drop shadow, no ground shadow, no reflection, no background.
- Fully transparent background, clean alpha channel.

OUTPUT: 1536x768, aspect ratio 2:1, PNG with transparency.
```

### 7.3. `fill_direction: "left"`

Giống §7.2, đổi hai dòng:

```
- Its interior is filled from RIGHT to LEFT with a smooth continuous
  HORIZONTAL gradient in {fill_color}...
- The silhouette must not taper sharply at the RIGHT end.
- If it has a terminal nub or cap, place it at the LEFT end.
```

### 7.4. `fill_direction: "down"` — vật hao mòn từ trên xuống

Giống §7.1, đổi hai dòng:

```
- Its interior is filled from TOP to BOTTOM with a smooth continuous
  VERTICAL gradient in {fill_color}. The TOP portion represents remaining
  charge; the bottom portion is the depleted part.
- The silhouette must be widest near the top, or of constant width.
```

### 7.5. Thư viện `{vessel_prompt}`

Mỗi vessel × mỗi bảng màu = một design mới. Đây là cách nhân số lượng mà không cần đổi code.

| Hướng | Vessel |
|---|---|
| `up` | ly boba có nắp, chai soda, lon nước ngọt, hộp sữa giấy, bình giữ nhiệt, ống nghiệm, nhiệt kế, lọ thuốc, bình Erlenmeyer, đèn lava, tủ lạnh mini, thang máy, bình xăng, chậu xương rồng, lọ mứt, tên lửa, ngọn hải đăng, robot đứng, bể cá đứng |
| `right` | pin AA nằm, thanh chocolate, khúc sushi, xe buýt, toa tàu, ống kem đánh răng, bút chì, sâu bướm, chú lười nằm trên cành, cá koi, bánh mì hotdog, tàu ngầm |
| `down` | nến đang cháy, đồng hồ cát, kem ốc quế đang tan, bình nước văn phòng, cột băng đang chảy |

---

## 8. Prompt C — Cặp `emoji` + `battery` đồng bộ

Hai asset này được vẽ chồng lên nhau trên status bar. Nếu lệch tông màu hoặc lệch độ dày nét,
kết quả trông nghiệp dư ngay lập tức. Vì vậy **không mô tả bằng chữ để ép đồng bộ — dùng reference image.**

Quy trình 2 bước:

**Bước 1** — tạo `emoji` bằng Prompt A (§6). Duyệt đạt rồi mới sang bước 2.

**Bước 2** — gọi lại model, đính kèm ảnh vừa tạo làm reference:

```
[attach: emoji.png                          as reference image 1]
[attach: 2-3 approved battery images        as reference images 2-4]

{STYLE_PREAMBLE}

Create a battery vessel that visually belongs to the SAME character set as
reference image 1. Match EXACTLY the color palette, outline weight, shading
style, and highlight treatment of reference image 1. Match the rendering
style of reference images 2-4.

The vessel casing may carry a subtle motif borrowed from that character
({motif}), but the character itself must NOT appear anywhere on the vessel.

{CRITICAL GEOMETRY block — copy verbatim from the matching section in §7}
```

Số reference tối ưu là **3–5**. Trên 8 thì model bắt đầu loãng và style trôi.

---

## 9. Model và tham số

| Giai đoạn | Model | Lý do |
|---|---|---|
| Style bible (~20 ảnh đầu) | **Nano Banana Pro** — `gemini-3-pro-image` | ~$0.134/ảnh, bám prompt hình học tốt nhất; chỉ dùng 20 lần |
| Batch sản xuất chính | **Nano Banana 2** — `gemini-3.1-flash-image` | ~$0.067 @1K, **Batch API giảm 50%**, nhận tới 14 reference image |
| Asset cần alpha sạch tuyệt đối | **Ideogram 3.0** — `/v1/ideogram-v3/generate-transparent` | Sinh alpha **native** lúc render, không phải remove background hậu kỳ |
| Scale >500 asset, style khoá cứng | **FLUX.2 [pro]/[flex]** + LoRA (fal / Replicate) | LoRA train từ 20–30 ảnh đã duyệt |

Lưu ý vận hành:

- Quy trình rẻ nhất: generate hàng loạt ở **512px** để chọn bố cục, rồi mới upscale bản thắng lên 1K/2K.
- `rendering_speed=FLASH` của Ideogram **không hỗ trợ** transparent — sẽ trả 400. Dùng `TURBO` hoặc `BALANCED`.
- Output Gemini có nhúng **SynthID** (watermark vô hình). Không ảnh hưởng chất lượng, không cản trở
  thương mại, và thực ra có lợi: nó là bằng chứng bạn tự tạo chứ không copy.

### 9.1. License — đọc kỹ trước khi dùng

- **FLUX.2 [dev] có license non-commercial.** Tự host weight `dev` để tạo asset bán trong app có IAP
  là **vi phạm**. Muốn dùng thương mại phải qua API `[pro]`/`[flex]` hoặc mua commercial license từ BFL.
- Gemini và Ideogram (tier trả phí) cho phép dùng output thương mại. **Tự đọc lại ToS tại thời điểm chạy** —
  điều khoản đổi thường xuyên.
- Ở Mỹ, ảnh do AI tạo hoàn toàn thường **không được bảo hộ copyright**. Đối thủ copy lại của bạn thì
  bạn khó kiện. Muốn có quyền thì cần công đoạn chỉnh sửa thật của con người lên trên output.

### 9.2. Provenance log — bắt buộc

Lưu cho **mỗi** asset: prompt đầy đủ, seed, model ID, timestamp, sha256 của file.
Nếu sau này có ai claim, đây là bằng chứng tạo lập độc lập mạnh nhất bạn có thể có.

---

## 10. Cổng QA tự động

Model sai hình học khoảng 20–30% số lần. Không thể duyệt bằng mắt 900 ảnh, nên bước này **bắt buộc**.

### 10.1. Kiểm tra hình học và alpha

```python
from PIL import Image

def check_geometry(img: Image.Image, direction: str):
    """Ném AssertionError nếu asset battery không tương thích renderer."""
    img = img.convert("RGBA")
    W, H = img.size
    mask = img.getchannel("A").point(lambda v: 255 if v > 10 else 0)
    bb = mask.getbbox()
    assert bb, "anh rong hoan toan"
    x0, y0, x1, y1 = bb
    tol_v, tol_h = H * 0.02, W * 0.02
    ar = (x1 - x0) / (y1 - y0)

    if direction in ("up", "down"):
        assert y0 <= tol_v,     f"ho {y0/H:.0%} phia tren"
        assert y1 >= H - tol_v, f"ho {(H-y1)/H:.0%} phia duoi"
        assert ar < 1.0,        f"vat the nam ngang (W/H={ar:.2f}) nhung direction={direction}"
    else:
        assert x0 <= tol_h,     f"ho {x0/W:.0%} ben trai"
        assert x1 >= W - tol_h, f"ho {(W-x1)/W:.0%} ben phai"
        assert ar > 1.4,        f"vat the dung doc (W/H={ar:.2f}) nhung direction={direction}"

    hist = img.getchannel("A").histogram()
    opaque = sum(hist[200:]) / (W * H)
    assert 0.20 <= opaque <= 0.75, f"do phu {opaque:.0%} ngoai dai 20-75%"
```

### 10.2. Kiểm tra fill đơn điệu — bắt lỗi "thắt đáy"

Đây là phép thử duy nhất bắt được hình dạng thóp lại ở đầu fill, thứ mà bbox không phát hiện ra.

```python
def check_fill_profile(img: Image.Image, direction: str):
    """Mo phong fill: dien tich sang phai tang deu theo muc pin."""
    img = img.convert("RGBA")
    W, H = img.size
    a = img.getchannel("A").point(lambda v: 1 if v > 10 else 0)
    px = a.load()

    if direction in ("up", "down"):
        line = [sum(px[x, y] for x in range(W)) for y in range(H)]
        if direction == "up":
            line = line[::-1]              # duyet tu day len
    else:
        line = [sum(px[x, y] for y in range(H)) for x in range(W)]
        if direction == "left":
            line = line[::-1]              # duyet tu phai sang

    peak = max(line)
    assert peak > 0, "khong co pixel dac"

    head = line[: max(1, len(line) // 10)]           # 10% dau tien cua huong fill
    assert sum(head) / len(head) >= peak * 0.30, \
        "vat the thop lai o dau fill — muc pin thap se gan nhu vo hinh"

    # Khe ho nho giua than pin va dau cuc la binh thuong (~3-4% truc).
    # Chi loai khi doan rong du dai de nguoi dung thay muc pin "dung hinh".
    run = worst = 0
    for v in line:
        run = run + 1 if v == 0 else 0
        worst = max(worst, run)
    assert worst <= len(line) * 0.05, \
        f"silhouette dut doan {worst/len(line):.0%} truc — muc pin trong doan nay se khong doi"
```

### 10.3. Kiểm tra asset `emoji`

```python
def check_emoji(img: Image.Image):
    img = img.convert("RGBA")
    W, H = img.size
    bb = img.getchannel("A").point(lambda v: 255 if v > 10 else 0).getbbox()
    x0, y0, x1, y1 = bb
    assert (x1 - x0) >= W * 0.90 and (y1 - y0) >= H * 0.90, "chua tight-crop"

    hist = img.getchannel("A").histogram()
    opaque = sum(hist[200:]) / (W * H)
    assert 0.15 <= opaque <= 0.80, f"do phu {opaque:.0%} ngoai dai 15-80%"

    # doc duoc o kich thuoc that tren status bar
    tiny = img.resize((24, 24), Image.LANCZOS)
    assert len(tiny.convert("RGB").getcolors(4096) or []) >= 6, \
        "mat het chi tiet khi thu nho ve 24px"
```

### 10.4. Kiểm tra sạch metadata

Nếu dùng kỹ thuật green-screen thay vì alpha native, kiểm tra thêm màu chroma sót lại.

```python
import struct

def check_clean(raw: bytes):
    """PNG khong duoc chua chunk van ban / EXIF / timestamp."""
    assert raw[:8] == b"\x89PNG\r\n\x1a\n"
    off, dirty = 8, []
    while off < len(raw):
        ln = struct.unpack(">I", raw[off:off+4])[0]
        typ = raw[off+4:off+8]
        if typ in (b"tEXt", b"iTXt", b"zTXt", b"eXIf", b"tIME"):
            dirty.append(typ.decode())
        off += 12 + ln
        if typ == b"IEND":
            break
    assert not dirty, f"con metadata: {dirty}"
```

---

## 11. Composite `photo` và `thumbnail`

Preview phải khớp chính xác với thứ overlay dựng ra. Tỉ lệ dưới đây dẫn xuất từ renderer:
viên pin vẽ ở `h * 0.70` chiều cao status bar, nhân vật vẽ ở `emojiSizeDp` mặc định 24dp
trên status bar cao ~24–28dp → nhân vật **to hơn viên pin khoảng 1.35 lần**, cùng tâm.

```python
from PIL import Image

CANVAS = 1080
BATTERY_H_RATIO = 0.60   # chieu cao vien pin so voi canvas
EMOJI_TO_BATTERY = 1.35  # nhan vat / vien pin — bam theo emojiSizeDp = 24

def build_photo(battery: Image.Image, emoji: Image.Image) -> Image.Image:
    canvas = Image.new("RGBA", (CANVAS, CANVAS), (0, 0, 0, 0))
    cx = cy = CANVAS // 2

    bh = int(CANVAS * BATTERY_H_RATIO)
    bw = int(bh * battery.width / battery.height)
    b = battery.resize((bw, bh), Image.LANCZOS)
    canvas.alpha_composite(b, (cx - bw // 2, cy - bh // 2))

    eh = int(bh * EMOJI_TO_BATTERY)
    ew = int(eh * emoji.width / emoji.height)
    e = emoji.resize((ew, eh), Image.LANCZOS)
    canvas.alpha_composite(e, (cx - ew // 2, cy - eh // 2))
    return canvas

def build_thumbnail(photo: Image.Image) -> Image.Image:
    return photo.resize((200, 200), Image.LANCZOS)
```

### 11.1. Sinh manifest

Giữ **nguyên tên field** của schema hiện tại thì không phải sửa dòng Kotlin nào —
chỉ cần trỏ `CONTENT_API_BASE_URL` trong `app/build.gradle` sang CDN mới.

```json
{
  "id": 1024,
  "name": "Boba Mint",
  "category_id": 3,
  "category_slug": "drinks",
  "is_premium": false,
  "emoji_is_premium": false,
  "battery_is_premium": false,
  "fill_direction": "up",
  "assets": {
    "thumbnail": "emoji-batteries/drinks/thumbnails/boba-mint.webp",
    "photo":     "emoji-batteries/drinks/photos/boba-mint.webp",
    "battery":   "emoji-batteries/drinks/batteries/boba-mint.webp",
    "emoji":     "emoji-batteries/drinks/emojis/boba-mint.webp"
  }
}
```

`fill_direction` là trường mới. Entry không khai báo → renderer mặc định `up`.

---

## 12. Chi phí và quy trình

Với Nano Banana 2 @1K qua Batch API (~$0.034/ảnh), giả định tỉ lệ reject 2.5×:

| Quy mô | Số lần gọi API | Chi phí |
|---|---|---|
| 100 design (MVP) | ~500 | ~$17 |
| 300 design | ~1.500 | ~$50 |
| 900 design (thay full) | ~4.500 | ~$155 |

Cộng ~$5 cho style bible bằng Nano Banana Pro. **Nút thắt là QA và thẩm mỹ, không phải tiền API.**

Lộ trình:

1. **Style bible** — 20 ảnh, chọn 1 hướng, khoá preamble §4. Bước này quyết định app đẹp hay xấu, đừng vội.
2. **Dựng pipeline** — generate → QA gate §10 → composite §11 → manifest → upload. Chạy thử 30 design,
   cắm thật vào app và xem trên status bar ở các mức 5/25/50/75/100%.
3. **Batch 200–300 design** phủ hết category, ưu tiên category traffic cao nhất trước.
4. **Mở rộng** chỉ khi đã xác nhận retention không giảm.

Đừng cố thay đủ 898 ngay. Phần lớn traffic tập trung vào vài chục design top;
200 design chất lượng cao và đồng bộ ăn đứt 900 design tạp nham.

---

## 13. Checklist trước khi upload

Mỗi design phải qua **toàn bộ** danh sách này.

**An toàn IP**
- [ ] Không nhân vật có bản quyền, không người thật, không trademark sự kiện
- [ ] `display_name` và `category_slug` không chứa tên IP
- [ ] Phép thử người lạ (§3.1): không ai gọi được tên nhân vật có sẵn

**Hình học `battery`**
- [ ] `check_geometry()` pass với đúng `fill_direction` đã khai báo
- [ ] `check_fill_profile()` pass — không thóp ở đầu fill, silhouette liền mạch
- [ ] Đã tight-crop, tỉ lệ khớp hướng (1:2 dọc / 2:1 ngang)
- [ ] Không bóng đổ, không chữ, không số, không tia sét

**Hình học `emoji`**
- [ ] `check_emoji()` pass — tight-crop, đọc được ở 24px
- [ ] Không bệ đỡ, không bóng, không chi tiết mảnh dưới 3px

**Đồng bộ**
- [ ] `emoji` và `battery` cùng bảng màu, cùng độ dày nét, cùng hướng rim light
- [ ] Đã xem thử composite ở 5 / 25 / 50 / 75 / 100% và mức sáng tăng đơn điệu

**Kỹ thuật**
- [ ] `check_clean()` pass — không metadata sót
- [ ] Xuất WebP lossless, `photo` và `thumbnail` sinh bằng script (không phải AI)
- [ ] Đã ghi provenance log (§9.2)

---

## 14. Ví dụ đầy đủ — pack "Football GOAT"

Yêu cầu gốc: *"tôi cần generate emoji và battery riêng cho Messi"*.

**Bước 0 — chuyển đổi an toàn.** Không vẽ Messi. Chuyển từ *người* sang *biểu tượng*:
dê chibi (GOAT = greatest of all time) đeo băng đội trưởng. Giữ được intent ASO
mà không đụng tên hay khuôn mặt ai. Không dùng chuỗi "Messi" ở bất kỳ đâu trong metadata.

**Bước 1 — `emoji`** (Prompt A, §6):

```
{STYLE_PREAMBLE}

SUBJECT: A chibi baby goat with cream-white fur and tiny curved horns,
wearing a plain white captain armband, hugging a round soccer ball,
tiny cleats, proud confident smile.

COMPOSITION:
- One single character, centered, facing the viewer, cheerful expression.
- Tightly cropped: the character fills 96% of the frame with only a 2%
  transparent margin on every side.
- Upright, roughly symmetrical pose. No props extending beyond the
  character silhouette. No base, no platform, no pedestal.
- No shadow of any kind. Fully transparent background, clean alpha channel.

OUTPUT: 1024x1024, square, PNG with transparency.
```

**Bước 2 — `battery`** (Prompt C, §8 + geometry §7.2, chọn `right` cho giống pin hệ thống).
Nhớ điều kiện tiên quyết ở §1.1: hướng `right` chỉ chạy đúng **sau khi** đã patch renderer theo §1.2.
Chưa patch thì đổi sang §7.1 (`up`).

```
[attach: goat_emoji.png as reference image 1]
[attach: 3 approved battery images from this pack as references 2-4]

{STYLE_PREAMBLE}

Create a battery vessel that visually belongs to the SAME character set as
reference image 1. Match EXACTLY the color palette, outline weight, shading
style, and highlight treatment of reference image 1.

The vessel casing is stitched like a soccer ball with subtle hexagon panels.
The goat character must NOT appear anywhere on the vessel.

CRITICAL GEOMETRY — follow exactly:
- The object lies HORIZONTALLY and is centered vertically.
- Its leftmost point TOUCHES the very left edge of the canvas.
- Its rightmost point TOUCHES the very right edge of the canvas.
- The object spans 100% of the canvas width, edge to edge, with zero
  horizontal padding.
- Its interior is filled from left to right with a smooth continuous
  HORIZONTAL gradient in fresh grass green, uniform along its whole
  length — no bubbles, no floating objects, no icons inside the fill.
- The silhouette height must stay roughly constant along its length.
- If it has a terminal nub or cap, place it at the RIGHT end.
- No text, no numbers, no percent sign, no lightning bolt.
- No drop shadow, no ground shadow, no reflection, no background.
- Fully transparent background, clean alpha channel.

OUTPUT: 1536x768, aspect ratio 2:1, PNG with transparency.
```

**Bước 3 — QA:** `check_geometry(img, "right")`, `check_fill_profile(img, "right")`, `check_clean(raw)`.

**Bước 4 — manifest:**

```json
{
  "id": 2001,
  "name": "Football GOAT",
  "category_slug": "sports",
  "fill_direction": "right",
  "is_premium": false,
  "assets": {
    "thumbnail": "emoji-batteries/sports/thumbnails/football-goat.webp",
    "photo":     "emoji-batteries/sports/photos/football-goat.webp",
    "battery":   "emoji-batteries/sports/batteries/football-goat.webp",
    "emoji":     "emoji-batteries/sports/emojis/football-goat.webp"
  }
}
```

---

## 15. Nếu cần phá quy tắc

Không tự ý đổi ràng buộc hình học ở §1 — nó dẫn xuất trực tiếp từ `OverlayBatteryView.drawBatteryCell()`.
Muốn đổi thì phải sửa renderer trước, rồi cập nhật tài liệu này trong **cùng** thay đổi đó.

Không tự ý nới quy tắc IP ở §3. Nêu rõ lý do và xin xác nhận người dùng.
