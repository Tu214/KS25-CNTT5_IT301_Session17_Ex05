# Phân tích lỗi: thứ tự gọi khách lên xe

## 1. Chạy tay mã hiện tại

| Vòng | app còn lại | counter còn lại | Cặp so sánh | result |
|---|---|---|---|---|
| 1 | `[("07:05","V512"), ("07:20","V430"), ("08:00","V601")]` | `[("07:05","V108"), ("07:40","V220"), ("09:10","V305")]` | `("07:05","V512") <= ("07:05","V108")` (False) | `["V108"]` |
| 2 | `[("07:05","V512"), ("07:20","V430"), ("08:00","V601")]` | `[("07:40","V220"), ("09:10","V305")]` | `("07:05","V512") <= ("07:40","V220")` (True) | `["V108", "V512"]` |
| 3 | `[("07:20","V430"), ("08:00","V601")]` | `[("07:40","V220"), ("09:10","V305")]` | `("07:20","V430") <= ("07:40","V220")` (True) | `["V108", "V512", "V430"]` |
| 4 | `[("08:00","V601")]` | `[("07:40","V220"), ("09:10","V305")]` | `("08:00","V601") <= ("07:40","V220")` (False) | `["V108", "V512", "V430", "V220"]` |
| 5 | `[("08:00","V601")]` | `[("09:10","V305")]` | `("08:00","V601") <= ("09:10","V305")` (True) | `["V108", "V512", "V430", "V220", "V601"]` |

Sau vòng `while`, `app` rỗng nên hai vòng `for time, code in app:` không chạy thêm phần tử nào; `counter` còn `[("09:10","V305")]`.

## 2. Lỗi cùng giờ đặt

Python so sánh tuple theo từng phần tử. Khi giờ đặt bằng nhau (`"07:05" == "07:05"`), `app[0] <= counter[0]` so tiếp mã vé (`"V512" <= "V108"` -> False), nên `V108` bị chọn trước `V512`. Sửa thành `app[i][0] <= counter[j][0]`.

## 3. Lỗi bỏ sót khách

Dòng `for time, code in app:` lặp lại ở cuối làm `counter` còn sót không bao giờ được nối vào `result`. Nếu `counter` hết trước thì `app` còn lại được nối đủ nên lỗi không lộ ra.

## 4. Lỗi sửa list vào và cách dùng chỉ số

`pop(0)` rút phần tử khỏi `app` và `counter` nên cuối kịch bản `len(app) == 0` và `len(counter) == 1` (đúng là `V305`). Mỗi lần `pop(0)` dịch toàn bộ phần tử phía sau sang trái, tốn $O(n)$ bước cho list dài $n$.

## 5. Lỗi ứng với bước nào

- Sai tiêu chí so sánh ở bước chọn phần tử nhỏ nhất của vòng trộn.
- Thiếu nối phần dư của `counter` ở bước vét phần còn lại.
- Đột biến dữ liệu đầu vào do dùng `pop(0)` thay vì hai con trỏ `i`, `j`.

## 6. Số phép so sánh và độ phức tạp

Trên kịch bản 3 vé `app` + 3 vé `counter`, hàm đã sửa thực hiện **5** phép so sánh giờ đặt. Độ phức tạp thời gian là $O(m + n)$ với $m = \text{len}(app)$, $n = \text{len}(counter)$.

## 7. Nếu đổi quy định cùng giờ

Đổi `<=` thành `<` ở `if app[i][0] < counter[j][0]:` (đổi ký tự `=` thành không có `=`, tức bỏ `=` trong toán tử so sánh).

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| `app = []`, `counter = [("08:00","V1")]` | `["V1"]` | Khớp |
| Cùng giờ đầu: `app=[("07:05","V512")]`, `counter=[("07:05","V108")]` | `["V512", "V108"]` | Khớp |
| `counter` còn nhiều vé khi `app` hết | Đủ mã `app` + phần dư `counter` theo thứ tự | Khớp |
| `app` còn nhiều vé khi `counter` hết | Đủ mã `counter` + phần dư `app` theo thứ tự | Khớp |
