# Phân tích và thiết kế: sổ tài xế

## 1. Input / Output

| Hàm / phương thức | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `is_valid_code` | `code` kiểu `str` | `True` nếu đúng dạng `TX` + 4 hoặc 5 chữ số: `"TX1001"`, `"TX54321"` | `False` với `""`, `"TX"`, `"TX123"`, `"TX123456"`, `"TX12A4"`, `"AB1234"` |
| `register` | `code` kiểu `str` (có thể thừa khoảng trắng, chữ thường), `name` kiểu `str` | `"Đã đăng ký TX1001: Nguyễn Văn An"`; bảng lưu `["Nguyễn Văn An", "Nghỉ"]` dưới khoá `"TX1001"` | trùng mã: `"Mã đã tồn tại: TX1001"` và tên cũ giữ nguyên; sai dạng: `"Mã không hợp lệ: TX12A4"` (in mã đã chuẩn hóa, nên `"TX12a4"` in ra `"TX12A4"`) |
| `set_status` | `code` kiểu `str`, `status` kiểu `str` thuộc `("Sẵn sàng", "Đang chở khách", "Nghỉ")` | `"TX1001: Sẵn sàng"`; trạng thái ghi đè tại chỗ, bộ đếm chỉ đổi khi tài xế thật sự vào/ra "Sẵn sàng" | trạng thái được kiểm tra trước nên mã không có vẫn báo `"Trạng thái không hợp lệ: Bay"` chứ không phải `"Không có tài xế"`; mã lạ: `"Không có tài xế TX9999"`; đặt lại `Sẵn sàng` cho tài xế đang `Sẵn sàng`: thông báo giống hệt, bộ đếm đứng nguyên |
| `lookup` | `code` kiểu `str` | `"TX1002 \| Trần Thị Bình \| Đang chở khách"` | `"Không có tài xế TX7777"` |
| `count_available` | không có tham số | `int` = số tài xế đang `Sẵn sàng` | sổ trống trả `0`; không có bẫy nào vì hàm chỉ đọc một biến đếm |

## 2. Chạy tay set_status của kịch bản

Sổ mới đăng ký `TX1001` (An) và `TX1002` (Bình), cả hai đang `Nghỉ`, bộ đếm = 0.

| Lệnh | Trạng thái TX1001 | Trạng thái TX1002 | Bộ đếm |
|---|---|---|---|
| `set_status("TX1001", "Sẵn sàng")` | Sẵn sàng | Nghỉ | 1 |
| `set_status("tx1002", "Sẵn sàng")` | Sẵn sàng | Sẵn sàng | 2 |
| `set_status("TX1002", "Đang chở khách")` | Sẵn sàng | Đang chở khách | 1 |
| `set_status("TX1001", "Sẵn sàng")` | Sẵn sàng | Đang chở khách | 1 |
| `set_status("TX9999", "Nghỉ")` | Sẵn sàng | Đang chở khách | 1 |
| `set_status("TX1001", "Bay")` | Sẵn sàng | Đang chở khách | 1 |

Lệnh 4 là bẫy 4: `TX1001` đã `Sẵn sàng` từ lệnh 1 nên không được cộng thêm. Lệnh 5 và 6 bị từ chối nên bộ đếm giữ nguyên, đúng yêu cầu "lệnh bị từ chối không làm đổi bộ đếm".

## 3. Giá trị lưu trong HashTable

Giá trị lưu cho mỗi mã là một **list hai phần tử** `[tên, trạng thái]` chứ không phải tuple, vì `HashTable.get` trả lại chính object đang nằm trong bucket: muốn đổi trạng thái chỉ cần gán `driver[1] = status` là sửa trực tiếp ô băm, không cần gọi `put` lại. Nếu lưu tuple (bất biến) thì buộc phải `put` lại cả giá trị mới, và `put` với khoá đã có sẽ duyệt lại bucket lần nữa.

Hai ô của bảng sau `register("TX1001", "Nguyễn Văn An")` và `register(" tx1002 ", "Trần Thị Bình")` (bảng còn `capacity = 8`, hàm băm `h * 31 + ord(ch)` cho `TX1001` ra ô 4, `TX1002` ra ô 5):

```text
_buckets[3] = []
_buckets[4] = [["TX1001", ["Nguyễn Văn An", "Nghỉ"]]]
_buckets[5] = [["TX1002", ["Trần Thị Bình", "Nghỉ"]]]
_buckets[6] = []
```

Vì `h("TX1009") = h("TX1001") + 8` nên hai mã này trùng ô, bucket thành chuỗi hai phần tử — đó là lý do `get`/`put` phải so khoá từng cặp trong bucket:

```text
_buckets[4] = [["TX1001", ["Nguyễn Văn An", "Nghỉ"]], ["TX1009", ["Phạm Dũng", "Nghỉ"]]]
```

## 4. Vì sao count_available là O(1)

`count_available()` trả `self._so_san_sang`, một biến số nguyên được cập nhật cộng/trừ 1 ngay trong `set_status` khi trạng thái thật sự đổi. Không có vòng lặp nào, nên mỗi lần gọi là O(1) bất kể sổ có bao nhiêu tài xế. Đo thật: 100.000 lần gọi hết 6,65 ms, tức 0,067 µs/lần; cả kịch bản 100.000 đăng ký + 50.000 đổi trạng thái chạy trong 703,8 ms (ngưỡng 3 giây).

