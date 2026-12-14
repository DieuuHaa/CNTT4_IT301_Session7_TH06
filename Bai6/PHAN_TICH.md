# Phân tích và thiết kế: giá cổ phiếu SSI

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
| --- | --- | --- | --- |
| `1. Thêm giá phiên mới` | `text` (`str` hoặc `int`) | Chuyển sang số nguyên và thêm vào cuối `prices`; in `Đã thêm phiên <số phiên>.` | Không phải số nguyên (`"1.5"`, `"abc"`, `""`, `bool`) hoặc nằm ngoài `[1.000, 10.000.000]` (`"500"`, `"10000001"`, `"-5000"`) → `Lỗi: Giá phải là số nguyên từ 1.000 đến 10.000.000` |
| `2. Xem k phiên gần nhất` | `k` (`str` chuyển thành `int`) | In danh sách `k` giá gần nhất định dạng `102.800đ, ...` và `Trung bình <m> phiên: <avg>đ` (làm tròn xuống `//`) | `k` không phải số nguyên dương (`"0"`, âm, chữ) → `Lỗi: Số phiên phải là số nguyên dương`; `k > len(prices)` → tự động lấy toàn bộ `len(prices)` phiên hiện có; danh sách rỗng → `Chưa có dữ liệu phiên nào.` |
| `3. Thời điểm mua bán tốt nhất trong quá khứ` | Không cần nhập thêm | In `Mua phiên <b_day>, bán phiên <s_day>: lãi <profit>đ mỗi cổ phiếu.` (1-indexed, ưu tiên bán sớm rồi mua sớm khi đồng lãi) | Danh sách `< 2` phiên hoặc giá chỉ giảm/đi ngang (lãi tối đa $\le 0$) → `Không có cơ hội mua bán có lãi.` |
| `4. Đo hiệu năng` | Không cần nhập thêm (`SIZES = (50000, 100000, 200000)`) | Chạy `benchmark(SIZES)` in số phiên `n`, thời gian `ms` qua `timeit` và dung lượng `sys.getsizeof(prices)` | Thời gian đo thực tế phụ thuộc tải CPU nhưng vẫn đảm bảo tuyến tính $O(n)$ |
| `5. Thoát` / chọn sai | `choice` (`str`) | Nhập `5` → `Lưu ý: số liệu chỉ để học, không phải khuyến nghị đầu tư. Tạm biệt!` | Nhập ngoài `1-5` → `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` |

## 2. Luồng chương trình

1. Khởi tạo `prices = make_prices()` gồm 10 phiên mẫu của mã FPT (`97.500đ` → `103.500đ`).
2. Vòng lặp `while True`: gọi `show_menu()` và đọc `choice`.
3. Trong khối `try ... except ValueError as err`:
   - Nhánh `1`: đọc chuỗi giá, gọi `add_price(prices, text)` kiểm tra chặt số nguyên trong `[1.000, 10.000.000]`.
   - Nhánh `2`: đọc `k`, kiểm tra nguyên dương, gọi `recent_average(prices, k)` lấy đoạn cuối `prices[-k:]` và tính trung bình chia nguyên.
   - Nhánh `3`: gọi `best_trade(prices)` tìm cặp mua/bán tối ưu chỉ trong **một lượt duyệt** với bộ nhớ phụ $O(1)$.
   - Nhánh `4`: chạy `benchmark(SIZES)` và in kết quả đo từng mức kích thước.
   - Nhánh `5`: in dòng lưu ý miễn trừ trách nhiệm và thoát.
4. Nếu phát sinh `ValueError`, in `Lỗi: <thông báo>` và quay lại menu.

## 3. Thử mọi cặp và một lượt duyệt

| Cách | Số phép so sánh | Big-O | Ước tính 500.000 phiên |
| --- | --- | --- | --- |
| Thử mọi cặp | $\frac{n(n-1)}{2}$ cặp `(mua, bán)`, với `n = 500.000` là $124.999.750.000$ phép kiểm tra | $O(n^2)$ thời gian, $O(1)$ bộ nhớ phụ | Mất hàng chục đến hàng trăm phút trên Python |
| Một lượt | Tối đa `2(n - 1)` phép so sánh (`profit > best_profit` và `prices[i] < min_price`), với `n = 500.000` là `999.998` phép | $O(n)$ thời gian, $O(1)$ bộ nhớ phụ | Khoảng ~`70–85 ms` (đạt giới hạn `< 1 giây` trong `kiem_tra.py`) |

Chạy tay trên 10 phiên mẫu:

| Phiên | Giá | Phiên thấp nhất đến đây | Lãi tốt nhất |
| --- | --- | --- | --- |
| 1 | `97.500` | Phiên 1 (`97.500`) | Chưa có (`None`) |
| 2 | `98.200` | Phiên 1 (`97.500`) | `700` (mua 1, bán 2) |
| 3 | `96.800` | Phiên 3 (`96.800`) | `700` (mua 1, bán 2) |
| 4 | `95.400` | Phiên 4 (`95.400`) | `700` (mua 1, bán 2) |
| 5 | `99.100` | Phiên 4 (`95.400`) | `3.700` (mua 4, bán 5) |
| 6 | `101.300` | Phiên 4 (`95.400`) | `5.900` (mua 4, bán 6) |
| 7 | `100.200` | Phiên 4 (`95.400`) | `5.900` (mua 4, bán 6) |
| 8 | `102.800` | Phiên 4 (`95.400`) | `7.400` (mua 4, bán 8) |
| 9 | `101.900` | Phiên 4 (`95.400`) | `7.400` (mua 4, bán 8) |
| 10 | `103.500` | Phiên 4 (`95.400`) | `8.100` (mua 4, bán 10) |

## 4. Số đo trên máy của bạn

Phiên bản Python, máy đo: `Python 3.14.5`, CPU `Intel(R) Core(TM) i3-10110U CPU @ 2.10GHz`, hệ điều hành `Windows` (đo bằng `benchmark((50000, 100000, 200000), number=5)`).

| n | best_trade (ms) | getsizeof (byte) |
| --- | --- | --- |
| 50.000 | `8.820` | `444.376` |
| 100.000 | `15.574` | `800.984` |
| 200.000 | `28.253` | `1.624.056` |
