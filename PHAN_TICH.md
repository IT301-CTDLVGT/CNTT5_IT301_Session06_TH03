# Phân tích và thiết kế: dọn đơn Pharmacity

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| **1. Xem danh sách đơn** | Không có (`orders`: `list`) | In từng dòng `<stt>. <mã> \| <trạng thái> \| <tiền>` (ví dụ: `1. PC1001 \| MOI \| 120.000đ`), cuối cùng in `Tổng: <n> đơn` | Danh sách rỗng (Bẫy 3): in `Chưa có đơn nào.` |
| **2. Nhận đơn** | `code`: `str` (chuỗi mã đơn, không phân biệt hoa/thường, có thể thừa khoảng trắng); `amount_text`: `str` (chuỗi số tiền) | Thêm `[MÃ_CHUẨN, "MOI", amount]` vào cuối danh sách; in `Đã nhận đơn <MÃ>.` | Mã sai dạng `PC` + 4 chữ số (Bẫy 5): `Lỗi: Mã đơn phải có dạng PC và 4 chữ số`<br>Số tiền ≤ 0 hoặc không phải số nguyên (Bẫy 5): `Lỗi: Số tiền phải là số nguyên dương` |
| **3. Hủy đơn** | `code`: `str` (mã đơn, tự chuẩn hóa hoa và cắt khoảng trắng) | Chuyển toàn bộ đơn trùng mã đang `"MOI"` sang `"HUY"`; in `Đã hủy <k> đơn.` | Mã không tồn tại hoặc tất cả đơn mã đó đã `"HUY"` (Bẫy 5): `Lỗi: Không có đơn <MÃ> đang chờ` |
| **4.1. Bỏ đơn hủy** | Chọn menu phụ `"1"` (`str`) | Dồn đơn `"MOI"` lên đầu tại chỗ giữ đúng thứ tự (Bẫy 1), cắt phần đuôi một lần; in `Đã bỏ <k> đơn hủy. Còn <n> đơn.` | Danh sách rỗng hoặc không có đơn `"HUY"` (Bẫy 3): `Đã bỏ 0 đơn hủy. Còn <n> đơn.` (không báo lỗi)<br>200.000 đơn (Bẫy 4): hoàn thành trong < 2 giây ($O(n)$) |
| **4.2. Gộp đơn trùng liền nhau** | Chọn menu phụ `"2"` (`str`) | Giữ đơn đầu tiên của mỗi nhóm mã giống nhau **liền kề** tại chỗ; in `Đã gộp <k> đơn trùng. Còn <n> đơn.` | Không liền nhau như `A, B, A` (Bẫy 2): không gộp (`Đã gộp 0 đơn trùng. Còn 3 đơn.`)<br>Danh sách rỗng hoặc 1 đơn (Bẫy 3): `Đã gộp 0 đơn trùng. Còn <n> đơn.` |
| **4.3. Đảo thứ tự** | Chọn menu phụ `"3"` (`str`) | Đổi chỗ hai đầu vào giữa tại chỗ; in `Đã đảo thứ tự danh sách.` | Danh sách rỗng hoặc 1 đơn (Bẫy 3): giữ nguyên danh sách, vẫn in `Đã đảo thứ tự danh sách.` |
| **Menu phụ sai** | Chuỗi khác `"1"`, `"2"`, `"3"` (`str`) | — | Bẫy 5: `Lựa chọn không hợp lệ.` |
| **5. Thoát** | Chọn `"5"` (`str`) | In `Đã chốt danh sách đơn. Tạm biệt!` và kết thúc vòng lặp | — |
| **Menu chính sai** | Chuỗi khác `"1"`..`"5"` (`str`) | — | Bẫy 5: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` |

## 2. Luồng chương trình

### Luồng chính (`main.py`)

```text
1. Khởi tạo orders = make_orders() (bản sao 9 đơn mẫu).
2. Lặp vô hạn:
   a. Gọi show_menu() để in menu 1-5.
   b. Đọc choice = input("Chọn chức năng (1-5): ").strip().
   c. Nếu choice == "1":
        Gọi show_orders(orders).
      Ngược lại nếu choice == "2":
        Đọc code và amount_text.
        Trong khối try: gọi add_order(orders, code, amount_text), in kết quả.
        Bắt ValueError as e: in "Lỗi: " + str(e).
      Ngược lại nếu choice == "3":
        Đọc code.
        Trong khối try: gọi cancel_order(orders, code), in "Đã hủy <k> đơn.".
        Bắt ValueError as e: in "Lỗi: " + str(e).
      Ngược lại nếu choice == "4":
        Gọi clean_menu(orders):
          - In 3 thao tác phụ, đọc sub_choice.
          - "1" -> gọi drop_cancelled(orders), in kết quả.
          - "2" -> gọi merge_duplicates(orders), in kết quả.
          - "3" -> gọi reverse_in_place(orders), in kết quả.
          - Khác -> in "Lựa chọn không hợp lệ.".
      Ngược lại nếu choice == "5":
        In "Đã chốt danh sách đơn. Tạm biệt!" và thoát vòng lặp (break).
      Ngược lại:
        In "Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.".