Nếu duyệt cả bảng thì mỗi lần gọi phải chạm đủ 100.000 cặp đã lưu (kèm 262.144 ô của bảng lúc đó), đo được 16,48 ms một lượt. Suy ra 100.000 lần gọi tốn khoảng 1.648 giây, tức hơn 27 phút, với 100.000 × 100.000 = 10.000.000.000 phép so sánh trạng thái. Màn hình điều phối gọi mỗi giây một lần nên cách duyệt bảng không dùng được; bộ đếm duy trì từng bước là bắt buộc.

## 5. Kiểm tra mã đã tồn tại

`register` gọi `self._table.get(code) is not None`. Bảng băm chaining tra khoá trong một ô, mà ô chỉ dài hơn 1 khi có trùng vị trí băm; hệ số tải được giữ ≤ 0,75 nhờ `_resize` gấp đôi số ô, nên độ dài chuỗi coi như hằng và phép tra là O(1) trung bình. Đo lúc tải cao: 100.000 tài xế làm bảng phình từ 8 lên 262.144 ô, hệ số tải còn 0,381.

Phải chuẩn hóa trước khi kiểm tra vì khoá chính là đầu vào của hàm băm: `"tx1001"` và `"TX1001"` cho hai giá trị băm khác nhau, nếu so mã thô thì `get` không thấy gì và tài xế bị đăng ký lần hai ở một ô khác. Hệ quả đúng như bối cảnh bài nêu là một người được tính lương hai lần, và `lookup` khi thì thấy khi thì không.

## 6. Bộ dữ liệu thử

| Đầu vào | Kết quả mong đợi | Kết quả chạy thật |
|---|---|---|
| `register("TX1001", "Nguyễn Văn An")` trên sổ trống | `Đã đăng ký TX1001: Nguyễn Văn An`, trạng thái `Nghỉ` | `Đã đăng ký TX1001: Nguyễn Văn An` |
| `register(" tx1002 ", "Trần Thị Bình")` (bẫy 1) | accepted, in ra mã chuẩn `TX1002` | `Đã đăng ký TX1002: Trần Thị Bình` |
| `register("TX1001", "Lê Văn Cường")` (bẫy 2) | từ chối, tên cũ còn nguyên | `Mã đã tồn tại: TX1001` |
| `lookup("Tx1001")` (bẫy 1) | thấy tài xế ghi bằng chữ hoa | `TX1001 \| Nguyễn Văn An \| Nghỉ` |
| `register("TX123", "X")`, `register("TX123456", "X")`, `register("AB1234", "X")`, `register("", "X")` (bẫy 3) | cả bốn bị từ chối, chuỗi rỗng in thành dòng không có mã | `Mã không hợp lệ: TX123`, `Mã không hợp lệ: TX123456`, `Mã không hợp lệ: AB1234`, `Mã không hợp lệ: ` |
| `set_status("TX1001", "Sẵn sàng")` rồi lặp lại y hệt (bẫy 4) | hai lần cùng thông báo, bộ đếm chỉ lên 1 | `TX1001: Sẵn sàng` rồi `TX1001: Sẵn sàng`, bộ đếm 1 rồi 1 |
| `set_status("TX1001", "Nghỉ")` sau đó (bẫy 4) | bộ đếm giảm về 0 | `TX1001: Nghỉ`, bộ đếm 0 |
| `set_status("TX1001", "Bay")` (thứ tự kiểm tra) | báo lỗi trạng thái, không đổi bộ đếm | `Trạng thái không hợp lệ: Bay`, bộ đếm 0 |
| `set_status("TX9999", "Nghỉ")` và `lookup("TX7777")` | báo không có tài xế, mã in ra đã chuẩn hóa | `Không có tài xế TX9999`, `Không có tài xế TX7777` |
| 100.000 tài xế, đổi trạng thái một nửa, gọi `count_available()` 100.000 lần (bẫy 5) | xong trong 3 giây, bộ đếm = 50.000 | `test_so_tai_xe.py::test_100000_tai_xe` PASS; phần đo riêng chạy hết 703,8 ms cho đăng ký + đổi trạng thái |

## 7. Độ phức tạp

| Hàm | Thời gian | Bộ nhớ phụ |
|---|---|---|
| `is_valid_code` | O(1) — mã tối đa 7 ký tự, `startswith` và `isdigit` chỉ quét phần đuôi cố định | O(1) |
| `register` | O(1) trung bình — một lần `get` để chặn trùng, một lần `put` để lưu; chuỗi trong bucket ngắn vì hệ số tải ≤ 0,75 | O(1) cho mỗi tài xế (list hai phần tử); `_resize` bên trong `HashTable` tốn O(số ô) nhưng thưa và tính amortized |
| `set_status` | O(1) trung bình — `get` ra ô rồi sửa `driver[1]` tại chỗ, không `put` lại, không duyệt sổ | O(1) |
| `lookup` | O(1) trung bình — chỉ một lần `get` | O(1) |
| `count_available` | O(1) — đọc biến đếm, không phụ thuộc số tài xế | O(1) |
