
# PHÂN TÍCH LỖI: CHỌN CÁCH XẾP

## 1. Chạy tay count_out_of_order

Dữ liệu: [75, 99, 99, 129, 149]

Mã cũ sử dụng `range(len(prices))`, nên vòng lặp chạy từ k = 0 đến k = 4.

| k | Cặp được so sánh | Kết quả |
|---|---|---|
| 0 | 75 và 99 | Không lệch |
| 1 | 99 và 99 | Bị tính lệch do dùng >= |
| 2 | 99 và 129 | Không lệch |
| 3 | 129 và 149 | Không lệch |
| 4 | 149 và prices[5] | Lỗi IndexError |

Lỗi xảy ra tại k = 4 vì không tồn tại phần tử prices[5].

## 2. Lỗi với giá bằng nhau

Nếu chỉ sửa phạm vi vòng lặp thành `range(len(prices) - 1)` nhưng vẫn giữ điều kiện `>=`, danh sách:

[75, 99, 99, 129, 149]

sẽ có 1 cặp lệch vì 99 >= 99 là đúng.

Khi đó hàm choose_algorithm trả về:

"Gần xếp xong: Insertion sort"

Điều này sai vì danh sách đã được xếp tăng dần. Hai giá bằng nhau không được tính là sai thứ tự.

Cách sửa: đổi điều kiện `>=` thành `>`.

## 3. Lỗi với list một phần tử

Dữ liệu: [120]

Ta có:

- bad = 0
- len(prices) - 1 = 0

Trong code cũ, điều kiện `bad == len(prices) - 1` đúng trước nên hàm trả về:

"Xếp ngược: đảo list"

Đây là kết quả sai vì list một phần tử đã được xếp.

Cách sửa: kiểm tra `bad == 0` trước điều kiện xếp ngược. Không cần thêm trường hợp riêng cho list một phần tử.

## 4. Danh sách lỗi và dữ liệu làm lộ

Có 3 lỗi chính.

| Lỗi | Vị trí | Dữ liệu làm lộ |
|---|---|---|
| Vòng lặp vượt chỉ số | range(len(prices)) | [120] |
| Dùng >= thay vì > | Điều kiện so sánh | [5, 5] |
| Kiểm tra xếp ngược trước đã xếp | Thứ tự if | [120] |

## 5. List xếp ngược

Với list có n phần tử xếp giảm dần, cả n - 1 cặp kề nhau đều lệch.

Ví dụ: [5, 4, 3, 2, 1] có 4 cặp lệch.

Chỉ cần đảo list vì đảo ngược một list giảm dần sẽ tạo ra list tăng dần.

Nếu dùng Bubble Sort với n = 1.000, số phép so sánh là:

n * (n - 1) / 2
= 1.000 * 999 / 2
= 499.500 phép so sánh.

Trong khi đó, đảo list chỉ cần O(n) thời gian.

## 6. Chi phí đo trước

Hàm count_out_of_order duyệt qua n - 1 cặp nên có:

- Số phép so sánh giữa hai giá: n - 1.
- Độ phức tạp thời gian: O(n).
- Bộ nhớ phụ: O(1).

Insertion Sort trên list gần xếp xong thường cần khoảng O(n) phép so sánh.

Vì vậy, việc đo trước cũng tốn O(n). Nếu chỉ để chọn thuật toán, cần cân nhắc vì chi phí đo có thể gần bằng chi phí sắp xếp. Tuy nhiên, trong bài này việc đo giúp nhận biết list xếp ngược để đảo list thay vì chạy Bubble Sort hoặc thuật toán khác.

## 7. Một cặp lệch mà Insertion Sort vẫn tốn nhiều phép so sánh

Dữ liệu:

[2, 3, 4, 5, 6, 1]

Chỉ có một cặp lệch là (6, 1).

Tuy nhiên, khi Insertion Sort đưa số 1 về đầu danh sách, nó phải so sánh với 6, 5, 4, 3, 2.

Với n = 6:

- Bốn lần chèn đầu: mỗi lần 1 phép so sánh.
- Lần chèn cuối: 5 phép so sánh.

Tổng cộng: 4 + 5 = 9 phép so sánh.

Như vậy, có ít cặp lệch chưa chắc Insertion Sort sẽ thực hiện ít phép so sánh.

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| [] | 0 - Đã xếp | 0 - Đã xếp |
| [120] | 0 - Đã xếp | 0 - Đã xếp |
| [20, 20] | 0 - Đã xếp | 0 - Đã xếp |
| [20, 10] | 1 - Xếp ngược | 1 - Xếp ngược |
| [75, 99, 99, 129, 149] | 0 - Đã xếp | 0 - Đã xếp |
| [9, 1, 8, 2, 7, 3] | 3 - Xáo trộn | 3 - Xáo trộn |
