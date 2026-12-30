# Phân tích và thiết kế: lịch suất chiếu CGV

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
| --- | --- | --- | --- |
| 1. Xem lịch | Menu `"1"`, tiêu chí `"1"`/`"2"`/`"3"` (`str`) | In bản sao đã xếp `<k>. <mã> \| <giờ> \| P<phòng> \| <phim> \| <ghế> ghế` (1: giờ, phòng; 2: ghế giảm, giờ, phòng; 3: phim, giờ); không đổi lịch gốc (Bẫy 3) | Tiêu chí sai (`"0"`, `"4"`, `"5"`, `""`, chữ) → `Lỗi: Tiêu chí phải là 1, 2 hoặc 3`. Bẫy 1 (cùng 42 ghế): `S03 → S06 → S01`; Bẫy 2 (cùng giờ): phòng nhỏ trước; Bẫy 5: 20.000 suất ≤ 2 giây |
| 2. Đặt vé | Mã suất (`str`, không phân biệt hoa thường), số vé (`str` → `int` `1..ghế trống`) | Trừ ghế trong `shows`, in `Đã đặt vé suất <mã>, còn <n> ghế` | Không có mã → `Lỗi: Không có suất <mã>`; Bẫy 4 (0 ghế) → `Lỗi: Suất <mã> đã hết vé`; số vé sai (`0`, âm, `2.5`, rỗng, quá ghế trống) → `Lỗi: Số vé phải từ 1 đến <ghế trống>` |
| 3. Suất còn vé | Menu `"3"` (`str`) | In bản sao các suất `ghế trống > 0` xếp theo tiêu chí `"1"` | Bẫy 4: loại suất `0` ghế (`S04` và suất vừa đặt về `0`); không đổi lịch gốc |
| 4. Thoát | Menu `"4"` (`str`) | `Tạm biệt!` rồi dừng | Menu chính ngoài `"1"`–`"4"` → `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 4.` |

## 2. Luồng chương trình

1. **Khởi tạo:** Tạo danh sách gốc `shows = make_shows()` (6 suất theo thứ tự lên lịch).
2. **Vòng lặp chính (`while True`):**
   - Gọi `show_menu()` in menu 4 chức năng, đọc `choice = input("Chọn chức năng (1-4): ").strip()`.
   - **Nhánh `"1"` — Xem lịch theo tiêu chí:**
     1. In menu phụ: `1. Theo giờ chiếu`, `2. Nhiều ghế trống nhất`, `3. Theo tên phim`.
     2. Đọc `criterion = input("Chọn tiêu chí (1-3): ")`.
     3. Gọi `sort_shows(shows, criterion)`:
        - Gọi `check_criterion(criterion)` chuẩn hóa khoảng trắng; nếu không thuộc `{"1", "2", "3"}` → ném `ValueError("Tiêu chí phải là 1, 2 hoặc 3")`.
        - Chọn khóa tuple tương ứng và gọi `sorted(shows, key=...)` một lần, trả về list mới (không sửa `shows`).
     4. Gọi `show_rows(rows)` in kết quả; nếu bắt `ValueError` → in `Lỗi: <thông báo>`.
   - **Nhánh `"2"` — Đặt vé:**
     1. Đọc `code = input("Mã suất: ")` và `seats_text = input("Số vé: ")`.
     2. Gọi `book(shows, code, seats_text)`:
        - Chuẩn hóa `code` (bỏ khoảng trắng, viết hoa) và gọi `find_show(shows, code)`; không thấy → ném `ValueError(f"Không có suất {code}")`.
        - Nếu suất có `ghế trống == 0` → ném `ValueError(f"Suất {mã} đã hết vé")`.
        - Chuyển `seats_text` sang số nguyên; nếu không phải số nguyên hoặc ngoài `1..ghế trống` → ném `ValueError(f"Số vé phải từ 1 đến {ghế_trống}")`.
        - Trừ trực tiếp số ghế trống của suất trong `shows`, trả về `(mã, ghế_còn_lại)`.
     3. In `Đã đặt vé suất <mã>, còn <n> ghế`; nếu bắt `ValueError` → in `Lỗi: <thông báo>`.
   - **Nhánh `"3"` — Xem suất còn vé:**
     1. Gọi `still_open(shows)`: lọc các suất có `s[4] > 0` thành list mới, xếp theo tiêu chí `"1"` bằng `sort_shows(..., "1")`.
     2. Gọi `show_rows(rows)` in kết quả.
   - **Nhánh `"4"` — Thoát:** In `Tạm biệt!` và `break` kết thúc chương trình.
   - **Nhánh khác:** In `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 4.` rồi quay lại đầu vòng lặp.

## 3. Khóa tuple của ba tiêu chí, chạy tay tiêu chí 2

Với suất `s = [mã, phim, giờ, phòng, ghế]`:
- Tiêu chí `"1"`: `(s[2], s[3])` — giờ tăng, cùng giờ phòng tăng.
- Tiêu chí `"2"`: `(-s[4], s[2], s[3])` — ghế giảm (đổi dấu), cùng ghế giờ tăng, rồi phòng tăng.
- Tiêu chí `"3"`: `(s[1], s[2])` — tên phim A-Z, cùng phim giờ tăng.

**Cách Python so sánh hai tuple:** So sánh từng cặp phần tử từ trái sang phải; cặp đầu tiên khác nhau quyết định kết quả, nếu bằng nhau mới xét tiếp phần tử kế tiếp.

**Chạy tay tiêu chí 2 trên 6 suất mẫu:**
- Khóa `(-ghế, giờ, phòng)`: `S01: (-42, "19:30", 3)`, `S02: (-120, "09:15", 1)`, `S03: (-42, "09:15", 2)`, `S04: (0, "21:50", 1)`, `S05: (-80, "14:00", 2)`, `S06: (-42, "19:30", 1)`.
- Sắp tăng dần: `(-120, "09:15", 1) < (-80, "14:00", 2) < (-42, "09:15", 2) < (-42, "19:30", 1) < (-42, "19:30", 3) < (0, "21:50", 1)`.
- Kết quả: `S02 → S05 → S03 → S06 → S01 → S04`.

## 4. Vì sao reverse=True sai

`reverse=True` đảo chiều **toàn bộ tuple**, nên ngoài ghế giảm dần thì giờ cũng bị đảo thành **muộn trước sớm** và phòng thành **lớn trước nhỏ**.

Ở nhóm cùng 42 ghế với khóa `(ghế, giờ, phòng)`: `(42, "19:30", 3) > (42, "19:30", 1) > (42, "09:15", 2)` → ra sai **`S01 (19:30, P3) → S06 (19:30, P1) → S03 (09:15, P2)`** (đúng phải là `S03 → S06 → S01`).

## 5. Big-O, sorted và list.sort()

- **Big-O của `sort_shows`:** Thời gian `O(n log n)` (tốt nhất `O(n)` với Timsort; tính khóa `O(n)`), bộ nhớ phụ `O(n)` — xếp 20.000 suất dễ dàng dưới 2 giây.
- **`sorted()` vs `list.sort()`:** `sorted()` nhận mọi iterable, tạo và trả về **list mới** nên giữ nguyên lịch gốc `shows`; còn `list.sort()` sắp xếp **tại chỗ** (sửa trực tiếp list gốc) và trả về **`None`** theo quy ước của Python để tránh nhầm rằng có tạo bản sao mới.
