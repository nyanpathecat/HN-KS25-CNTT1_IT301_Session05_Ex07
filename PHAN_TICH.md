# Phân tích lỗi: bỏ món khỏi giỏ hàng

## 1. Chạy tay `pop(0)` trên `["A", "B", "C"]`

Trạng thái đầu: `_size = 3`, `_data = ["A", "B", "C"]`, `moves = 0`.

| Bước | j | Việc làm | `_data` | `moves` | `_size` |
|---|---|---|---|---|---|
| lấy giá trị | – | `value = _data[0]` = `"A"` | `["A", "B", "C"]` | 0 | 3 |
| dịch 1 | 0 | `_data[0] = _data[1]` | `["B", "B", "C"]` | 1 | 3 |
| dịch 2 | 1 | `_data[1] = _data[2]` | `["B", "C", "C"]` | 2 | 3 |
| kết thúc vòng | – | `range(0, 3 - 1)` dừng ở j = 1 | `["B", "C", "C"]` | 2 | **3** |

Kết quả: trả về `"A"`, nhưng `_size` vẫn là 3 nên `items()` cho `["B", "C", "C"]` — giỏ không ngắn đi và `"C"` xuất hiện hai lần.

Các bước còn thiếu so với đặc tả `pop(i)` (dồn `n − i − 1` tham chiếu rồi giảm size và xóa tham chiếu ô cuối):

1. `self._size -= 1` — không giảm kích thước logic.
2. `self._data[self._size] = None` (sau khi đã giảm) — không bỏ tham chiếu thừa ở ô cuối, ô đó vẫn giữ `"C"` và bị đếm là phần tử hợp lệ.

Vòng dịch `for j in range(index, self._size - 1)` là đúng, đủ `n − i − 1` lần; lỗi nằm hoàn toàn ở hai bước cuối bị thiếu.

## 2. Vì sao lần `pop()` đầu tiên trả đúng `"Chè"` nhưng giỏ vẫn còn `"Chè"`

Với `pop()` mặc định `index = -1`, `_normalize_index` đổi thành 4, `value = _data[4] = "Chè"` — nên giá trị trả về **đúng**, vì đọc `_data` trước khi dịch.

Nhưng `range(4, 5 - 1) = range(4, 4)` rỗng nên không có lần dịch nào; rồi `_size` không được giảm. Giỏ vẫn là `_size = 5`, `_data = ["Phở bò", "Trà đá", "Bánh mì", "Trà đá", "Chè"]`, nên `items()` vẫn in ra `"Chè"` ở cuối. Nói cách khác: `pop` lấy được món nhưng **không hề xóa** nó — món cuối "còn sống" hai lần (một lần vừa trả về, một lần vẫn nằm trong giỏ).

## 3. Chạy tay `remove("Trà đá")` (mã hiện tại)

Giỏ sau hai lần pop (do `pop` chưa giảm size): `_size = 5`, `_data = ["Trà đá", "Bánh mì", "Trà đá", "Chè", "Chè"]`, `checks = 0`, `moves = 0`.

`range(self._size)` được tính **một lần** lúc vào vòng lặp là `range(5)`, nên j chạy 0 → 4 bất kể bên trong có xóa hay không.

| Vòng | j | `_data[j]` | So sánh | Hành động | `_data` sau vòng | `_size` | `checks` | `moves` |
|---|---|---|---|---|---|---|---|---|
| 1 | 0 | `"Trà đá"` | khớp | `pop(0)`: dịch j' = 0..3 | `["Bánh mì", "Trà đá", "Chè", "Chè", "Chè"]` | 5 | 1 | 4 |
| 2 | 1 | `"Trà đá"` | khớp | `pop(1)`: dịch j' = 1..3 | `["Bánh mì", "Chè", "Chè", "Chè", "Chè"]` | 5 | 2 | 7 |
| 3 | 2 | `"Chè"` | không khớp | – | không đổi | 5 | 3 | 7 |
| 4 | 3 | `"Chè"` | không khớp | – | không đổi | 5 | 4 | 7 |
| 5 | 4 | `"Chè"` | không khớp | – | không đổi | 5 | 5 | 7 |

Kết quả `items()` = `['Bánh mì', 'Chè', 'Chè', 'Chè', 'Chè']`, `len` = 5 — đúng như Console của mã cũ.

Vì sao vòng lặp không dừng sau lần khớp đầu:

