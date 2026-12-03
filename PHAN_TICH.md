# PHAN_TICH.md

## 1. Phân tích số tham chiếu phải dịch

Với list ban đầu:

``` python
["A", "B", "C", "D", "E", "F"]
```

Có 6 phần tử, chỉ số từ `0` đến `5`.

### 1.1. `pop(0)`

Xóa phần tử `A` ở đầu. Các phần tử đứng sau nó phải dồn sang trái một vị
trí:

``` text
Trước: [A] [B] [C] [D] [E] [F]
Dịch:      B→A C→B D→C E→D F→E
Sau:    [B] [C] [D] [E] [F]
```

Có **5 tham chiếu phải dịch**. Công thức đúng:

``` python
n - i - 1
```

Với `n = 6`, `i = 0`: `6 - 0 - 1 = 5`.

Mã cũ dùng `n - i`, nên tính thành `6`, thừa 1.

### 1.2. `pop(5)`

Xóa phần tử `F` ở cuối. Không còn phần tử nào phía sau cần dồn sang
trái:

``` text
Trước: [A] [B] [C] [D] [E] [F]
Dịch:                              (không có)
Sau:    [A] [B] [C] [D] [E]
```

Có **0 tham chiếu phải dịch**. Công thức đúng cho `pop(i)` là
`n - i - 1`:

`6 - 5 - 1 = 0`.

### 1.3. `insert(0, x)`

Chèn `x` vào đầu. Sáu phần tử cũ đều phải dịch sang phải một vị trí:

``` text
Trước: [A] [B] [C] [D] [E] [F]
Dịch:  A→1 B→2 C→3 D→4 E→5 F→6
Sau:   [x] [A] [B] [C] [D] [E] [F]
```

Có **6 tham chiếu phải dịch**. Công thức đúng cho `insert(i, x)` là
`n - i`:

`6 - 0 = 6`.

### 1.4. `insert(6, x)`

Chèn `x` vào cuối. Không phần tử cũ nào phải dịch:

``` text
Trước: [A] [B] [C] [D] [E] [F]
Dịch:                              (không có)
Sau:   [A] [B] [C] [D] [E] [F] [x]
```

Có **0 tham chiếu phải dịch**:

`6 - 6 = 0`.

### 1.5. Đối chiếu công thức

  Thao tác           Kết quả đúng Công thức mã cũ     Kết quả mã cũ
  ---------------- -------------- ----------------- ---------------
  `pop(0)`                      5 `n - i`                         6
  `pop(5)`                      0 `n - i`                         1
  `insert(0, x)`                6 `n - i - 1`                     5
  `insert(6, x)`                0 `n - i - 1`                    -1

Mã cũ sai ở cả hai công thức: `pop` phải trừ thêm 1; `insert` không được
trừ 1.

## 2. Lỗi với chỉ số âm của `pop`

Trong mã cũ, `pop(-1)` được kiểm tra hợp lệ vì `-6 <= -1 < 6`, nhưng sau
đó đưa thẳng `i = -1` vào công thức `n - i`:

``` text
6 - (-1) = 7
```

Đây là lý do công cụ báo 7, dù lấy phần tử cuối không cần dịch phần tử
nào.

Với list có `n` phần tử, chỉ số âm phải được đổi sang chỉ số không âm
trước khi tính:

``` python
if i < 0:
    i += n
```

Vì vậy `-1 + 6 = 5`. Áp dụng công thức đúng của `pop`:

`6 - 5 - 1 = 0`.

## 3. Lỗi với `insert(99, x)`

Mã cũ chỉ kẹp trường hợp `i > n` về `n`, rồi dùng công thức sai
`n - i - 1`.

Với `n = 6`, `i = 99`:

1.  Kẹp `i` về `6`.
2.  Công thức cũ cho kết quả `6 - 6 - 1 = -1`.

Số tham chiếu phải dịch không thể âm. Công thức đúng là `n - i`, nên sau
khi kẹp:

`6 - 6 = 0`.

Với `insert`, chỉ số âm cũng phải được chuẩn hóa theo quy tắc của list,
sau đó kẹp vào khoảng từ `0` đến `n`: - Nếu `i < 0`, cộng `n`. - Nếu vẫn
nhỏ hơn `0`, kẹp về `0`. - Nếu `i > n`, kẹp về `n`.

Ví dụ `insert(-2, x)` trên list 6 phần tử: `-2 + 6 = 4`; số tham chiếu
dịch là `6 - 4 = 2`.

## 4. Vì sao `queue_cost` bị tính gần gấp đôi?

Mã cũ tính chi phí của lần `pop(0)` đầu tiên rồi nhân thẳng với `k`:

``` python
return k * shift_cost("pop", n, 0)
```

