# Phân tích lỗi: chèn điểm dừng vào lộ trình

 1. Chạy tay chèn "Chợ Lớn" (mã hiện tại)

Trạng thái trước khi gọi  route.insert(1, "Chợ Lớn") :
-  _size = 3 ,  _capacity = 4 
-  _data = ['Đón khách', 'Bến Thành', 'Sân bay', None] 
-  index = 1 ,  range(1, 3)  chạy với  j = 1 , sau đó  j = 2 . Sau vòng lặp gán  _data[1] = "Chợ Lớn"  và  _size  thành  4 .

| Vòng (j) | Lệnh gán | _data sau vòng |
|---|---|---|
|  j = 1  |  _data[2] = _data[1]  ( moves  = 1) |  ['Đón khách', 'Bến Thành', 'Bến Thành', None]  |
|  j = 2  |  _data[3] = _data[2]  ( moves  = 2) |  ['Đón khách', 'Bến Thành', 'Bến Thành', 'Bến Thành']  |
| Sau vòng |  _data[1] = "Chợ Lớn" ,  _size = 4  |  ['Đón khách', 'Chợ Lớn', 'Bến Thành', 'Bến Thành']  |

Vòng làm mất "Sân bay": Vòng  j = 1  ( _data[2] = _data[1] ) đã ghi đè  'Bến Thành'  lên ô  _data[2]  vốn đang giữ  'Sân bay' .

 2. Vòng dịch đúng chiều; chạy tay lại

Vòng dịch phải đi từ phải sang trái (từ  _size  lùi về  index + 1 ):

   python
for j in range(self._size, index, -1):
    self._data[j] = self._data[j - 1]
    self.moves += 1

Chạy tay lại route.insert(1, "Chợ Lớn") từ _data = ['Đón khách', 'Bến Thành', 'Sân bay', None], _size = 3, _capacity = 4, index = 1:
j = 3: _data[3] = _data[2] ('Sân bay') ['Đón khách', 'Bến Thành', 'Sân bay', 'Sân bay'], moves = 1.
j = 2: _data[2] = _data[1] ('Bến Thành')  ['Đón khách', 'Bến Thành', 'Bến Thành', 'Sân bay'], moves = 2.
Gán _data[1] = "Chợ Lớn", _size = 4  ['Đón khách', 'Chợ Lớn', 'Bến Thành', 'Sân bay'].
Số lần dịch: 2 tham chiếu (moves = 2).

 3. Vì sao lần chèn thứ hai báo IndexError

 Sau lần chèn thứ nhất, _size tăng lên 4 và _capacity vẫn là 4 (mảng đã đầy). Phương thức insert hiện tại không kiểm tra _size == _capacity để gọi _resize(2 * _capacity), đồng thời không quy đổi chỉ số âm (index = -1).

 Khi gọi route.insert(-1, "Quận 3"), vòng lặp range(-1, 4) chạy tới j = 3 và thực hiện _data[j + 1] = _data[j], tức gán vào _data[4]. Do _capacity == 4, chỉ số hợp lệ lớn nhất của _data là 3, nên Python phát sinh IndexError: list assignment index out of range.

Tại thời điểm xảy ra lỗi:

_capacity = 4

_size = 4

4. Chỉ số âm

Mã hiện tại xử lý index = -1 thế nào: Mã hiện tại không xử lý chỉ số âm; index giữ nguyên giá trị -1 và đi thẳng vào range(-1, self._size), gây dịch sai vị trí và chạm tới _data[4] gây IndexError.

Theo đặc tả index = -1 phải thành chỉ số nào: Với index < 0, quy đổi index += self._size. Khi _size (trước khi chèn, sau khi đã mở rộng nếu đầy) bằng 4, index = -1 + 4 = 3 (chèn ngay trước phần tử cuối cùng đang ở chỉ số 3, đẩy phần tử cuối sang chỉ số 4).

index = -99 thì sao: Sau khi cộng self._size, index vẫn nhỏ hơn 0 (index < 0), nên kẹp về đầu danh sách: index = 0.

5. Số tham chiếu phải dịch; Big-O

Với lộ trình có n = 6 điểm dừng (giả sử vùng lưu trữ đã đủ chỗ):
Chèn vào  |   Số tham chiếu dịch
0             6
2             4
len           0

Độ phức tạp thời gian (Big-O) của insert:

Trường hợp tốt nhất: O(1) (khi chèn vào cuối index == _size, không cần dịch phần tử nào; chi phí mở rộng mảng là O(1) phân bổ đều).
Trường hợp xấu nhất: O(n) (khi chèn vào đầu index == 0, cần dịch toàn bộ $n$ tham chiếu; nếu mảng đầy thì _resize cũng tốn O(n) sao chép, tổng vẫn là O(n)).

6. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| Lộ trình rỗng [], insert(0, "A") | stops() là ["A"] ,  len  là  1 ,  moves  là  0  | Đạt ( ["A"] ,  len == 1 ,  moves == 0 ) |
| Chèn khi đầy ( _size == _capacity ), ví dụ  ["A", "B"]  ( cap=2 ),  insert(0, "X")  rồi  insert(0, "Y")  | Tự mở rộng  _capacity  lên  4 ,  stops()  là  ["Y", "X", "A", "B"] ,  len  là  4  | Đạt ( _capacity == 4 ,  ["Y", "X", "A", "B"] ,  len == 4 ) |
| Chỉ số âm:  ["A", "B", "C"] ,  insert(-1, "X")  và  insert(-99, "Y")  |  insert(-1, "X")  ->  ["A", "B", "X", "C"] ; tiếp tục  insert(-99, "Y")  ->  ["Y", "A", "B", "X", "C"]  | Đạt |
| Chỉ số vượt:  ["A", "B", "C"] ,  insert(99, "Z")  | Kẹp  index  về  len  ( 3 ),  stops()  là  ["A", "B", "C", "Z"] ,  moves  là  0  | Đạt ( ["A", "B", "C", "Z"] ,  moves == 0 ) |