```

### Luồng các thuật toán tại chỗ (`don_thuoc.py`)

- **`compact(orders)`**: Dùng hai chỉ số `write_idx = 0` và `read_idx` duyệt từ `0` đến `n - 1`. Khi gặp `orders[read_idx][1] == "MOI"`: nếu `read_idx != write_idx` thì đổi chỗ `orders[write_idx]` với `orders[read_idx]` (tăng `assign_count += 2`), sau đó tăng `write_idx += 1`. Trả về `(write_idx, assign_count)`.
- **`drop_cancelled(orders)`**: Gọi `kept_count, _ = compact(orders)`, tính `removed_count = len(orders) - kept_count`, thực hiện `del orders[kept_count:]` đúng một lần, trả về `removed_count`.
- **`merge_duplicates(orders)`**: Nếu `len(orders) <= 1` trả về `0`. Đặt `write_idx = 1`, duyệt `read_idx` từ `1` đến `n - 1`: nếu `orders[read_idx][0] != orders[write_idx - 1][0]` thì ghi `orders[write_idx] = orders[read_idx]` (khi `write_idx != read_idx`) và tăng `write_idx`. Cuối cùng `del orders[write_idx:]` một lần, trả về `n - write_idx`.
- **`reverse_in_place(orders)`**: Đặt `left_idx = 0`, `right_idx = len(orders) - 1`. Trong khi `left_idx < right_idx`, đổi chỗ `orders[left_idx]` và `orders[right_idx]`, rồi tăng `left_idx` và giảm `right_idx`.

## 3. Chạy tay compact

Danh sách mẫu ban đầu (9 đơn):
`[PC1001(MOI), PC1002(HUY), PC1003(MOI), PC1003(MOI), PC1004(HUY), PC1005(MOI), PC1005(MOI), PC1005(MOI), PC1006(MOI)]`

Khởi tạo: `write_idx = 0`, `assign_count = 0`.
Mỗi lần đổi chỗ `orders[write_idx], orders[read_idx] = orders[read_idx], orders[write_idx]` thực hiện **2 phép gán** phần tử vào list. Khi `read_idx == write_idx`, phần tử đã ở đúng vị trí nên không cần gán (0 phép gán).

| Chỉ số đọc (`read_idx`) | Trạng thái đơn đang đọc | Chỉ số ghi (`write_idx` sau bước) | Danh sách mã sau bước | Số lần gán (tích lũy) |
|---|---|---|---|---|
| 0 | `PC1001` (`MOI`) — `read == write`, không đổi chỗ | 1 | `PC1001, PC1002, PC1003, PC1003, PC1004, PC1005, PC1005, PC1005, PC1006` | 0 |
| 1 | `PC1002` (`HUY`) — bỏ qua | 1 | `PC1001, PC1002, PC1003, PC1003, PC1004, PC1005, PC1005, PC1005, PC1006` | 0 |
| 2 | `PC1003` (`MOI`) — đổi chỗ vị trí 1 và 2 | 2 | `PC1001, PC1003, PC1002, PC1003, PC1004, PC1005, PC1005, PC1005, PC1006` | 2 |
| 3 | `PC1003` (`MOI`) — đổi chỗ vị trí 2 và 3 | 3 | `PC1001, PC1003, PC1003, PC1002, PC1004, PC1005, PC1005, PC1005, PC1006` | 4 |
| 4 | `PC1004` (`HUY`) — bỏ qua | 3 | `PC1001, PC1003, PC1003, PC1002, PC1004, PC1005, PC1005, PC1005, PC1006` | 4 |
| 5 | `PC1005` (`MOI`) — đổi chỗ vị trí 3 và 5 | 4 | `PC1001, PC1003, PC1003, PC1005, PC1004, PC1002, PC1005, PC1005, PC1006` | 6 |
| 6 | `PC1005` (`MOI`) — đổi chỗ vị trí 4 và 6 | 5 | `PC1001, PC1003, PC1003, PC1005, PC1005, PC1002, PC1004, PC1005, PC1006` | 8 |
| 7 | `PC1005` (`MOI`) — đổi chỗ vị trí 5 và 7 | 6 | `PC1001, PC1003, PC1003, PC1005, PC1005, PC1005, PC1004, PC1002, PC1006` | 10 |
| 8 | `PC1006` (`MOI`) — đổi chỗ vị trí 6 và 8 | 7 | `PC1001, PC1003, PC1003, PC1005, PC1005, PC1005, PC1006, PC1002, PC1004` | 12 |

**Kết quả sau `compact(orders)`**:
- Trả về `(7, 12)`: có **7** đơn `"MOI"` ở đầu danh sách giữ nguyên thứ tự (`PC1001, PC1003, PC1003, PC1005, PC1005, PC1005, PC1006`), **2** đơn `"HUY"` (`PC1002, PC1004`) được đẩy về cuối, tổng cộng **12** lần gán phần tử vào list.
- Tính bất biến vòng lặp: tại mọi bước, đoạn `orders[0 : write_idx]` chỉ chứa đơn `"MOI"` đúng thứ tự ban đầu, còn đoạn `orders[write_idx : read_idx]` chỉ chứa đơn `"HUY"`.

## 4. remove trong vòng lặp và dồn tại chỗ

Giả sử danh sách có $n$ đơn, trong đó có $m$ đơn `"HUY"` cần bỏ (ví dụ ngày khuyến mãi: $n = 200.000$, $m = 100.000$ đơn `"HUY"` xen kẽ đều).

| Cách | Số phần tử bị dịch | Big-O |
|---|---|---|
| `remove` trong vòng lặp | Mỗi lần gọi `orders.remove(x)` phải tìm kiếm tuyến tính và dịch toàn bộ các phần tử đứng sau sang trái 1 ô (trung bình $\approx \frac{n}{2}$ phần tử mỗi lần xóa). Với $m$ đơn hủy, tổng số lần dịch lên tới $\approx \frac{m \cdot (2n - m)}{2}$ (khi $m = \frac{n}{2}$ là $\approx \frac{3n^2}{8}$, với $n = 200.000$ lên đến $\approx 1{,}5 \times 10^{10}$ phép dịch) | $O(n \cdot m)$, trường hợp xấu $O(n^2)$ |
| Dồn tại chỗ (`compact` + `del orders[k:]`) | Duyệt đúng 1 lượt qua $n$ phần tử; mỗi đơn `"MOI"` được đổi chỗ tối đa 1 lần (tối đa $2n$ phép gán, không dịch dồn phần đuôi lặp lại) | $O(n)$ thời gian, $O(1)$ bộ nhớ phụ |

### Vì sao `del orders[k:]` ở cuối chỉ chạy một lần là chấp nhận được?

1. **Không phải dịch phần tử nào phía sau**: `orders[k:]` nằm hoàn toàn ở **phần đuôi** của mảng động (`list`). Khi xóa từ vị trí `k` đến hết list, Python chỉ cần giảm bộ đếm tham chiếu của $n - k$ phần tử bị loại và cập nhật lại kích thước (`ob_size = k`) của list, không cần chép/dịch bất kỳ phần tử nào còn lại lên trước.
2. **Chỉ chạy đúng một lần sau vòng lặp**: Chi phí giải phóng $n - k$ tham chiếu ở cuối là $O(n - k) \le O(n)$, tách biệt khỏi vòng lặp duyệt chính $O(n)$. Tổng độ phức tạp của cả hàm `drop_cancelled` vẫn là $O(n) + O(n - k) = O(n)$ (chạy 200.000 đơn chỉ mất vài chục mili-giây, đáp ứng dễ dàng giới hạn 2 giây).
