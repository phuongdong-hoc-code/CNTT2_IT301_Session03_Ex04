# Phân tích lỗi: số tháng tiết kiệm "Heo đất"

## 1. Chạy tay ví dụ 5 tháng

Đầu vào: `balance = 1.000.000`, `goal = 5.000.000`, `monthly = 800.000`.

| Tầng | `balance` | Gọi tiếp | Giá trị trả về |
| --- | --- | --- | --- |
| 1 | 1.000.000 | `months_to_goal(1800000, 5000000, 800000) + 1` | `None` *(lỗi `TypeError` khi cộng)* |
| 2 | 1.800.000 | `months_to_goal(2600000, 5000000, 800000) + 1` | `None` |
| 3 | 2.600.000 | `months_to_goal(3400000, 5000000, 800000) + 1` | `None` |
| 4 | 3.400.000 | `months_to_goal(4200000, 5000000, 800000) + 1` | `None` |
| 5 | 4.200.000 | `months_to_goal(5000000, 5000000, 800000) + 1` | `None` |
| 6 | 5.000.000 | *(Đạt `balance == goal`)* | `0` |

* **Tầng trả về `None` và lý do:** Mọi tầng từ tầng 5 trở lên (thực tế là tầng 5 gọi tầng 6 trả về `0`, sau đó tầng 5 tính biểu thức nhưng thiếu từ khóa `return`, nên tầng 5 trả về `None` ngầm định, kéo theo các tầng 4, 3, 2, 1 cũng không trả về giá trị số).
* **Vì sao lỗi là `TypeError`:** Ở tầng 5, biểu thức `months_to_goal(5000000, 5000000, 800000) + 1` được đánh giá thành `0 + 1 = 1` nhưng không được `return`, nên tầng 5 trả về `None`. Khi quay lên tầng 4, Python thực hiện `None + 1` (cộng `'NoneType'` với `'int'`) và báo lỗi `TypeError: unsupported operand type(s) for +: 'NoneType' and 'int'`.

## 2. Điều kiện `balance == goal` và cơ sở đúng

* **Với `balance = 0`, `goal = 1.000.000`, `monthly = 300.000`:** Số dư tăng theo dãy `0 -> 300.000 -> 600.000 -> 900.000 -> 1.200.000...`, không bao giờ bằng đúng `1.000.000` nên `balance == goal` không bao giờ đúng. Khi vượt `1.000.000`, hàm tiếp tục gọi đệ quy mãi dẫn tới `RecursionError`.
* **Sửa cơ sở:** Kiểm tra `balance >= goal` (đã bằng hoặc vượt mục tiêu thì trả về `0`):

  ```python
  if balance >= goal:
      return 0
  ```

## 3. Góp 0đ: kiểm tra cần thêm

* **Tiến về cơ sở khi `monthly == 0`:** Không tiến về cơ sở. Với `balance < goal`, `balance + 0` giữ nguyên giá trị nên hàm gọi đệ quy vô hạn và gây `RecursionError`.
* **Kiểm tra cần thêm và vị trí đặt:** Kiểm tra `if monthly <= 0: return None` ngay ở đầu hàm (trước khi gọi đệ quy), để xử lý cả trường hợp góp 0đ lẫn số tiền góp âm.

## 4. Số tầng với mục tiêu 100 triệu; vì sao vẫn `RecursionError`

* **Số tầng đệ quy:** `100.000.000 / 50.000 = 2.000` tháng (cần khoảng $2.001$ lời gọi / tầng trên call stack).
* **Vì sao vẫn báo `RecursionError`:** Giới hạn độ sâu đệ quy mặc định của Python (`sys.getrecursionlimit()`) chỉ khoảng $1.000$ tầng, nhỏ hơn mức $2.000$ tầng cần thiết nên vẫn chạm giới hạn ngăn xếp và báo `RecursionError`.

## 5. Cách vòng lặp; so sánh bộ nhớ phụ

* **Hàm viết bằng vòng lặp:**

  ```python
  def months_to_goal(balance, goal, monthly):
      if balance >= goal:
          return 0
      if monthly <= 0:
          return None
      months = 0
      while balance < goal:
          balance += monthly
          months += 1
      return months
  ```
* **So sánh bộ nhớ phụ (với $n$ tháng):**

| Cách | Bộ nhớ phụ |
| --- | --- |
| **Đệ quy** | $O(n)$ (mỗi tháng chưa hoàn tất tạo thêm một khung gọi trên call stack) |
| **Vòng lặp** | $O(1)$ (chỉ dùng một vài biến đếm và số dư với kích thước cố định) |

## 6. Vì sao không dùng `sys.setrecursionlimit(100000)`

Tăng giới hạn đệ quy lên `100.000` chỉ nới rộng call stack chứ không đổi độ phức tạp bộ nhớ $O(n)$: mỗi khung đệ quy vẫn tốn bộ nhớ riêng và với mục tiêu rất lớn (hàng chục hoặc hàng trăm nghìn tháng) vẫn có nguy cơ tràn ngăn xếp/sập tiến trình hoặc tốn nhiều RAM, trong khi vòng lặp giải quyết triệt để với bộ nhớ $O(1)$.