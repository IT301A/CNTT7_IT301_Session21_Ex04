# Phân tích lỗi: báo giá kỳ lưu trú theo giá từng đêm

## 1. Mảng cộng dồn hiện tại và mảng đúng
Với `nightly = [800, 800, 950, 1200, 1200, 800, 750]` (độ dài `7`):
- **Mảng hiện tại (`build_prefix` cũ):** `[800, 1600, 2550, 3750, 4950, 5750, 6500]` (độ dài `7`, thiếu `0` ở đầu).
- **Mảng đúng:** `[0, 800, 1600, 2550, 3750, 4950, 5750, 6500]` (độ dài `8`, `prefix[0] = 0`).
- **Điểm khác nhau:** Mảng cũ bị **lệch chỉ số (off-by-one)** do không khởi tạo `prefix = [0]`: `prefix_cu[k]` thực chất là tổng `k + 1` đêm đầu (từ đêm `0` đến đêm `k`), và mảng ngắn hơn 1 phần tử so với đặc tả `len(nightly) + 1`.

## 2. stay_total(prefix, 2, 5) đang cộng những đêm nào
- Trên mảng cũ, `prefix_cu[5] - prefix_cu[2] = 5750 - 2550 = 3200`.
- Vì `prefix_cu[5]` là tổng 6 đêm đầu (`nightly[0..5]`) và `prefix_cu[2]` là tổng 3 đêm đầu (`nightly[0..2]`), phép trừ này thực chất cộng các đêm ở chỉ số **`3, 4, 5`** (`1200 + 1200 + 800 = 3200`) thay vì các đêm `2, 3, 4` (`950 + 1200 + 1200 = 3350`).

## 3. IndexError khi đặt cả tuần; ví dụ đúng do may mắn
- **Nhận 0, trả 7 gây `IndexError`:** `stay_total` truy cập `prefix[7]`. Mảng cũ chỉ có độ dài `7` (chỉ số hợp lệ `0..6`), nên `prefix[7]` vượt biên.
- **Nhận 0, trả 1 ra đúng `800`:** Trên mảng cũ, `prefix_cu[1] - prefix_cu[0] = 1600 - 800 = 800` (thực chất là `nightly[0] + nightly[1] - nightly[0] = nightly[1]`, trùng giá trị với `nightly[0]` vì `nightly[0] == nightly[1] == 800`).
- **Nếu đêm 1 đổi thành `950`:** Dòng đó sẽ in `Nhận 0, trả 1: 2 đêm, 950 nghìn đồng` (sai tiền vì lấy nhầm giá đêm 1 thay vì đêm 0, và vẫn thừa 1 đêm).

## 4. Lỗi số đêm
- Dòng **`nights = checkout - checkin + 1`** trong `report()` làm số đêm bị thừa 1.
- Khách nhận `2`, trả `5` ở các đêm **`2, 3, 4`** (tổng cộng `5 - 2 = 3` đêm; đêm trả phòng `5` không tính).

## 5. Chạy tay sau khi sửa
Mảng đúng: `prefix = [0, 800, 1600, 2550, 3750, 4950, 5750, 6500]`.
- `stay_total(prefix, 5, 6)`: trừ **`prefix[6] - prefix[5]`** = `5750 - 4950` = **`800`**.
- `stay_total(prefix, 0, 7)`: trừ **`prefix[7] - prefix[0]`** = `6500 - 0` = **`6500`**.

## 6. 10.000 lượt báo giá trên 365 đêm
- **Cộng lại từ đầu mỗi lượt (trường hợp xấu nhất):** mỗi lượt có thể cộng tối đa ~`365` đêm → khoảng `10.000 × 365 ≈ 3.650.000` phép cộng (chính xác tối đa `10.000 × 364 = 3.640.000` nếu đoạn dài nhất là `364`).
- **Dùng mảng cộng dồn:** chỉ cần `365` phép cộng một lần khi dựng `prefix`, sau đó mỗi lượt báo giá chỉ tốn `1` phép trừ (`10.000` phép trừ).

## 7. Độ phức tạp
- `build_prefix(nightly)`: thời gian $O(n)$ với $n = \text{len(nightly)}$.
- `stay_total(prefix, checkin, checkout)`: thời gian $O(1)$.
- Bộ nhớ phụ của mảng cộng dồn: $O(n)$ (list dài $n + 1$).

## 8. Bộ dữ liệu thử

| Nhận, trả | Kết quả mong đợi (cộng tay) | Kết quả sau khi sửa |
|---|---|---|
| (0, 1) — Một đêm đầu tuần | 800 | 800 |
| (3, 4) — Một đêm cuối tuần | 1200 | 1200 |
| (0, 7) — Cả tuần | 6500 | 6500 |
| (6, 7) — Đêm cuối cùng | 750 | 750 |
| (2, 4) — Hai đêm khác giá | 2150 | 2150 |