# Mẫu prompt

Thay phần `{...}`. Giữ nguyên thứ tự các khối.

## A. Thẻ nhân vật

### A1. Đoạn anchor (viết 1 lần, dán y nguyên mọi nơi)
Đủ 6 nhóm: tuổi + giới + dáng · mặt · tóc · da · trang phục (màu + chất liệu + kiểu, từ trên xuống) · phụ kiện / dấu hiệu nhận diện.

```
{CHAR_A}: a {28}-year-old Vietnamese {man}, {slim build, 1.72 m}, {oval face, thin double eyelids, straight nose, small mole under left eye}, {short black textured hair with a soft fringe}, {warm light-tan skin with natural texture}, wearing {an oversized charcoal-black crewneck sweatshirt with a small white chest print, loose olive-brown corduroy trousers, white canvas sneakers}, {thin silver ring on right index finger}
```

### A2. Ba ảnh tham chiếu (nền xám, đèn studio đều)
```
[Toàn thân] Full-body reference photo of {CHAR_A anchor}. Standing straight, arms relaxed, facing camera, entire body from head to shoes visible. Plain neutral mid-grey seamless studio background, soft even diffused lighting, no harsh shadows. 50mm lens, f/8, eye-level. Natural skin texture, true fabric texture and folds. Aspect ratio 2:3.

[Cận chính diện] Close-up frontal portrait reference of {CHAR_A anchor}. Head and shoulders, looking straight into the lens, neutral expression, mouth closed. Plain neutral mid-grey background, soft even studio light from front, 85mm lens, f/8. Visible pores and natural skin detail, no retouching, no makeup look. Aspect ratio 1:1.

[Cận nghiêng] Close-up exact 90-degree side profile reference of {CHAR_A anchor}, facing left. Head and shoulders, clear nose bridge and jawline silhouette, ear visible. Plain neutral mid-grey background, soft even studio light, 85mm lens, f/8. Natural skin detail. Aspect ratio 1:1.
```
Ghi chú tiếng Việt: dùng nền **xám**, không nền trắng; không làm tờ nhiều góc. Tạo vài lần, chọn bộ 3 ảnh cùng một khuôn mặt.

## B. Thẻ bối cảnh

### B1. Đoạn anchor
Đủ: loại không gian + kích thước · tường / sàn / trần (chất liệu, màu) · cửa chính ở đâu · nguồn sáng chính ở đâu (hướng, giờ trong ngày) · 3–5 đồ vật mốc và vị trí tương đối · không khí.

```
{SET_1}: a {spacious industrial loft apartment, about 10 x 14 m}, {exposed dark concrete ceiling with black track lights, warm wooden plank floor, textured grey plaster walls}, {floor-to-ceiling black-framed windows along the entire right wall overlooking a night city skyline}, {main entrance: a dark wooden door in the far-left corner}, {a long wooden dining table with six chairs in the centre, a grey fabric sofa with a knitted throw near the windows, tall bookshelves on the back wall, a tripod floor lamp beside the sofa}, {evening, warm 2700K interior lamps mixed with cool blue city light from the windows}
```

### B2. Ba ảnh tham chiếu (không có người)
```
[Rộng chéo] Wide establishing interior photo of {SET_1 anchor}. Camera placed in one corner of the room shooting diagonally across, showing the main entrance and the main light source (windows) in one frame. 24mm lens, f/8, eye-level 1.5 m, deep focus. No people. Aspect ratio 16:9.

[Trên xuống] Top-down overhead view of {SET_1 anchor}, like an architectural floor plan photographed from the ceiling, showing exact positions and distances between all furniture. Orthographic-looking straight-down camera, even exposure. No people. Aspect ratio 1:1.

[Ngược 180°] Reverse-angle wide interior photo of {SET_1 anchor}, camera rotated 180 degrees from the establishing shot, looking back toward the wall behind the main subject's usual position. Same lighting, same time of day, same furniture. 24mm lens, f/8, eye-level. No people. Aspect ratio 16:9.
```
Ghi chú tiếng Việt: ảnh ngược 180° giúp giữ đúng nền sau lưng nhân vật khi quay đối diện. Cảnh khó (cầu thang, ban công) thì thêm góc riêng.

