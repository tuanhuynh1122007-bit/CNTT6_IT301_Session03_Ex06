# Phân tích lỗi: giao dịch lớn nhất tháng

## 1. largest([]) và cơ sở đúng

- **Vì sao `largest([])` gây `IndexError`:** Trong mã nguồn ban đầu, hàm chỉ có một điều kiện cơ sở là `if len(transactions) == 1:`. Khi truyền list rỗng `[]`, `len([]) == 0 != 1`, nên hàm bỏ qua nhánh cơ sở và chạy xuống dòng `if transactions[0] > largest(transactions[1:]):`. Việc truy cập `transactions[0]` trên list rỗng gây ra lỗi `IndexError: list index out of range`.
- **Cách sửa trường hợp cơ sở:** Bổ sung kiểm tra list rỗng ngay đầu hàm để trả về `None`, đồng thời giữ nguyên nhánh `len(transactions) == 1` để trả về `transactions[0]`:

```python
if not transactions:
    return None
if len(transactions) == 1:
    return transactions[0]
```

## 2. Cây lời gọi

| List | Số lời gọi |
|---|---|
| `[1, 2, 3]` | `7` |
| `[3, 2, 1]` | `3` |

Cây lời gọi của mã hiện tại với **`[1, 2, 3]`** (tăng dần — `7` lời gọi, vì `transactions[0] > largest(transactions[1:])` luôn sai nên gọi lại `largest(transactions[1:])` lần thứ hai ở mỗi tầng):

```text
largest([1, 2, 3])
├── largest([2, 3])        # trong câu lệnh if: 2 > 3 là False
│   ├── largest([3]) -> 3
│   └── largest([3]) -> 3  # gọi lặp lần 2
└── largest([2, 3])        # trong return vì 1 > 3 là False -> gọi lặp cả nhánh!
    ├── largest([3]) -> 3
    └── largest([3]) -> 3
```

Cây lời gọi của mã hiện tại với **`[3, 2, 1]`** (giảm dần chặt — `3` lời gọi, vì phép so sánh `>` trong `if` luôn đúng nên trả về ngay và không bao giờ chạy tới dòng `return largest(transactions[1:])` thứ hai):

```text
largest([3, 2, 1])         # 3 > 2 là True -> trả về 3 ngay
└── largest([2, 1])        # 2 > 1 là True -> trả về 2 ngay
    └── largest([1]) -> 1
```

## 3. Số lời gọi đo được với list tăng dần

Đo bằng biến đếm toàn cục tăng lên `1` ở đầu mỗi lần gọi hàm cũ trên list tăng dần `[1, 2, ..., n]`:

| Độ dài | Số lời gọi |
|---|---|
| `10` | `1023` ($2^{10} - 1$) |
| `15` | `32767` ($2^{15} - 1$) |
| `20` | `1048575` ($2^{20} - 1$) |

**Vì sao list giảm dần nhanh:** Với list giảm dần chặt, ở mọi tầng, phần tử đầu `transactions[0]` luôn lớn hơn giá trị lớn nhất của phần còn lại `largest(transactions[1:])`. Nhánh `if transactions[0] > largest(transactions[1:]):` luôn đúng và trả về ngay `transactions[0]`, bỏ qua lệnh gọi đệ quy thứ hai ở dòng `return`. Nhờ đó mỗi tầng chỉ gọi đệ quy **1 lần** (tổng cộng chỉ có `n` lời gọi), trong khi list tăng dần gọi đệ quy **2 lần** ở mỗi tầng khiến số lời gọi bùng nổ theo hàm mũ $2^n - 1$ (với `30` phần tử lên tới hơn `1 tỷ` lời gọi).

## 4. Phần ghép mới; số lời gọi; Big-O

Gọi đệ quy một lần duy nhất và lưu kết quả vào biến `rest_max` trước khi so sánh:

```python
rest_max = largest(transactions[1:])
if transactions[0] > rest_max:
    return transactions[0]
return rest_max
```

- **Số lời gọi sau khi sửa:** Với list dài $n$ ($n \ge 1$), cần đúng **`n`** lời gọi (giảm kích thước từ $n$ xuống $1$; với $n = 0$ cần `1` lời gọi).
- **Big-O thời gian:**
  - Tính theo số lời gọi đệ quy (mỗi tầng $O(1)$ phép so sánh): **$O(n)$** (giảm từ $O(2^n)$ xuống tuyến tính).
  - Nếu tính gộp cả chi phí tạo lát cắt `transactions[1:]` ở mỗi tầng: tổng số thao tác sao chép là $O(n^2)$ (xem mục 5), vẫn nhanh hơn rất nhiều so với $O(2^n)$.

## 5. Chi phí sao chép lát cắt

- Ở tầng đệ quy có list dài $k$ ($k$ đi từ $n$ xuống $2$), biểu thức `transactions[1:]` tạo một list mới dài **$k - 1$** phần tử. Do đó, các lát cắt tạo ra lần lượt có độ dài: $n - 1, n - 2, \dots, 2, 1$ (tầng $k = 1$ dừng ở cơ sở nên không cắt nữa).
- **Tổng số phần tử được sao chép** với list dài $n$ ($n \ge 1$):
  $$(n - 1) + (n - 2) + \dots + 1 = \frac{n(n - 1)}{2}$$
  (Tức **$O(n^2)$** phần tử tham chiếu được sao chép.)
- **Ảnh hưởng khi $n$ chỉ vài trăm:** Với vài trăm giao dịch mỗi tháng (ví dụ $n = 500$), tổng số phần tử sao chép là $\frac{500 \times 499}{2} = 124.750$ tham chiếu — trong Python chỉ tốn khoảng vài trăm KB bộ nhớ tạm và chạy trong vài mili-giây nên **chưa ảnh hưởng đáng kể** đến trải nghiệm người dùng. (Tuy nhiên nếu $n$ lên hàng chục nghìn, cần tránh slicing và dùng chỉ số hoặc vòng lặp để đạt $O(n)$ thật sự và tránh vượt giới hạn độ sâu đệ quy.)

## 6. Bộ dữ liệu thử

| Đầu vào | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| List rỗng: `[]` | `None` | `None` |
| Một phần tử: `[75000]` | `75000` | `75000` |
| Tăng dần (30 phần tử): `[10000 * k for k in range(1, 31)]` | `300000` | `300000` |
| Hai giao dịch bằng nhau và lớn nhất: `[100000, 250000, 250000, 50000]` | `250000` | `250000` |
