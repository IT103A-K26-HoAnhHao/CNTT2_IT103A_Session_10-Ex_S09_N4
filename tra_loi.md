## Kết quả đo ba thẻ số liệu (`.stat-card`)

### 1. Bề rộng và chiều cao của ba thẻ

* **Ở 390 px:**
  * **Thẻ 1 (126 loài cá nước ngọt):** rộng `171 px`, cao `109.2 px`
  * **Thẻ 2 (2 lần cho cá ăn mỗi ngày):** rộng `171 px`, cao `109.2 px`
  * **Thẻ 3 (1 bể chạm tay, xuống dòng):** rộng `358 px`, cao `86.8 px`
* **Ở 1280 px:**
  * **Cả 3 thẻ nằm trên cùng một hàng:** mỗi thẻ rộng `405.3 px`, cao `86.8 px`

### 2. Vì sao hai thẻ cùng hàng cao bằng nhau mà không phải đặt `height`?

Trong Flexbox, thuộc tính `align-items` có giá trị mặc định là `stretch`. Do đó, các phần tử con (`.stat-card`) nằm trên cùng một dòng sẽ tự động kéo giãn theo trục phụ (trục dọc) để bằng với chiều cao của thẻ cao nhất trong hàng đó mà không cần khai báo `height` cố định.
