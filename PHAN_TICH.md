# Phân tích lỗi: danh bạ tài xế

## 1. Chạy tay kịch bản (mã hiện tại)

Ban đầu h = 0. Hàm hiện tại chỉ cộng mã ASCII của từng ký tự.

| Bước | Ký tự TX1001 | h của TX1001 | Ký tự TX1010 | h của TX1010 |
|---|---|---:|---|---:|
| 1 | T | 84 | T | 84 |
| 2 | X | 172 | X | 172 |
| 3 | 1 | 221 | 1 | 221 |
| 4 | 0 | 269 | 0 | 269 |
| 5 | 0 | 317 | 1 | 318 |
| 6 | 1 | 366 | 0 | 366 |

Hai mã có cùng tập ký tự và số lần xuất hiện của từng ký tự. Phép cộng có tính giao hoán nên thứ tự không ảnh hưởng đến tổng. Cả hai có h = 366 và chỉ số 366 % 8 = 6.

## 2. Khoảng giá trị của h và số ô tối đa được dùng

ord('T') = 84, ord('X') = 88, ord('0') = 48, ord('9') = 57.

- h nhỏ nhất (TX00000): 84 + 88 + 5 × 48 = 412.
- h lớn nhất (TX99999): 84 + 88 + 5 × 57 = 457.
- Có tối đa 457 - 412 + 1 = 46 giá trị h khác nhau.

Nếu chỉ sửa phép chia dư theo capacity mà vẫn dùng phép cộng, bảng 32.768 ô chỉ có thể dùng tối đa 46 ô. Với nguyên trạng mã lỗi (return h % 8), thực tế chỉ có tối đa 8 ô được dùng, từ 0 đến 7.

## 3. Dòng làm các ô từ 8 trở đi luôn rỗng

Dòng `return h % 8` cố định số chia là 8, bất kể kích thước bảng. Sửa thành `return h % self._capacity` để chỉ số thuộc khoảng từ 0 đến capacity - 1 (capacity dương). Đồng thời sửa dòng tính h thành `h = h * 31 + ord(ch)` theo đặc tả.

## 4. Chạy tay hàm băm đúng (h % 16)

Ban đầu r = 0, sau mỗi ký tự tính r = (r * 31 + ord(ch)) % 16.

| Bước | Ký tự TX1001 | h % 16 | Ký tự TX1010 | h % 16 |
|---|---|---:|---|---:|
| 1 | T | 4 | T | 4 |
| 2 | X | 4 | X | 4 |
| 3 | 1 | 13 | 1 | 13 |
| 4 | 0 | 3 | 0 | 3 |
| 5 | 0 | 13 | 1 | 14 |
| 6 | 1 | 4 | 0 | 2 |

TX1001 nằm ở ô 4, TX1010 nằm ở ô 2. Hai mã không còn chung ô. Phép nhân 31 làm thứ tự ký tự ảnh hưởng tới kết quả, nhưng không loại bỏ hoàn toàn khả năng va chạm.

## 5. Ô dài nhất với 20.000 tài xế, trước và sau khi sửa

Thử nghiệm thực tế trên bảng 32.768 ô, thêm lần lượt 20.000 mã `TX%05d` với i từ 0 đến 19999, giống bộ test.

| Chỉ số | Trước khi sửa | Sau khi sửa |
|---|---:|---:|
| Số ô đang dùng | 8 | 7982 |
| Ô dài nhất | 2506 | 7 |
| Số cặp trung bình trên mỗi ô có dữ liệu | 2500 | 2,5056 |
| Số phép so sánh trung bình khi get thành công | 1250,5031 | 2,2437 |

Giả sử mỗi tài xế hiện có được tra với xác suất như nhau. Với ô chứa k cặp, số phép so sánh để tìm lần lượt từng khóa là 1, 2, ..., k. Tổng là k(k+1)/2. Cộng tổng này trên tất cả các ô rồi chia 20.000 để tính trung bình chính xác. Với tra cứu thất bại, get duyệt toàn bộ ô được băm tới; trung bình phụ thuộc phân bố mã truy vấn không tồn tại.

Mã tái hiện phép đo (chạy riêng, không sửa tệp chương trình):

```python
from danh_ba_tai_xe import DriverTable

class OldDriverTable(DriverTable):
    def _index(self, code):
        return sum(ord(ch) for ch in code) % 8

for cls in (OldDriverTable, DriverTable):
    table = cls(32768)
    for i in range(20000):
        table.put('TX%05d' % i, i)
    comparisons = sum(len(b) * (len(b) + 1) // 2 for b in table._buckets)
    print(cls.__name__, table.used_buckets(), table.longest_bucket(),
          comparisons / 20000)
```

## 6. Tính đúng hay tốc độ

put và get cùng sử dụng _index nên cùng một mã luôn được đưa vào và tìm ở cùng một ô. Chaining lưu nhiều cặp trong một ô và so sánh chính xác pair[0] với code, vì vậy va chạm không làm mất dữ liệu hay nhầm tên. Trong các kích thước bảng đang xét, lỗi ảnh hưởng chủ yếu đến tốc độ: ô quá dài làm tra cứu và cập nhật chậm, có thể tiến tới O(n). Với bảng dưới 8 ô, phép chia dư cố định còn có thể gây IndexError.

## 7. Tăng số ô mà quên sửa dòng return

Nếu tăng từ 16 lên 32 ô nhưng giữ `return h % 8`, chỉ các ô 0 đến 7 được dùng. Các ô 8 đến 31 luôn rỗng, bao gồm toàn bộ 16 ô mới. Việc tăng kích thước không giúp giảm va chạm. Nếu dùng số chia cố định 16 thì tương tự, các ô mới từ 16 đến 31 vẫn rỗng.

## 8. Bộ dữ liệu thử

Mỗi dòng là một trường hợp kiểm thử độc lập với DriverTable(16).

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| put('TX1001', 'An'); put('TX1010', 'Bình') | Chỉ số lần lượt 4 và 2; get trả đúng hai tên | Đạt |
| put('TX1009', 'Nam') | _index('TX1009') = 12 > 8; get trả 'Nam' | Đạt |
| get('TX9999', 'không có') trên bảng rỗng | Trả 'không có' | Đạt |
| put('TX1001', 'An'); put('TX1001', 'An (ca tối)') | get trả 'An (ca tối)'; _size = 1 | Đạt |

Kết quả chạy `python danh_ba_tai_xe.py`:

```text
Số tài xế: 12 | số ô: 16
Ô của TX1001, TX1010, TX2100: 4 2 3
Số ô đang dùng: 9 | ô dài nhất: 2 cặp
TX2100 -> Tài xế 12 | TX9999 -> không có
```

Kết quả chạy `pytest -q`: 5 passed.
