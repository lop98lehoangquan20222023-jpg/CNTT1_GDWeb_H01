# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 04
- **Họ tên:**Lê Hoàng Quân
- **Lớp:**CNTT1
- **Link repository:**
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):**Claude
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:**https://claude.ai/share/3215968a-d9eb-4581-9581-79ccbc2608e1

## 4.7. Responsive mobile-first

> Chấm trực tiếp trên file nhipkhoe/css/style.css.

- [x] Ảnh co giãn
- [x] Khối thẻ 1 / 2 / 4 thẻ mỗi hàng
- [x] Header xếp dọc dưới 768px, một hàng từ 768px
- [x] Ô thống kê xếp dọc dưới 768px, cùng hàng từ 768px

## 4.8. Phản biện CSS do AI viết (file ai_goi_y.css)

| Lỗi | Dòng mã gây lỗi | Hậu quả (ở bề rộng nào, thấy gì) | Cách sửa |
|---|---|---|---|
| 1 | `img { width: 100%; height: 300px; }` | Ở mọi bề rộng: ảnh bị ép cao 300px nên méo, không giữ tỉ lệ. Ví dụ banner (tỉ lệ gốc 3:1) ở 320px gần như thành hình vuông, ở 1400px bị dẹt thành 4:1. Ảnh nhỏ hơn khung còn bị kéo giãn. | `img { max-width: 100%; height: auto; }` |
| 2 | `@media (min-width: 768)` | Thiếu đơn vị `px` nên cả khối bị bỏ qua. Từ 768px trở lên, header và ô thống kê vẫn xếp dọc. Từ 768px đến 1023px, mỗi hàng vẫn chỉ có 1 thẻ. | `@media (min-width: 768px)` |
| 3 | `@media (min-width: 1024px)` đặt trước `@media (min-width: 768)` | Lỗi này đang bị lỗi 2 che đi. Khi đã thêm `px`, từ 1024px cả hai truy vấn cùng đúng, `flex-basis: 48%` viết sau ghi đè `23%`, nên chỉ có 2 thẻ mỗi hàng thay vì 4. | Đặt khối `768px` trước, khối `1024px` sau. |

## 4.9. Kiểm chứng bằng DevTools

### Số đo trang chủ của bạn (DevTools, chế độ thiết bị)

| Bề rộng | Số thẻ trên hàng đầu | Chiều rộng thẻ đầu tiên (px) | Trang có cuộn ngang không |
|---|---|---|---|
| 390px | 1 | ≈ 359 | Không |
| 768px | 2 | ≈ 339 | Không |
| 1280px | 4 | ≈ 271 | Không |

Nếu số đo khác yêu cầu ở Mục 4.7, ghi chỗ sai và nguyên nhân:

(Viết 1-2 câu – xoá dòng này)
