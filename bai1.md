# Phân tích lỗi: dải Giá tốt Lazada

## 1. Chạy tay mã hiện tại với k = 3 trên list 9 giá

- Ban đầu: [259, 99, 149, 389, 129, 99, 459, 75, 199]
- Lượt i = 0 (tìm nhỏ nhất từ vị trí 0 đến 8 là 75 ở vị trí 7, đổi chỗ với vị trí 0):
  [75, 99, 149, 389, 129, 99, 459, 259, 199]
- Lượt i = 1 (tìm nhỏ nhất từ vị trí 1 đến 8 là 99 ở vị trí 1, giữ nguyên):
  [75, 99, 149, 389, 129, 99, 459, 259, 199]
- Lượt i = 2 (tìm nhỏ nhất từ vị trí 2 đến 8 là 99 ở vị trí 5, đổi chỗ với vị trí 2):
  [75, 99, 99, 389, 129, 149, 459, 259, 199]

- Vì sao kết quả [75, 99, 99] đúng mà trang shop vẫn bị lỗi: hàm trả về lát cắt 3 phần tử đầu đúng là 3 giá nhỏ nhất, nhưng quá trình đổi chỗ đã làm thay đổi trực tiếp vị trí các phần tử trong list prices gốc dùng để hiển thị trang shop.

## 2. Dòng làm list gốc bị đổi và cách sửa

- Dòng làm list gốc bị đổi là dòng hoán đổi trực tiếp trên tham số đầu vào:
  prices[i], prices[min_index] = prices[min_index], prices[i]
- Cách sửa: nếu k <= 0 thì trả về [] ngay; còn lại tạo một bản sao ban_sao = list(prices) trước khi chạy Selection sort trên bản sao đó để list prices ban đầu được giữ nguyên.

## 3. Trường hợp k = -2 và k = 0

- Với k = -2: hàm range(-2) rỗng nên vòng for chạy 0 lượt. Sau đó lệnh prices[:-2] cắt từ đầu đến trước 2 phần tử cuối nên trả về 7 phần tử đầu của list (tức là [75, 99, 99, 389, 129, 149, 459]).
- Với k = 0: vòng for cũng chạy 0 lượt nhưng lát cắt prices[:0] tình cờ trả về list rỗng [] nên khớp với yêu cầu tắt dải Giá tốt.

## 4. Lỗi khi list có 4 món và k = 10

- Lỗi xảy ra ở lượt i = 4 (lượt thứ 5), ngay tại dòng:
  prices[i], prices[min_index] = prices[min_index], prices[i]
- Nguyên nhân: list chỉ có 4 phần tử (chỉ số hợp lệ từ 0 đến 3). Khi i chạy tới 4, min_index bằng 4 vượt quá chỉ số lớn nhất của list nên Python báo IndexError: list index out of range. Cần giới hạn số lượt chạy tối đa là min(k, len(ban_sao)).

## 5. Số phép so sánh sau khi sửa

- Chạy k lượt Selection sort trên n món tốn số phép so sánh là:
  (n - 1) + (n - 2) + ... + (n - k) = k * n - k * (k + 1) / 2
- Với n = 2000 và k = 5:
  - Chạy 5 lượt tốn: 1999 + 1998 + 1997 + 1996 + 1995 = 9985 phép so sánh.
  - Xếp cả list 2000 món tốn: 2000 * 1999 / 2 = 1.999.000 phép so sánh (gấp khoảng 200 lần so với chỉ chạy 5 lượt).

## 6. Khi nào nên chạy k lượt và khi nào tốn như nhau

- Nên chạy k lượt khi k nhỏ hơn rất nhiều so với tổng số món n của shop (ví dụ shop có vài nghìn món nhưng chỉ lấy 3 đến 6 món lên dải Giá tốt).
- Hai cách tốn số phép so sánh bằng nhau khi k >= n - 1 (lấy gần hết hoặc lấy toàn bộ danh sách món của shop), vì lúc đó Selection sort đều phải duyệt gần như toàn bộ các lượt.

## 7. Bộ nhớ phụ và hướng không chép cả list

- Bộ nhớ phụ của hàm sau khi sửa là O(n), do phải tạo một bản sao ban_sao = list(prices) có độ dài bằng đúng n phần tử của list gốc.
- Cách giữ list gốc mà không chép cả list (tốn O(k) bộ nhớ phụ): tạo một list kết quả rỗng chỉ chứa tối đa k phần tử và một tập lưu chỉ số đã chọn; qua mỗi lượt duyệt list gốc để tìm giá nhỏ nhất chưa có trong tập chỉ số rồi thêm vào list kết quả.

## 8. Năm bộ dữ liệu thử và kết quả chạy thực tế

| STT | Bộ dữ liệu thử | Kết quả mong đợi | Kết quả chạy thực tế |
|---|---|---|---|
| 1 | List rỗng: cheapest_k([], 3) | [] | [] |
| 2 | Tắt dải: cheapest_k([259, 99, 149], 0) | [] | [] |
| 3 | k âm: cheapest_k([259, 99, 149], -2) | [] | [] |
| 4 | k lớn hơn số món: cheapest_k([120, 80, 95, 60], 10) | [60, 80, 95, 120] | [60, 80, 95, 120] |
| 5 | Giá trùng nhau: cheapest_k([99, 50, 99, 50, 120], 3) | [50, 50, 99] | [50, 50, 99] |