- Trong `if` chỉ gọi `self.pop(j)`, **không có `return`/`break`**, nên sau khi xóa xong vòng lặp vẫn chạy tiếp.
- `pop` cũ không giảm `_size`, nên `range(self._size)` cũ vẫn đúng và j tăng tiếp, quét cả những ô đã bị nhân bản.
- Vì các phần tử phía sau đã dồn lên, `"Trà đá"` thứ hai rơi vào chỉ số 1 đang chờ được xét → bị xóa thêm lần nữa. Mỗi lần xóa lại dồn `"Chè"` lên và nhân bản nó, nên giỏ thành toàn `"Chè"`.
- Không có `raise ValueError` ở cuối hàm, nên khi không tìm thấy món thì hàm im lặng kết thúc.

## 4. Hai món trùng liền nhau

Giả sử `pop` đã đúng, nhưng `remove` vẫn không dừng sau lần khớp đầu. Với giỏ `["Trà đá", "Trà đá", "Chè"]`, `_size = 3`:

- j = 0: khớp → `pop(0)`, giỏ thành `["Trà đá", "Chè"]`, `_size = 2`; `"Trà đá"` thứ hai dồn về chỉ số 0 — **chỉ số đã đi qua**.
- Vòng lặp (biên `range(3)` tính từ đầu) đi tiếp j = 1 (`"Chè"`), j = 2 (`None` hoặc ô cũ) — không khớp, nên lần này chỉ mất một ly.
- Nhưng với giỏ `["Trà đá", "Trà đá", "Chè", "Trà đá"]`: j = 0 khớp → giỏ `["Trà đá", "Chè", "Trà đá"]`, `_size = 3`; j = 1 là `"Chè"`; j = 2 là `"Trà đá"` (món thứ ba) → **khớp và bị xóa luôn**, kết quả `["Trà đá", "Chè"]`: mất **hai** ly thay vì một.
- Đồng thời `"Trà đá"` dồn về chỉ số 0 bị bỏ qua; nếu nó đứng ngay sau món khớp và là món cần xét tiếp thì lần khớp đó bị mất dấu.

Hệ quả nghiệp vụ: khách bị xóa mất món chưa trả tiền (hoặc bị tính thiếu), số món sai; nếu vòng lặp chạy tới chỉ số ≥ `_size` mới còn có thể đọc ô `None`/ô cũ và so sánh sai. Vì vậy sau khi `pop(j)` thành công phải `return` ngay.

## 5. `checks`, `moves`; Big-O

Với giỏ `n` món, `remove` gọi trên một món:

| Món ở | checks | moves | Ghi chú |
|---|---|---|---|
| đầu | 1 | `n − 1` | khớp ngay, dồn toàn bộ phần còn lại |
| cuối | `n` | 0 | phải quét hết mới khớp, không có gì để dồn |
| không có | `n` | 0 | quét hết rồi `raise ValueError("không tìm thấy món")` |

Ví dụ kiểm chứng: giỏ `["Phở", "Trà", "Trà", "Chè"]` bỏ `"Trà"` → `checks = 2`, `moves = 2`.

Big-O:

- `pop(i)`: `O(n − i − 1)` thời gian (xấu nhất `O(n)` khi `i = 0`, `O(1)` khi lấy món cuối), bộ nhớ thêm `O(1)`.
- `remove(value)`: `O(n)` thời gian (tối đa `n` lượt so sánh + tối đa `n − 1` lượt dịch), bộ nhớ thêm `O(1)`.

## 6. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| Giỏ một món `["A"]`, gọi `pop()` | trả `"A"`, `items() == []`, `len == 0`, `_data[0] is None` | đúng |
| `pop()` trên giỏ rỗng `[]` | `IndexError("Chỉ số ngoài phạm vi phần tử")`, giỏ vẫn `[]`, `len == 0` | đúng (do `_normalize_index` chặn trước khi sửa `_data`) |
| Hai món trùng liền nhau `["Phở", "Trà", "Trà", "Chè"]`, `remove("Trà")` | `["Phở", "Trà", "Chè"]`, `len == 3`, `checks == 2`, `moves == 2` | đúng (dừng ngay sau lần khớp đầu) |
| Bỏ món không có: `["Phở"]`, `remove("Cơm")` | `ValueError("không tìm thấy món")`, giỏ giữ nguyên `["Phở"]`, `checks == 1`, `moves == 0` | đúng |

Ngoài ra, kịch bản trong `__main__` cho kết quả:

```plaintext
Lấy món cuối: Chè | giỏ: ['Phở bò', 'Trà đá', 'Bánh mì', 'Trà đá']
Lấy món đầu: Phở bò | giỏ: ['Trà đá', 'Bánh mì', 'Trà đá']
Bỏ một Trà đá: ['Bánh mì', 'Trà đá'] | số món: 2
Bỏ Cơm tấm: không tìm thấy món
```
