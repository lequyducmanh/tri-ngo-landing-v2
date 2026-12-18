# Tri Ngộ – Landing page (bản ảnh toàn màn hình, nền trắng ngà)

Landing page cho chương trình 1 ngày Hà Nội – Chùa Địa Tạng Phi Lai Tự – Hà Nội, do CLB Phật tử Địa Tạng Phi Lai Tự cùng Tri Ngộ tổ chức.
Bản dựng lại từ [tri-ngo-landing](https://github.com/lequyducmanh/tri-ngo-landing), theo phong cách tạp chí du lịch: ảnh chùa toàn màn hình tự chuyển cảnh, số lớn chữ có chân, hàng thẻ kính mờ ở đáy; nội dung bên dưới trên nền trắng ngà.

- Trang chính: `index.html` (HTML/CSS/JS thuần, không cần build)
- Ảnh: `images/`
- Logo hoa sen – mái chùa (vector): `tri-ngo-logo.svg` (nâu, cho nền sáng), `tri-ngo-logo-sang.svg` (ngà, cho nền ảnh)

## Bảng màu (lấy từ ảnh hoa trước hiên gỗ)

| Biến | Màu | Dùng cho |
|---|---|---|
| `--wood-900` | `#1B120C` | Nền nâu gỗ |
| `--wood-700` | `#4A2C1C` | Gỗ cửa |
| `--tile` | `#B8714C` | Ngói đất nung |
| `--leaf-500` | `#5B9A3A` | Lá xanh – nút chính, mục đang chọn |
| `--bud` | `#BCCB7E` | Nụ non – icon, nhãn phụ |
| `--petal` | `#F5F3EC` | Cánh hoa trắng – chữ |
| `--pollen` | `#E8C64A` | Nhụy vàng – giờ, giá, điểm nhấn |

## Ghi chú
- Danh sách chuyến trong form tự tính 4 Chủ nhật tới, bỏ chuyến đã qua 12:00 trưa thứ Sáu (giờ chốt danh sách).
- Form chưa gửi dữ liệu về đâu: khi bấm gửi, trang soạn sẵn tin nhắn giữ chỗ để khách sao chép và gửi qua Zalo.

## Cần cập nhật trước khi quảng bá
- Số Zalo, hotline, fanpage (đang để trong ngoặc vuông)
- Nối form với nơi nhận dữ liệu (Google Form, Zalo OA…) nếu muốn nhận đăng ký tự động
- Thay các ảnh có watermark bằng ảnh tự chụp

Xem trực tuyến: https://lequyducmanh.github.io/tri-ngo-landing-v2/
