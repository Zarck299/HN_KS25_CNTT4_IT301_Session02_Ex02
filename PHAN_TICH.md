# Phân tích và thiết kế: kho sách Fahasa

## 1. Input / Output

| Chức năng | Dữ liệu nhập | Kết quả hợp lệ | Bẫy dữ liệu |
|---|---|---|---|
| 1. Xem kho sách | Danh sách kho (`books`) | Từng đầu sách kèm STT + `Tổng: <a> đầu sách, <b> cuốn, trị giá <c>.` | Kho rỗng vẫn tính tổng `0 đầu sách, 0 cuốn, trị giá 0đ.` |
| 2. Nhập sách | Mã (`str`); có sẵn: số lượng (`int > 0`); mới: tên (`str`), giá bán (`int > 0`), số lượng (`int > 0`) | Có sẵn: cộng dồn, in `Đã cộng thêm sách. Tồn mới: <tồn>.`<br>Mới: thêm cuối kho, in `Đã thêm sách mới <mã>. Kho có <a> đầu sách.` | Bẫy 1 & 3: số lượng/giá bán `0`, `-2`, `2.5`, `abc`, rỗng hoặc mã/tên trống, trùng mã -> báo `Lỗi: <thông báo>`, kho giữ nguyên. |
| 3. Bán sách | Mã (`str`), số lượng bán (`int > 0`) | Trừ tồn và in số cuốn còn lại (bằng tồn thì còn `0` cuốn). | Bẫy 2: mã không có -> `Lỗi: Mã sách <MÃ> không có trong kho.`; bán quá tồn -> `Lỗi: Không đủ sách: còn <n> cuốn, tồn giữ nguyên.`; tồn giữ nguyên. |
| 4. Top 3 tồn nhiều nhất | Danh sách kho (`books`) | Tối đa 3 sách tồn cao nhất; bằng tồn giữ thứ tự kho. | Kho ít hơn 3 sách hoặc rỗng thì lấy tối đa số hiện có; kho gốc không đổi. |
| Menu | Lựa chọn (`str`, `"1"`-`"5"`) | Chạy chức năng; chọn `"5"` in `Đã đóng sổ kho. Hẹn gặp lại!` và thoát. | Bẫy 4: nhập `abc`, `7`, `2.5`, Enter -> in `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` và hỏi lại. |

## 2. Luồng chương trình
- Tạo `books = make_books()`.
- Lặp menu cho đến khi chọn `5`: kiểm tra lựa chọn `1`-`5` (sai thì báo lỗi và hỏi lại), gọi hàm xử lý chức năng `1`-`4` (bắt lỗi `ValueError` và in `Lỗi: <thông báo>`), chọn `5` thì in `Đã đóng sổ kho. Hẹn gặp lại!` và dừng.
## 3. Top 3 và thứ tự của kho; bộ nhớ phụ
- Không sắp xếp thẳng trên danh sách kho để tránh làm xáo trộn thứ tự gốc của kho và thứ tự khi bằng số lượng tồn.
- Sắp xếp trên bản sao/danh sách chỉ mục (`sorted`) tốn bộ nhớ phụ $O(n)$ theo số đầu sách $n$.
## 4. Big-O

| Chức năng | Big-O thời gian | Lý do |
|---|---|---|
| 1. Xem kho sách| O(n)| Duyệt hết n đầu sách để in và tính tổng|
| 2. Nhập sách| O(n)| Tìm mã tối đa n bước; thêm cuối kho tốn $O(1)$ amortized|
| 3. Bán sách| O(n)| Quét tối đa n đầu sách để tìm mã trước khi trừ tồn|
| 4. Top 3 tồn nhiều nhất| O(log n)| Sắp xếp danh sách n phần tử (hoặc O(n) nếu quét trực tiếp lấy top 3)|