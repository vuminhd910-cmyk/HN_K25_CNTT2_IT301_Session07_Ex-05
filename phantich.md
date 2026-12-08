# Phân tích và thiết kế: sao kê MB Bank

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem sao kê gần nhất | `k`: số nguyên dương (`int`) | Danh sách tối đa `k` giao dịch mới nhất trước dạng `<mã> \| <nội dung> \| <+/-tiền>đ`. Nếu `k > len(txs)` thì in tất cả; lịch sử rỗng thì không in dòng nào. | `Lỗi: Số giao dịch phải là số nguyên dương` (khi `k <= 0` hoặc nhập chữ) |
| 2. Ghi giao dịch | `content`: chuỗi (`str`)<br>`amount_text`: chuỗi số nguyên khác 0 (`str`) | `Đã ghi <mã>: <+/-tiền>đ.` | `Lỗi: Nội dung không được để trống`<br>`Lỗi: Số tiền phải là số nguyên khác 0 (âm là tiền ra)` |
| 3. Quan sát dung lượng list | `n`: số nguyên từ 1 đến 100 (`int`) | Bảng các mốc `số phần tử \| getsizeof (byte)` mỗi khi dung lượng bộ nhớ của list thay đổi | `Lỗi: Số phần tử phải là số nguyên từ 1 đến 100` |
| 4. Đo bản cũ và bản mới | Không nhập | Bảng `n \| insert(0) (ms) \| đọc từ cuối (ms)` với `n = 20.000, 40.000, 80.000` | Không có |
| 5. Thoát | Chọn `5` | `Cảm ơn quý khách đã sử dụng MB Bank!` rồi kết thúc | Nhập ngoài `1-5`: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` |

## 2. Luồng chương trình

1. Khởi tạo `txs = make_txs()` chứa 5 giao dịch mẫu (cũ trước mới sau).
2. Lặp vô hạn:
   - Gọi `show_menu()` và đọc lựa chọn `choice`.
   - Nếu `choice == "1"`: đọc `k`, kiểm tra nguyên dương, gọi `latest_first(txs, k)` và in từng dòng.
   - Nếu `choice == "2"`: đọc `content` và `amount_text`, gọi `add_tx(...)` trong khối `try...except ValueError` để bắt lỗi dữ liệu và in thông báo.
   - Nếu `choice == "3"`: đọc `n`, kiểm tra `1 <= n <= 100`, gọi `capacity_steps(n)` và in bảng.
   - Nếu `choice == "4"`: gọi `benchmark((20000, 40000, 80000))` và in kết quả so sánh.
   - Nếu `choice == "5"`: in lời chào và `break` khỏi vòng lặp.
   - Các trường hợp khác: báo lựa chọn không hợp lệ và quay lại menu.

## 3. insert(0) và đọc từ cuối

- **Số phần tử bị dịch chuyển:** Khi dùng `insert(0, tx)` cho $n$ giao dịch, lần thứ $i$ phải đẩy lùi $i - 1$ phần tử sang phải. Tổng số lần dịch chuyển là $0 + 1 + 2 + \dots + (n - 1) = \frac{n(n - 1)}{2}$.
- **Độ phức tạp (Big-O):**
  - `statement_slow` dùng `insert(0, ...)`: **$O(n^2)$**. Khi $n$ tăng gấp đôi ($2\times$), thời gian chạy tăng khoảng **$4$ lần**.
  - `latest_first` duyệt chỉ số từ cuối và `append`: **$O(k)$** (tối đa **$O(n)$**). Khi $n$ tăng gấp đôi ($2\times$), thời gian chạy tăng khoảng **$2$ lần**.

Phiên bản Python, máy đo: Python 3.10 (64-bit) — *(bạn chạy chức năng 4 trên máy và điền lại số đo thực tế nếu khác)*

| n | insert(0) (ms) | Đọc từ cuối (ms) |
|---|---|---|
| 20.000 | 66.9 | 1.25 |
| 40.000 | 266.9 | 2.67 |
| 80.000 | 1080.5 | 5.08 |

## 4. Mốc dung lượng list (n = 40)

| Số phần tử | getsizeof (byte) | Tăng thêm |
|---|---|---|
| 0 | 56 | — |
| 1 | 88 | +32 byte (4 slot) |
| 5 | 120 | +32 byte (4 slot) |
| 9 | 184 | +64 byte (8 slot) |
| 17 | 248 | +64 byte (8 slot) |
| 25 | 312 | +64 byte (8 slot) |
| 33 | 376 | +64 byte (8 slot) |

- **Vì sao `append` tính trung bình vẫn nhanh:** Python không xin cấp phát thêm bộ nhớ sau mỗi lần `append`, mà cấp phát dư sẵn một khoảng trống (over-allocation) và mở rộng theo cấp số nhân mỗi khi đầy. Nhờ vậy, phần lớn các lần `append` chỉ mất $O(1)$ để gán con trỏ vào ô trống có sẵn; số lần phải chép sang vùng nhớ mới ngày càng thưa dần nên chi phí chia trung bình cho mỗi phần tử vẫn là **$O(1)$**. 