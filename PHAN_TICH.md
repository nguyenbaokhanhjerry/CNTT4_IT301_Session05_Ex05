# Phân tích lỗi: bộ đệm điểm GPS

## 1. \_size và \_capacity sau 6 lần append (mã hiện tại)

| Lần append | \_size | \_capacity | Số tham chiếu chép thêm |
| ---------- | ------ | ---------- | ----------------------- |
| 1          | 1      | 1          | 0                       |
| 2          | 2      | 3          | 1                       |
| 3          | 3      | 3          | 0                       |
| 4          | 4      | 5          | 3                       |
| 5          | 5      | 5          | 0                       |
| 6          | 6      | 7          | 5                       |

Vì sao len ra 7:

Vì hàm len đang trả về \_capacity (số ô có thể chứa), không phải \_size

## 2. Chỉ số \_normalize_index cho qua; chỉ số trỏ vào ô dự phòng

Với \_size = 6, \_capacity = 7

- Chỉ số không âm được cho qua: 0, 1, 2, 3, 4, 5, 6
- Chỉ số âm: -1, -2, -3, -4, -5, -6 lần lượt được đổi thành 5, 4, 3, 2, 1, 0
- Chỉ số 6 được cho qua nhưng trỏ vào ô dự phòng đang chứa None

## 3. Tổng số lần chép khi mở rộng thêm 2 ô; Big-O

Vì số lần chép tăng theo bình phương của số phần tử, một lần append có chi phí trung bình O(n)

## 4. Các lần mở rộng khi gấp đôi; vì sao 16.383

Với 10000 điểm, các lần mở rộng chép 1 + 2 + 4 + ... + 8192 = 16383 tham chiếu

Tổng nhỏ hơn 2n, nên append có chi phí O(1) khấu hao

## 5. Bộ nhớ dự phòng lớn nhất; đánh đổi

Khi vừa mở rộng gấp đôi, sức chứa gần gấp đôi số phần tử đang có. Số ô dự phòng có thể gần bằng số phần tử thật, tức gần 50% số ô đã cấp phát. Đổi lại, chương trình ít phải mở rộng và chép dữ liệu hơn, nên append đạt O(1) khấu hao

## 6. Bộ dữ liệu thử

| Dữ liệu                                       | Kết quả mong đợi                                                                     | Sau khi sửa |
| --------------------------------------------- | ------------------------------------------------------------------------------------ | ----------- |
| Mảng rỗng: a = DynamicArray()                 | len(a) == 0; đọc a[0] báo IndexError                                                 | Đạt         |
| Đọc chỉ số size: tạo 5 phần tử rồi đọc a[5]   | Báo IndexError("Chỉ số ngoài phạm vi phần tử")                                       | Đạt         |
| Đọc chỉ số -size: tạo 5 phần tử rồi đọc a[-5] | Trả về phần tử đầu tiên (GPS1)                                                       | Đạt         |
| Append 8 lần                                  | len(a) == 8, sức chứa là 8; ghi thêm lần nữa thì mở rộng lên 16 và chép 8 tham chiếu | Đạt         |
