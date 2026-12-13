---
name: viet-prompt-ai
description: "Viết prompt tạo ẢNH và tạo VIDEO bằng AI theo phương pháp chống lỗi xuyên cảnh: dựng bộ tham chiếu trước (thẻ nhân vật 3 ảnh toàn thân / cận chính diện / cận nghiêng trên nền xám; thẻ bối cảnh 3 ảnh góc rộng chéo / nhìn từ trên xuống / ngược 180°), dùng đoạn mô tả cố định dán y nguyên vào mọi cảnh, và thay từ rỗng (8K, siêu nét, điện ảnh) bằng thông số máy quay thật (tiêu cự, ánh sáng, loại phim). Ra prompt tiếng Anh kèm giải thích tiếng Việt, chỉnh theo công cụ (Higgsfield, Kling, Veo, Sora, Runway, Hailuo, Midjourney, Flux, GPT Image, Nano Banana…). Dùng khi người dùng nói: /viet-prompt-ai, viết prompt ảnh, viết prompt video, prompt AI, prompt Midjourney / Kling / Veo / Higgsfield, làm phim AI, phim ngắn AI, nhân vật nhất quán, giữ nhân vật không đổi mặt, giữ bối cảnh, lỗi xuyên cảnh, ảnh tham chiếu, storyboard AI, phân cảnh AI, image to video, chất ảnh điện ảnh."
---

# Viết prompt ảnh & video AI — chống lỗi xuyên cảnh

Trả lời tiếng Việt, xưng em gọi bác. **Prompt viết bằng tiếng Anh** để dán vào công cụ; mỗi prompt kèm 1 dòng tiếng Việt giải thích.

Nguồn phương pháp: phân tích một reel hướng dẫn làm phim AI (2026-12-13). Skill chỉ lấy phương pháp, không chép tên kênh, hình, lời.

## 0. Ba luật gốc (luôn áp dụng)

1. **Nhân vật: 3 ảnh, không dùng tờ nhiều góc.** Tờ 8–10 góc làm mô hình video rối và mỗi góc mờ vì độ phân giải bị chia nhỏ. Chỉ cần: **toàn thân** (trang phục, tỉ lệ) · **cận chính diện** (ngũ quan) · **cận nghiêng 90°** (sống mũi, đường hàm). **Nền xám trung tính**, không nền trắng: giữ chất da thật và cách ánh sáng rơi lên vải.
2. **Bối cảnh: dựng bộ ảnh nhiều góc trước khi làm video.** Chỉ tả bằng chữ thì mô hình tự bịa và cảnh vỡ khi đổi góc. Cần: **góc rộng chéo** từ một góc phòng (thấy cửa chính + nguồn sáng chính) · **nhìn từ trên xuống** như sơ đồ mặt bằng (giữ khoảng cách đồ vật) · **ngược 180°** (giữ đúng nền sau lưng khi quay ngược về nhân vật). Cảnh phức tạp thì thêm góc trên nền 3 ảnh này.
3. **Chất ảnh: thông số vật lý, không từ rỗng.** Cấm: `8K, 4K, ultra HD, hyper-detailed, masterpiece, best quality, cinematic quality, award-winning, stunning`. Thay bằng: **tiêu cự** + **ánh sáng** (hướng, độ mềm, nhiệt độ màu, nguồn) + **loại phim / tông màu**. Mỗi lớp thêm vào là chất ảnh đổi rõ.

Luật phụ của skill:
4. **Đoạn mô tả cố định (anchor).** Mỗi nhân vật và mỗi bối cảnh có một đoạn tiếng Anh cố định, **dán y nguyên từng chữ** vào mọi prompt. Không diễn đạt lại, không thêm bớt tính từ giữa các cảnh.
5. **Mỗi prompt một hành động, một chuyển động máy.** Video AI hỏng khi nhồi nhiều việc trong một cảnh 5–10 giây.
6. **Không IP / người thật:** không tên người nổi tiếng, nhân vật có bản quyền, logo, thương hiệu, tên phim để "bắt chước phong cách". Tả bằng đặc điểm. Bản đồ Việt Nam phải có Hoàng Sa, Trường Sa (Việt Nam); gọi Biển Đông.

## 1. Quy trình

### Bước 1 — Hỏi đủ trước khi viết (gộp 1 lần, có giá trị mặc định)
- Ý tưởng / kịch bản / sản phẩm cần quảng bá.
- **Công cụ** tạo ảnh và tạo video (mặc định: viết dạng trung tính dùng được nhiều nơi). Xem `references/cong-cu.md`.
- Tỉ lệ khung (mặc định 9:16 cho reel), số cảnh / thời lượng.
- Phong cách: chân thực điện ảnh (mặc định), hoạt hình 3D, anime, minh hoạ…
- Đã có ảnh nhân vật / bối cảnh thật chưa (có thì dùng làm tham chiếu, bỏ bước tạo).

