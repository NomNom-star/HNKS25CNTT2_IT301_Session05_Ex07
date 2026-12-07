# Phân tích lỗi: bỏ món khỏi giỏ hàng

## 1. Chạy tay pop(0) trên ["A", "B", "C"]

Khởi tạo `Basket(["A", "B", "C"])`: `_data = ['A', 'B', 'C']`, `_size = 3`.

Chạy `pop(0)` trên mã hiện tại:
- `_normalize_index(0)` trả về `0`; lưu `value = 'A'`.
- Vòng dịch `for j in range(0, 2)`:
  - `j = 0`: `_data[0] = _data[1]` -> `_data = ['B', 'B', 'C']`, `moves = 1`.
  - `j = 1`: `_data[1] = _data[2]` -> `_data = ['B', 'C', 'C']`, `moves = 2`.
- Kết thúc vòng dịch: `_data = ['B', 'C', 'C']`, `_size = 3`.

Các bước còn thiếu:
1. Giảm `self._size` đi `1` (`self._size -= 1`) để số món còn `2`.
2. Đặt ô cuối vừa bỏ trống về `None` (`self._data[self._size] = None` sau khi giảm `_size`, hoặc `self._data[self._size - 1] = None` trước khi giảm) để không giữ tham chiếu thừa `'C'` tại `_data[2]`.

## 2. Vì sao "Chè" vẫn trong giỏ

Ở lần gọi `basket.pop()` đầu tiên (mặc định `index = -1`), `_normalize_index(-1)` tính ra `4`, nên `value = self._data[4]` lấy đúng `'Chè'` để trả về. Vòng lặp `range(4, 4)` rỗng nên không dịch phần tử nào. Tuy nhiên, vì `pop()` không giảm `self._size` (vẫn là `5`) và không gán `self._data[4] = None`, nên khi `basket.items()` duyệt `range(self._size)` (`0..4`), phần tử `'Chè'` ở chỉ số `4` vẫn nằm trong phạm vi đọc và vẫn hiện trong giỏ.

## 3. Chạy tay remove("Trà đá") (mã hiện tại)

Trạng thái đầu (sau hai lần `pop` trên mã hiện tại): `_size = 5`, `_data = ['Trà đá', 'Bánh mì', 'Trà đá', 'Chè', 'Chè']`.
Vòng lặp `for j in range(self._size):` duyệt `j = 0, 1, 2, 3, 4`:

| j | _size | _data sau vòng |
|---|---|---|
| 0 | 5 | `['Bánh mì', 'Trà đá', 'Chè', 'Chè', 'Chè']` (khớp tại `j = 0`, gọi `pop(0)`) |
| 1 | 5 | `['Bánh mì', 'Chè', 'Chè', 'Chè', 'Chè']` (khớp ly thứ hai vừa dồn lên `j = 1`, gọi `pop(1)`) |
| 2 | 5 | `['Bánh mì', 'Chè', 'Chè', 'Chè', 'Chè']` (`_data[2] == 'Chè'` không khớp) |
| 3 | 5 | `['Bánh mì', 'Chè', 'Chè', 'Chè', 'Chè']` (`_data[3] == 'Chè'` không khớp) |
| 4 | 5 | `['Bánh mì', 'Chè', 'Chè', 'Chè', 'Chè']` (`_data[4] == 'Chè'` không khớp) |

Vòng lặp không dừng sau lần khớp đầu vì sau khi gọi `self.pop(j)` trong nhánh `if self._data[j] == value:`, mã hiện tại không có lệnh `return` để thoát khỏi hàm `remove` (và cũng thiếu `raise ValueError("không tìm thấy món")` sau vòng lặp khi không tìm thấy).

## 4. Hai món trùng liền nhau

Nếu đã sửa `pop` (giảm `_size` và gán `None` vào ô cuối) nhưng `remove` vẫn không dừng sau lần khớp đầu, ví dụ với giỏ `['Phở', 'Trà đá', 'Trà đá', 'Chè']` (`_size = 4`):
- Tại `j = 1`, `pop(1)` xóa ly `'Trà đá'` thứ nhất và dồn ly `'Trà đá'` thứ hai từ chỉ số `2` lên chỉ số `1` (`_data = ['Phở', 'Trà đá', 'Chè', None]`, `_size = 3`).
- Ở lượt kế tiếp, vòng lặp tăng `j` lên `2` nên bỏ qua phần tử vừa dồn lên chỉ số `1` (nếu có thêm `'Trà đá'` ở vị trí sau nữa thì vòng lặp lại tiếp tục xóa nhầm thêm lần nữa thay vì chỉ xóa lần xuất hiện đầu tiên).
- Ngoài ra, `range(self._size)` đã lấy cận trên `4` ngay từ lúc bắt đầu vòng lặp trong khi `_size` đã giảm xuống `3`, nên ở vòng cuối (`j = 3`) vòng lặp đọc nhầm vào ô `None` đã bỏ trống ngoài phạm vi phần tử hợp lệ (và nếu `value` là `None` còn gọi `pop(3)` gây `IndexError`).

## 5. checks, moves; Big-O

Với giỏ có $n$ món ($n \ge 1$ khi món có mặt):

| Món ở | checks | moves |
|---|---|---|
| đầu (`index = 0`) | `1` ($O(1)$) | `n - 1` ($O(n)$) |
| cuối (`index = n - 1`) | `n` ($O(n)$) | `0` ($O(1)$) |
| không có | `n` ($O(n)$) | `0` ($O(1)$) |

Độ phức tạp thời gian của `remove`: $O(n)$ trong cả ba trường hợp (vì tổng số bước so sánh và dịch chuyển `checks + moves` luôn là tuyến tính theo $n$).

## 6. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| Giỏ một món: `b = Basket(["Phở"]); b.pop()` | Trả về `'Phở'`, `items() == []`, `len(b) == 0`, `_data == [None]` | Trả về `'Phở'`, `items() == []`, `len(b) == 0`, `_data == [None]` |
| `pop` trên giỏ rỗng: `b = Basket(); b.pop()` | Báo `IndexError("Chỉ số ngoài phạm vi phần tử")` | Báo `IndexError: Chỉ số ngoài phạm vi phần tử` |
| Hai món trùng liền nhau: `b = Basket(["Phở", "Trà đá", "Trà đá", "Chè"]); b.remove("Trà đá")` | Giỏ còn `['Phở', 'Trà đá', 'Chè']`, `len(b) == 3`, `checks == 2`, `moves == 2` | `items() == ['Phở', 'Trà đá', 'Chè']`, `len(b) == 3`, `checks == 2`, `moves == 2` |
| Bỏ món không có: `b = Basket(["Phở", "Bánh mì"]); b.remove("Cơm tấm")` | Báo `ValueError("không tìm thấy món")`, giỏ giữ nguyên `['Phở', 'Bánh mì']`, `checks == 2`, `moves == 0` | Báo `ValueError: không tìm thấy món`, `items() == ['Phở', 'Bánh mì']`, `checks == 2`, `moves == 0` |
