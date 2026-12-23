# Phân tích lỗi: gộp lịch nhiều bến

## 1. Chạy tay mã hiện tại với ba bến

Đầu vào:
- `schedules[0] = mien_dong = ["05:30", "09:15", "22:00"]`
- `schedules[1] = mien_tay = ["06:00", "13:00"]`
- `schedules[2] = an_suong = ["07:00", "10:30", "23:00"]`

Ban đầu: `result = schedules[0] = ["05:30", "09:15", "22:00"]`.
Vòng lặp: `for k in range(1, len(schedules) - 1):` $\rightarrow$ `range(1, 2)` $\rightarrow$ chỉ có `k = 1`.

| `k` | Hai list đem trộn | `result` sau vòng |
|---|---|---|
| `1` | `["05:30", "09:15", "22:00"]` và `["06:00", "13:00"]` | `["05:30", "06:00", "09:15", "13:00", "22:00"]` |

- Bến **`an_suong` (`schedules[2]`)** không bao giờ được trộn vì `range(1, 3 - 1)` dừng ở `1` (chỉ số `len(schedules) - 1 = 2` bị bỏ qua).

## 2. Các giá trị `k` theo số bến

Với `range(1, len(schedules) - 1)`:

| Số bến (`len(schedules)`) | Biểu thức | Các giá trị `k` | Bến bị bỏ sót |
|---|---|---|---|
| `1` | `range(1, 0)` | *(không có)* | Không bỏ sót nhưng không tạo list mới |
| `2` | `range(1, 1)` | *(không có)* | `schedules[1]` |
| `3` | `range(1, 2)` | `1` | `schedules[2]` |
| `4` | `range(1, 3)` | `1, 2` | `schedules[3]` |

## 3. Lỗi làm đổi lịch gốc

- Khi chỉ có **một bến**, `range(1, 0)` rỗng nên vòng lặp không chạy và `merge` không được gọi lần nào. Hàm trả thẳng `result = schedules[0]` (cùng tham chiếu với biến `only` ở ngoài).
- Khi bảng điện tử gọi `board.append("21:00")`, nó thêm trực tiếp vào đối tượng list `only`, làm lịch gốc của bến bị đổi theo.
- Khi có từ **hai bến trở lên** (sau khi sửa vòng lặp), `merge` luôn được gọi ít nhất 1 lần và trả về một đối tượng list **mới**, nên `board` và các list bến không còn dùng chung tham chiếu.

## 4. Lỗi ngày nghỉ lễ và giá trị khởi đầu đúng

- Dòng gây `IndexError` ngày nghỉ lễ (`schedules = []`) là **`result = schedules[0]`**.
- **Giá trị khởi đầu đúng:** **`result = []`**, rồi duyệt **mọi** bến `for schedule in schedules: result = merge(result, schedule)`:
  1. Nếu `schedules` rỗng: vòng lặp không chạy, trả về `[]` (không lỗi `IndexError`).
  2. Nếu có 1 bến: gọi `merge([], schedules[0])`, trả về **list mới** (không sửa lịch gốc `only`).
  3. Nếu có nhiều bến: duyệt hết mọi bến từ đầu tới cuối, không bỏ sót bến cuối cùng.

## 5. Các lần gọi `merge` sau khi sửa

Với ba bến `mien_dong = ["05:30", "09:15", "22:00"]`, `mien_tay = ["06:00", "13:00"]`, `an_suong = ["07:00", "10:30", "23:00"]`:

1. `merge([], ["05:30", "09:15", "22:00"])` $\rightarrow$ **`0` phép so sánh** (một bên rỗng) $\rightarrow$ `["05:30", "09:15", "22:00"]`.
2. `merge(["05:30", "09:15", "22:00"], ["06:00", "13:00"])` $\rightarrow$ **`4` phép so sánh** (`05:30<=06:00`, `09:15<=06:00`, `09:15<=13:00`, `22:00<=13:00`) $\rightarrow$ `["05:30", "06:00", "09:15", "13:00", "22:00"]`.
3. `merge(["05:30", "06:00", "09:15", "13:00", "22:00"], ["07:00", "10:30", "23:00"])` $\rightarrow$ **`7` phép so sánh** (`05:30<=07:00`, `06:00<=07:00`, `09:15<=07:00`, `09:15<=10:30`, `13:00<=10:30`, `13:00<=23:00`, `22:00<=23:00`) $\rightarrow$ `["05:30", "06:00", "07:00", "09:15", "10:30", "13:00", "22:00", "23:00"]`.

**Tổng:** $0 + 4 + 7 = \mathbf{11}$ phép so sánh.

## 6. Số phép so sánh của trộn lần lượt

Với $k$ bến, mỗi bến $m$ chuyến, lần trộn thứ $t$ ($t = 2..k$) trộn list dài $(t - 1)m$ với list dài $m$, tốn nhiều nhất $tm - 1$ phép so sánh.

Tổng nhiều nhất:
$$\sum_{t=2}^{k} (tm - 1) = m\left(\frac{k(k+1)}{2} - 1\right) - (k - 1)$$

- Với $k = 3, m = 50$: $50(6 - 1) - 2 = \mathbf{248}$ phép so sánh.
- Với $k = 30, m = 50$: $50(465 - 1) - 29 = 23.200 - 29 = \mathbf{23.171}$ phép so sánh.

## 7. So với nối rồi Merge sort

Gọi tổng số chuyến là $N = k \cdot m$:
- **Trộn lần lượt:** tốn $O(k^2 \cdot m) = O(k \cdot N)$.
- **Nối mọi list rồi gọi Merge sort:** tốn **$O(N \log N) = O(km \log(km))$**.
- **Khi nào cách nối rồi Merge sort tốt hơn:** Khi số bến $k$ lớn (cụ thể khi $k$ lớn hơn $\log_2(km)$), vì lúc đó $O(N \log N)$ tăng chậm hơn nhiều so với $O(k \cdot N)$. Ngược lại khi $k$ nhỏ (như 2–3 bến), trộn lần lượt đơn giản và ít tốn chi phí hơn.

## 8. Bộ dữ liệu thử

| Trường hợp | Dữ liệu (`schedules`) | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|---|
| Không bến | `[]` | `[]` | `[]` |
| Một bến | `[["08:00", "20:00"]]` (thêm `"21:00"` vào bản trả về) | Trả `["08:00", "20:00"]`; list gốc không đổi | Đạt như mong đợi |
| Hai bến | `[["06:00"], ["05:00"]]` | `["05:00", "06:00"]` | `["05:00", "06:00"]` |
| Có bến rỗng ở giữa | `[[], ["06:00"], []]` | `["06:00"]` | `["06:00"]` |
