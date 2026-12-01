# Phân tích lỗi: tra cứu đơn hàng theo mã

## 1. Các giá trị của i với danh sách 4 đơn; đơn không bao giờ được xét

- Với danh sách 4 đơn (`len(orders) = 4`), điều kiện `i < len(orders) - 1` tức là `i < 3`, nên `i` chỉ nhận các giá trị **`0, 1, 2`**.
- **Đơn cuối cùng** ở vị trí `i = 3` (`"DH1004"`) không bao giờ được xét. Cần sửa điều kiện thành `i < len(orders)`.

## 2. Bảng chạy tay lần tra DH0903

Danh sách `week` có 3 đơn (`len(week) - 1 = 2`, điều kiện mã cũ `i < 2`):
- `week[0]`: `{"code": "DH0901", "status": "Đã giao"}`
- `week[1]`: `{"code": "DH0902", "status": "Đã hủy"}`
- `week[2]`: `{"code": "DH0903", "status": "Đang giao"}`

*(Giá trị `i` và `checked` ghi ở thời điểm kết thúc mỗi lượt lặp)*

| Lượt | i | checked | Đơn đang xét | Ghi chú |
|---|---|---|---|---|
| 1 | `1` | `1` | `DH0901` (`week[0]`) | Chưa hủy, khác `DH0903` -> tăng `checked` lên `1`, tăng `i` lên `1` |
| 2 | `1` | `1` | `DH0902` (`week[1]`) | Trạng thái `"Đã hủy"` -> gặp `continue`, nhảy về đầu `while` |
| 3 | `1` | `1` | `DH0902` (`week[1]`) | Lại gặp `"Đã hủy"` -> `continue` (lặp lại y hệt lượt 2 mãi mãi) |

- Từ **lượt 2 trở đi**, giá trị của `i` đứng yên ở `1` (không còn thay đổi).
- **Vì sao vòng lặp không dừng:** Khi gặp đơn `"Đã hủy"`, lệnh `continue` nhảy thẳng lên kiểm tra điều kiện lặp mà bỏ qua dòng `i += 1` ở cuối, làm `i = 1 < 2` luôn đúng mãi mãi (lặp vô hạn).

## 3. Dòng lệnh bỏ qua i += 1 và cách viết lại thân vòng lặp

- **Dòng làm bỏ qua `i += 1`:** lệnh **`continue`** nằm trong khối `if orders[i]["status"] == "Đã hủy":` đặt trước `i += 1`.
- **Cách viết lại thân vòng lặp** (bỏ `continue` để mọi lượt không `return` đều đi tới `i += 1`):
  ```python
  while i < len(orders):
      checked += 1
      if orders[i]["status"] != "Đã hủy" and orders[i]["code"] == code:
          return i, checked
      i += 1
  ```

## 4. Đơn đã hủy có được cộng vào checked không

- **Trong mã hiện tại:** **Không**, vì lệnh `continue` chạy trước dòng `checked += 1`.
- **Theo quy ước đúng:** **Có** — chương trình vẫn phải đọc đơn đó mới biết là `"Đã hủy"`, nên phải đặt `checked += 1` ngay đầu mỗi lượt lặp.

## 5. Tra mã DH0902 phải trả về gì

- Phải trả về **`(None, 3)`** (không tìm thấy, đã đọc qua cả 3 đơn trong `week`).
- **Vì sao không được trả về vị trí `1`:** Đơn `DH0902` ở vị trí `1` có trạng thái `"Đã hủy"`, theo quy tắc nghiệp vụ coi như không có đơn này.

## 6. Số đơn đã xét trong trường hợp tốt nhất và xấu nhất

Với khách có `n` đơn (`n >= 1`):
- **Trường hợp tốt nhất:** xét **`1` đơn** (`O(1)`) — khi đơn cần tìm nằm ngay đầu danh sách (`i = 0`) và không bị hủy. *(Với danh sách rỗng `n = 0` thì xét `0` đơn).*
- **Trường hợp xấu nhất:** xét đủ **`n` đơn** (`O(n)`) — xảy ra khi:
  1. Đơn cần tìm nằm ở **cuối danh sách** (`i = n - 1`), hoặc
  2. Mã cần tìm **không tồn tại** trong danh sách, hoặc
  3. Đơn có mã trùng nhưng ở trạng thái **"Đã hủy"**.

## 7. Ba bộ dữ liệu thử

| Bộ | Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|---|
| Mã có | `find_order(today, "DH1004")` và `find_order(week, "DH0903")` | `(3, 4)` và `(2, 3)` | `(3, 4)` và `(2, 3)` |
| Mã không có | `find_order(today, "DH9999")` và `find_order(week, "DH0902")` | `(None, 4)` và `(None, 3)` | `(None, 4)` và `(None, 3)` |
| Danh sách rỗng | `find_order([], "DH1001")` | `(None, 0)` | `(None, 0)` |
