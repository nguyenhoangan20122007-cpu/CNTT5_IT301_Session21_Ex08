# PHÂN TÍCH BÀI 8 – DOANH THU THEO KHOẢNG NGÀY

## 1. Mảng cộng dồn của mười ngày mẫu

Doanh thu:

`revenue = [42, 38, 51, 60, 75, 80, 47, 39, 55, 63]`

Mảng cộng dồn:

`prefix = [0, 42, 80, 131, 191, 266, 346, 393, 432, 487, 550]`

Trong đó `prefix[k]` là tổng doanh thu của k ngày đầu tiên.

## 2. Lỗi công thức trong `period_total`

Mã cũ dùng:

`prefix[last_day] - prefix[first_day]`

Với ngày 3 đến ngày 5, mã cũ trừ `prefix[5] - prefix[3] = 266 - 131 = 135`. Hai phần tử này tương ứng với tổng 5 ngày đầu trừ tổng 3 ngày đầu, nên chỉ cộng ngày 4 và ngày 5: `60 + 75 = 135`. Doanh thu ngày 3 là 51 bị bỏ sót.

Đổi yêu cầu ngày 3 đến hết ngày 5 sang lát cắt:

`revenue[2:5]`

Vì vậy `lo = 2`, `hi = 5`. Theo quy tắc prefix cho `revenue[lo:hi]`, tổng là `prefix[hi] - prefix[lo]`.

Với ngày bắt đầu `first_day` và ngày kết thúc `last_day`, lát cắt tương ứng là:

`revenue[first_day - 1:last_day]`

Do đó công thức tổng quát là:

`prefix[last_day] - prefix[first_day - 1]`

Ví dụ ngày 3 đến ngày 5:

`prefix[5] - prefix[2] = 266 - 80 = 186`

## 3. Vì sao khoảng một ngày ra 0?

Mã cũ tính `prefix[d] - prefix[d]` khi chọn riêng ngày d, nên kết quả luôn bằng 0. Công thức mới tính:

`period_total(prefix, d, d) = prefix[d] - prefix[d - 1]`

Riêng ngày 1, phép trừ là `prefix[1] - prefix[0] = 42 - 0 = 42`. Như vậy `prefix[0]` là phần tử được dùng khi `first_day = 1`.

## 4. Kiểm tra chỉ số, không truy cập ngoài mảng

Giả sử có n ngày và `1 <= first_day <= last_day <= n`.

Mảng `prefix` có n + 1 phần tử, với chỉ số hợp lệ từ 0 đến n. Chỉ số `last_day` nằm trong [1, n], còn `first_day - 1` nằm trong [0, n - 1]. Cả hai đều hợp lệ trong `prefix`. Khi `first_day = 1`, chỉ số dưới là 0 và dùng `prefix[0] = 0`.

## 5. Lỗi hiệu năng trong `answer_all`

Mã cũ đặt `build_prefix(revenue)` bên trong vòng lặp:

`for first_day, last_day in queries:`

Với n = 20.000 ngày và q = 20.000 câu hỏi, mã cũ dựng lại mảng cộng dồn q lần. Mỗi lần dựng cần n phép cộng, tổng cộng khoảng:

`n × q = 20.000 × 20.000 = 400.000.000` phép cộng.

Sau khi chuyển `build_prefix(revenue)` ra trước vòng lặp, mảng cộng dồn chỉ được dựng một lần: khoảng 20.000 phép cộng. Mỗi câu hỏi chỉ thực hiện một phép trừ, nên 20.000 câu hỏi cần thêm 20.000 phép trừ.

## 6. Lưu ý khi doanh thu thay đổi

Nếu doanh thu của một ngày thay đổi sau khi đã dựng mảng cộng dồn, mảng `prefix` cũ không tự cập nhật. Các câu trả lời dùng mảng đó có thể bị sai. Cần dựng lại mảng cộng dồn sau khi dữ liệu thay đổi (bài này không yêu cầu cài đặt cập nhật).

## 7. Độ phức tạp

- Trước khi sửa: `O(n × q)`, vì dựng mảng cộng dồn O(n) cho từng câu hỏi.
- Sau khi sửa: `O(n + q)`, vì dựng mảng một lần O(n), sau đó mỗi câu hỏi xử lý O(1).
- Bộ nhớ phụ: O(n) cho mảng cộng dồn và O(q) cho danh sách dòng kết quả.

## 8. Năm bộ dữ liệu thử

### Bộ 1 – Một ngày đầu

- Dữ liệu: `revenue = [42]`
- Câu hỏi: `queries = [(1, 1)]`
- Kết quả mong đợi (cộng tay): `["Ngày 1 đến 1: 42 triệu đồng"]`
- Kết quả chạy thật: `["Ngày 1 đến 1: 42 triệu đồng"]`

### Bộ 2 – Một ngày cuối

- Dữ liệu: `revenue = [42, 38, 51, 60, 75, 80, 47, 39, 55, 63]`
- Câu hỏi: `queries = [(10, 10)]`
- Kết quả mong đợi (cộng tay): `["Ngày 10 đến 10: 63 triệu đồng"]`
- Kết quả chạy thật: `["Ngày 10 đến 10: 63 triệu đồng"]`

### Bộ 3 – Cả kỳ

- Dữ liệu: `revenue = [42, 38, 51, 60, 75, 80, 47, 39, 55, 63]`
- Câu hỏi: `queries = [(1, 10)]`
- Cộng tay: `42 + 38 + 51 + 60 + 75 + 80 + 47 + 39 + 55 + 63 = 550`
- Kết quả mong đợi: `["Ngày 1 đến 10: 550 triệu đồng"]`
- Kết quả chạy thật: `["Ngày 1 đến 10: 550 triệu đồng"]`

### Bộ 4 – Hai ngày liền nhau

- Dữ liệu: `revenue = [42, 38, 51, 60, 75, 80, 47, 39, 55, 63]`
- Câu hỏi: `queries = [(3, 4)]`
- Cộng tay: `51 + 60 = 111`
- Kết quả mong đợi: `["Ngày 3 đến 4: 111 triệu đồng"]`
- Kết quả chạy thật: `["Ngày 3 đến 4: 111 triệu đồng"]`

### Bộ 5 – Danh sách câu hỏi rỗng

- Dữ liệu: `revenue = [42, 38, 51, 60, 75, 80, 47, 39, 55, 63]`
- Câu hỏi: `queries = []`
- Kết quả mong đợi: `[]`
- Kết quả chạy thật: `[]`

## 9. Kết luận kiểm thử

Đã kiểm tra năm trường hợp trên, cùng các test trong `test_doanh_thu_ngay.py`. Lệnh kiểm thử: `pytest -q`.