Cách này giả định hàng luôn có `n` phần tử. Thực tế, sau mỗi lần lấy
người đầu hàng, hàng giảm một phần tử, nên số tham chiếu phải dịch cũng
giảm dần.

Lần thứ `t` (đếm từ 0), hàng còn `n - t` phần tử. Lấy phần tử đầu cần
dịch:

`n - t - 1` tham chiếu.

Với `k` không vượt quá `n`, tổng đúng là:

``` text
(n - 1) + (n - 2) + ... + (n - k)
```

Công thức đóng:

``` text
queue_cost(n, k) = k * (2*n - k - 1) / 2
```

Nếu `k > n`, chỉ phục vụ được `n` người. Vì vậy cần thay `k` bằng
`min(k, n)` trước khi tính.

Khi phục vụ hết hàng, `k = n`:

``` text
queue_cost(n, n) = n * (n - 1) / 2
```

Với `n = 200000`:

``` text
200000 * 199999 / 2 = 19,999,900,000
```

Mã cũ dùng chi phí lần đầu là `n` (do công thức `pop` sai), rồi nhân với
`n`, thành `n * n = 40,000,000,000`. Nó vừa dùng sai chi phí mỗi lần,
vừa không tính việc hàng ngắn dần.

## 5. So sánh hai cách phục vụ 200.000 người

### Cách 1: Lấy đầu hàng bằng `pop(0)`

Tổng số tham chiếu phải dịch:

``` text
199999 + 199998 + ... + 1 + 0
= 200000 * 199999 / 2
= 19,999,900,000
```

Độ phức tạp: - Một lần `pop(0)`: `O(n)` vì các phần tử phía sau phải dồn
trái. - Lấy hết `n` người: `O(n²)`.

### Cách 2: Đảo hàng một lần, sau đó dùng `pop()`

Đảo list một lần để người vốn đứng đầu chuyển xuống cuối, rồi lấy từng
người bằng `pop()`.

-   Đảo list một lần: `O(n)` thời gian.
-   Mỗi lần `pop()` ở cuối: `O(1)`, không phải dịch các tham chiếu còn
    lại.
-   Lấy hết `n` người: `O(n)` tổng thời gian.

Theo mô hình đếm **tham chiếu phải dịch** của bài: - `pop()` ở cuối dịch
**0** tham chiếu mỗi lần. - Tổng tham chiếu phải dịch do các lần lấy
cuối hàng là **0**. - Phép đảo vẫn cần thời gian tuyến tính `O(n)` (thực
hiện các lần hoán đổi), nhưng không phải chuỗi dịch trái như `pop(0)`.

Kết luận: nếu cần phục vụ tuần tự từ đầu hàng, đảo list một lần rồi
`pop()` ở cuối giảm độ phức tạp từ `O(n²)` xuống `O(n)`.

## 6. Bốn bộ dữ liệu kiểm thử biên

Các kết quả dưới đây giả định đã sửa công thức và chuẩn hóa/kẹp chỉ số
đúng quy tắc list Python.

  ----------------------------------------------------------------------------------------------
  Trường hợp              Lệnh kiểm thử                    Kết quả mong đợi
  ----------------------- -------------------------------- -------------------------------------
  List rỗng               `shift_cost("append", 0)`        `0`

  List rỗng, lấy phần tử  `shift_cost("pop", 0, 0)`        Ném
                                                           `ValueError("chỉ số không hợp lệ")`

  Chỉ số `-n`             `shift_cost("pop", 6, -6)`       `5` (chỉ số `-6` đổi thành `0`)

  `insert` với chỉ số rất `shift_cost("insert", 6, -99)`   `6` (kẹp về vị trí `0`)
  âm                                                       

  `k` lớn hơn `n`         `queue_cost(5, 8)`               `10` (chỉ phục vụ 5 người:
                                                           `4 + 3 + 2 + 1 + 0`)
  ----------------------------------------------------------------------------------------------

## 7. Kết luận

Các lỗi cần sửa: 1. Chuẩn hóa chỉ số âm của `pop` trước khi tính. 2.
Công thức `pop(i)` là `n - i - 1`. 3. Chuẩn hóa và kẹp chỉ số `insert`
vào `[0, n]`. 4. Công thức `insert(i, x)` là `n - i`. 5. `queue_cost`
phải cộng chi phí của từng lần lấy khi hàng ngắn dần, đồng thời giới hạn
số người phục vụ ở `min(k, n)`.

Với hàng 200.000 người, lấy liên tục bằng `pop(0)` cần 19.999.900.000
tham chiếu dịch và có độ phức tạp `O(n²)`. Đảo hàng một lần rồi dùng
`pop()` có tổng thời gian `O(n)` và không phải dịch tham chiếu khi lấy
từng phần tử cuối.