## C. Prompt ảnh cho cảnh (khung đầu)
```
{CHAR_A anchor}, {hành động cụ thể + biểu cảm}, {vị trí trong SET_1: e.g. sitting at the near end of the long wooden table, windows on his right}. {SET_1 anchor}. {Khung hình: medium close-up, eye-level, rule of thirds, subject on left third}. Shot on {35mm lens, f/2.0, shallow depth of field}. {Ánh sáng: soft side light from the windows on the right, warm practical lamp rim light from behind, 2700K/6500K mixed}. {Film: Kodak Vision3 500T look, subtle grain, gentle halation on highlights}. Aspect ratio {9:16}.
Reference images: CHAR_A front + profile, SET_1 {establishing / reverse}.
```

## D. Prompt video (ảnh → video)
```
{Chuyển động chủ thể có nhịp: He slowly looks up from the laptop, pauses, then gives a small tired smile}. {Máy: slow push-in from medium to close-up over the whole shot}. {Môi trường: city lights flicker softly through the window, faint steam rises from a coffee cup}. Duration {5}s.
Keep the character's face, hairstyle and outfit exactly as in the reference. Keep the room layout, props and lighting unchanged. No new objects, no text, no extra people, no morphing.
{Âm thanh (nếu hỗ trợ): quiet room tone, distant city traffic, soft keyboard clicks.}
```
Quy tắc: 1 hành động chính + 1 chuyển động máy. Hành động mô tả bằng động từ chậm, có thứ tự ("then", "pauses"). Thoại ngắn ≤ 1 câu/5 giây và ghi trong ngoặc kép nếu công cụ hỗ trợ lời nói.

## E. Ví dụ hoàn chỉnh (2 cảnh)

**Ý tưởng:** Cô gái trẻ nhận thư từ quê trong căn hộ nhỏ ở Đà Nẵng, 9:16, chân thực.

Anchor nhân vật:
```
LAN: a 24-year-old Vietnamese woman, petite, 1.58 m, soft round face, gentle almond eyes, small natural lips, shoulder-length straight black hair tucked behind her right ear, light warm skin with natural texture, wearing a loose cream linen button-up shirt with sleeves rolled to the elbows and high-waisted light-blue denim jeans, barefoot, thin red string bracelet on left wrist
```
Anchor bối cảnh:
```
HOME: a small bright studio apartment in Da Nang, about 4 x 6 m, white-painted walls, pale terracotta tile floor, one large window with thin white curtains on the left wall facing the morning sun, a low wooden table with a ceramic teapot near the window, a single bed with light-green sheets against the back wall, a potted monstera in the right corner, morning 9 a.m.
```
Cảnh 1 — ảnh:
```
LAN: [dán anchor], standing just inside the front door, holding a handwritten paper envelope with both hands, surprised soft expression. HOME: [dán anchor]. Medium-wide shot, eye-level, window on the left of frame. Shot on 35mm lens, f/2.8. Soft morning side light from the left window through thin curtains, warm 4500K, gentle shadows. Kodak Portra 400 look, fine grain, soft pastel colours. Aspect ratio 9:16.
```
Cảnh 1 — video:
```
She slowly turns the envelope over, reads the handwriting, then presses it gently to her chest. Static camera, very subtle handheld breathing. Curtains sway slightly in the breeze. Duration 5s. Keep the character's face, hairstyle and outfit exactly as in the reference. Keep the room layout, props and lighting unchanged. No new objects, no text, no extra people, no morphing.
```
Cảnh 2 — ảnh (góc ngược, nền sau lưng là cửa):
```
LAN: [dán anchor], sitting cross-legged at the low wooden table by the window, unfolding the letter, eyes glistening. HOME: [dán anchor]. Close-up, slightly high angle, reverse angle so the window is now on the right of frame and the front door is softly blurred behind her. Shot on 85mm lens, f/1.8. Same soft morning window light, now from frame right, warm 4500K. Kodak Portra 400 look, fine grain. Aspect ratio 9:16.
Reference images: LAN front + profile, HOME reverse 180°.
```
