# Kết quả đo ô nhập tìm kiếm (N3)

## Bề rộng ô nhập (`.search-form input`)
- Ở 390 px: 227 px
- Ở 1280 px: 1117 px

## Giải thích số đo
- Vùng nội dung của `.search-form` bằng chiều rộng khung nhìn trừ `padding` của `main` (`32 px`), `border` của `.search-form` (`2 px`) và `padding` của `.search-form` (`24 px`), tức `332 px` ở 390 px và `1222 px` ở 1280 px.
- Phần còn lại sau khi trừ `2 × gap` (`16 px`), nhãn "Đĩa" (`~26 px`) và nút "Tìm" (`~63 px`) được giao trọn cho ô nhập nhờ `flex: 1; min-width: 0;`, không có bề rộng cố định.

## Đối chiếu
- Ở cả 390 px và 1280 px, mép phải của nút "Tìm" trùng khít với mép phải vùng nội dung màu xanh lam của biểu mẫu `.search-form` trong DevTools, cuối dòng không còn khoảng trống.
