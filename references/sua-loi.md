# Sửa lỗi thường gặp

| Lỗi | Nguyên nhân hay gặp | Cách sửa |
|---|---|---|
| Mặt nhân vật đổi giữa các cảnh | Không có ảnh tham chiếu, hoặc dùng tờ nhiều góc mờ; anchor bị viết lại khác chữ | Làm lại thẻ nhân vật 3 ảnh nền xám; đính kèm cả chính diện + nghiêng; dán anchor y nguyên; bớt tính từ cảm xúc lên mặt |
| Áo / phụ kiện đổi | Anchor tả trang phục chung chung ("casual outfit") | Tả màu + chất vải + kiểu + chi tiết nhận diện; đính kèm ảnh toàn thân; thêm "same outfit as reference" |
| Da trông nhựa, quá mịn | Nền trắng, từ "beautiful, flawless, 8K" | Nền xám; thêm "natural skin texture, visible pores, no retouching"; bỏ từ rỗng |
| Bối cảnh vỡ khi đổi góc | Chỉ tả phòng bằng chữ | Làm thẻ bối cảnh 3 ảnh; đính kèm góc gần nhất; giữ hướng nguồn sáng trong prompt |
| Nền sau lưng sai khi quay ngược | Thiếu ảnh ngược 180° | Tạo ảnh ngược 180°, ghi rõ "reverse angle, window now on frame right" |
| Đồ vật đổi vị trí, xa gần lung tung | Thiếu ảnh nhìn từ trên xuống | Tạo ảnh top-down; trong prompt ghi vị trí tương đối ("table in the centre, sofa near the right windows") |
| Ảnh "đẹp nhưng nhạt", giống mọi ảnh AI | Từ rỗng (cinematic, 8K, masterpiece) | Thay bằng tiêu cự + ánh sáng có hướng + loại phim; thêm từng lớp, so kết quả |
| Video nhân vật biến dạng, tay méo | Nhồi nhiều hành động; chuyển động nhanh | 1 hành động chậm; máy tĩnh hoặc push-in chậm; negative "deformed hands, morphing" |
| Máy quay lung tung | Không ghi chuyển động máy | Luôn ghi 1 chuyển động máy cụ thể, hoặc "static locked-off camera" |
| Xuất hiện chữ / logo lạ | Mô hình tự thêm | Thêm "no text, no logo, no watermark"; với biển hiệu cần chữ thì ghi chữ chính xác trong ngoặc kép |
| Ánh sáng nhảy giữa cảnh | Mỗi cảnh tả ánh sáng một kiểu | Dùng chung một câu ánh sáng cho cả bối cảnh; chỉ đổi phía khi góc máy đổi |

Quy tắc sửa: mỗi lần chỉ đổi **một** yếu tố rồi tạo lại, để biết yếu tố nào gây lỗi.
