# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 05
- **Họ tên: Nguyễn Quỳnh Chi**
- **Lớp: CNTT2**
- **Link repository: https://github.com/chiqn2k8elsa-cyber/HN-H26-CNTT2_GDWeb_H01**
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini): ChatGPT**
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng: https://chatgpt.com/share/6b35c45c-bab8-83ec-abef-148e2c8f143e**

## 4.7. Responsive mobile-first

> Chấm trực tiếp trên file codenhi/css/style.css.

- [x] Ảnh co giãn
- [x] Khối thẻ 1 / 2 / 2 thẻ mỗi hàng
- [x] Cột bên xếp dưới/trên nội dung dưới 1024px, cùng hàng từ 1024px

## 4.8. Phản biện CSS do AI viết (file ai_goi_y.css)

| Lỗi | Dòng mã gây lỗi | Hậu quả (ở bề rộng nào, thấy gì) | Cách sửa |
|---|---|---|---|
| 1 | height: 300px; | Ở mọi bề rộng, ảnh có thể bị méo do chiều cao cố định, không giữ đúng tỉ lệ. | Đổi thành height: auto; và max-width: 100%; |
| 2 | .layout { flex-direction: row; } và @media (min-width: 1024px) { flex-direction: column; } | Dưới 1024px bố cục vẫn nằm ngang, từ 1024px lại xếp dọc. Ngược với yêu cầu đề bài. Sidebar cũng không đúng vị trí và kích thước. | Mặc định dùng column, từ 1024px đổi thành row. Đặt sidebar rộng 100% dưới 1024px và 280px từ 1024px. |
| 3 | @media (min-width: 768) và .card | Thiếu px khiến truy vấn media không hợp lệ, thẻ phim không chuyển thành 2 cột ở màn hình từ 768px. Ngoài ra, cần dùng đúng tên class .movie-card nếu đó là class trong HTML. | Sửa thành @media (min-width: 768px) và dùng .movie-card. Bổ sung flex-basis: 30% từ 1024px. |

## 4.9. Kiểm chứng bằng DevTools

### Số đo trang chủ của bạn (DevTools, chế độ thiết bị)

| Bề rộng | Số thẻ trên hàng đầu | Chiều rộng thẻ đầu tiên (px) | Trang có cuộn ngang không |
|---|---|---|---|
| 390px | 1 | 351.35px | Không |
| 768px | 2 | 331.775px | Không |
| 1280px | 2 | 403.2px | Không |

Nếu số đo khác yêu cầu ở Mục 4.7, ghi chỗ sai và nguyên nhân:

Trang web hiển thị đúng số thẻ theo từng kích thước màn hình và không bị cuộn ngang. Đáp ứng yêu cầu responsive của đề bài