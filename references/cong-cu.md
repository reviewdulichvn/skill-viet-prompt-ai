# Ghi chú theo công cụ

Các công cụ đổi phiên bản liên tục. Ghi chú dưới đây là cách viết an toàn chung; khi người dùng hỏi về giới hạn cụ thể mới nhất, tra web (hoặc `models_list` / `models_get` của Higgsfield nếu đã kết nối) rồi mới khẳng định.

## Chung
- Viết tiếng Anh, câu đầy đủ, mô tả như chỉ đạo quay phim. Không dồn hàng chục từ khoá rời bằng dấu phẩy.
- Prompt ảnh: 60–150 từ là vừa. Prompt video: 40–120 từ.
- Có ô đính kèm ảnh tham chiếu thì luôn dùng: nhân vật (chính diện + nghiêng), bối cảnh (góc gần nhất với cảnh đang làm).
- Có ô negative prompt thì điền: `extra fingers, deformed hands, morphing face, changing outfit, text, watermark, logo, extra people, flickering`.

## Tạo ảnh
| Công cụ | Lưu ý |
|---|---|
| Midjourney | Tham số cuối prompt: `--ar 9:16`, `--style raw` (bớt "làm đẹp"), `--cref <url>` giữ nhân vật / `--oref` (bản mới), `--sref` giữ phong cách. Không cần câu "keep…". |
| Flux / Flux Kontext | Hiểu câu dài tự nhiên tốt. Kontext sửa ảnh theo lệnh: "Change only X, keep everything else identical". |
| GPT Image (ChatGPT) | Hiểu chỉ dẫn dài, chữ trên ảnh tốt. Đính kèm ảnh tham chiếu và nói rõ "use the attached person as the exact same character". |
| Nano Banana / Gemini Image | Mạnh sửa ảnh giữ nhân vật, ghép nhiều ảnh tham chiếu. Viết lệnh dạng "Using image 1 as the character and image 2 as the room, create…". |
| Higgsfield (Soul, các model ảnh) | Có preset phong cách và nhân vật lưu sẵn (Soul ID). Chọn preset rồi vẫn ghi tiêu cự/ánh sáng/phim. |

## Tạo video
| Công cụ | Lưu ý |
|---|---|
| Kling | Image-to-video ổn định nhất khi có ảnh đầu (và ảnh cuối). Có ô negative prompt. Chuyển động máy nên ghi rõ đầu câu. |
| Veo (Google Flow) | Hỗ trợ âm thanh và thoại: ghi thoại trong ngoặc kép kèm người nói, ghi tiếng nền. "Ingredients" để đưa nhân vật/bối cảnh tham chiếu. |
| Sora | Hiểu kịch bản dài, nhiều nhịp. Vẫn nên 1 hành động chính/cảnh để giữ nhất quán. |
| Runway | Image-to-video + điều khiển máy; dùng tham chiếu nhân vật. Prompt ngắn, tập trung chuyển động. |
| Hailuo / MiniMax | Có lệnh máy trong ngoặc vuông kiểu `[Push in]`, `[Pan left]` ở bản mới. |
| Higgsfield | Nhiều preset chuyển động máy đặt tên sẵn (crash zoom, dolly, orbit…): chọn preset, prompt chỉ cần tả chủ thể + môi trường. Connector hiện tại là **chỉ đọc**: Claude xem được model, số dư, kết quả cũ, không tạo được. Muốn tạo trực tiếp phải thêm connector đầy đủ (https://higgsfield.ai/mcp?tab=claude). |

## Khi không rõ công cụ
Viết dạng trung tính (mẫu ở `mau-prompt.md`), thêm 1 dòng: "Nếu dùng Midjourney thêm `--ar 9:16 --style raw`; nếu công cụ có ô negative thì dán dòng negative chung."
