# Phân tích lỗi: trung bình trượt lượt tìm kiếm

## 1. Chạy tay mã hiện tại (k = 3)

Với `counts = [40, 55, 70, 120, 90, 60, 30, 85]`, trước vòng lặp `total = 40 + 55 + 70 = 165` (tổng đúng cửa sổ `[0..2]`).

| i | counts[i] | total sau vòng | Tổng đúng của cửa sổ |
|---|---|---|---|
| 3 | 120 | 285 | 245 (`55 + 70 + 120`) |
| 4 | 90 | 375 | 280 (`70 + 120 + 90`) |
| 5 | 60 | 435 | 270 (`120 + 90 + 60`) |
| 6 | 30 | 465 | 180 (`90 + 60 + 30`) |
| 7 | 85 | 550 | 175 (`60 + 30 + 85`) |

## 2. Lỗi làm tổng chỉ tăng

- Dòng `total += counts[i]` chỉ cộng giờ mới vào mà không trừ giờ cũ ra, trái với **bước 3** của giải thuật ("cộng giờ mới và trừ giờ vừa ra khỏi cửa sổ").
- Ở vòng `i = 3`, giờ vừa ra khỏi cửa sổ cần trừ đi là `counts[0] = 40`. Sửa đúng là `total += counts[i] - counts[i - k]`.

## 3. Vì sao k = 8 vẫn đúng

- Khi `k = 8 = len(counts)`, `range(8, 8)` rỗng nên vòng lặp `for` không chạy lần nào; hàm trả về `[sum(counts[:8])] = [550]` (`550 / 8 = 68.8`).
- Điều này cho thấy kiểm thử không thể chỉ thử trường hợp đặc biệt `k = n` mà phải thử cả `k < n` (cửa sổ thật sự trượt) và các biên `k > n`, `k <= 0`.

## 4. k lớn hơn số giờ

- Với `k = 9`, mã hiện tại lấy `sum(counts[:9]) = 550` và không chạy vòng `for`, trả về `[550]` → `moving_average` chia cho `9` thành `61.1`.
- Theo đặc tả, khi `k > len(counts)` phải trả về `[]`.
- Trả `[]` hợp lý hơn báo lỗi vì chưa đủ dữ liệu (như dãy rỗng hoặc mới có ít giờ) là tình huống bình thường trên giao diện biểu đồ: trả `[]` giúp in `(không đủ dữ liệu)` thay vì dừng chương trình.

## 5. k = 0

- Lỗi `ZeroDivisionError: division by zero` phát sinh ở hàm **`moving_average`** tại phép chia `total / k`.
- Cần kiểm tra và báo `ValueError("k phải lớn hơn 0")` ngay đầu `window_sums` để chặn đầu vào sai sớm trước khi tính toán và dùng thống nhất ở mọi nơi gọi `window_sums` hay `moving_average`.

## 6. Chạy tay sau khi sửa (k = 3)

- Sáu tổng cửa sổ: `[165, 245, 280, 270, 180, 175]` (trung bình: `55.0, 81.7, 93.3, 90.0, 60.0, 58.3`).
- Trung bình cao nhất là **`93.3`** (tổng `280 / 3`), rơi vào **3 giờ `2, 3, 4`** (`70, 120, 90`).

## 7. Số phép tính và độ phức tạp

Với `n = 200.000` giờ và `k = 50.000` (có `150.001` cửa sổ):
- **Tính lại từ đầu mỗi cửa sổ:** tốn khoảng $150{,}001 \times 49{,}999 \approx 7{,}5 \times 10^9$ phép cộng → độ phức tạp $O(n \cdot k)$.
- **Cửa sổ trượt:** cửa sổ đầu tốn `49.999` phép cộng, `150.000` cửa sổ sau mỗi bước tốn `1` phép cộng + `1` phép trừ → tổng khoảng $350{,}000$ phép tính → độ phức tạp $O(n)$.

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| `k = 1` trên `counts` mẫu | `[40, 55, 70, 120, 90, 60, 30, 85]` | `[40, 55, 70, 120, 90, 60, 30, 85]` |
| `k = n` (`k = 8`) trên `counts` mẫu | `[550]` | `[550]` |
| `k = n + 1` (`k = 9`) trên `counts` mẫu | `[]` | `[]` |
| Dãy rỗng `[]`, `k = 3` | `[]` | `[]` |
| `k = 0` trên `counts` mẫu | `ValueError: k phải lớn hơn 0` | `Lỗi: k phải lớn hơn 0` |
