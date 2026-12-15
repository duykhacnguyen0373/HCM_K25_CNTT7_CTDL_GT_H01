# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 
- **Họ tên:** 
- **Lớp:** 
- **Link repository:** 
- **Công cụ AI đã dùng:** 
- **Link trò chuyện (Share):**

## 4.6. Ô tô rời hàng chờ

Đã hoàn thiện phương thức `roi_hang(value)` trong `autofix/hang_doi.py`.

- Duyệt từ `head` để tìm node đầu tiên có `value` cần xóa.
- Nếu không tìm thấy, trả về `False` và không thay đổi hàng.
- Nếu node cần xóa là node đầu, cập nhật `head` sang node kế tiếp.
- Nếu node nằm giữa hoặc cuối, nối node đứng trước với node đứng sau.
- Nếu node bị xóa là `tail`, cập nhật `tail` về node đứng trước.
- Nếu xóa hết phần tử cuối cùng, cả `head` và `tail` đều là `None`.
- Giảm `_size` đúng một đơn vị và trả về `True`.
- Nếu mã phiếu bị trùng, vòng lặp dừng ngay ở lần xuất hiện đầu tiên nên chỉ xóa node đầu tiên.

## 4.7. Kiểm thử `roi_hang` với pytest

Hai bài kiểm thử nằm trong `autofix/test_roi_hang.py`:

- `test_roi_o_to_cuoi_hang`: kiểm tra xóa ô tô cuối hàng, cập nhật `tail` và `_size`.
- `test_roi_o_to_dau_hang`: kiểm tra xóa ô tô đầu hàng, cập nhật `head` và `_size`.

**Lệnh chạy** (đứng trong thư mục `autofix`):

```bash
python -m pytest -q test_roi_hang.py
```

**Kết quả chạy thực tế:**

```text
..                                                                       [100%]
2 passed in 0.04s
```

## 4.8. Kiểm chứng và phân tích

### a) Kết quả chạy `python kiem_chung.py`

**Lệnh chạy** (đứng trong thư mục `autofix`):

```bash
python kiem_chung.py
```

**Kết quả chạy thực tế:**

```text
TH1. Hàng rỗng, gọi roi_hang("PS-111")
   roi_hang trả False; to_list() = []; size() = 0; head is None: True; tail is None: True
TH2. Hàng chỉ có PS-111, ô tô đó rời hàng
   roi_hang trả True; to_list() = []; size() = 0; head is None: True; tail is None: True
TH3. Hàng PS-111, PS-222, PS-333; ô tô cuối rời hàng, sau đó thêm PS-444
   roi_hang trả True; to_list() = ['PS-111', 'PS-222']; size() = 2; head is None: False; tail is None: False
   Sau khi thêm PS-444: to_list() = ['PS-111', 'PS-222', 'PS-444']; size() = 3; head is None: False; tail is None: False
TH4. Hàng PS-111, PS-222; gọi roi_hang("PS-999") (không có trong hàng)
   roi_hang trả False; to_list() = ['PS-111', 'PS-222']; size() = 2; head is None: False; tail is None: False
```

| Trường hợp | Kết quả | Nhận xét |
|---|---|---|
| TH1. Hàng rỗng | Đúng | Trả `False`, hàng vẫn rỗng, `head` và `tail` đều `None`. |
| TH2. Hàng chỉ có 1 ô tô, ô tô đó rời hàng | Đúng | Trả `True`, xóa node duy nhất, `head` và `tail` đều trở về `None`. |
| TH3. Ô tô cuối rời hàng, sau đó thêm 1 ô tô mới | Đúng | `tail` được lùi về node trước; thêm ô tô mới vẫn nối đúng cuối hàng. |
| TH4. Mã phiếu không có trong hàng | Đúng | Trả `False`, danh sách và `_size` giữ nguyên. |

### b) Độ phức tạp của `roi_hang`

| Bước | Độ phức tạp xấu nhất | Lý do |
|---|---|---|
| Tìm node có giá trị `value` | `O(n)` | Có thể phải duyệt toàn bộ n node mới tìm thấy node cần xóa hoặc kết luận không có. |
| Gỡ node khi đã biết node đó và node đứng trước | `O(1)` | Chỉ cập nhật liên kết `next`, `head` hoặc `tail` nếu cần; không phải duyệt thêm. |
| Toàn bộ `roi_hang` | `O(n)` | Thời gian tìm kiếm `O(n)` chi phối thao tác gỡ node `O(1)`. |

**Đổi sang danh sách liên kết đôi, độ phức tạp của cả `roi_hang` có giảm không? Vì sao?**

Không. Danh sách liên kết đôi giúp thao tác gỡ một node đã biết thuận tiện hơn nhờ có liên kết `prev`. Tuy nhiên, chương trình vẫn phải tìm node theo mã phiếu từ đầu hàng; bước tìm kiếm vẫn là `O(n)`. Vì vậy, độ phức tạp tổng thể của `roi_hang` vẫn là `O(n)`, không giảm.

## Cách chạy toàn bộ phần Pha 2

Mở terminal tại thư mục `autofix`, sau đó chạy:

```bash
python -m pytest -q test_roi_hang.py
python kiem_chung.py
```
