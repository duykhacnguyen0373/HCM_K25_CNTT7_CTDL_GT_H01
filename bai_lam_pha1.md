# BÀI LÀM PHA 1 – HACKATHON 01

- **Mã đề:** 04
- **Họ tên:**
- **Lớp:**
- **Link repository:**
- **Hệ điều hành (Windows/macOS):** Windows (điền/xác nhận trên máy cá nhân)
- **Phiên bản Python (gõ `python --version`):** Python 3.13.5 (môi trường thực thi hiện tại)

## 4.1. Phân tích độ phức tạp

| Hàm | Độ phức tạp thời gian (xấu nhất) | Lý do (một câu) |
|---|---|---|
| tim_o_to | O(n) | Duyệt tối đa n ô tô, mỗi lần so sánh mã phiếu mất O(1). |
| loc_trung | O(n²) | Với mỗi ô tô, kiểm tra mã đã có trong list kết quả có thể mất O(n). |
| goi_het | O(n²) | `pop(0)` phải dịch chuyển các phần tử còn lại, lặp n lần. |

## 4.2. Hàng ô tô chờ sửa

> Chấm trực tiếp trên file autofix/hang_doi.py. Đánh dấu `[x]` vào các mục đã làm để tự kiểm tra.

- [x] enqueue
- [x] dequeue (gồm trường hợp hàng rỗng và lấy phần tử cuối cùng)
- [x] size

## 4.3. Lịch sửa chữa có nút Hoàn tác

> Chấm trực tiếp trên file autofix/lich_sua.py.

- [x] huy_sua
- [x] hoan_tac

## 4.4. Nút Làm lại

> Chấm trực tiếp trên file autofix/lich_sua.py.

- [x] hoan_tac đẩy thao tác vào _lam_lai
- [x] lam_lai
- [x] dat_sua, huy_sua xoá hết các thao tác chờ làm lại


## 4.5. Đệ quy

> Mục a và phần sửa hàm ở mục b chấm trực tiếp trên file autofix/de_quy.py.

### b) Mã làm hàm la_doi_xung lỗi

```text
(Ghi mã đã thử vào đây – xoá dòng này)

```

### b) Tên lỗi Python báo

```text
(Dán dòng lỗi cuối cùng vào đây – xoá dòng này)

```

### b) Nguyên nhân

(Viết 1-2 câu – xoá dòng này)
