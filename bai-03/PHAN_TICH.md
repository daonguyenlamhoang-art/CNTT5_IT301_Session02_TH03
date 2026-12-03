# Phân tích và thiết kế: check-in Vietjet

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1 (3 cách xem) | Chọn "1" (str), cách xem "1"/"2"/"3" (str); nếu chọn 2 hoặc 3 thì nhập thêm k (str) | Cách 1: in toàn bộ có số thứ tự và `Tổng: <n> hành khách`. Cách 2: in k người đầu. Cách 3: in k người cuối | k > số người: in tất cả. Danh sách rỗng: `Danh sách hành khách đang trống.` Bẫy 4: k sai (0, âm, thực, chữ, trống) -> `Lỗi: Số hành khách phải là số nguyên dương`; cách xem sai -> `Lựa chọn không hợp lệ.` |
| 2 | Chọn "2" (str), mã đặt chỗ, họ tên, hành lý kg (đều str) | Chèn đúng vị trí tăng dần, in `Đã check-in <MÃ> ở vị trí <i>/<n>.` (Bẫy 3: mã nhỏ nhất vào vị trí 1, lớn nhất vào cuối) | Bẫy 1 & 2 (danh sách giữ nguyên): mã sai dạng -> `Lỗi: Mã đặt chỗ phải gồm 2 chữ cái và 3 chữ số`; mã trùng -> `Lỗi: Mã đặt chỗ <MÃ> đã check-in`; tên trống -> `Lỗi: Họ tên không được để trống`; hành lý ngoài 0..40 hoặc không phải số nguyên -> `Lỗi: Hành lý phải là số nguyên từ 0 đến 40 kg` |
| 3 (2 cách tìm) | Chọn "3" (str), cách tìm "1"/"2" (str), mã đặt chỗ (str) | `<Cách tìm>: <thông tin> (so sánh <k> mã).` hoặc `<Cách tìm>: không có <MÃ> (so sánh <k> mã).` | Mã viết thường/thừa khoảng trắng vẫn nhận đúng. Cách tìm sai -> `Lựa chọn không hợp lệ.` |
| 4 | Chọn "4" (str) | `Tổng hành lý: <tổng> kg. Vượt 20 kg: <số người> hành khách.` | Danh sách rỗng: tổng 0 kg, vượt 20 kg là 0 hành khách |
| Menu chính, menu phụ | Lựa chọn "1".."5" (str) | Chọn "5": in `Đóng quầy check-in. Chúc chuyến bay tốt đẹp!` và thoát | Bẫy 4: menu phụ sai -> `Lựa chọn không hợp lệ.`; menu chính ngoài 1-5 -> `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` và hỏi lại |

## 2. Luồng chương trình

1. Khởi tạo danh sách hành khách mẫu bằng `passengers = make_passengers()`.
2. Lặp `while True`:
   - Gọi `show_menu()` để in menu 5 chức năng.
   - Đọc lựa chọn `choice = input("Chọn chức năng (1-5): ").strip()`.
   - Nếu `choice == "1"`: gọi `view_menu(passengers)` -> hiện menu phụ (1 toàn bộ, 2 k người đầu, 3 k người cuối); nếu chọn 2 hoặc 3 thì kiểm tra `k` bằng `parse_count` rồi gọi `first_k`/`last_k` và in bằng `print_list`.
   - Nếu `choice == "2"`: gọi `checkin_menu(passengers)` -> nhập mã, tên, hành lý, gọi `check_in`, bắt `ValueError` để in `Lỗi: <thông báo>`.
   - Nếu `choice == "3"`: gọi `find_menu(passengers)` -> hiện menu phụ (1 tìm tuần tự, 2 tìm có dừng sớm), nhập mã rồi gọi `find_linear` hoặc `find_early_stop` và in kết quả kèm số mã đã so sánh.
   - Nếu `choice == "4"`: gọi `baggage_stats(passengers)` và in tổng kg hành lý cùng số hành khách vượt 20 kg.
   - Nếu `choice == "5"`: in `Đóng quầy check-in. Chúc chuyến bay tốt đẹp!` rồi `break`.
   - Trường hợp khác: in `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.`.

## 3. Số lần so sánh của hai cách tìm

Trên 6 hành khách mẫu (`AB123, BK207, CK310, DN452, HV518, QT609`):

| Mã | Tìm tuần tự | Tìm có dừng sớm |
|---|---|---|
| DN452 | 4 | 4 |
| CA000 | 6 | 3 |
| AA000 | 6 | 1 |
| ZZ999 | 6 | 6 |

Nhận xét và Big-O:
- Khi nào dừng sớm có lợi: khi mã cần tìm không có trong danh sách và nhỏ hơn mã đứng cuối (càng nhỏ càng tiết kiệm nhiều, ví dụ `AA000` chỉ so 1 lần thay vì 6, `CA000` so 3 lần thay vì 6 vì gặp `CK310 > CA000` là dừng ngay).
- Khi nào dừng sớm không có lợi: khi mã có tồn tại trong danh sách (như `DN452`, hai cách đều dừng ngay khi thấy nên đều tốn 4 lần), hoặc khi mã không có nhưng lớn hơn mã cuối cùng (như `ZZ999`, cả hai đều phải duyệt hết cả 6 mã).
- Big-O xấu nhất của cả hai cách đều là O(n) (xảy ra khi mã ở vị trí cuối hoặc mã không có và lớn hơn mã cuối cùng).

## 4. Chi phí check-in giữ thứ tự; bộ nhớ phụ của thống kê

Chi phí check-in giữ thứ tự theo n:
- Kiểm tra mã đã check-in chưa: duyệt tối đa n phần tử tốn O(n) bước.
- Tìm vị trí chèn `pos`: duyệt từ đầu đến khi gặp mã lớn hơn, tốn khoảng `pos` bước (tối đa n bước nếu chèn cuối).
- Chèn vào danh sách (`passengers.insert(pos, ...)`): vì list lưu các phần tử liên tiếp nên phải dịch `n - pos` phần tử phía sau sang phải 1 vị trí (chèn đầu tốn n bước dịch, chèn cuối tốn 0 bước dịch).
- Cộng bước tìm vị trí và bước dịch phần tử luôn tốn cỡ n bước (bù trừ nhau: chèn đầu tìm ít nhưng dịch nhiều, chèn cuối tìm nhiều nhưng dịch ít), thêm bước kiểm tra trùng nên tổng chi phí check-in là O(n).

Vì sao chức năng 4 chỉ cần bộ nhớ phụ O(1):
- Hàm `baggage_stats` chỉ duyệt qua danh sách `passengers` một lần và dùng đúng 2 biến số nguyên (`total_kg` để cộng dồn cân nặng và `over_limit_count` để đếm người vượt 20 kg), không tạo thêm list phụ để lọc danh sách hành khách vượt cân. Số biến phụ là hằng số không tăng theo số hành khách n nên bộ nhớ phụ là O(1).