Người dùng nói "cứ làm" thì dùng mặc định, ghi rõ mặc định đã chọn.

### Bước 2 — Bộ tham chiếu (Reference Pack)
Viết theo mẫu ở `references/mau-prompt.md` mục A, B:
- **Thẻ nhân vật** cho từng nhân vật: đoạn anchor + 3 prompt ảnh (toàn thân / cận chính diện / cận nghiêng).
- **Thẻ bối cảnh** cho từng địa điểm: đoạn anchor + 3 prompt ảnh (rộng chéo / trên xuống / ngược 180°).
- **Thẻ đạo cụ** nếu có vật quan trọng xuất hiện nhiều cảnh (sản phẩm, xe, con vật).

Nhắc người dùng: tạo xong bộ tham chiếu, chọn ảnh ưng nhất, rồi mới sang cảnh. Ảnh tham chiếu kém thì mọi cảnh sau đều kém.

### Bước 3 — Bảng phân cảnh
Bảng: `# | thời lượng | nội dung | khung hình | góc máy | chuyển động máy | nhân vật | bối cảnh (góc tham chiếu nào)`. Nối cảnh theo luật 180° (giữ hướng nhìn), xen cảnh rộng – trung – cận.

### Bước 4 — Prompt từng cảnh
Mỗi cảnh ra 2 prompt, theo `references/mau-prompt.md` mục C, D:
- **Prompt ảnh (khung đầu):** theo thứ tự cố định:
  `[chủ thể = anchor nhân vật] + [hành động, biểu cảm] + [bối cảnh = anchor bối cảnh] + [khung hình, góc máy] + [tiêu cự, khẩu độ] + [ánh sáng] + [phim / tông màu] + [tỉ lệ]`
  Ghi kèm: "đính kèm ảnh tham chiếu: nhân vật X (chính diện + nghiêng), bối cảnh Y (góc …)".
- **Prompt video (ảnh → video):**
  `[chuyển động chủ thể, có nhịp] + [chuyển động máy + tốc độ] + [thay đổi môi trường: gió, khói, ánh sáng] + [thời lượng] + [câu giữ nhất quán] + [âm thanh nếu công cụ hỗ trợ]`
  Câu giữ nhất quán chuẩn: `Keep the character's face, hairstyle and outfit exactly as in the reference. Keep the room layout, props and lighting unchanged. No new objects, no text, no extra people.`

Tra thông số ở `references/thong-so.md` — chọn từ bảng, không tự nghĩ từ rỗng.

### Bước 5 — Tự kiểm trước khi gửi
- [ ] Không còn từ trong danh sách cấm (luật 3).
- [ ] Anchor dán giống nhau từng chữ ở mọi cảnh (so bằng mắt).
- [ ] Mỗi cảnh có đủ tiêu cự + ánh sáng + phim/tông.
- [ ] Mỗi prompt video chỉ 1 hành động chính + 1 chuyển động máy.
- [ ] Hướng nguồn sáng giống nhau giữa các cảnh cùng bối cảnh (cửa sổ bên trái thì luôn bên trái, trừ cảnh ngược 180° thì sang phải).
- [ ] Không tên người thật, thương hiệu, phim có bản quyền.
- [ ] Độ dài hợp công cụ (xem `references/cong-cu.md`).

## 2. Đầu ra

Gửi trong chat theo thứ tự: mặc định đã chọn → Bộ tham chiếu → Bảng phân cảnh → Prompt từng cảnh (mỗi prompt trong một khối code để bác bấm sao chép) → 3 mẹo sửa nếu kết quả lỗi (xem `references/sua-loi.md`).

Dự án dài (từ 6 cảnh) thì ghi thêm ra file `prompt_<tên-dự-án>.md` trong thư mục làm việc để dùng lại.

## 3. File tham khảo

| File | Mở khi |
|---|---|
| `references/mau-prompt.md` | **Luôn đọc.** Mẫu thẻ nhân vật, thẻ bối cảnh, prompt ảnh, prompt video, một ví dụ hoàn chỉnh |
| `references/thong-so.md` | Chọn tiêu cự, khẩu độ, ánh sáng, loại phim, tông màu, góc máy, chuyển động máy |
| `references/cong-cu.md` | Người dùng nêu công cụ cụ thể: cú pháp, độ dài, cách đính kèm tham chiếu |
| `references/sua-loi.md` | Người dùng báo kết quả lỗi (đổi mặt, đổi áo, cảnh vỡ, chuyển động lạ, chữ méo) |
